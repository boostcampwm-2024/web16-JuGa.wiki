## 🧑🏻 작성자
| ⚙️ Web BE | ⚙️ Web BE |
| --- | --- |
| <img src="https://github.com/uuuo3o.png" width="100"/> | <img src="https://github.com/sieunie.png" width="100"/> |
| [김진](https://github.com/uuuo3o) | [이시은](https://github.com/sieunie) |

## 💣 문제 상황

[이 링크](https://github.com/boostcampwm-2024/web16-JuGa/wiki/%ED%95%9C%EA%B5%AD%ED%88%AC%EC%9E%90-Open-API-%EC%9B%B9%EC%86%8C%EC%BC%93-%EC%97%B0%EA%B2%B0%EC%9D%B4-%EC%A4%91%EB%8B%A8%EB%90%98%EB%8A%94-%EB%AC%B8%EC%A0%9C)에서는 세션을 두 개로 나누어서 문제를 해결했었다. 그러나, 한국투자 Open API Websocket에서 한 세션 당 41건의 이벤트만 구독이 가능해 세션을 하나라도 아끼기 위해 세션을 하나로 합쳐서 관리하기로 했다.

## ✨ 해결 과정

기존에 세션을 두 개로 유지했던 이유는 다음과 같다.

- 매수/매도 체결 로직은 체결이 완료되면 해당 종목 코드에 대한 한국투자 Open API Websocket과 BE 서버 사이의 구독이 끊긴다.
- 주식 상세 페이지에서 벗어나면 해당 종목 코드에 대한 한국투자 Open API Websocket과 BE 서버 사이의 구독이 끊긴다.

⇒ 서로 다른 로직에 의해 구독이 잘못 해지될 가능성이 있었다.

한국투자 Open API Websocket과 BE 서버 사이의 구독, 구독 해제 요청 로직을 아래와 같이 변경했다.

```tsx
subscribeByCode(trKey: string) {
    this.baseSocketDomainService.registerCode(this.TR_ID, trKey);

    if (this.connection[trKey]) {
      this.connection[trKey] += 1;
      return;
    }
    this.connection[trKey] = 1;
  }

  unsubscribeByCode(trKey: string) {
    if (!this.connection[trKey]) return;
    if (this.connection[trKey] > 1) {
      this.connection[trKey] -= 1;
      return;
    }
    delete this.connection[trKey];
    this.baseSocketDomainService.unregisterCode(this.TR_ID, trKey);
  }
```

구독을 할 때에는 종목 코드에 대한 연결 수를 모두 셀 수 있도록 했다.

구독을 해지할 때는 해당 종목 코드에 대한 모든 연결이 끊겼을 때에만( **`this.connection[trKey] = 0`** 이 되는 시점) 한국투자 Open API Websocket에 구독 해제 요청을 보내도록 했다.

이렇게 코드를 수정한다면, 몇 개의 요청이 있는지와 상관 없이 모든 연결이 끊겼을 때에만 구독 해제 요청을 하게 되므로 잘못 해지할 가능성을 없앨 수 있다.

## 👓 참고 자료