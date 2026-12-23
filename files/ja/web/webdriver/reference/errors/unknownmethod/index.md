---
title: "`unknown method` エラーコード"
short-title: unknown method
slug: Web/WebDriver/Reference/Errors/UnknownMethod
l10n:
  sourceCommit: f99d00a1c3697e26a679925954e26564e7e79b98
---

**unknown method** エラーは、ドライバーがエンドポイントに使用された [HTTP リクエストメソッド](/ja/docs/Web/HTTP/Reference/Methods)を認識しない場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

WebDriver はほぼ RESTful な API を提供しますが、この API のすべてのエンドポイントが `GET`、`POST`、`DELETE` メソッドに対応しているわけではありません。エンドポイントが対応していない HTTP リクエストメソッドで呼び出すと、このエラーが発生します。

## 例

New Session コマンドは、新しい WebDriver セッションを作成できる `POST` リクエストエンドポイントを提供します。

```bash
% curl -d '{}' http://localhost:4444/session
{"sessionId":"d4605710-5a4e-4d64-a52a-778bb0c31e00","value":{"XULappId":"{ec8030f7-c20a-464f-9b0e-13a3a9e97384}","acceptSslCerts":false,"appBuildId":"20160913030425","browserName":"firefox","browserVersion":"51.0a1","command_id":1,"platform":"LINUX","platformName":"linux","platformVersion":"4.9.0-1-amd64","processId":17474,"proxy":{},"raisesAccessibilityExceptions":false,"rotatable":false,"specificationLevel":0,"takesElementScreenshot":true,"takesScreenshot":true,"version":"51.0a1"}}
```

また、セッションを終了する `DELETE` メソッドも実装しています。

```bash
% curl -X DELETE http://localhost:4444/session/d4605710-5a4e-4d64-a52a-778bb0c31e00
{}
```

しかし、例えば `GET` メソッドには対応していません。このため、unknown method エラーが返されます。

```bash
% curl http://localhost:4444/session/650f9df3-740e-314c-958d-307e41752fae
{"value":{"error":"unknown command","message":"GET /session/650f9df3-740e-314c-958d-307e41752fae did not match a known command","stacktrace":""}}%
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- [WebDriver コマンド一覧](/ja/docs/Web/WebDriver/Reference/Classic/Commands)
