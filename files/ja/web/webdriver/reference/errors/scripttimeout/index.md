---
title: "`script timeout` エラーコード"
short-title: script timeout
slug: Web/WebDriver/Reference/Errors/ScriptTimeout
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**script timeout** エラーは、ユーザーが指定したスクリプトがセッションのスクリプトタイムアウト時間内に完了しなかった場合に発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。

スクリプトタイムアウト時間は設定可能なキャパビリティです。そのため、注入されたスクリプトが中断されるまでの時間を変更できます。ドライバーはデフォルトでスクリプトを中断してスクリプトタイムアウトエラーを返すまで 30 秒待機しますが、この時間は延長、制限、または無期限に設定できます。

`null` 値を使用してセッションのスクリプトタイムアウト時間を無期限に設定すると、セッションが回復不能な状態になるリスクがあります。この設定は慎重に使用してください。

## 例

35 秒後に Promise を解決するか、コールバックを呼び出す、次の非同期スクリプトについて考えます。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
try:
    session.execute_script("""
        let [resolve] = arguments;
        setTimeout(resolve, 35000);
        """)
except exceptions.ScriptTimeoutException as e:
    print(e.message)
```

出力:

```plain
ScriptTimeoutException: Timed out after 35000 ms
```

ただし、スクリプトに長い時間がかかると予想される場合は、キャパビリティを使用してセッションのデフォルトのスクリプトタイムアウトを延長できます。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox(capabilities={"alwaysMatch": {"timeouts": {"script": 150000}}})
session.execute_script("""
    let [resolve] = arguments;
    setTimeout(resolve, 35000);
    """)
print("finished successfully")
```

出力:

```plain
finished successfully
```

## 関連情報

- [WebDriver エラー一覧](/ja/docs/Web/WebDriver/Reference/Errors)
- 関連コマンドと型:
  - [JavaScript エラー](/ja/docs/Web/WebDriver/Reference/Errors/JavaScriptError)
  - [Execute Script](/ja/docs/Web/WebDriver/Reference/Commands/ExecuteScript)
  - [Execute Async Script](/ja/docs/Web/WebDriver/Reference/Commands/ExecuteAsyncScript)
