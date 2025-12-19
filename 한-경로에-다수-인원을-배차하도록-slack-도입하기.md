## 들어가며

가치타 서비스의 핵심은 **여러 예약자들을 제한된 시간 내에 효율적으로 배차**하는 것입니다.  
하지만 초기 구현에서는 단 한 명의 시간 조건만 어긋나도 전체 경로가 배차 불가능 판정을 받는 문제가 있었습니다.  

이를 해결하기 위해, Slack(여유 시간) 개념을 알고리즘에 도입했습니다.  
이번 글에서는 Slack 도입 전후의 구조 차이와, 실제 코드 레벨에서의 개선 과정을 공유합니다.

<br/>

## 문제 상황: “조금이라도 어긋나면 배차 불가”

초기 구현은 매우 단순한 규칙을 가지고 있었습니다.

- 출발 시각 기준으로 각 노드에 도착 시간을 순차적으로 누적 계산한다.
- 각 노드의 마감 시간(deadline) 범위를 초과하면 곧바로 배차에 실패한다.

```java
// (변경 전) 노드 시간 업데이트
private List<NodeDto> updateNodeTime(List<NodeDto> nodeList, List<Integer> durationList) {
    List<NodeDto> updatedList = new ArrayList<>();
    LocalTime baseTimeSec = nodeList.get(0).time();
    int cumulativeSec = 0;

    updatedList.add(nodeList.get(0));

    for (int i = 1; i < nodeList.size(); i++) {
        cumulativeSec += durationList.get(i - 1);
        LocalTime newTime = baseTimeSec.plusSeconds(cumulativeSec);

        NodeDto updatedNode = NodeDto.updateTime(nodeList.get(i), newTime);
        updatedList.add(updatedNode);
    }

    return updatedList;
}
```

이 방식의 문제는 조금만 늦어져도 실패 처리가 난무한다는 점이었습니다.
예를 들어, 도착 허용 범위 08:00 ~ 08:30 인 승객을 08:32에 도착시키게 되면, 전체 경로가 바로 배차 불가로 떨어집니다.
이 경우 2분 정도는 충분히 배차할 수 있는데도 말이죠.

<br/>

## 해결 아이디어: Slack(여유 시간) 계산하기

Slack은 각 노드의 deadline 대비 남는 시간을 계산해, 경로에 추가 배차가 가능한지 판단하는 지표입니다.

* Slack = prevNode.deadline.latest - (currentNode.예상 도착 시각)
* Slack > 0 → 여유 있음 → 다른 승객을 끼워 넣을 수 있음
* Slack ≤ 0 → 여유 없음 → 더 이상 경로 확장 불가

<br/>

## 개선된 구조: Slack을 활용한 시간 보정

Slack을 도입한 후의 흐름은 다음과 같습니다.

- `earliest` : deadline의 시작 시각
- `latest` : deadline의 종료 시각

```mermaid
flowchart TD
    A[이전 노드 시간] --> B[다음 노드 이동 시간 계산]
    B --> C{이전 노드가 END 타입인가?}
    C -->|Yes| D["Slack 계산<br/>(deadline.latest - 예상 도착)"]
    C -->|No| E[Slack = 0]
    D --> F["도착 시간 =<br/>이전 시간 + 이동시간 + Slack"]
    E --> F
    F --> G["deadline 보정<br/>(earliest 이상이면 earliest로)"]
    G --> H[노드 시간 업데이트 완료]
```

<br/>

## 코드 변경 후

Slack 계산 로직이 들어가면서, 이전보다 훨씬 유연한 배차가 가능해졌습니다.
```java
private List<NodeDto> updateNodeTime(List<NodeDto> nodeList, List<Integer> durationList) {
    log.trace("[updateNodeTime] 노드 시간 업데이트 시작. 후보 노드 수: {}", nodeList.size());

    List<NodeDto> updatedList = new ArrayList<>();
    updatedList.add(nodeList.get(0)); // 첫 번째 노드는 그대로
    LocalTime previousTime = nodeList.get(0).time(); // 초기 기준

    for (int i = 1; i < nodeList.size(); i++) {
        NodeDto currentNode = nodeList.get(i);
        NodeDto previousNode = updatedList.get(i - 1);

        int travelSec = durationList.get(i - 1);

        // Slack 계산 (이전 노드가 END인 경우만)
        long slackSec = 0;
        if (previousNode.type() == NodeType.END) {
            LocalTime latest = previousNode.deadline().getSecond();
            slackSec = Math.max(0, Duration.between(previousTime.plusSeconds(travelSec), latest).getSeconds());
        }

        // 기본 도착 예상 시간
        LocalTime newTime = previousTime.plusSeconds(travelSec + slackSec);

        // deadline 보정 (earliest 이전이면 earliest로 맞추기)
        LocalTime earliest = (currentNode.deadline() != null) ? currentNode.deadline().getFirst() : null;
        if (earliest != null && newTime.isBefore(earliest)) newTime = earliest;

        NodeDto updatedNode = NodeDto.updateTime(currentNode, newTime);
        updatedList.add(updatedNode);
        previousTime = newTime;

        log.trace(" -> 노드 {} 시간 업데이트: {}", i, newTime);
    }

    return updatedList;
}
```

<br/>

## 효과

Slack 도입 이후 얻은 성과는 다음과 같았습니다.

1. 배차 성공률 증가  
Slack 덕분에 기존에는 실패 처리되던 케이스에서, 여유 시간을 활용해 여러 승객을 같은 경로에 포함시킬 수 있었습니다.

2. 경로 유연성 확보  
작은 지연에도 경로 전체가 실패 처리되지 않게 되며 안정적인 배차가 가능해졌습니다.

3. 로깅 기반 디버깅  
Slack 계산 과정과 deadline 보정을 로그로 기록하여, 문제 상황을 쉽게 추적할 수 있었습니다.

<br/>

## 마치며

Slack 개념을 도입하면서, 단순히 “조건 만족 여부”만 확인하던 구조에서,
“여유 시간을 활용해 더 많은 승객을 수용하는” 구조로 발전할 수 있었습니다.

<br/>