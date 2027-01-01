---
title: chrome_url_overrides
slug: Mozilla/Add-ons/WebExtensions/manifest.json/chrome_url_overrides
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
      <th scope="row">マニフェストバージョン</th>
      <td>2 以上</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
  "chrome_url_overrides" : {
    "newtab": "my-new-tab.html"
  }</pre
        >
      </td>
    </tr>
  </tbody>
</table>

ブラウザー自身が通常提供するさまざまな特別なページに読み込まれる文書を、独自のものに置き換えるには、`chrome_url_overrides` キーを使用します。

## 構文

`chrome_url_overrides` キーはオブジェクトで、次のプロパティを持つことがあります。

<table class="fullwidth-table standard-table">
  <thead>
    <tr>
      <th scope="col">名前</th>
      <th scope="col">型</th>
      <th scope="col">説明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>bookmarks</code></td>
      <td><code>String</code></td>
      <td>
        <p>ブックマークを表示するページの置き換えを提供します。</p>
      </td>
    </tr>
    <tr>
      <td><code>history</code></td>
      <td><code>String</code></td>
      <td>
        <p>
          閲覧履歴を表示するページの置き換えを提供します。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>newtab</code></td>
      <td><code>String</code></td>
      <td>
        <p>
          「新しいタブ」ページに表示される文書の置き換えを提供します。これは、ユーザーが新しいタブを開いたものの、まだ文書を読み込んでいない場合、例えば <kbd>Ctrl</kbd>/<kbd>Command</kbd>+<kbd>T</kbd> キーボードショートカットを使用した場合に表示されるページです。
        </p>
        <p>
          置き換えは HTML ファイルへの URL として指定します。ファイルは拡張機能に同梱する必要があります。リモート URL は指定できません。拡張機能のルートフォルダーからの相対パスとして、例えば `"path/to/newtab.html"` と指定できます。
        </p>
        <p>
          文書は通常のウェブページと同様に CSS と JavaScript を読み込むことができます。ページ内で実行される JavaScript は、拡張機能のバックグラウンドスクリプトと同じ特権のある <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/API">`browser.*` API</a> にアクセスできます。
        </p>
        <p>
          ページには、<a href="/ja/docs/Web/HTML/Reference/Elements/title">`&lt;title>`</a> を含めることを強く推奨します。含めない場合、タブのタイトルは `moz-extension://...` の URL になります。
        </p>
        <p>
          一般的なユースケースとして、ユーザーが独自の新しいタブページを定義できるようにできます。そのためには、ユーザーが定義したページへ移動する独自の新しいタブページを提供します。
        </p>
        <p>
          複数の拡張機能が独自の新しいタブページを定義している場合、最後にインストールまたは有効化された拡張機能の値が使用されます。
        </p>
        <p>
          ブラウザーのホームページを上書きする場合は、代わりに
          <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_settings_overrides">chrome_settings_overrides</a>
          を使用してください。
        </p>
      </td>
    </tr>
  </tbody>
</table>

すべてのプロパティは[ローカライズ可能](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

## 例

```json
"chrome_url_overrides" : {
  "newtab": "my-new-tab.html"
}
```

## ブラウザーの互換性

{{Compat}}
