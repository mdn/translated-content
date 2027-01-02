---
title: 멱등성
slug: Glossary/Idempotent
l10n:
  sourceCommit: 99d723c4f77d7f537292a07dd7b5e5c13cb610da
---

동일한 요청을 한 번 보냈을 때와 여러 번 보냈을 때 클라이언트가 서버에 의도한 효과가 같다면, 해당 HTTP 메서드는 **멱등성**을 가집니다.

HTTP 명세는 여러 HTTP 메서드와 각 메서드의 동작을 정의합니다. 여기에는 각 메서드의 멱등성 여부도 포함됩니다. 모든 {{glossary("Safe/HTTP", "안전한")}} 메서드와 {{HTTPMethod("PUT")}}, {{HTTPMethod("DELETE")}} 메서드는 멱등성을 가집니다. {{HTTPMethod("POST")}}와 {{HTTPMethod("PATCH")}} 메서드는 멱등성이 보장되지 않습니다.

클라이언트가 멱등성을 가진 메서드로 요청하면, 요청이 서버에 도달했는지 확실하지 않은 경우에도 안전하게 재시도할 수 있습니다. 동일한 요청이 서버에 여러 번 도달하더라도 해당 메서드가 멱등성을 가진다면 문제가 발생하지 않습니다.

HTTP 명세에서 멱등성은 서버에 미치는 효과 중 클라이언트가 의도한 효과만을 기준으로 정의됩니다. 예를 들어, `POST` 요청은 서버에 데이터를 전송하는 것을, `DELETE` 요청은 서버의 리소스를 삭제하는 것을 목적으로 합니다. 실제로 서버는 제공하는 각 요청 경로가 HTTP 명세에 정의된 대로 동작하도록 구현할 책임이 있습니다.

> [!NOTE]
> 서버는 HTTP 명세에 정의된 각 메서드의 동작을 준수하는 것이 강력히 권장되지만, 명세에서 이를 의무화하지는 않습니다. 실제 운영 환경에서는 서버가 멱등성을 가진 HTTP 메서드로 멱등성을 갖지 않는 엔드포인트를 제공하는 경우도 있습니다. 이는 클라이언트가 예상하지 못한 동작일 수 있습니다.

다음 사항도 유의하세요.

- 멱등성을 가진 메서드로 요청하더라도 서버에는 클라이언트가 의도하지 않은 부수효과가 발생할 수 있습니다. 예를 들어, 서버는 각 요청을 수신한 시각을 로그로 남길 수 있습니다.
- 각 요청에 대한 응답은 다를 수 있습니다. 예를 들어, 서버는 첫 번째 {{HTTPMethod("DELETE")}} 요청에 {{HTTPStatus("200")}}을, 이후 요청에 {{HTTPStatus("404")}}를 반환할 가능성이 높습니다.

## 예제

`GET /pageX HTTP/1.1`는 안전한(읽기 전용) 메서드이기 때문에 멱등성을 가집니다. 그 동안 서버의 데이터가 업데이트된 경우, 다음에 하는 호출은 클라이언트에 다른 데이터를 반환할 수 있습니다.

`POST /add_row HTTP/1.1`은 멱등성을 가지지 않습니다. 여러 번 호출되면 여러 행을 추가합니다.

```http
POST /add_row HTTP/1.1
POST /add_row HTTP/1.1   -> Adds a 2nd row
POST /add_row HTTP/1.1   -> Adds a 3rd row
```

`DELETE /idX/delete HTTP/1.1`의 상태 코드는 응답마다 달라질 수 있지만, 그럼에도 멱등성을 가집니다.

```http
DELETE /idX/delete HTTP/1.1   -> Returns 200 if idX exists
DELETE /idX/delete HTTP/1.1   -> Returns 404 as it just got deleted
DELETE /idX/delete HTTP/1.1   -> Returns 404
```

## 같이 보기

- HTTP 명세의 [멱등성](https://httpwg.org/specs/rfc9110.html#idempotent.methods) 정의
- 멱등성 메서드 문서: {{HTTPMethod("GET")}}, {{HTTPMethod("HEAD")}}, {{HTTPMethod("PUT")}}, {{HTTPMethod("DELETE")}}, {{HTTPMethod("OPTIONS")}}, {{HTTPMethod("TRACE")}}
- 비 멱등성 메서드 문서: {{HTTPMethod("POST")}},{{HTTPMethod("PATCH")}}, {{HTTPMethod("CONNECT")}}
