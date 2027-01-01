---
title: homepage_url
slug: Mozilla/Add-ons/WebExtensions/manifest.json/homepage_url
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
        <pre class="brush: json">
"homepage_url": "https://example.org/my-addon"</pre
        >
      </td>
    </tr>
  </tbody>
</table>

拡張機能のホームページの URL です。

[developer](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/developer) キーに "url" プロパティと "homepage_url" が定義されている場合、Firefox は "developer.url" を使用し、Opera は "homepage_url" を使用します。
Chrome と Safari は "developer" キーに対応していません。

これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"homepage_url": "https://github.com/mdn/webextensions-examples/tree/main/beastify"
```

## ブラウザーの互換性

{{Compat}}
