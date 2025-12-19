## 실시간 데이터 통신 방법


### 종류

- polling/long polling ✅
- websocket/sse

Polling은 일정 주기마다 fetch를 진행하는 간단한 방법이나, 서버의 부하가 크고 실시간성이 떨어지는 단점이 있습니다. websocket/sse의 경우 서버에 푸시하여 실시간성을 고려하는 방법이나, 서버의 실시간 통신을 위한 추가적인 설계가 필요하다는 단점이 있습니다.

### 도입

현재 가치타 서비스의 경우, `관제 시스템`의 특성을 지녔기에 실시간성을 최대한 보장해야 하나 매초마다 달라지는 실시간은 보장은 과한 방법입니다. websocket/sse를 도입하는 것은 오버 엔지니어링이라고 판단하여, 적절한 시간에 `polling`을 진행하는 방법을 도입하기로 결정했습니다.

## polling


### 🤔 고민 포인트

실시간 데이터라고 해서 모두 같은 polling 전략이 통하지는 않았습니다.

예약 현황과 운행 현황은 요구하는 실시간성의 성격이 전혀 달랐고, 이를 구분하지 못하면 불필요하게 서버에 부담이 증가할 수 있었습니다.

- **실시간 예약 현황**

사용자가 직접 예약을 등록하거나 취소하는 순간 화면에 즉시 반영되어야 했습니다. 짧은 주기의 Aggressive Polling(공격적 polling)이 필요했고, 새로운 데이터가 들어오면 바로 반영될 수 있도록 데이터 병합 구조를 도입했습니다.

- **실시간 운행 현황**

운행 경로는 이미 전날 확정되고, 변화는 운행 시간대별 상태 변경에 국한되었습니다. 매초 확인할 필요는 없었기에 긴 주기의 Relaxed Polling(느긋한 polling)으로도 충분했고, 데이터를 단순히 덮어씌우는 방식으로 관리해 불필요한 병합 비용을 줄였습니다.

즉, 각 데이터의 특성과 변동성에 따라 polling 전략을 달리 설계했습니다. 이를 가능하게 한 것이 Adaptive + Exponential Backoff Polling이었습니다.

- 새로운 데이터가 발생하면 주기를 짧게 조정 → 거의 실시간에 가까운 경험 제공
- 데이터가 없거나 실패 시 주기를 늘려서 서버 부하 최소화 → 비용 절감

이렇게 해서 예약 현황은 빠르게, 운행 현황은 안정적으로 반영할 수 있는 `동적인 Polling 아키텍처`를 구축했습니다.

### 데이터 통신 방법

- **종류**
    - **Fixed Interval Polling**: 일정 주기로 서버에 요청을 보냄
    - **Adaptive/Dynamic Interval Polling**: “새로운 데이터가 자주 생기는지 여부”에 따라 polling 주기를 동적으로 조정
    - **Exponential Backoff Polling**: 실패하거나 새로운 데이터가 없을 때 interval을 점점 늘려감
    - **Long Polling**: 요청을 열어두고 서버가 새로운 데이터가 있을 때까지 응답 지연
- **도입: Adaptive+Exponential Backoff Polling**
    - Adaptive: 새로운 데이터가 들어오는 경우 `짧은 interval`, 새로운 데이터가 들어오지 않는 경우 `Interval *= 2`
    - Exponential Backoff Polling: 실패하는 경우 `interval *= 2`

데이터가 들어오는 경우와 통신에 실패하는 경우를 모두 대비하기 위해 Adaptive, Exponential Backoff Polling을 결합한 방법을 선택하게 되었습니다.

### 데이터 관리 방법

- 분리
    - 화면에 보이는 과거 데이터
    - 화면에 보이지 않는 Polling으로 가져온 최신 데이터

화면에 보이는 데이터와, Polling으로 가져온 데이터를 분리하여 사용자 모르게 준비해두는 방식입니다. Polling이 발생함을 알리고, 의도적으로 버튼을 클릭하면 과거 데이터와 최신 데이터를 병합하게 됩니다.

- 분리하지 않음: Polling으로 가져온 최신 데이터

데이터는 분리하거나, 분리하지 않는 방법으로 관리할 수 있습니다. 빈번하게 최신 정보가 발생한다면 분리하여 관리하는 것이 효율적이며, 드물게 최신 정보가 발생한다면 분리하지 않고 하나의 데이터로 덮어씌우는 방식으로 관리하는 편이 좋다고 생각했습니다.

### 데이터 통신 빈도

- 최소 주기, 최대 주기 설정
- 성공, 에러에 따라 `동적으로` 주기 설정

```tsx
 if (query.state.error) {
    intervalRef.current = Math.min(intervalRef.current * 2, maxInterval);
} else if (query.state.data && query.state.data?.data.items?.length > 0) {
    intervalRef.current = minInterval;
} else {
    intervalRef.current = Math.min(intervalRef.current * 2, maxInterval);
}
    return intervalRef.current;
}
```

