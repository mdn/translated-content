---
title: author
slug: Mozilla/Add-ons/WebExtensions/manifest.json/author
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
      <th scope="row">マニフェストバージョン</th>
      <td>2 以上</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td><pre class="brush: json">"author": "Walt Whitman"</pre></td>
    </tr>
  </tbody>
</table>

拡張機能の制作者です。ブラウザーのユーザーインターフェイスに表示するためのものです。値に指定する文字列は[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

Firefox では、このキーで拡張機能を開発した人または組織の名前を表すことを想定しています。[developer](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/developer) キーも `name` プロパティを持つオブジェクトとして指定された場合、`name` の値が `author` キーを上書きします。

Firefox では、制作者を示すために `developer` キーを使用することが推奨されています。

2025 年 5 月時点では、Chrome および Chrome ウェブストアはこのキーを使用していません。

## 例

```json
"author": "Walt Whitman"
```

## ブラウザーの互換性

{{Compat}}
