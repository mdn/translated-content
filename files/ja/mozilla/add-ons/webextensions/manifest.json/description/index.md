---
title: description
slug: Mozilla/Add-ons/WebExtensions/manifest.json/description
l10n:
  sourceCommit: 09109b6f9444d22215ba330ec1e64e73980b2a6c
---

<table class="fullwidth-table">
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
"description": "Replaces pictures with pictures of cats."</pre
        >
      </td>
    </tr>
  </tbody>
</table>

ブラウザーのユーザーインターフェイスに表示するための、拡張機能の簡単な説明です。Chromium 系ブラウザーでは、この値は最大 132 文字です。他のブラウザーでは制限が異なる場合があります。

これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"description": "Replaces pictures with pictures of cats."
```

## ブラウザーの互換性

{{Compat}}
