---
title: "`invalid cookie domain` エラーコード"
short-title: invalid cookie domain
slug: Web/WebDriver/Reference/Errors/InvalidCookieDomain
l10n:
  sourceCommit: 336163f964fa8840c30e53571e284c74e9efecfa
---

**invalid cookie domain** エラーは、現在の文書とは異なる[ドメイン](/ja/docs/Glossary/Domain)に[Cookie](/ja/docs/Glossary/Cookie)を設定しようとする不正な操作を行った場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

WebDriverでは、[現在のブラウジングコンテキスト](/ja/docs/Glossary/Browsing_context)の[文書](/ja/docs/Web/API/Document)のドメイン以外のドメインに Cookie を設定することはできません。

文書が _Cookie 不許容_、つまり `http://`、`https://`、`ftp://` で読み込まれていない場合にも、このエラーが発生します。

## 例

### その他のドメイン

現在のドメインが `example.com` の場合、ドメイン `example.org` に[Cookie を追加](/ja/docs/Web/WebDriver/Reference/Classic/Commands/AddCookie)することはできません。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
session.get("https://example.com/")
try:
    cookie = {"name": "foo",
              "value": "bar",
              "domain": "example.org"}
    session.add_cookie(cookie)
except exceptions.InvalidCookieDomainException as e:
    print(e.message)
```

出力:

```plain
InvalidCookieDomainException: https://example.org/
```

### Cookie 不許容の文書

ローカルディスク上のファイルなど、Cookie 不許容の文書に移動した場合にも、このエラーが発生することがあります。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
session.get("file:///home/jdoe/document.html")
try:
    foo_cookie = {"name": "foo", "value": "bar"}
    session.add_cookie(foo_cookie)
except exceptions.InvalidCookieDomainException as e:
    print(e.message)
```

出力:

```plain
InvalidCookieDomainException: Document is cookie-averse
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- 関連する WebDriver コマンド:
  - [Add Cookie](/ja/docs/Web/WebDriver/Reference/Classic/Commands/AddCookie)コマンド
  - [Delete Cookie](/ja/docs/Web/WebDriver/Reference/Classic/Commands/DeleteCookie)コマンド
  - [Delete All Cookies](/ja/docs/Web/WebDriver/Reference/Classic/Commands/DeleteAllCookies)コマンド
  - [Get All Cookies](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetAllCookies)コマンド
  - [Get Named Cookie](/ja/docs/Web/WebDriver/Reference/Classic/Commands/GetNamedCookie)コマンド
