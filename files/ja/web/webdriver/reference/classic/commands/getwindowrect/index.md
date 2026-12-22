---
title: Get Window Rect
slug: Web/WebDriver/Reference/Classic/Commands/GetWindowRect
l10n:
  sourceCommit: 46a755ea71206e4512e3639596e6f68f4e71f041
---

_Get Window Rect_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、指定されたウィンドウのサイズと位置を返します。多くの [WebDriver クライアント](/ja/docs/Web/WebDriver/Reference/Clients)では要素の位置と寸法を取得する個別の API メソッドを提供していますが、最適化のために両方ともこのプリミティブを使用しています。

このコマンドは現在選択されているウィンドウを対象に操作し、OS のウィンドウのサイズと位置を返します。返された [`WindowRect`](/ja/docs/Web/WebDriver/Reference/WindowRect)は、ウィンドウの位置と寸法を操作する [Set Window Rect](/ja/docs/Web/WebDriver/Reference/Classic/Commands/SetWindowRect)コマンドへの入力として使用できます。

## 構文

| メソッド                                         | URI テンプレート                    |
| ------------------------------------------------ | ----------------------------------- |
| [`GET`](/ja/docs/Web/HTTP/Reference/Methods/GET) | `/session/{session id}/window/rect` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### レスポンス

レスポンスのペイロードは [`WindowRect`](/ja/docs/Web/WebDriver/Reference/WebWindow)オブジェクトです。

- `x`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS のウィンドウの水平位置です。[`Window.screenX`](/ja/docs/Web/API/Window/screenX)と同等です。
- `y`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS のウィンドウの垂直位置です。[`Window.screenY`](/ja/docs/Web/API/Window/screenY)と同等です。
- `width`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS のウィンドウの外側の境界の幅です。[`Window.outerWidth`](/ja/docs/Web/API/Window/outerWidth)と同等です。
- `height`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS のウィンドウの外側の境界の高さです。[`Window.outerHeight`](/ja/docs/Web/API/Window/outerHeight)と同等です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- [`unexpected alert open`](/ja/docs/Web/WebDriver/Reference/Errors/UnexpectedAlertOpen)
  - : [`window.alert`](/ja/docs/Web/API/Window/alert)などのユーザープロンプトが、処理されるまでコマンドの実行をブロックします。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- WebWindow
- 関連コマンド:
  - [ウィンドウ矩形の設定](/ja/docs/Web/WebDriver/Reference/Classic/Commands/SetWindowRect)
  - [ウィンドウハンドルの取得](/ja/docs/Web/WebDriver/Reference/Commands/GetWindowHandle)
  - [ウィンドウハンドル一覧の取得](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetWindowHandles)
  - [ウィンドウを閉じる](/ja/docs/Web/WebDriver/Reference/Classic/Commands/CloseWindow)
