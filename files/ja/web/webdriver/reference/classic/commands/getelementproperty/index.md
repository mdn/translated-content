---
title: Get Element Property
slug: Web/WebDriver/Reference/Classic/Commands/GetElementProperty
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Get Element Property_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、参照された[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)のプロパティを返します。ユーザーが `<input value=foo>` の値を `bar` に変更した場合、返されるプロパティは初期値の `foo` ではなく `bar` です。要素のプロパティにアクセスすることと同等です。

## 構文

| メソッド | URI テンプレート                                             |
| -------- | ------------------------------------------------------------ |
| `GET`    | `/session/{session id}/element/{element id}/property/{name}` |

### URL 引数

- `session id`
  - : セッションの識別子です。
- `element id`
  - : タグ名を取得する[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)の識別子です。
- `name`
  - : 取得する[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)のプロパティの識別子です。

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
import urllib

from selenium import webdriver

def inline(doc):
    return "data:text/html;charset=utf-8,{}".format(urllib.quote(doc))

session = webdriver.Firefox()
session.get(inline("<input value=foo>"))
textbox = driver.find_element_by_tag_name("input")
textbox.send_keys("bar")

print(text_box.get_attribute("value"))
print(text_box.get_property("value"))
```

出力:

```plain
foo
bar
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Get Element Attribute](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetElementAttribute) コマンド
- _[プロパティと属性の違いとは？](https://stackoverflow.com/questions/6003819/what-is-the-difference-between-properties-and-attributes-in-html)_ (Stack Overflow)