## 프로젝트의 도입


### 실시간 예약 현황 페이지

<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-polling1.png" />


- **기능**
    - Polling으로 새로운 데이터 수신 알림
    - 새로운 데이터만 부분 렌더링
- **데이터 종류**
    - visibleData: 화면에 현재 보여지는 데이터
    - pendingData: 새로 들어왔지만 아직 화면에 붙지 않은 데이터

```tsx
const [visibleData, setVisibleData] = useState<BookData[]>([]);
const [pendingData, setPendingData] = useState<BookData[]>([]);
const [isNewDataActive, setIsNewDataActive] = useState(false);
```

- **데이터 관리 방법: fetch 후 화면에 보이지 않는 데이터 처리**

기존 데이터와 ID를 기준으로 비교하여, 중복을 제거해 새 데이터만 pendingData에 저장하게 됩니다.

O(n)의 탐색을 거쳐 빠르게 새로운 데이터를 병합할 수 있습니다.

```tsx
useEffect(() => {
    const existingIds = new Set([
      ...visibleData.map((item) => item.id),
      ...pendingData.map((item) => item.id),
    ]);
    const newItems = bookData.filter((item) => !existingIds.has(item.id));
    if (newItems.length > 0) {
      setPendingData((prev) => [...newItems, ...prev]);
      setIsNewDataActive(true);
    }
  }
}, [bookData, visibleData, pendingData]);
```

- **데이터 관리 방법: 병합**

화면에 보이는 데이터와 polling으로 가져온 최신 데이터를 분리함으로써, 사용자가 보고 있는 화면을 방해하지 않고 새 데이터 알림을 보여줄 수 있습니다.

새 데이터가 들어오면 pendingData에 쌓이고, 배너 클릭 시 mergePendingToVisible로 visibleData와 합쳐집니다.

```tsx
const mergePendingToVisible = () => {
  setVisibleData((prev) => [...pendingData, ...prev]);
  setPendingData([]);
  setIsNewDataActive(false);
};
```

- **데이터 통신 빈도**
    - 최소 주기: 30초
    - 최대 주기: 1분

관리자가 예약을 진행함과 동시에 화면에 신규 예약, 실패 예약이 빠르게 떠야하기에, 주기를 짧게 잡는 것이 중요하다고 판단했습니다. 단, 지나치게 짧게 잡게 된다면 서버의 부하가 커져 이는 비용 소모로 이어지기에 가치타 서비스의 규모에 맞는 주기를 설정해야 했습니다.

`Adaptive+Exponential Backoff Polling`를 활용해 `동적`으로 주기를 축소-확장하고, 최소-최대 주기를 설정했습니다. 

### 실시간 운행 현황 페이지

<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-polling2.png" />

- **데이터 관리 방법**

새롭게 등장할 데이터의 확률이 극히 적기에, Polling으로 가져온 데이터를 덮어씌우는 방식을 선택했습니다.

```tsx
const entireScheduleData = data?.data?.items?.map((partData) =>
    APIMatcher.matchScheduleAPI(partData),
  );
```

- **데이터 통신 빈도**
    - 최소 주기: 1분
    - 최대 주기: 2분

운행 경로의 경우, 전날 운행 경로가 모두 결정되기에 경로 상 새롭게 생겨나는 요소가 없습니다. 유일하게 운행 시간에 따른 분류에서 실시간적 특성을 띄게 됩니다. 이 상황은 강력한 짧은 주기가 필요하지 않으리라 판단했습니다. 

서버의 부하를 줄이고, 효율적인 통신을 진행하기 위해 실시간 예약과 동일하게 `Adaptive+Exponential Backoff Polling`를 활용해 `동적`으로 주기를 축소-확장하고, 최소-최대 주기를 설정했습니다. 

## 후기



관제 시스템 특성상 적당한 실시간성이 필요했고, 동시에 안정적으로 최신 데이터 확인이 보장되어야 했습니다.

Adaptive + Exponential Backoff Polling의 도입으로 불필요한 요청을 최소화하며, 새로운 데이터 발생시 빠르게 반영할 수 있는 구조를 만들었습니다. 관리자가 보는 화면의 흐름을 방해하지 않으며, 원하는 시점에 데이터가 병합되는 UX를 구현했습니다.

특히 예약 현황과 운행 현황의 데이터 차이를 고려하여, 데이터를 병합하는 방식-덮어쓰기 방식을 다르게 적용하며 백엔드의 리소스 최소화와 프론트엔드의 실시간성 보장을 모두 해낼 수 있었다고 생각합니다!

추가적으로 백엔드의 추가 구현 없이 프론트에서 한정된 자원으로 실시간 데이터 통신을 구현하며, 모두의 입장에서 최대의 아웃풋을 추출할 수 있는 방법에 대해 깊은 고민을 할 수 있었습니다. 🙂

