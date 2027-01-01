---
title: developer
slug: Mozilla/Add-ons/WebExtensions/manifest.json/developer
l10n:
  sourceCommit: 09109b6f9444d22215ba330ec1e64e73980b2a6c
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Object</code></td>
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
"developer": {
  "name": "Walt Whitman",
  "url": "https://en.wikipedia.org/wiki/Walt_Whitman"
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

拡張機能の開発者の名前と、そのホームページ URL で、ブラウザーのユーザーインターフェイスに表示するためのものです。

このオブジェクトと、そのプロパティの 2 つとも省略可能です。"name" プロパティと "url" プロパティは、存在する場合、それぞれ [author](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/author) キーと [homepage_url](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/homepage_url) キーを上書きします。このオブジェクトでは、単一の開発者名と URL のみ指定できます。

これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"developer": {
  "name": "Walt Whitman",
  "url": "https://en.wikipedia.org/wiki/Walt_Whitman"
}
```

## ブラウザーの互換性

{{Compat}}
