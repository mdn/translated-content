---
title: "`invalid argument` エラーコード"
short-title: invalid argument
slug: Web/WebDriver/Reference/Errors/InvalidArgument
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**invalid argument** エラーは、[コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)に渡された引数が無効または不正な形式である場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

invalid argument エラーは、入力値が期待された型でない場合や何らかの形で不正な形式である場合に多くの API で発生し得る [JavaScript](/ja/docs/Web/JavaScript)の [`TypeError`](/ja/docs/Web/JavaScript/Reference/Global_Objects/TypeError)に例えられます。[各 WebDriver コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)の型制約と範囲制約を参照してください。

## 例

例えば、ウィンドウサイズを負の値に設定することはできません。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
try:
    session.set_window_size(-100, 0)
except exceptions.InvalidArgumentException as e:
    print(e.message)
```

出力:

```plain
InvalidArgumentException: Expected -100 to be >= 0
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- [WebDriver コマンド一覧](/ja/docs/Web/WebDriver/Reference/Classic/Commands)
