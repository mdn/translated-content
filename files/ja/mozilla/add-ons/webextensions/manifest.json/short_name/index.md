---
title: short_name
slug: Mozilla/Add-ons/WebExtensions/manifest.json/short_name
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
      <td><pre class="brush: json">"short_name": "My Extension"</pre></td>
    </tr>
  </tbody>
</table>

拡張機能の短い名前です。指定した場合、[name](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/name) フィールドが長すぎるコンテキストで使用されます。短い名前は 12 文字を超えないことを推奨します。manifest.json に短い名前フィールドが含まれていない場合は、代わりに `name` が使用されることがありますが、切り捨てられる場合があります。

これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"short_name": "My Extension"
```

## ブラウザーの互換性

{{Compat}}
