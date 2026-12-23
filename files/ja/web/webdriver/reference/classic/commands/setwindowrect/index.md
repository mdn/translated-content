---
title: Set Window Rect
slug: Web/WebDriver/Reference/Classic/Commands/SetWindowRect
l10n:
  sourceCommit: 865686a652cb8dc4e9522e23399896e6373bfc19
---

_Set Window Rect_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、現在の [`window`](/ja/docs/Web/API/Window)に関連付けられた OS ウィンドウのサイズと位置を変更します。このコマンドは [Get Window Rect](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetWindowRect)のセッターとして機能し、Get Window Rect が返すオブジェクトはこのコマンドのペイロードとして直接渡せます。

一部のデバイスでは、ウィンドウの寸法または位置を設定できません。この構成では、コマンドは [`unsupported operation`](/ja/docs/Web/WebDriver/Reference/Errors/UnsupportedOperation)エラーを返します。このようなエラーを避けるには、セッションで [`setWindowRect` キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities/setWindowRect)が `true` に設定されている場合にのみ、このコマンドを呼び出せます。

ウィンドウ矩形の設定には、入力として `x`、`y`、`width`、`height` を指定します。すべてのフィールドは省略可能です。例えば、空のオブジェクトでコマンドを呼び出すことができ、この場合は操作なしとして扱われます。位置を設定するには `x` と `y` の両方が必要です。同様に、ウィンドウの寸法を変更するには `width` と `height` の両方が必要です。

幅または高さを設定した場合、結果のウィンドウサイズが要求した値と正確に一致するとは限りません。ドライバーは、物理的な画面寸法より大きい値や最小ウィンドウサイズより小さい値をクランプすることが想定されています。ドライバーによっては、1 ピクセル単位でサイズ変更できないなどの制限があります。このため、返される `width` と `height` は、[`Window.outerWidth`](/ja/docs/Web/API/Window/outerWidth)および [`Window.outerHeight`](/ja/docs/Web/API/Window/outerHeight)と完全に一致しない場合があります。

ウィンドウの位置を設定することは、[`Window.moveTo(x, y)`](/ja/docs/Web/API/Window/moveTo)を呼び出すことと性質が似ていますが、ウィンドウ操作に関連するセキュリティ制限を迂回する点が異なります。

Set Window Rect コマンドはブロックします。

## 構文

| メソッド                                         | URI テンプレート                    |
| ------------------------------------------------ | ----------------------------------- |
| [POST](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session/{session id}/window/rect` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### ペイロード

入力は [`WindowRect`](/ja/docs/Web/WebDriver/Reference/WindowRect)オブジェクトです。

- `x`
  - : [`window`](/ja/docs/Web/API/Window)の水平位置で、[`Window.screenX`](/ja/docs/Web/API/Window/screenX)と同等です。−(2^31)から 2^31 − 1 の範囲の数値、`null`、または `undefined`でなければなりません。
- `y`
  - : [`window`](/ja/docs/Web/API/Window)の垂直位置で、[`Window.screenY`](/ja/docs/Web/API/Window/screenY)と同等です。−(2^31)から 2^31 − 1 の範囲の数値、`null`、または `undefined`でなければなりません。
- `width`
  - : [`window`](/ja/docs/Web/API/Window)の外側の幅で、[`Window.outerWidth`](/ja/docs/Web/API/Window/outerWidth)と同等です。0 から 2^31 − 1 の範囲の数値、`null`、または `undefined`でなければなりません。
- `height`
  - : [`window`](/ja/docs/Web/API/Window)の外側の高さで、[`Window.outerHeight`](/ja/docs/Web/API/Window/outerHeight)と同等です。0 から 2^31 − 1 の範囲の数値、`null`、または `undefined`でなければなりません。

### レスポンス

レスポンスのペイロードは [`WindowRect`](/ja/docs/Web/WebDriver/Reference/WebWindow)オブジェクトです。

- `x`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS ウィンドウの水平位置で、[`Window.screenX`](/ja/docs/Web/API/Window/screenX)と同等です。
- `y`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS ウィンドウの垂直位置で、[`Window.screenY`](/ja/docs/Web/API/Window/screenY)と同等です。
- `width`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS ウィンドウの外側の境界の幅で、[`Window.outerWidth`](/ja/docs/Web/API/Window/outerWidth)と同等です。
- `height`
  - : [`window`](/ja/docs/Web/API/Window)に関連付けられた OS ウィンドウの外側の境界の高さで、[`Window.outerHeight`](/ja/docs/Web/API/Window/outerHeight)と同等です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : [`WindowRect`](/ja/docs/Web/WebDriver/Reference/WindowRect)ペイロードオブジェクト内のフィールドが型または範囲の制約を満たさない場合、または `x`/`y` のペアまたは `width`/`height` のペアの片方だけが指定された場合に発生します。
- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- [`no such window`](/ja/docs/Web/WebDriver/Reference/Errors/NoSuchWindow)
  - : [`window`](/ja/docs/Web/API/Window)が閉じられています。
- [`unexpected alert open`](/ja/docs/Web/WebDriver/Reference/Errors/UnexpectedAlertOpen)
  - : [`window.alert`](/ja/docs/Web/API/Window/alert)などのユーザープロンプトが、処理されるまでコマンドの実行をブロックします。
- [`unsupported operation`](/ja/docs/Web/WebDriver/Reference/Errors/UnsupportedOperation)
  - : ドライバーがウィンドウのサイズまたは位置の変更に対応していない場合です。モバイル端末ではブラウザーの寸法が固定されており、画面上で移動できないため、この場合が一般的です。

    [`setWindowRect` キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities/setWindowRect)を確認することで、端末がこのコマンドに対応しているか判断できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`WebWindow`](/ja/docs/Web/WebDriver/Reference/WebWindow)オブジェクト
- 関連コマンド:
  - [ウィンドウ矩形の取得](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetWindowRect)
  - [ウィンドウハンドルの取得](/ja/docs/Web/WebDriver/Reference/Commands/GetWindowHandle)
  - [ウィンドウハンドル一覧の取得](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetWindowHandles)
  - [ウィンドウを閉じる](/ja/docs/Web/WebDriver/Reference/Classic/Commands/CloseWindow)
