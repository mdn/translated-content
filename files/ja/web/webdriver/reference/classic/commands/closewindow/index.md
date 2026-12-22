---
title: Close Window
slug: Web/WebDriver/Reference/Classic/Commands/CloseWindow
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Close Window_ [コマンド](/ja/docs/Web/WebDriver/Reference/Command)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、現在の最上位ブラウジングコンテキスト（ウィンドウまたはタブ）を閉じ、現在開いている [`WebWindow`](/ja/docs/Web/WebDriver/Reference/WebWindow)の一覧を返します。閉じるウィンドウが最後のウィンドウである場合、WebDriver セッションは暗黙的に削除されます。そのため、セッション終了後にコマンドを実行すると、[`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)エラーが発生します。

## 構文

| メソッド                                               | URI テンプレート               |
| ------------------------------------------------------ | ------------------------------ |
| [`DELETE`](/ja/docs/Web/HTTP/Reference/Methods/DELETE) | `/session/{session id}/window` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- [`unexpected alert open`](/ja/docs/Web/WebDriver/Reference/Errors/UnexpectedAlertOpen)
  - : [`window.alert`](/ja/docs/Web/API/Window/alert)などのユーザープロンプトが、処理されるまでコマンドの実行をブロックします。

## 例

Python:

```python
from selenium import webdriver

session = webdriver.Firefox()
original_window = session.window_handle

new_window = session.execute_script("return window.open()")
session.switch_to.window(new_window)

session.close()
session.switch_to.window(original_window)
```

C#:

```cs
using OpenQA.Selenium.Firefox;

namespace MDNWebDriverExamples
{
    class Example
    {
        public static void Main(string[] args)
        {
            FirefoxDriver session = new FirefoxDriver();
            string original_window = session.CurrentWindowHandle; // ハンドルを変数に保存する場合は省略可

            session.ExecuteScript("window.open()");
            session.SwitchTo().Window(session.WindowHandles[1]); // 2 番目のウィンドウに切り替え

            session.Close(); // 現在のウィンドウを閉じる
            session.SwitchTo().Window(session.WindowHandles[0]); // 最初のウィンドウに切り替える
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
- [ウィンドウハンドル一覧の取得](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetWindowHandles)コマンド
