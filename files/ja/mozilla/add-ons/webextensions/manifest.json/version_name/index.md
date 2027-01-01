---
title: version_name
slug: Mozilla/Add-ons/WebExtensions/manifest.json/version_name
l10n:
  sourceCommit: 9a1a8665d37c3b75f9d9a545c4c2407296615a41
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
      <td><pre class="brush: json">"version_name": "0.1 beta"</pre></td>
    </tr>
  </tbody>
</table>

更新目的で使用される [`version`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version) キーに加えて、`version_name` に説明的なバージョン文字列を設定できます。存在する場合は、表示されるバージョン値として使用されます。

`version_name` が存在しない場合は、表示用として `version` プロパティが使用されます。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`version`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version) マニフェストキー
