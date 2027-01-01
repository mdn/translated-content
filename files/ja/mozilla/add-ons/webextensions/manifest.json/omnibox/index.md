---
title: omnibox
slug: Mozilla/Add-ons/WebExtensions/manifest.json/omnibox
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
"omnibox": {
  "keyword": "mdn"
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

`omnibox` キーを使用して、拡張機能用の omnibox キーワードを定義します。

ユーザーがブラウザーのアドレスバーにこのキーワードを入力し、続けてスペースを入力すると、それ以降の文字は [`omnibox`](/ja/docs/Mozilla/Add-ons/WebExtensions/API/omnibox) API を使用して拡張機能に送られます。拡張機能は、そのサジェストを使用してアドレスバーのドロップダウンに表示される候補リストを生成できます。

2 つ以上の拡張機能が同じキーワードを定義している場合、最後にインストールされた拡張機能がキーワードを管理します。同じキーワードを定義した以前にインストールされた拡張機能は、`omnibox` API を使用できなくなります。

## 例

```json
"omnibox": {
  "keyword": "mdn"
}
```

## ブラウザーの互換性

{{Compat}}
