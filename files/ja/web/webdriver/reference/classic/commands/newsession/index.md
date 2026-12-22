---
title: New Session
short-title: New Session
slug: Web/WebDriver/Reference/Classic/Commands/NewSession
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_New Session_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、ブラウザーとの新しい WebDriver セッションを作成します。
レスポンスで返されるセッション識別子は、以降のすべてのコマンドで必要になります。

## 構文

| メソッド                                           | URI テンプレート |
| -------------------------------------------------- | ---------------- |
| [`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session`       |

### ペイロード

- `capabilities`
  - : 新しいセッションを作成する際にドライバーが満たす必要がある機能を定義するために使用します。
    利用可能なオプションについては、[キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities#キャパビリティの一覧)を参照してください。

### レスポンス

レスポンスのペイロードは、次のフィールドを持つ JSON オブジェクトです。

- `sessionId`
  - : セッションの一意な識別子です。
- `capabilities`
  - : セッションでネゴシエートされたキャパビリティです。

### エラー

- `session not created`
  - : 新しいセッションを作成できませんでした。

## 例

### 新しいセッションを開始する

WebDriver サーバーが `localhost:4444` で動作しているとします。次のコマンドは、ブラウザーとして Firefox を要求する新しい WebDriver セッションを開始します。

```bash
curl -i -H "Content-Type: application/json" -d '{"capabilities": {"alwaysMatch": {"browserName": "firefox"}}}' http://localhost:4444/session
```

出力は次のようになります。`27c8437e-5e42-43f9-a26f-2db0fd509ec1` はこのセッションの一意な識別子です。

```http
HTTP/1.1 200 OK
content-type: application/json; charset=utf-8

{"value":{"sessionId":"27c8437e-5e42-43f9-a26f-2db0fd509ec1","capabilities":{"acceptInsecureCerts":false,"browserName":"firefox","browserVersion":"147.0.4","pageLoadStrategy":"normal","platformName":"mac","proxy":{},"setWindowRect":true,"strictFileInteractability":false,"timeouts":{"implicit":0,"pageLoad":300000,"script":30000}}}}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities)
