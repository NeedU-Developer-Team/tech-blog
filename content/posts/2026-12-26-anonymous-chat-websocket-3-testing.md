---
title: 연결 끊김을 테스트 코드로 재현하기
description: 연결이 끊기고 다시 붙는 상황은 손으로 확인하기 어렵고, 매번 같은 순서로 재현하기는 더 어렵습니다. Vitest와 MSW로 순서와 타이밍을 직접 만들고, Playwright로 실제 서버 사이에 끼어들어 확인 응답만 버리거나 연결을 끊으며 익명 채팅을 검증한 과정을 정리했습니다.
date: 2026-12-26
author: 김주희
category: Frontend
tags: [Vitest, MSW, Playwright, E2E, WebSocket, 테스트]
featured: false
---

안녕하세요, NeedU 프론트엔드 개발자 김주희입니다.

앞선 두 글에서는 익명 채팅의 연결이 끊겨도 메시지를 잃지 않게 만든 과정을 이야기했습니다.

- [연결이 끊겨도 보낸 메시지를 잃지 않으려면](https://needu-developer-team.github.io/tech-blog/posts/anonymous-chat-websocket-1-resend/)
- [다시 연결되자마자 보낸 메시지가 거절된 이유](https://needu-developer-team.github.io/tech-blog/posts/anonymous-chat-websocket-2-reconnect-order/)

이번 글에서는 이 작업들을 무엇으로 확인했는지 다뤄 보려고 합니다. 연결이 끊기는 순간, 서버가 응답하는 순서, 응답이 사라지는 상황처럼 손으로는 재현하기 어려운 일들을 테스트 코드로 만든 과정입니다.

## 손으로 확인하는 데 한계가 있었습니다

처음 연결 복구와 놓친 메시지 복구를 만들 때는 테스트 코드 없이 브라우저에서 직접 확인했습니다. 창 두 개에 각각 다른 계정으로 로그인하고, 개발자 도구에서 네트워크를 끊었다가 다시 붙이면서 메시지가 잘 채워지는지 눈으로 봤습니다.

그런데 기능이 늘어날수록 이 방법으로는 버티기 어려웠습니다.

- **원하는 순간에 끊기가 어렵습니다.** "서버가 메시지를 저장한 직후, 확인 응답이 오기 전"처럼 몇 밀리초 사이에 연결을 끊어야 하는 상황은 손으로 만들 수 없었습니다.
- **같은 상황을 다시 만들기 어렵습니다.** 조회 요청이 실패하고, 재시도를 기다리는 동안 새 메시지가 오고, 그다음에 다시 연결되는 순서를 매번 똑같이 맞추기 힘들었습니다.

특히 이번 작업은 대부분 **순서와 타이밍** 문제였습니다. 어떤 일이 먼저 일어나느냐에 따라 결과가 달라지는데, 손으로 확인하면 그 순서를 제가 고를 수 없었습니다. 그래서 순서를 직접 정할 수 있는 테스트 코드를 만들기로 했습니다.

## 테스트를 두 가지로 나눴습니다

테스트는 성격이 다른 두 가지로 나눴습니다.

![단위 테스트는 소켓 이벤트, 조회 API, 시간을 흉내 내고 복구 훅과 전송 모듈만 실제 코드로 실행한다. E2E 테스트는 Chrome, 프로덕션 빌드, 실제 BE를 쓰고 끊김과 응답 유실만 테스트가 만든다.](/images/2026-12-26-anonymous-chat-websocket-3-testing/1-test-layers.svg "단위 테스트는 순서를 마음대로 만들고, E2E 테스트는 실제 순서를 그대로 봅니다.")

| | 단위 테스트 | E2E 테스트 |
|---|---|---|
| 도구 | Vitest, MSW, Testing Library | Playwright |
| 실제로 돌아가는 것 | 복구 훅, 전송 모듈, 상태 저장소 | 브라우저, 프로덕션 빌드, BE, DB, WebSocket |
| 테스트가 대신 만드는 것 | 소켓 이벤트, 조회 API 응답, 시간 | 연결 끊김, 확인 응답 유실 |
| 잘하는 것 | 원하는 순서와 타이밍을 정확히 만들기 | 실제 서버가 만드는 순서 그대로 확인하기 |
| 아쉬운 점 | 테스트가 가정한 순서가 실제와 다를 수 있음 | 느리고, BE를 켜 둬야 함 |

두 테스트는 서로의 빈틈을 채웁니다. 단위 테스트는 "이 순서로 일이 일어나면 이렇게 동작해야 한다"를 빠르고 촘촘하게 확인합니다. 하지만 그 순서 자체가 실제와 다르면 아무 의미가 없습니다. [이전 글](https://needu-developer-team.github.io/tech-blog/posts/anonymous-chat-websocket-2-reconnect-order/)에서 이야기한 문제가 바로 그런 경우였습니다. 단위 테스트는 모두 통과했는데, 실제 서버를 붙인 E2E 테스트에서만 문제가 보였습니다.

## 단위 테스트: 순서와 타이밍을 직접 만들기

단위 테스트에서는 복구 훅과 전송 모듈만 실제 코드로 실행하고, 그 바깥은 모두 테스트가 대신 만들었습니다.

### 소켓 이벤트는 직접 호출했습니다

복구 훅은 소켓이 "연결됨" 이벤트를 보내면 놓친 메시지를 조회합니다. 테스트에서 실제 WebSocket을 열 필요는 없었습니다. 훅이 이벤트를 받는 함수만 가로채서, 테스트가 원하는 순간에 직접 호출하도록 했습니다.

```ts
vi.mock("@/lib/websocket/anonymousChatSocket", async (importOriginal) => ({
  ...(await importOriginal<object>()),
  addAnonymousChatSocketListener: (listener: AnonymousChatSocketListener) => {
    mocks.socketListeners.add(listener);
    return () => mocks.socketListeners.delete(listener);
  },
}));

// 테스트가 원하는 순간에 "다시 연결됨"을 보냄
function emitConnected(isReconnect: boolean) {
  mocks.socketListeners.forEach((listener) => listener.onConnected?.({ isReconnect }));
}
```

이렇게 하면 "다시 연결됐다 → 조회 중에 또 다시 연결됐다"처럼 실제로는 만들기 어려운 순서도 한 줄로 만들 수 있습니다.

### 조회 API는 MSW로 대신 응답했습니다

놓친 메시지 조회는 REST API라서 MSW(Mock Service Worker)로 대신 응답했습니다. MSW는 실제 네트워크 요청을 가로채서 미리 정한 응답을 돌려주기 때문에, 코드에서 `fetch`를 따로 흉내 낼 필요가 없습니다.

```ts
function mockMessageServer(messageIds: number[], { getFailure } = {}) {
  const requests: string[] = [];

  server.use(
    http.get("*/api/v1/anonymous-chats/:roomId/messages", ({ request }) => {
      const { search } = new URL(request.url);
      requests.push(search);
      // ...afterMessageId 이후의 메시지만 골라 돌려주고, 필요하면 getFailure로 실패 응답을 줌
    }),
  );

  return requests;
}
```

가짜 서버가 받은 요청 주소를 `requests`에 모아 두기 때문에, "어떤 기준으로 조회했는지"까지 확인할 수 있습니다. 실패 응답도 원하는 요청에만 줄 수 있어서 "첫 조회만 503으로 실패하는" 상황도 쉽게 만들 수 있었습니다.

### 시간은 가짜 타이머로 당겼습니다

전송 모듈에는 기다리는 시간이 많습니다. 확인 응답은 10초 기다리고, 대기 메시지는 5분이 지나면 실패로 바뀌고, 조회 재시도는 1·2·4초 간격으로 합니다. 이걸 실제로 기다리면 테스트 하나에 몇 분씩 걸립니다.

그래서 Vitest의 가짜 타이머를 썼습니다. `vi.advanceTimersByTimeAsync(10_000)` 한 줄이면 10초가 지난 것처럼 만들 수 있습니다. 덕분에 "10초가 지난 순간 확인 조회가 시작되고, 조회가 끝나기 전에 늦은 응답이 도착하는" 상황도 몇 밀리초 만에 확인할 수 있었습니다.

### 테스트를 쓰다가 버그를 찾았습니다

단위 테스트를 처음 들였을 때는 이미 만들어 둔 복구 기능을 확인하려는 목적이었습니다. 그런데 테스트를 쓰는 과정에서 손으로는 보지 못했던 버그가 나왔습니다.

조회가 실패해 재시도를 기다리는 동안 상대의 새 메시지를 실시간으로 받으면, 그다음 조회의 기준이 **새 메시지 이후**로 밀려 버렸습니다. 그 사이에 있던 메시지들은 조회되지 않고 빠졌습니다.

```ts
it("재시도 대기 중 새 메시지를 받고 다시 연결돼도 처음 기준부터 조회함", async () => {
  const requests = mockMessageServer(createMessageIds(1, 50), {
    getFailure: (requestNumber) =>
      requestNumber === 1 ? createErrorResponse(503, "일시적인 오류입니다.") : undefined,
  });
  storeMessages([10]);
  renderRecovery();

  emitConnected(true); // 다시 연결 → 첫 조회는 503으로 실패
  // ...
  receiveMessageAndReconnect(50); // 재시도 대기 중 50번 메시지를 받고 다시 연결

  expect(requests.at(-1)).toBe("?afterMessageId=10&size=50"); // 50이 아니라 10부터 조회해야 함
  expect(getStoredMessageIds()).toEqual(createMessageIds(10, 50));
});
```

조회 실패, 재시도 대기, 실시간 메시지 수신, 재연결이 이 순서로 일어나야만 생기는 버그라서 손으로는 재현하기 어려웠습니다. 처음 실패한 위치를 기준으로 기억해 두도록 고쳤고, 이 테스트는 그 뒤로 같은 실수를 막아 주고 있습니다.

## E2E 테스트: 실제 서버 사이에 끼어들기

단위 테스트만으로는 부족하다는 걸 알았기 때문에, 실제 서버를 붙인 E2E 테스트도 만들었습니다. 목표는 **서버는 실제로 두고, 끊김과 응답 유실만 테스트가 만드는 것**이었습니다.

### 실제와 최대한 비슷한 환경

- **프로덕션 빌드:** 개발 서버는 실제 배포 환경과 동작이 달라서, `next build`로 만든 프로덕션 빌드를 띄웠습니다.
- **HTTPS:** 로그인 쿠키가 WebSocket 연결에도 함께 전달되려면 페이지와 소켓이 같은 HTTPS 주소를 써야 했습니다. 그래서 앞에 Caddy라는 웹 서버를 두어 `https://localhost:3000`으로 접속했습니다.
- **실제 BE:** 백엔드는 로컬에서 직접 띄워 두고, 꺼져 있으면 테스트를 시작하기 전에 안내하고 멈추도록 했습니다.
- **계정 두 개:** 질문하는 사람과 답하는 사람, 두 계정으로 각각 Chrome 창을 띄웠습니다.

대부분의 시나리오는 테스트용 대화방 하나를 함께 쓰고, 테스트마다 메시지에 고유한 표시를 붙여 앞선 테스트의 메시지와 섞이지 않게 했습니다. 상대가 방을 나가는 시나리오처럼 대화방이 끝나 버리는 경우에만 테스트마다 대화방을 새로 만들었습니다. 같은 대화방을 쓰기 때문에 테스트는 동시에 돌리지 않고 하나씩 실행합니다.

### 연결 끊기: 오프라인만으로는 부족했습니다

처음에는 Playwright의 `setOffline(true)`로 브라우저를 오프라인으로 바꾸면 연결이 끊길 거라고 생각했습니다. 그런데 오프라인으로 바꿔도 **이미 열려 있는 WebSocket은 끊기지 않았습니다.** 새 요청만 막힐 뿐이었습니다.

그래서 페이지가 열리기 전에 `WebSocket`을 감싸서 마지막으로 만든 소켓을 기록해 두고, 끊을 때는 오프라인 전환과 함께 그 소켓을 직접 닫았습니다.

```ts
// 오프라인 전환만으로는 이미 열린 WebSocket이 끊기지 않으므로 직접 닫음
export async function disconnectChat(page: Page) {
  await page.context().setOffline(true);
  await page.evaluate(() => window.__e2eChatConnection?.socket.close());
  await page.waitForFunction(() => window.__e2eChatConnection?.isConnected === false);
}
```

소켓을 기록할 때 제품 코드는 건드리지 않았습니다. 브라우저의 `WebSocket` 생성자를 감싸서 만들어진 소켓을 옆에 적어 두기만 하고, 연결 방식은 그대로 두었습니다.

### 확인 응답만 버리기: routeWebSocket

가장 까다로웠던 건 [첫 글](https://needu-developer-team.github.io/tech-blog/posts/anonymous-chat-websocket-1-resend/)에서 다룬 "서버는 저장했는데 확인 응답만 오지 않는" 상황이었습니다. 연결을 끊는 것과 달리, 연결은 그대로 둔 채 서버가 보내는 메시지 하나만 사라지게 해야 했습니다.

여기에는 Playwright의 `page.routeWebSocket`을 썼습니다. 이 API를 쓰면 브라우저의 WebSocket 연결을 테스트가 가로채서, 클라이언트와 실제 서버 사이에서 메시지를 중계할 수 있습니다.

![클라이언트와 실제 서버 사이에 테스트 중계가 끼어 메시지를 전달한다. dropNextReceipt는 확인 응답만 버리고, disconnectBeforeNextReceipt는 확인 응답이 오는 순간 연결을 끊고, keepDisconnected와 allowReconnect는 재연결을 막았다가 풀어 준다.](/images/2026-12-26-anonymous-chat-websocket-3-testing/2-disconnect-tools.svg "평소에는 모든 메시지를 그대로 전달하고, 지시를 받았을 때만 끼어듭니다.")

```ts
await page.routeWebSocket(ANONYMOUS_CHAT_SOCKET_URL, (socket) => {
  const server = socket.connectToServer();

  socket.onMessage((frame) => server.send(frame)); // 클라이언트 → 서버는 그대로 전달
  server.onMessage((frame) => {
    if (interception !== "none" && isMessageSentReceipt(frame)) {
      const current = interception;
      interception = "none";

      if (current === "disconnect") {
        void server.close();
        void socket.close();
      }
      return; // 저장 확인 응답 하나를 클라이언트에 전달하지 않음
    }

    socket.send(frame); // 나머지는 그대로 전달
  });
});
```

평소에는 모든 메시지를 그대로 전달하다가, 테스트가 지시하면 다음 저장 확인 응답 하나만 다르게 처리합니다. 이 중계 하나로 세 가지 상황을 만들 수 있었습니다.

| 테스트에서 부르는 함수 | 만드는 상황 |
|---|---|
| `dropNextReceipt()` | 서버는 저장했지만 확인 응답만 사라짐. 연결은 그대로 |
| `disconnectBeforeNextReceipt()` | 서버가 저장한 직후, 확인 응답이 오기 전에 연결이 끊김 |
| `disconnectBeforeNextReceipt({ keepDisconnected: true })` + `allowReconnect()` | 끊긴 상태를 유지하는 동안 상대가 방을 나가고, 그 뒤에 다시 연결됨 |

서버가 보내는 STOMP 메시지는 문자열이라서, `MESSAGE`로 시작하고 저장 확인 이벤트 이름이 들어 있는지만 보면 확인 응답인지 알 수 있었습니다. 실제 서버가 메시지를 저장하는 과정은 그대로 두고 응답만 건드리기 때문에, 서버 쪽 중복 처리까지 실제로 확인할 수 있었습니다.

### 재연결을 기다리는 시간도 고려해야 했습니다

E2E 테스트를 여러 개 연달아 돌리면 짧은 시간에 연결을 여러 번 맺게 됩니다. 서버에는 1분에 20번까지만 연결할 수 있는 제한이 있어서, 이 제한에 걸리면 클라이언트가 5·10·20·30초 간격으로 다시 연결을 시도합니다. 그래서 재연결을 기다리는 시간을 넉넉하게 75초로 잡고, 테스트 하나의 제한 시간도 기본값(30초)보다 긴 120초로 늘렸습니다.

## 고치기 전 코드로 먼저 실패하는지 확인했습니다

테스트를 만드는 것만큼 신경 쓴 건, **그 테스트가 정말 문제를 잡을 수 있는지** 확인하는 일이었습니다.

![테스트 작성, 고치기 전 코드에서 실패 확인, 코드 수정, 기존 테스트까지 전체 통과 순서](/images/2026-12-26-anonymous-chat-websocket-3-testing/3-red-green.svg "고치기 전 코드에서도 통과하는 테스트는 문제를 잡지 못합니다.")

작업마다 다음 순서를 지켰습니다.

1. 고친 뒤 기대하는 동작을 테스트로 먼저 씁니다.
2. 고치기 전 코드로 돌려서 **실패하는지** 확인합니다.
3. 제품 코드를 고칩니다.
4. 새 테스트와 기존 테스트가 모두 통과하는지 확인합니다.

2번이 중요합니다. 고치기 전 코드에서도 통과하는 테스트라면, 문제를 고쳤는지와 상관없이 늘 통과하는 테스트일 수 있습니다. 예를 들어 확인 응답이 사라진 메시지를 서버에 확인하는 기능을 만들 때는, 고치기 전 코드로 돌렸을 때 단위 테스트 8개와 응답 유실 E2E 테스트가 실패하는 것을 먼저 봤습니다.

반대로 테스트를 통과시키려고 제품 코드의 동작을 바꾸지는 않았습니다. 테스트가 실패하면 먼저 테스트가 실제 상황을 제대로 흉내 내고 있는지부터 의심했습니다.

## 마치며

지금 익명 채팅에는 단위 테스트 98개와 E2E 테스트 15개가 있습니다. 연결이 끊기는 순간, 응답이 사라지는 상황, 끊긴 동안 상대가 나가는 상황을 손으로 다시 확인하지 않아도, 기능을 고칠 때마다 이 테스트들이 기존 동작이 깨지지 않았는지 알려 줍니다.

이번 작업에서 가장 크게 느낀 건, 테스트도 **무엇을 흉내 내고 무엇을 실제로 둘지** 정하는 게 중요하다는 점이었습니다. 단위 테스트는 순서를 마음대로 만들 수 있어서 좋지만, 그 순서가 실제와 다르면 통과해도 안심할 수 없습니다. E2E 테스트는 느리지만 실제 서버가 만드는 순서를 보여 줍니다. 실제로 재시도 대기 중 메시지가 빠지는 버그는 단위 테스트에서 찾았고, 다시 연결되자마자 보낸 메시지가 거절되는 문제는 E2E 테스트에서만 드러났습니다.

아직 남은 숙제도 있습니다. E2E 테스트는 로컬에 BE를 띄워야 해서 CI에서는 단위 테스트만 돌고 있습니다. 모바일에서 브라우저를 백그라운드로 내리는 상황도 아직 테스트로 만들지 못했습니다. 이 부분은 앞으로 조금씩 채워 가려고 합니다.

익명 채팅 이야기를 끝까지 읽어 주셔서 감사합니다!
