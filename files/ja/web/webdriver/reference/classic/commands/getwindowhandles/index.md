---
title: Get Window Handles
slug: Web/WebDriver/Reference/Classic/Commands/GetWindowHandles
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Get Window Handles_ [コマンド](/ja/docs/Web/WebDriver/Reference/Command)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、すべての [`WebWindow`](/ja/docs/Web/WebDriver/Reference/WebWindow)の一覧を返します。タブブラウザーを使用しているかどうかによって、各タブまたはウィンドウには、[ウィンドウへの切り替え](/ja/docs/Web/WebDriver/Reference/Commands/SwitchToWindow)時に参照として使用されるウィンドウハンドルが関連付けられます。

ブラウザーとの特定のやり取りによって新しいウィンドウが開くかどうかを確認するには、やり取りを実行する前にウィンドウハンドルのセットを取得し、操作後のセットと比較します。

## 構文

| メソッド                                         | URI テンプレート                       |
| ------------------------------------------------ | -------------------------------------- |
| [`GET`](/ja/docs/Web/HTTP/Reference/Methods/GET) | `/session/{session id}/window/handles` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### エラー

- `invalid session id`
  - : セッションが存在しません。

## 例

C#:

```cs
using System.Collections.ObjectModel;
using OpenQA.Selenium.Firefox;

namespace MDNWebDriverExamples
{
    class Example
    {
        public static void Main(string[] args)
        {
            FirefoxDriver session = new FirefoxDriver();

            session.ExecuteScript("window.open()");

            ReadOnlyCollection<string> currentWindowHandles = session.WindowHandles;
        }
    }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウィンドウへの切り替え](/ja/docs/Web/WebDriver/Reference/Commands/SwitchToWindow)コマンド
- [ウィンドウハンドルの取得](/ja/docs/Web/WebDriver/Reference/Commands/GetWindowHandle)コマンド
- [ウィンドウを閉じる](/ja/docs/Web/WebDriver/Reference/Classic/Commands/CloseWindow)コマンド
