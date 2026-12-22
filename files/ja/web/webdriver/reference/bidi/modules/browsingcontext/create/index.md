---
title: "`browsingContext.create` コマンド"
short-title: create
slug: Web/WebDriver/Reference/BiDi/Modules/browsingContext/create
l10n:
  sourceCommit: eb950353cc947fb1c00397334b13a5f9457d734a
---

`browsingContext.create` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`browsingContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext) モジュールに属し、新しいタブまたは新しいウィンドウとして[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)を作成し、そのコンテキスト ID を返します。

## 構文

```json-nolint
/* 必須の引数あり */
{
  "method": "browsingContext.create",
  "params": {
    "type": "window"
  }
}

/* 必須の引数とオプションの引数あり */
{
  "method": "browsingContext.create",
  "params": {
    "type": "tab",
    "background": true,
    "referenceContext": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "userContext": "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"
  }
}
```

### 引数

`params` フィールドには次のものが含まれます。

- `background` {{optional_inline}}
  - : コンテキストをバックグラウンドまたは前面で作成するかを示す論理値です。
    - `false`: コンテキストは作成後、前面に表示されフォーカスを受けます。これがデフォルトです。
    - `true`: コンテキストはバックグラウンドで作成されます。前面に表示してフォーカスを与えるには、[`browsingContext.activate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate)を参照してください。
- `referenceContext` {{optional_inline}}
  - : 新しいコンテキストの配置に使用する既存の[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)の ID を含む文字列です。

    `type` が `"tab"` の場合、新しいコンテキストは `referenceContext` で指定したコンテキストと同じウィンドウで開きます。
    `type` が `"window"` の場合、または `referenceContext` が省略された場合、新しいコンテキストが表示される場所はブラウザーが決定します。

    `userContext` が明示的に指定されていない限り、新しいコンテキストは指定された参照コンテキストの[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)を継承します。

    コンテキスト ID は、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)などのコマンドによって返されます。

- `type`
  - : 作成するコンテキストの種類を指定する文字列です。
    次のいずれかの値を受け入れます。
    - `"tab"`: 既存のウィンドウ内にタブとしてコンテキストを作成します。
      `referenceContext` が指定された場合、新しいタブはその隣に開きます。
    - `"window"`: 新しいブラウザーウィンドウ内にコンテキストを作成します。
- `userContext` {{optional_inline}}
  - : コンテキストを作成する[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)の ID を含む文字列です。

    指定しない場合、新しいコンテキストは `"default"` ユーザーコンテキストを使用するか、指定されている場合は `referenceContext` のユーザーコンテキストを継承します。

    ユーザーコンテキスト ID は、[`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)または [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)によって返されます。

### 返値

レスポンスの `result` オブジェクトには、次のフィールドが含まれます。

- `context`
  - : 新しく作成されたコンテキストの ID を含む文字列です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 必須の引数がないか、型が不正です。
    `referenceContext` に指定したコンテキストが最上位コンテキストでない場合にも、このエラーが返されます。
- `no such frame`
  - : 指定した `referenceContext` ID を持つコンテキストが見つかりません。
- `no such user context`
  - : 指定した `userContext` ID を持つユーザーコンテキストが見つかりません。
- `unsupported operation`
  - : ブラウザーは新しい[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)を作成できません。

## 解説

`browsingContext.create` コマンドは常に[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)を作成します。
`type` 引数は、新しいコンテキストをブラウザー内でどのように表示するかを決定します。`"window"` は新しい[クライアントウィンドウ](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#クライアントウィンドウ)を作成し、`"tab"` は既存のクライアントウィンドウ内にタブとして開きます。

デフォルトでは、新しいコンテキストは直ちにフォーカスを受けます。
この動作を無効にするには、`background` を `true` に設定します。
バックグラウンドのコンテキストは、後から [`browsingContext.activate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate)を使用して前面に表示できます。

新しいタブを特定の既存タブの隣に開く場合は、そのタブのコンテキスト ID を `referenceContext` として渡します。指定しない場合、ブラウザーは新しいタブを任意の場所に配置します。

デフォルトでは、新しいコンテキストは `"default"` [ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)に追加され、そのコンテキスト内の他のタブとストレージを共有します。分離するには、つまり Cookie とセッションデータを別にするには、`userContext` を使用して別のユーザーコンテキストを指定します。

## 例

### タブを作成

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、新しいタブを作成するには次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browsingContext.create",
  "params": {
    "type": "tab"
  }
}
```

作成に成功すると、ブラウザーは新しいタブのコンテキスト ID を応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "context": "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
  }
}
```

`background` が指定されていないため、タブはデフォルトで前面に開きます。

### 既存のコンテキストの隣にタブを作成

次の例は、指定されたユーザーコンテキスト内で既存タブの隣にバックグラウンドのタブを作成する方法を示します。

まず、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)を使用して参照タブのコンテキスト ID を取得し、[`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)または [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)を使用してユーザーコンテキスト ID を取得します。その後、次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "browsingContext.create",
  "params": {
    "type": "tab",
    "referenceContext": "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa",
    "background": true,
    "userContext": "3a8e2d1f-4b5c-6d7e-8f9a-0b1c2d3e4f5a"
  }
}
```

ブラウザーは参照コンテキストと同じウィンドウ内に新しいタブを開き、次のように応答します。

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "context": "b2e3f461-8a5c-4d12-9b87-c3d4e5f6a7b8"
  }
}
```

### バックグラウンドでウィンドウを作成

アクティブ化せずに新しいウィンドウを作成するには、次のメッセージを送信します。

```json
{
  "id": 3,
  "method": "browsingContext.create",
  "params": {
    "type": "window",
    "background": true
  }
}
```

ブラウザーは新しいウィンドウのコンテキスト ID を次のように応答します。

```json
{
  "id": 3,
  "type": "success",
  "result": {
    "context": "d87a0c61-7b0e-4e8b-b4f0-0a7d5af2e0c3"
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`browsingContext.activate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate) コマンド
- [`browsingContext.close`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/close) コマンド
- [`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) コマンド
- [`browsingContext.contextCreated`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/contextCreated) イベント
- [`browsingContext.contextDestroyed`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/contextDestroyed) イベント
