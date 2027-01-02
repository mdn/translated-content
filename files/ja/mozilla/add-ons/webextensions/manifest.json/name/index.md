---
title: name
slug: Mozilla/Add-ons/WebExtensions/manifest.json/name
l10n:
  sourceCommit: 276ba1b693cea46ed322a954ee9c58a2e880ece5
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>String</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>はい</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td><pre class="brush: json">"name": "My Extension"</pre></td>
    </tr>
  </tbody>
</table>

拡張機能の名前です。これはブラウザーのユーザーインターフェイスや addons.mozilla.org のようなサイトで拡張機能を識別するために使用されます。

名前が UI に表示されるよう長すぎないようにするのは良い習慣です。さらに、公開された拡張機能の名前の長さは制限される場合があります。例えば、2024 年 2 月時点では、次の制限があります。

- addons.mozilla.org では最大 45 文字です。
- Chrome ウェブストアでは最大 75 文字です。
- Microsoft Edge Add-ons ストアでは最大 45 文字です。

これらの制限は、自己ホストされる拡張機能やストア以外で配布される拡張機能には適用されません。

これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"name": "My Extension"
```

## ブラウザーの互換性

{{Compat}}
