---
title: "`unknown command` エラーコード"
short-title: unknown command
slug: Web/WebDriver/Reference/Errors/UnknownCommand
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**unknown command** エラーは、ドライバーがコマンドまたは HTTP エンドポイントを認識しない場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

## 例

`/session/{session id}/foo` エンドポイントは存在しないため、[`404 Not Found`](/ja/docs/Web/HTTP/Reference/Status/404) HTTP ステータスコードの unknown command エラーを返します。

```bash
curl -i -d '{}' http://localhost:4444/session/foo
```

```http
HTTP/1.1 404 Not Found
Connection: close
Content-Type: application/json; charset=utf-8
Cache-Control: no-cache
Content-Length: 113
Date: Fri, 30 Mar 2018 15:30:51 GMT

{"value":{"error":"unknown command","message":"POST /session/asd did not match a known command","stacktrace":""}}
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- [WebDriver コマンド一覧](/ja/docs/Web/WebDriver/Reference/Classic/Commands)
