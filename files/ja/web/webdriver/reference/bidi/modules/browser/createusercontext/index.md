---
title: "`browser.createUserContext` コマンド"
short-title: createUserContext
slug: Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext
l10n:
  sourceCommit: ef8c3806c33f2b1d9d381f4fe3b643b5af5e3d22
---

`browser.createUserContext` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は、[`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、ブラウザー内に新しい[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)を作成します。

## 構文

```json-nolint
/* オプションの引数なし */
{
  "method": "browser.createUserContext",
  "params": {}
}

/* オプションの引数あり */
{
  "method": "browser.createUserContext",
  "params": {
    "acceptInsecureCerts": true,
    "proxy": {
      "proxyType": "manual",
      "httpProxy": "127.0.0.1:80"
    },
    "unhandledPromptBehavior": {
      "default": "accept"
    }
  }
}
```

### 引数

`params` は空のオブジェクト (`{}`) にするか、次の省略可能なフィールドを含めます。

- [`acceptInsecureCerts`](/ja/docs/Web/WebDriver/Reference/Capabilities/acceptInsecureCerts) {{optional_inline}}
  - : このユーザーコンテキスト内で、信頼されていない TLS 証明書（自己署名または期限切れの証明書など）を受け入れるかどうかを制御する論理値です。設定すると、このユーザーコンテキストでは[セッションレベル](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new#acceptinsecurecerts)の `acceptInsecureCerts` 設定より優先されます。
- `proxy` {{optional_inline}}
  - : ブラウザーがこのユーザーコンテキスト内のネットワークリクエストに使用するプロキシー構成を指定するオブジェクトです。設定すると、このユーザーコンテキストでは[セッションレベル](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new#proxy)の `proxy` 設定より優先されます。
- `unhandledPromptBehavior` {{optional_inline}}
  - : このユーザーコンテキスト内でユーザープロンプト（`alert`、`confirm`、`prompt` ダイアログなど）が表示されたときのデフォルトの動作を指定するオブジェクトです。設定すると、このユーザーコンテキストでは[セッションレベル](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new#unhandledpromptbehavior)の `unhandledPromptBehavior` 設定より優先されます。

> [!NOTE]
> 引数を設定すると、このユーザーコンテキスト内の既存のタブと今後作成されるすべてのタブに適用されます。

### 返値

レスポンスの `result` オブジェクトに含まれる次のフィールドは、作成されたユーザーコンテキストを表します。

- `userContext`
  - : 作成されたユーザーコンテキストを一意に識別する ID を含む文字列です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 必須の引数が指定されていないか、型が無効です。
- `unsupported operation`
  - : `acceptInsecureCerts` が `true` であるのに、ブラウザーが保護されていない TLS 接続の受け入れに対応していない場合、または `proxy` が指定されているのに、ブラウザーがこのユーザーコンテキストのプロキシー設定を構成できないか、指定されたプロキシー構成を適用できない場合に発生します。

## 例

### デフォルト設定でユーザーコンテキストを作成

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、次のメッセージを送信してユーザーコンテキストを作成します。

```json
{
  "id": 1,
  "method": "browser.createUserContext",
  "params": {}
}
```

ブラウザーは、ユーザーコンテキストの作成に成功すると、次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "userContext": "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"
  }
}
```

### プロキシーを使用してユーザーコンテキストを作成

ネットワークリクエストをプロキシー経由で送信するユーザーコンテキストを作成するには、次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "browser.createUserContext",
  "params": {
    "proxy": {
      "proxyType": "manual",
      "httpProxy": "127.0.0.1:80"
    }
  }
}
```

ブラウザーは、ユーザーコンテキストの作成に成功すると、次のように応答します。

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "userContext": "7d9e2a1b-5c3f-4e6d-8a7b-2c1d0e9f8a7b"
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) コマンド
- [`browser.removeUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext) コマンド
