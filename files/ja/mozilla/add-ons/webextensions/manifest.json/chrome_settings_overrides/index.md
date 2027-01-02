---
title: chrome_settings_overrides
slug: Mozilla/Add-ons/WebExtensions/manifest.json/chrome_settings_overrides
l10n:
  sourceCommit: a4c63d2855b2f557e7d1ee821dee65011d569a41
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row" style="width: 30%">型</th>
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
      <td><pre class="brush: json">
"chrome_settings_overrides" : {
  "homepage": "https://developer.mozilla.org/"
 },
</pre></td>
    </tr>
  </tbody>
</table>

`chrome_settings_overrides` キーを使用して、ブラウザーのホームページを上書きしたり、新しい検索エンジンを追加したりします。

## 構文

`chrome_settings_overrides` キーはオブジェクトで、次のプロパティを持つことがあります。

- `homepage`
  - : `string`。ブラウザーのホームページとして使用するページを定義します。

    置換先は URL で指定します。URL は次のものを指定できます。
    - 拡張機能にバンドルされたファイルを指定できます。この場合、
      manifest.json ファイルからの相対 URL として指定します。
    - `"https://developer.mozilla.org/"` のようなリモート URL。

    複数の拡張機能がこの値を設定している場合、最後にインストールされた拡張機能の設定が優先されます。

    新しいタブを上書きするには、代わりに [chrome_url_overrides](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_url_overrides) を使用してください。

    これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。

- `search_provider`
  - : `object`。ブラウザーに追加する検索プロバイダーを定義します。

    検索プロバイダーには名前と主要な検索 URL が必要です。
    画像検索など、より専門的な検索に使用する URL を含む代替 URL を指定できます。
    指定する URL には、次のように `{searchTerms}` を使用して検索語を URL に挿入します。
    `https://www.discogs.com/search/?q={searchTerms}`。
    また、検索と一緒に送信する POST 引数を指定できます。

    検索プロバイダーは、ブラウザーに組み込まれたプロバイダーと並んでユーザーに表示されます。
    `is_default` プロパティを含めて `true` に設定すると、新しい検索プロバイダーがデフォルトの選択肢になります。
    `keyword` プロパティを指定すると、検索語の前に検索バーまたはアドレスバーにキーワードを入力して検索プロバイダーを選択できるようになります。

    このオブジェクトには、以下のプロパティがあります。すべての文字列プロパティは[ローカライズ可能](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#manifest.json_を国際化する)です。
    - `name`
      - : `string`。ユーザーに表示される検索エンジンの名前。

    - `search_url`
      - : `string`。検索エンジンが使用する URL。HTTPS URL である必要があります。

    - `is_default` {{optional_inline}}
      - : `boolean`。検索エンジンをデフォルトの選択肢にする場合は `true`。
        Firefox では、これはオプトイン方式であり、拡張機能の最初のインストール時に一度だけユーザーに確認します。
        後から検索エンジンが追加されても、再度確認されることはありません。

    - `alternate_urls` {{optional_inline}}
      - : `string` の `array`。`search_url` の代わりに使用できる代替 URL の配列。

    - `encoding` {{optional_inline}}
      - : `string`。"UTF-8" などの[標準の文字エンコーディング名](https://www.iana.org/assignments/character-sets)として指定する検索語のエンコーディング。

    - `favicon_url` {{optional_inline}}
      - : `string`。検索エンジンのアイコンを指す URL。Manifest V2 では、絶対 HTTP または HTTPS URL である必要があります。
        Manifest V3 では、拡張機能のルートからの相対パスで指定された拡張機能内のアイコンを参照する必要があります。

    - `image_url` {{optional_inline}}
      - : `string`。画像検索に使用する URL。

    - `image_url_post_params` {{optional_inline}}
      - : `string`。`image_url` に送信する POST 引数。

    - `instant_url` {{optional_inline}}
      - : `string`。インスタント検索に使用する URL。

    - `instant_url_post_params` {{optional_inline}}
      - : `string`。`instant_url` に送信する POST 引数。

    - `keyword` {{optional_inline}}
      - : `string`。検索エンジンのアドレスバーキーワード。

    - `prepopulated_id` {{optional_inline}}
      - : `string`。使用する組み込み検索エンジンの ID。

    - `search_url_get_params` {{optional_inline}}
      - : `string`。`search_url` に送信する GET 引数。Firefox でのみ使用できます。ブラウザー間の互換性を最適化するには、代わりに `search_url` を使用してください。

    - `search_url_post_params` {{optional_inline}}
      - : `string`。`search_url` に送信する POST 引数。

    - `suggest_url` {{optional_inline}}
      - : `string`。検索候補に使用する URL。HTTPS URL である必要があります。

    - `suggest_url_get_params` {{optional_inline}}
      - : `string`。`suggest_url` に送信する GET 引数。Firefox でのみ使用できます。ブラウザー間の互換性を最適化するには、代わりに `suggest_url` を使用してください。

    - `suggest_url_post_params` {{optional_inline}}
      - : `string`。`suggest_url` に送信する POST 引数。

## 例

この例は検索プロバイダーの設定方法を示しています。

```json
"chrome_settings_overrides": {
  "search_provider": {
    "name": "Discogs",
    "search_url": "https://www.discogs.com/search/?q={searchTerms}",
    "keyword": "disc",
    "favicon_url": "https://www.discogs.com/favicon.ico"
  }
}
```

## ブラウザーの互換性

{{Compat}}
