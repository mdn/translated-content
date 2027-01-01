---
title: version
slug: Mozilla/Add-ons/WebExtensions/manifest.json/version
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
      <td>はい</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td><pre class="brush: json">"version": "0.1"</pre></td>
    </tr>
  </tbody>
</table>

拡張機能の**バージョン文字列**です。

## バージョン形式

バージョン文字列は、ピリオドで区切られた 1～4 個の数で構成されます。例えば、`1.2.3.4`です。ゼロ以外の数の先頭にはゼロを含められません。例えば、`2.01` は許可されません。一方、`0.2`、`2.0.1`、`2.10` は許可されています。

拡張機能ストアやブラウザーは、バージョン文字列がこの形式に準拠しているかを強制したり警告したりする場合があります。また、使用できる数の範囲にも制限を設ける場合があります。例えば、次のとおりです。

- [addons.mozilla.org](https://addons.mozilla.org/) (AMO) は、最大 9 桁の数を使用したバージョン文字列を許可し、正規表現 `^(0|[1-9][0-9]{0,8})([.](0|[1-9][0-9]{0,8})){0,3}$` に準拠する必要があります。また、Firefox 108 以降では、拡張機能のバージョン番号がこの形式に一致しない場合に警告が表示されます。
- Chrome ウェブストアでは、[0 ～ 65535 の数](https://developer.chrome.com/docs/extensions/reference/manifest/version)を必要とし、すべてゼロで構成された拡張機能の文字列は許可されません。例えば、0.0 や 0.0.0.0 は許可されません。

ブラウザー上では有効なバージョン番号を持っているように見えても、ストア要件に準拠しない拡張機能を作成できる場合があります。大きな数の要素を使用するクロスブラウザー拡張機能を開発する場合は、特に注意してください。

一部のブラウザーやウェブストアでは、[version_name](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version_name) キーを認識する場合があります。このキーを使用すると、バージョン番号の代わりに表示できる説明的なバージョン文字列を指定できます。例えば、`1.0 beta`です。

### バージョンの比較

2 つの拡張機能バージョンのうちどちらが新しいかを判断するには、バージョン文字列の数を左から右へ比較します。不足しているバージョン文字列の要素は `0` と同等です。例えば、1.0 は 1.0.0.0 と同等です。もう一方のバージョン文字列の対応する数より大きい数が最初に現れたバージョン文字列が新しいバージョンです。例えば、1.10 は 1.9 より新しいバージョンです。

## 過去のバージョン形式

過去に対応していたバージョン文字列の詳細については、[過去のバージョン形式](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version/format)を参照してください。

## コードからバージョン番号にアクセスする

JavaScript コードで拡張機能のバージョンを取得するには、次のようにします。

```js
console.log(browser.runtime.getManifest().version);
```

マニフェストに次の記述がある場合、

```json
"version": "0.1"
```

コンソールログには次のように表示されます。

```plain
"0.1"
```

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{WebExtAPIRef("runtime.getVersion()")}} メソッド
- [`version_name`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/version_name) マニフェストキー
