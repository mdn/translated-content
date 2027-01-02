---
title: Get Element Tag Name
slug: Web/WebDriver/Reference/Classic/Commands/GetElementTagName
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Get Element Tag Name_ [コマンド](/ja/docs/Web/WebDriver/Reference/Command)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、参照された[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)のタグ名を返します。例えば要素が {{HTMLElement("img")}} の場合、返されるタグ名は `"IMG"` で、要素の {{domxref("Element.tagName")}} を呼び出すことと同等です。XML/XHTML 文書では、大文字・小文字が異なる場合があります。

## 構文

| メソッド | URI テンプレート                                  |
| -------- | ------------------------------------------------- |
| `GET`    | `/session/{session id}/element/{element id}/name` |

### URL 引数

- `session id`
  - : セッションの識別子です。
- `element id`
  - : タグ名を取得する[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)の識別子です。

### エラー

- [`session not created`](/ja/docs/Web/WebDriver/Reference/Errors/SessionNotCreated)
  - : セッションが存在しません。
- [`no such window`](/ja/docs/Web/WebDriver/Reference/Errors/NoSuchWindow)
  - : [`window`](/ja/docs/Web/API/Window)オブジェクトが破棄されています。タブまたはウィンドウが閉じられたことを示します。
- [`unexpected alert open`](/ja/docs/Web/WebDriver/Reference/Errors/UnexpectedAlertOpen)
  - : [`window.alert`](/ja/docs/Web/API/Window/alert)などのユーザープロンプトが、処理されるまでコマンドの実行をブロックします。

## 例

Python:

```python
from selenium import webdriver

session = webdriver.Firefox()
session.get("https://google.com/?hl=en")
search_box = driver.find_element_by_id("q")

print(search_box.tag_name)
```

出力:

```plain
INPUT
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
