---
title: "`browser.getClientWindows` コマンド"
short-title: getClientWindows
slug: Web/WebDriver/Reference/BiDi/Modules/browser/getClientWindows
l10n:
  sourceCommit: 8626312a42264212095783a26ec0fb1f8d80487b
---

`browser.getClientWindows` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、[クライアントウィンドウ](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#クライアントウィンドウ)の一覧を返します。

## 構文

```json-nolint
{
  "method": "browser.getClientWindows",
  "params": {}
}
```

### 引数

なし。ただし、`params` フィールドを含め、その値を空のオブジェクト (`{}`) に設定する必要があります。

### 返値

レスポンスの `result` オブジェクトにある次のフィールドは、ブラウザーのクライアントウィンドウを表します。

- `clientWindows`
  - : それぞれがクライアントウィンドウを表すオブジェクトの配列です。
    ブラウザーに開いているウィンドウがない場合、この配列は空になります。
    各オブジェクトには次のフィールドがあります。
    - `active`
      - : クライアントウィンドウが OS からのキーボード入力を受け取れるかどうかを示す論理値です。
        ウィンドウ内のタブがシステムフォーカスを持っているか、ブラウザー UI 自体にフォーカスがあることを示す場合があります。
    - `clientWindow`
      - : クライアントウィンドウを一意に識別する文字列です。
    - `height`
      - : ウィンドウの高さを {{glossary("CSS pixel", "CSS ピクセル")}}単位で示す数値です。
    - `state`
      - : ウィンドウの現在の状態を示す文字列です。
        - `"fullscreen"`
          - : ウィンドウが全画面モードであることを示します。
        - `"maximized"`
          - : ウィンドウが画面領域いっぱいになるよう最大化されていることを示します。
        - `"minimized"`
          - : ウィンドウが最小化されている（画面から隠れている）ことを示します。
        - `"normal"`
          - : ウィンドウが通常の（復元された）状態であることを示します。
    - `width`
      - : ウィンドウの幅を {{glossary("CSS pixel", "CSS ピクセル")}}単位で示す数値です。
    - `x`
      - : ウィンドウの x 座標を {{glossary("CSS pixel", "CSS ピクセル")}}単位で示す数値です。画面領域の左端からの距離です。
    - `y`
      - : ウィンドウの y 座標を {{glossary("CSS pixel", "CSS ピクセル")}}単位で示す数値です。画面領域の上端からの距離です。

## 例

### すべてのクライアントウィンドウを取得

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、すべてのクライアントウィンドウを取得するには次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browser.getClientWindows",
  "params": {}
}
```

ブラウザーは次のようにクライアントウィンドウの一覧を成功応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "clientWindows": [
      {
        "active": true,
        "clientWindow": "09a7bf22-c52d-4011-88ad-507a7e0012c7",
        "height": 970,
        "state": "normal",
        "width": 1280,
        "x": 4,
        "y": 38
      }
    ]
  }
}
```

### 複数のブラウザーウィンドウが開いているときのクライアントウィンドウを取得

複数のブラウザーウィンドウが開いている場合、ブラウザーはウィンドウごとに次のような 1 件の項目を応答します。

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "clientWindows": [
      {
        "active": true,
        "clientWindow": "09a7bf22-c52d-4011-88ad-507a7e0012c7",
        "height": 800,
        "state": "normal",
        "width": 1280,
        "x": 0,
        "y": 26
      },
      {
        "active": false,
        "clientWindow": "b3f8a1e5-d4c2-4e9f-8b3a-1f2e3d4c5b6a",
        "height": 0,
        "state": "minimized",
        "width": 0,
        "x": 0,
        "y": 0
      }
    ]
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`browser.setClientWindowState`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/setClientWindowState) コマンド
