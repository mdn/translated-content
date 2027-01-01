---
title: devtools_page
slug: Mozilla/Add-ons/WebExtensions/manifest.json/devtools_page
l10n:
  sourceCommit: 09109b6f9444d22215ba330ec1e64e73980b2a6c
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>String</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>いいえ</td>
    </tr>
    <tr>
      <th scope="row">マニフェストのバージョン</th>
      <td>2 またはそれ以降</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">"devtools_page": "devtools/my-page.html"</pre>
      </td>
    </tr>
  </tbody>
</table>

このキーを使用すると、拡張機能はブラウザー内蔵の開発者ツールを拡張できます。

このキーは HTML ファイルの URL として定義されます。HTML ファイルは拡張機能に含める必要があり、URL は拡張機能のルートからの相対パスで指定します。

このマニフェストキーを使用すると、[開いているタブのデータへのアクセスを開発者ツールで拡張することに関するインストール時の権限警告](https://support.mozilla.org/en-US/kb/permission-request-messages-firefox-extensions#w_extend-developer-tools-to-access-your-data-in-open-tabs)が表示されます。インストール時の権限警告を避けるには、[`optional_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions) マニフェストキーで `"devtools"` 権限を列挙し、この機能をオプションにします。

詳しくは[開発者ツールの拡張](/ja/docs/Mozilla/Add-ons/WebExtensions/Extending_the_developer_tools)をご覧ください。

## 例

```json
"devtools_page": "devtools/my-page.html"
```

## ブラウザーの互換性

{{Compat}}
