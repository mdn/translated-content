---
title: "`session.new` コマンド"
short-title: new
slug: Web/WebDriver/Reference/BiDi/Modules/session/new
l10n:
  sourceCommit: 9703f3f0a1ae56e4e40af5505451f96c78495cb9
---

`session.new` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`session`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session) モジュールに属し、ブラウザーとの新しい BiDi セッションを作成します。

このコマンドは新しいセッションを作成するために使用するため、すでにアクティブなセッションがない状態で実行されます（BiDi では、このようなコマンドを静的コマンドと呼びます）。

> [!NOTE]
> この方法で作成されたセッションは、WebSocket 経由でのみアクセスでき、従来の WebDriver HTTP コマンドでは管理できません。

## 構文

```json-nolint
/* 必須の引数あり */
{
  "method": "session.new",
  "params": {
    "capabilities": {}
  }
}

/* 必須の引数とオプションの引数あり */
{
  "method": "session.new",
  "params": {
    "capabilities": {
      "alwaysMatch": {
        "acceptInsecureCerts": true,
        "proxy": {
          "proxyType": "manual",
          "httpProxy": "127.0.0.1:80"
        },
        "unhandledPromptBehavior": {
          "default": "accept"
        }
      },
      "firstMatch": [
        {
          "browserName": "firefox",
          "platformName": "mac"
        },
        {
          "browserName": "chrome",
          "platformName": "windows"
        }
      ]
    }
  }
}
```

### 引数

`params` フィールドには次のものが含まれます。

