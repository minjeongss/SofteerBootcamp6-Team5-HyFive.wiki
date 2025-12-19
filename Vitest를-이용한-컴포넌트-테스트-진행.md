## **0. 테스트 결과 화면 미리보기**
<img width="568" height="483" alt="스크린샷 2025-08-27 오전 1 25 44" src="https://github.com/user-attachments/assets/8e827401-127f-4b00-9782-ed40f0ecfcfb" />

## **1. 테스트를 도입하게 된 계기**

개발을 하면서 “테스트 코드를 작성하는 게 좋다”라는 말은 많이 들어왔다. 하지만 실제로는 **프론트엔드에서 단위 테스트를 어디까지, 얼마나 해야 하는지** 감이 잘 오지 않았다.
컴포넌트의 동작은 다 화면상으로 볼 수 있었기에 테스트를 굳이 해야하나 의문도 들었다.

“렌더링만 되는 단순한 컴포넌트도 테스트해야 할까?”

“상태 관리가 조금 섞여 있을 때는 어느 정도까지 케이스를 작성해야 할까?”

“API가 연동되거나, 다른 컴포넌트와 엮여있을 때에는 어떡해야하지?”

이런 고민이 있었지만, 이번 프로젝트에서 내가 직접 만든 **달력 컴포넌트**에 테스트를 도입해보기로 했다. 달력은 기능이 복잡하게 얽혀 있고, 꼭 제대로 동작해야 하는 핵심 기능이기도 했기 때문이다.

---

## **2. Vitest + React Testing Library 선택**

테스트 환경을 찾으면서 **Jest**와 **Vitest**를 알게 되었는데, 우리 프로젝트가 Vite 기반이라 Vitest를 사용했다.

- Vitest: Jest와 비슷한 문법을 제공하면서 Vite와 호환성이 뛰어남
- React Testing Library: 가상 DOM 환경(JSDOM)에서 실제 유저가 클릭·타이핑하는 방식으로 테스트를 돕는 라이브러리

즉, 컴포넌트를 실제 브라우저에 띄우지 않아도 **유저 시나리오를 흉내 내며 테스트**할 수 있었다.

---

## **3. TDD 시도와 현실적인 한계**

처음에는 **TDD** 방식으로 시도했다.

1. “달력은 반드시 이런 기능들이 있어야 한다” → 먼저 테스트 코드 작성
2. 테스트가 실패하는 상태에서 기능을 하나씩 붙여나가기

이 방식은 분명 체계적이었지만, 시간이 너무 오래 걸렸다. 모든 기능을 테스트로 먼저 적어내고 구현하다 보니, 기능 개발 속도가 눈에 띄게 느려졌다.

결국 전략을 바꿔, **우선 컴포넌트를 구현하고** 이후에 **주요 기능에 대해 테스트 케이스를 추가**하는 방식으로 진행했다.

---

## **4. 테스트 작성 과정에서의 고민**

테스트 코드를 직접 작성하다 보니 딜레마도 있었다.

- “내가 만든 컴포넌트에 내가 테스트를 짜면, 무조건 통과하게 되는 거 아닌가?”
- “단순 렌더링 + 간단 상태 관리인데, 얼마나 많은 테스트 케이스가 필요할까?”

강사님께도 이 부분을 여쭤봤다.

- **답변:** 모든 걸 다 커버할 필요는 없다. 주요 기능 위주로 작성해도 충분하다.
- 그리고 AI에게 코드를 제공하고, 필요한 케이스를 추천받아 추가하는 방식도 좋은 방법이라는 조언을 받았다.

실제로 AI에게 도움을 받아 **경계값 테스트나 놓치기 쉬운 케이스**를 보강하기도 했다.

### 작성한 테스트 코드 일부(기능)

