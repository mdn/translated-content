---
title: browser_action
slug: Mozilla/Add-ons/WebExtensions/manifest.json/browser_action
l10n:
  sourceCommit: f99d00a1c3697e26a679925954e26564e7e79b98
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
      <td>2</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"browser_action": {
  "default_icon": {
    "16": "button/geo-16.png",
    "32": "button/geo-32.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html",
  "theme_icons": [{
    "light": "icons/geo-16-light.png",
    "dark": "icons/geo-16.png",
    "size": 16
  }, {
    "light": "icons/geo-32-light.png",
    "dark": "icons/geo-32.png",
    "size": 32
  }]
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

ブラウザーアクションは、ブラウザーのツールバーに拡張機能が追加するボタンです。ボタンにはアイコンがあり、HTML、CSS、JavaScript を使用して指定したコンテンツを表示するポップアップをオプションで設定することができます。

このキーは、マニフェスト V3 拡張機能では [`action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/action) に置き換えられました。

拡張機能にブラウザーのツールバーのボタンを含めるには、このキーを指定しなければなりません。指定すると、{{WebExtAPIRef("browserAction")}} API を使用してプログラムからボタンを操作することができます。

ポップアップを指定した場合、ユーザーがボタンをクリックするとポップアップが開き、ポップアップで実行される JavaScript がユーザーとの対話を処理できます。ポップアップを指定しない場合、ユーザーがボタンをクリックすると、拡張機能の[バックグラウンドスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#background_scripts)にクリックイベントが送られます。

## 構文

`browser_action` キーはオブジェクトで、次に示す任意のプロパティを持つことができます。すべて省略可能です。

- [`browser_style`](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles) {{optional_inline}} {{deprecated_inline}}
  - : `Boolean`。省略可能で、デフォルトは `false`。

    > [!WARNING]
    > `browser_style` を true に設定しないでください。Firefox 118 以降、マニフェスト V3 では対応していません。[`browser_style` のマニフェスト V3 移行](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles#manifest_v3_migration)を参照してください。

    Firefox では、スタイルシートを `chrome://browser/content/extension.css` または macOS の `chrome://browser/content/extension-mac.css` で確認できます。寸法を設定する場合、このスタイルシートが `box-sizing: border-box` を設定することに注意してください ([box-sizing](/ja/docs/Web/CSS/Reference/Properties/box-sizing) を参照)。

    [ブラウザースタイル](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles)では、ポップアップ内の要素に特定のスタイルを適用するためのクラスについて説明しています。[latest-download](https://github.com/mdn/webextensions-examples/tree/main/latest-download) のサンプル拡張機能は、ポップアップで `browser_style` を使用しています。

    > [!NOTE]
    > `browser_style` を `true` に設定すると、拡張機能のポップアップやサイドバーコンテンツ内のテキストをユーザーが選択できなくなります。これは通常の動作です。ブラウザーの UI 部分を選択することはできません。ただし、次の 2 通りの方法でこの制限を回避し、テキストを選択できるようにできます。
    >
    > 1. `browser_style` を `false` に設定します。
    > 2. サイドバーまたはポップアップの HTML の body 要素に CSS を適用し、`-moz-user-select` を `all` または `text` に設定してテキスト選択を許可します。

- `default_area` {{optional_inline}}
  - : `String`。ボタンを最初に配置するブラウザー内の部分を定義します。この文字列は、次の 4 つの値のいずれかを取ることができます。
    - `"navbar"`: ボタンをアドレスバーと並んで、ブラウザーのメインツールバーに配置します。
    - `"menupanel"`: ボタンをポップアップパネルに配置します。
    - `"tabstrip"`: ボタンをブラウザータブを含むツールバーに配置します。
    - `"personaltoolbar"`: ボタンをブックマークツールバーに配置します。

    このプロパティは Firefox でのみ対応しています。省略可能で、デフォルトは `"menupanel"` です。Firefox は拡張機能の `default_area` 設定を記憶するため、拡張機能をアンインストールして再インストールしても設定が保持されます。ブラウザーに新しい値を認識させるには、拡張機能の ID を変更しなければなりません。拡張機能はインストール後にボタンの位置を変更できませんが、ユーザーはブラウザーに組み込まれた UI のカスタマイズ機能を使用してボタンを移動できます。

- `default_icon` {{optional_inline}}
  - : `Object` または `String`。ブラウザーアクションのアイコンを 1 個以上指定します。デフォルトでは、アイコンはブラウザーのツールバーに表示されます。アイコンは、manifest.json ファイル自体からの相対 URL として指定します。

    次のように文字列を指定して、アイコンファイルを 1 個指定できます。

    ```json
    "default_icon": "path/to/geo.svg"
    ```

    さまざまなサイズのアイコンを複数指定するには、オブジェクトを指定します。各プロパティの名前はアイコンの高さ (ピクセル数) で、整数に変換できる必要があります。値は URL です。例:

    ```json
    "default_icon": {
      "16": "path/to/geo-16.png",
      "32": "path/to/geo-32.png"
    }
    ```

    同じサイズのアイコンを複数指定することはできません。詳しくは[アイコンサイズの選択](#アイコンサイズを選ぶ)を参照してください。

- `default_popup` {{optional_inline}}
  - : `String`。ポップアップの仕様を含む HTML ファイルへのパスです。

    HTML ファイルには、通常のウェブページと同様に、`<link>` 要素や `<script>` 要素を使用して CSS ファイルや JavaScript ファイルを含めることができます。ただし、`<script>` 要素には、ファイルを読み込むための `src` 属性を指定しなければなりません。埋め込みコードを持つ `<script>` は使用しないでください。混乱を招くコンテンツセキュリティポリシーエラーが発生します。

    通常のウェブページとは異なり、ポップアップで実行される JavaScript は、すべての [WebExtension API](/ja/docs/Mozilla/Add-ons/WebExtensions/API) にアクセスできます。ただし、拡張機能に適切な[権限](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions)がある場合に限ります。これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json)です。

- `default_title` {{optional_inline}}
  - : `String`。ボタンのツールチップで、ユーザーがマウスカーソルをボタンの上に移動したときに表示されます。ボタンをブラウザーのメニューパネルに追加した場合は、アプリアイコンの下にも表示されます。これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json)です。

- `theme_icons` {{optional_inline}}
  - : `Array`。Firefox がテーマで使用されている文字がダークかライトかを検出した場合に、それぞれ異なるアイコンを指定できます。指定すると、少なくとも 1 個の `ThemeIcons` オブジェクトを含む配列になります。`ThemeIcons` オブジェクトには、次の 3 個の必須プロパティがあります。
    - `"dark"`
      - : アイコンを指す URL です。このアイコンは、ダークテキストを使用するテーマ (Firefox Light テーマなど) が有効な場合、および `default_icon` が指定されていない場合のデフォルトテーマで表示されます。
    - `"light"`
      - : アイコンを指す URL です。このアイコンは、ライトテキストを使用するテーマ (Firefox Dark テーマなど) が有効な場合に表示されます。
    - `"size"`
      - : 2 個のアイコンのサイズ (ピクセル数) です。

    アイコンは manifest.json ファイルからの相対 URL として指定します。16x16 のアイコンと、32x32 (Retina ディスプレイ用) のアイコンを指定してください。

    > [!NOTE]
    > また、`default_icon` に SVG アイコンを指定し、`prefers-color-scheme` に対するメディアクエリーを使用して、ライトテーマとダークテーマでアイコンを更新することもできます。例:
    >
    > ```css
    > #outside {
    >   fill: black;
    > }
    > #inside {
    >   fill: red;
    > }
    > @media (prefers-color-scheme: dark) {
    >   #outside {
    >     fill: white;
    >   }
    >   #inside {
    >     fill: black;
    >   }
    > }
    > ```
    >
    > 詳しくは、[themed-icons](https://github.com/mdn/webextensions-examples/tree/main/themed-icons) の例を参照してください。

## アイコンサイズを選ぶ

ブラウザーアクションのアイコンは、状況によって異なるサイズで表示される必要があります。

- アイコンはブラウザーのツールバーに表示されます。Firefox の古いバージョンでは、アイコンをブラウザーのメニューパネル (ユーザーが「ハンバーガー」アイコンをクリックすると開くパネル) に配置するオプションがありました。そのバージョンの Firefox では、メニューパネルのアイコンはツールバーのアイコンより大きく表示されました。
- Retina スクリーンなどの高密度ディスプレイでは、アイコンを 2 倍の大きさにする必要があります。

特定の状況でブラウザーが適切なサイズのアイコンを見つけられない場合は、最も近いアイコンを選択して拡大または縮小します。拡大または縮小するとアイコンがぼやけることがあるため、アイコンサイズは慎重に選択してください。

主な方法は 2 つあります。単一のアイコンを SVG ファイルとして指定すると、正しく拡大縮小されます。

```json
"default_icon": "path/to/geo.svg"
```

または、さまざまなサイズのアイコンを複数指定することもできます。その場合、ブラウザーが最も適切なアイコンを選択します。

Firefox では、次のとおりです。

- ツールバーのアイコンのデフォルトの高さと幅は、16 × [`window.devicePixelRatio`](/ja/docs/Web/API/Window/devicePixelRatio)です。
- メニューパネルのアイコンのデフォルトの高さと幅は、32 × [`window.devicePixelRatio`](/ja/docs/Web/API/Window/devicePixelRatio)です。

したがって、通常のディスプレイと Retina ディスプレイの両方で正確に一致するアイコンを指定するには、次のように 3 個のアイコンファイルを指定します。

```json
"default_icon": {
  "16": "path/to/geo-16.png",
  "32": "path/to/geo-32.png",
  "64": "path/to/geo-64.png"
}
```

Firefox が要求されたサイズに完全一致するアイコンを見つけられない場合は、指定されたアイコンのうち理想サイズより大きい最小のアイコンを選択します。すべてのアイコンが理想サイズより小さい場合は、指定された最大のアイコンを選択します。

## 例

```json
"browser_action": {
  "default_icon": {
    "16": "button/geo-16.png",
    "32": "button/geo-32.png"
  }
}
```

アイコンだけを 2 つの異なるサイズで指定したブラウザーアクションです。ユーザーがアイコンをクリックすると、拡張機能のバックグラウンドスクリプトで次のようなコードを使用してクリックイベントを受け取ることができます。

```js
browser.browserAction.onClicked.addListener(handleClick);
```

```json
"browser_action": {
  "default_icon": {
    "16": "button/geo-16.png",
    "32": "button/geo-32.png"
  },
  "default_title": "Whereami?",
  "default_popup": "popup/geo.html"
}
```

アイコン、タイトル、ポップアップを持つブラウザーアクションです。ユーザーがボタンをクリックするとポップアップが表示されます。

ブラウザーアクションを使用するシンプルかつ完全な拡張機能については、[チュートリアル](/ja/docs/Mozilla/Add-ons/WebExtensions/Your_second_WebExtension)を参照してください。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`page_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/page_action)
- [`sidebar_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action)
- [ブラウザーのスタイル](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles)