- `capabilities`
  - : セッションに要求する機能を指定するオブジェクトです。次のフィールドを含めることができます。
    - [`alwaysMatch`](/ja/docs/Web/WebDriver/Reference/Capabilities#alwaysmatch) {{optional_inline}}
      - : セッション作成時にブラウザーがすべて満たさなければならない、要求する機能を指定するオブジェクトです。
        ブラウザーがこのオブジェクト内の要求された機能をすべて満たせない場合、セッションは作成されません。
    - [`firstMatch`](/ja/docs/Web/WebDriver/Reference/Capabilities#firstmatch) {{optional_inline}}
      - : セッション作成時に代替となる要求機能のセットをそれぞれ指定するオブジェクトの配列です。
        ブラウザーは指定された順序で各セットを試し、要求された機能をすべて満たせる最初のセットを使用してセッションを作成します。
        いずれのセットに対してもブラウザーが要求された機能をすべて満たせない場合、セッションは作成されません。

`alwaysMatch` オブジェクトと `firstMatch` オブジェクトには、次の機能を含めることができます。

- [`acceptInsecureCerts`](/ja/docs/Web/WebDriver/Reference/Capabilities/acceptInsecureCerts) {{optional_inline}}
  - : セッション中に信頼されていない TLS 証明書（自己署名証明書や期限切れの証明書など）を受け入れるかどうかを制御する論理値です。
- `browserName` {{optional_inline}}
  - : 使用するブラウザーの名前を指定する文字列です（例: `"firefox"` または `"chrome"`）。
- `browserVersion` {{optional_inline}}
  - : 一致させるブラウザーのバージョンを指定する文字列です（例: `"120.0"`）。
- `platformName` {{optional_inline}}
  - : 一致させるオペレーティングシステムを指定する文字列です（例: `"windows"`、`"mac"`、`"android"`、または `"linux"`）。
- `proxy` {{optional_inline}}
  - : ネットワークリクエストでブラウザーが使用するプロキシー構成を指定するオブジェクトです。
- `unhandledPromptBehavior` {{optional_inline}}
  - : コマンドの実行中にユーザープロンプト（`alert`、`confirm`、または `prompt` ダイアログなど）が発生した場合のデフォルトの動作を指定するオブジェクトです。

### 返値

レスポンスの `result` オブジェクトにある次のフィールドは、作成されたセッションの特性を表します。

- `capabilities`
  - : セッションでネゴシエートされ、有効になっている機能を表すオブジェクトです。次のフィールドがあります。
    - [`acceptInsecureCerts`](/ja/docs/Web/WebDriver/Reference/Capabilities/acceptInsecureCerts)
      - : セッション中に信頼されていない TLS 証明書（自己署名証明書や期限切れの証明書など）を受け入れるかどうかを示す論理値です。
    - `browserName`
      - : ブラウザーの名前を含む文字列です。
    - `browserVersion`
      - : ブラウザーのバージョンを含む文字列です。
    - `platformName`
      - : オペレーティングシステムの名前を含む文字列です。
    - `proxy` {{optional_inline}}
      - : 有効なプロキシー構成を表すオブジェクトです。
        空のオブジェクト (`{}`) は、プロキシーが構成されていないことを示します。
    - `setWindowRect`
      - : [ウィンドウ矩形の設定](/ja/docs/Web/WebDriver/Reference/Classic/Commands/SetWindowRect)コマンドを使用してブラウザーウィンドウのサイズ変更と位置変更ができるかどうかを示す論理値です。
    - `unhandledPromptBehavior` {{optional_inline}}
      - : コマンドの実行中にユーザープロンプト（`alert`、`confirm`、または `prompt` ダイアログなど）が発生した場合のデフォルトの動作を表すオブジェクトです。このフィールドは `capabilities` 引数で指定した場合のみ存在します。
    - `userAgent`
      - : ブラウザーのユーザーエージェント文字列を含む文字列です（例: `"Mozilla/5.0 (X11; Linux x86_64; rv:130.0) Gecko/20100101 Firefox/130.0"`）。
    - [`webSocketUrl`](/ja/docs/Web/WebDriver/Reference/Capabilities/webSocketUrl) {{optional_inline}}
      - : セッションの WebSocket URL を含む文字列です。
- `sessionId`
  - : 新しく作成されたセッションの一意な識別子を含む文字列です。

ブラウザーは、ブラウザー識別子を接頭辞に持つベンダー固有の機能（Firefox の `moz:buildID` など）を返す場合があります。

### エラー

- `session not created`
  - : セッションがすでに存在するか、ブラウザーが新しいセッションを作成できません（例えば、要求された機能を満たせない場合）。

## 例

### デフォルトの機能でセッションを作成

WebDriver BiDi 接続が確立されている状態で、次のメッセージを送信してデフォルトの機能で新しいセッションを作成します。

```json
{
  "id": 1,
  "method": "session.new",
  "params": {
    "capabilities": {}
  }
}
```

ブラウザーは、セッション識別子とネゴシエートされた機能を応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "capabilities": {
      "acceptInsecureCerts": false,
      "browserName": "firefox",
      "browserVersion": "147.0.4",
      "platformName": "mac",
      "setWindowRect": true,
      "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:147.0) Gecko/20100101 Firefox/147.0",
      "proxy": {}
    }
  }
}
```

### 必須の機能でセッションを作成

特定のブラウザーを要求し、`alwaysMatch` を使用して保護されていない証明書を受け入れるには、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "session.new",
  "params": {
    "capabilities": {
      "alwaysMatch": {
        "browserName": "firefox",
        "acceptInsecureCerts": true
      }
    }
  }
}
```

ブラウザーが要求された機能を満たせる場合、セッション識別子とネゴシエートされた機能を次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "capabilities": {
      "acceptInsecureCerts": true,
      "browserName": "firefox",
      "browserVersion": "147.0.4",
      "platformName": "mac",
      "setWindowRect": true,
      "userAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:147.0) Gecko/20100101 Firefox/147.0",
      "proxy": {}
    }
  }
}
```

### セッションがすでに存在する状態で作成を試みる

複数のセッションに対応していないブラウザー（Firefox など）では、セッションがすでにアクティブなときに `session.new` を送信すると、エラー応答になります。

```json
{
  "type": "error",
  "id": 1,
  "error": "session not created",
  "message": "Maximum number of active sessions",
  "stacktrace": ""
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.status`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/status) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド
- [`alwaysMatch` と `firstMatch` の組み合わせ](/ja/docs/Web/WebDriver/Reference/Capabilities#alwaysmatch-と-firstmatch-の組み合わせ)