```tsx
it("좌우 버튼을 클릭하면 연도와 월이 변경된다.", async () => {
    const user = userEvent.setup();
    const fixedDate = new Date("2025-08-01T00:00:00");
    vi.setSystemTime(fixedDate);

    render(<TestCalender initialDate={fixedDate} />);

    // 1. 초기 렌더링: 2025년 8월
    expect(screen.getByText("2025년 8월")).toBeInTheDocument();

    // 2. "이전 달" 버튼 클릭: 2025년 7월
    await user.click(screen.getByRole("button", { name: /이전/i }));
    expect(screen.getByText("2025년 7월")).toBeInTheDocument();

    // 3. "다음 달" 버튼 클릭: 다시 2025년 8월
    await user.click(screen.getByRole("button", { name: /다음/i }));
    expect(screen.getByText("2025년 8월")).toBeInTheDocument();
  });
  
  it("헤더의 월이 아닌 날짜를 클릭하면 currentDate가 변경된다.", async () => {
    const user = userEvent.setup();
    // 시스템 시간을 2025년 8월 1일로 고정
    const fixedDate = new Date("2025-08-01T00:00:00");
    vi.setSystemTime(fixedDate);

    render(<TestCalender initialDate={fixedDate} />);

    expect(screen.getByText("2025년 8월")).toBeInTheDocument();

    // 1. 이전 달 날짜 클릭 (예: 7월 31일)
    await user.click(screen.getByTestId("day-2025-7-31"));
    expect(screen.getByText("2025년 7월")).toBeInTheDocument();

    // 2. 다음 달 날짜 클릭 (예: 8월 1일)
    await user.click(screen.getByTestId("day-2025-8-1"));
    expect(screen.getByText("2025년 8월")).toBeInTheDocument();
  });
```

### 작성한 테스트 코드 일부(스타일)

```tsx
it("오늘 날짜는 다른 색상이 적용된다.", () => {
    const mockToday = new Date("2025-08-10T00:00:00");
    vi.setSystemTime(mockToday);

    render(<TestCalender highlightType="week" initialDate={mockToday} />);

    const todayCell = screen.getByTestId("day-2025-8-10");
    expect(todayCell).toHaveStyle(`color: ${theme.color.Maincolor.primary}`);

    vi.useRealTimers();
  });

  it("현재 월이 아닌 날짜는 흐리게 표시된다.", () => {
    const fixedDate = new Date("2025-08-01");
    vi.setSystemTime(fixedDate);

    render(<TestCalender initialDate={fixedDate} />);

    const prevMonthDay = screen.getByTestId("day-2025-7-31");
    expect(prevMonthDay).toHaveStyle(`color: ${theme.color.GrayScale.gray3};`);
  });
```

### 테스트 진행 결과

<img width="778" height="243" alt="스크린샷 2025-08-27 오전 1 27 04" src="https://github.com/user-attachments/assets/cf6322cc-2f1d-46c7-a46a-3485acb6df1b" />



---

## **5. QA 과정에서 느낀 테스트의 필요성**

[개발일지 - [QA] 달력 컴포넌트에서 월이 2단위로 이동하는 오류 수정](https://www.notion.so/2-24962570e7c480e19eaac180e800e15a?pvs=21)

QA 과정에서 버그가 터졌을 때, 이미 작성해둔 테스트 코드 덕분에 원인을 빠르게 파악할 수 있었다.

수정 후 다시 테스트를 돌리니, **기존 기능이 깨지지 않았음을 즉시 확인**할 수 있었다.

이 경험을 통해 깨달았다:

- 개발할 때는 테스트 코드 때문에 시간이 두 배는 더 걸리는 것 같았다.
- 하지만 **QA 및 유지보수 단계에서는 압도적으로 효율적**이었다.
- 기능 추가나 리팩토링 시, “기존 기능이 잘 돌아가는지”를 바로 확인할 수 있다는 점이 가장 큰 장점이었다.

---

## **6. 느낀 점과 앞으로의 방향**

- 테스트 코드는 **많을수록, 상세할수록** 유지보수에 강하다.
- 하지만 중요한 건 양보다 **커버리지**. “무엇을 테스트하지 않았는가”를 항상 점검해야 한다.
- 특히 날짜, 경계값(31일, 1일, 윤년 등) 같은 부분은 반드시 테스트에 포함해야 한다.
- AI를 적극적으로 활용해서 테스트 케이스를 확장하는 것도 좋은 전략이었다.

👉 결론:

테스트 코드는 개발 속도를 늦추지만, **프로젝트가 커질수록 유지보수에서 빛을 발한다.**

이번 경험은 프론트엔드에서도 단위 테스트와 TDD가 충분히 가치 있음을 직접 체감한 계기가 되었다.