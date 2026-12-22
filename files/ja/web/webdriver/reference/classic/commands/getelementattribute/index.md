---
title: Get Element Attribute
slug: Web/WebDriver/Reference/Classic/Commands/GetElementAttribute
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Get Element Attribute_ [コマンド](/ja/docs/Web/WebDriver/Reference/Command)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、参照された[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)に指定された名前の属性が持つ値を返します。論理属性の場合、存在するときは関連付けられた値が `"true"` になります。属性が存在しない場合は `null` を返します。要素の JavaScript で {{domxref("Element.getAttribute()")}} を呼び出すことと同等です。

## 構文

| メソッド | URI テンプレート                                              |
| -------- | ------------------------------------------------------------- |
| `GET`    | `/session/{session id}/element/{element id}/attribute/{name}` |

### URL 引数

- `session id`
  - : セッションの識別子です。
- `element id`
  - : タグ名を取得する[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)の識別子です。
- `name`
  - : 取得する[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)の属性の識別子です。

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
search_box = session.find_element_by_id("q")

print(search_box.get_attribute("id"))
```

出力:

```plain
q
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
