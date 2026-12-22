---
title: "`stale element reference` エラーコード"
short-title: stale element reference
slug: Web/WebDriver/Reference/Errors/StaleElementReference
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**stale element reference** エラーは、参照された[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)が [DOM](/ja/docs/Glossary/DOM)に接続されなくなったために発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

すべての DOM 要素は、_ウェブ要素_ と呼ばれる一意な識別参照で WebDriver に表されます。
ウェブ要素参照は、特定の要素を対象に[要素のタグ名を取得する](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetElementTagName)や要素の[プロパティを取得する](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetElementProperty)などのコマンドを実行するために使用される {{Glossary("UUID")}}です。

要素が DOM に接続されなくなった場合、つまり文書から削除された場合や文書が変更された場合、その要素は stale と呼ばれます。stale は、ウェブ要素参照を取得した文書から移動した場合などに発生します。

## 例

### 文書の移動

移動時には、以前の文書へのすべてのウェブ要素参照が文書とともに破棄されます。そのため、[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)との以降のやり取りは、stale element reference エラーで失敗します。

```python
import urllib

from selenium import webdriver
from selenium.common import exceptions

def inline(doc):
    return "data:text/html;charset=utf-8,{}".format(urllib.quote(doc))

session = webdriver.Firefox()
session.get(inline("<strong>foo</strong>"))
foo = session.find_element_by_css_selector("strong")

session.get(inline("<i>bar</i>"))
try:
    foo.tag_name
except exceptions.StaleElementReferenceException as e:
    print(e)
```

出力:

```plain
StaleElementReferenceException: The element reference of e75a1764-ff73-40fa-93c1-08cb90394b65 is stale either the element is no longer attached to the DOM, it is not in the current frame context, or the document has been refreshed
```

### ノードの削除

文書ノードが DOM から削除されると、そのウェブ要素参照は無効になります。これにより、[ウェブ要素](/ja/docs/Web/WebDriver/Reference/WebElement)との以降のやり取りが stale element reference エラーで失敗します。

```python
import urllib

from selenium import webdriver
from selenium.common import exceptions

def inline(doc):
    return "data:text/html;charset=utf-8,{}".format(urllib.quote(doc))

session = webdriver.Firefox()
session.get(inline("<button>foo</button>"))
button = session.find_element_by_css_selector("button")
session.execute_script("""
    let [button] = arguments;
    button.remove();
    """, script_args=(button,))

try:
    button.click()
except exceptions.StaleElementReferenceException as e:
    print(e)
```

出力:

```plain
StaleElementReferenceException: The element reference of e75a1764-ff73-40fa-93c1-08cb90394b65 is stale either the element is no longer attached to the DOM, it is not in the current frame context, or the document has been refreshed
```

## 関連情報

- [WebElement](/ja/docs/Web/WebDriver/Reference/WebElement)
- 関連コマンド:
  - [Find Element](/ja/docs/Web/WebDriver/Reference/Commands/FindElement)
  - [Find Elements](/ja/docs/Web/WebDriver/Reference/Commands/FindElements)
  - [Find Element From Element](/ja/docs/Web/WebDriver/Reference/Commands/FindElementFromElement)
  - [Find Elements From Element](/ja/docs/Web/WebDriver/Reference/Commands/FindElementsFromElement)
