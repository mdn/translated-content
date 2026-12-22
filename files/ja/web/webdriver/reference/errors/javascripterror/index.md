---
title: "`javascript` エラーコード"
short-title: javascript
slug: Web/WebDriver/Reference/Errors/JavaScriptError
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**JavaScript** エラーは、ユーザーが指定したスクリプトの実行に失敗した場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

ブラウザーの JavaScript エンジンが提供するスタックトレースとともに、実行エラーの根本的な原因がエラーメッセージに含まれることがよくあります。

## 例

未定義の変数を使用しようとする、次の注入スクリプトについて考えます。JavaScriptでは通常、これは ReferenceError の発生を引き起こします。WebDriverはこのエラーを捕捉し、JavaScript エラーとしてシリアライズします。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
try:
    session.execute_script("return foo")
except exceptions.JavascriptException as e:
    print(e.message)
```

出力:

```plain
JavascriptException: ReferenceError: foo is not defined
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- 関連コマンド:
  - [Execute Script](/ja/docs/Web/WebDriver/Reference/Commands/ExecuteScript)
  - [Execute Async Script](/ja/docs/Web/WebDriver/Reference/Commands/ExecuteAsyncScript)
