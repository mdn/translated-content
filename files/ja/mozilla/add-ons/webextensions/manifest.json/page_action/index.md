---
title: page_action
slug: Mozilla/Add-ons/WebExtensions/manifest.json/page_action
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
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
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html"
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

ページアクションは、拡張機能がブラウザーの URL バー内に追加するアイコンです。

拡張機能には、関連付けられたポップアップをオプションで指定でき、HTML、CSS、JavaScript を使用してポップアップの内容を指定します。

このキーを指定して、拡張機能にページアクションを含める必要があります。指定すると、{{WebExtAPIRef("pageAction")}} API を使用してプログラムからボタンを操作できます。

ポップアップを指定すると、ユーザーがアイコンをクリックしたときにポップアップが開き、ポップアップ内で動作する JavaScript がユーザーとの対話を処理します。ポップアップを指定しない場合、ユーザーがアイコンをクリックすると、拡張機能の[バックグラウンドスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#バックグラウンドスクリプト)にクリックイベントが配信されます。

ページアクションはブラウザーアクションと似ていますが、ブラウザー全体ではなく特定のウェブページに関連付けられる点が異なります。特定のページだけに関連するアクションにはページアクションを使用し、関連するページだけに表示してください。すべてのページまたはブラウザー自体に関連するアクションにはブラウザーアクションを使用してください。

ブラウザーアクションはデフォルトで表示されますが、ページアクションはデフォルトで非表示になります。タブの `id` を渡して {{WebExtAPIRef("pageAction.show()")}} を呼び出すと、特定のタブに表示できます。また、`show_matches` プロパティを使用してこのデフォルトの動作を変更できます。

## 構文

`page_action` キーはオブジェクトで、三つのプロパティを任意に設定できます。すべて省略可能です。

- [`browser_style`](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles) {{optional_inline}} {{deprecated_inline}}
  - : `Boolean`。デフォルトは `false`。

    > [!WARNING]
    > `browser_style` を `true` に設定しないでください。Firefox 118 以降、マニフェスト V3 では対応していません。[`browser_style` のマニフェスト V3 移行](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles#manifest_v3_migration)を参照してください。

    Firefox では、スタイルシートは `chrome://browser/content/extension.css` または macOS の `chrome://browser/content/extension-mac.css` にあります。[latest-download](https://github.com/mdn/webextensions-examples/tree/main/latest-download) サンプル拡張機能は、ポップアップで `browser_style` を使用しています。

- `default_icon` {{optional_inline}}
  - : `Object` または `String`。アクションのアイコンを指定します。

    2 つのアイコン（19 × 19 ピクセルと 38 × 38 ピクセル）を指定し、`"19"` と `"38"` という名前のプロパティを持つオブジェクトで指定することを推奨します。例を示します。

    ```json
    "default_icon": {
      "19": "geo-19.png",
      "38": "geo-38.png"
    }
    ```

    これを指定すると、ブラウザーは画面のピクセル密度に適したアイコンサイズを選択します。

    文字列を指定することもできます。

    ```json
    "default_icon": "geo.png"
    ```

    文字列を指定すると、アイコンはツールバーに合うよう拡大縮小され、ぼやけて表示される場合があります。

    SVG アイコンを使用できます。また、`prefers-color-scheme` のメディアクエリーを使用して、アイコンをライトテーマとダークテーマに適応させることもできます。例を示します。

    ```css
    #outside {
      fill: black;
    }
    #inside {
      fill: red;
    }
    @media (prefers-color-scheme: dark) {
      #outside {
        fill: white;
      }
      #inside {
        fill: black;
      }
    }
    ```

    詳しくは [themed-icons](https://github.com/mdn/webextensions-examples/tree/main/themed-icons) の例を参照してください。

    > [!NOTE]
    > 暗い UI テーマでは、SVG アイコンに暗黙的な CSS フィルターが適用されます。このフィルターは Firefox デスクトップ 152 以降で無効化されます ([Firefox bug 2016509](https://bugzil.la/2016509))。`extensions.webextensions.pageActionIconDarkModeFilter.enabled` という論理型の `about:config` 設定を作成し、`false` に設定すると、CSS フィルターを無効にして SVG アイコンをテストできます。このフィルターは Firefox デスクトップ Nightly 149 以降でデフォルトで無効化されています。

- `default_popup` {{optional_inline}}
  - : `String`。ポップアップの仕様を含む HTML ファイルへのパス。HTML ファイルには、通常のウェブページと同様に、`<link>` 要素と `<script>` 要素を使用して CSS ファイルや JavaScript ファイルを含めることができます。

    ただし、埋め込みコードを持つ `<script>` は使用しないでください。コンテンツセキュリティポリシーエラーが発生します。代わりに、`<script>` には `src` 属性を使用して別のスクリプトファイルを読み込ませる必要があります。

    通常のウェブページとは異なり、ポップアップ内で実行される JavaScript は、拡張機能に適切な[権限](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions)がある場合に、すべての [WebExtension API](/ja/docs/Mozilla/Add-ons/WebExtensions/API) にアクセスできます。これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json)です。

- `default_title` {{optional_inline}}
  - : `String`。アイコンのツールチップで、ユーザーがマウスカーソルをアイコン上に移動したときに表示されます。これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json)です。

- `hide_matches` {{optional_inline}}
  - : 文字列の配列。URL が指定された[マッチパターン](/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns)のいずれかに一致するページでは、デフォルトでページアクションを非表示にします。ただし、`<all_urls>` は除きます。

    ページアクションは、`show_matches` が指定されていない限り常にデフォルトで非表示になります。そのため、このプロパティを含める意味があるのは `show_matches` も指定されている場合だけです。また、このプロパティは `show_matches` のパターンを上書きします。

    例えば、次の値を考えてみてください。

    ```json
    "page_action": {
      "show_matches": ["https://*.mozilla.org/*"],
      "hide_matches": ["https://developer.mozilla.org/*"]
    }
    ```

    これは、`"mozilla.org"` ドメイン配下のすべての HTTPS URL ではデフォルトでページアクションを表示しますが、`"developer.mozilla.org"` 配下のページでは表示しません。

- `show_matches` {{optional_inline}}
  - : 文字列の配列。URL が指定されたマッチパターンのいずれかに一致するページでは、デフォルトでページアクションを表示します。`hide_matches`も参照してください。

- `pinned` {{optional_inline}} {{deprecated_inline}}
  - : `Boolean`。省略可能。デフォルトは `true`。ユーザーが拡張機能をインストールしたときに、ページアクションをデフォルトでロケーションバーに表示するかどうかを制御します。このプロパティは Firefox 89 以降対応していません。

## 例

```json
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  }
}
```

アイコンだけを指定したページアクションです。アイコンには 2 種類のサイズを指定しています。ユーザーがアイコンをクリックすると、拡張機能のバックグラウンドスクリプトは次のコードでクリックイベントを受け取ることができます。

```js
browser.pageAction.onClicked.addListener(handleClick);
```

```json
"page_action": {
  "default_icon": {
    "19": "button/geo-19.png",
    "38": "button/geo-38.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html"
}
```

アイコン、タイトル、ポップアップを持つページアクションです。ユーザーがアイコンをクリックすると、ポップアップが表示されます。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`browser_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action)
- [`sidebar_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action)
- [ブラウザースタイル](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles)
