---
title: sidebar_action
slug: Mozilla/Add-ons/WebExtensions/manifest.json/sidebar_action
l10n:
  sourceCommit: ba3c8980510073ee92674aa71cb2c8c5b71294ab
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
"sidebar_action": {
  "default_icon": {
    "16": "button/geo-16.png",
    "32": "button/geo-32.png"
  },
  "default_title": "My sidebar",
  "default_panel": "sidebar/sidebar.html",
  "open_at_install":true
}</pre
        >
      </td>
    </tr>
    <tr>
      <th scope="row"> </th>
      <td></td>
    </tr>
  </tbody>
</table>

[サイドバー](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Sidebars)は、ブラウザーウィンドウの左側、ウェブページの横に表示されるペインです。ブラウザーは、現在利用できるサイドバーをユーザーに表示し、表示するサイドバーを選択できる UI を提供します。

sidebar_action キーを使用すると、サイドバーのデフォルトのプロパティを定義できます。これらのプロパティは {{WebExtAPIRef("sidebarAction")}} API を使用して実行時に変更できます。

## 構文

`sidebar_action` キーは、以下に示すプロパティを任意に設定できるオブジェクトです。必須のプロパティは `default_panel` だけです。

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
      <td>
        <code>
          <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles">
            browser_style
          </a>
        </code>
        <br />{{optional_inline}}
        <br />マニフェスト V3 では {{deprecated_inline}}
      </td>
      <td><code>Boolean</code></td>
      <td>
        <p>省略可能。デフォルトは次のとおりです。</p>
        <ul>
          <li>マニフェスト V2、および Firefox 115 より前のマニフェスト V3では <code>true</code></li>
          <li>Firefox 115 以降のマニフェスト V3では <code>false</code></li>
        </ul>
        <div class="notecard warning">
          <p>
            <code>browser_style</code> を <code>true</code> に設定しないでください。Firefox 118 以降、マニフェスト V3 では対応していません。<a href="/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles#manifest_v3_migration"><code>browser_style</code> のマニフェスト V3 移行</a>を参照してください。
          </p>
        </div>
        <p>
          Firefox では、スタイルシートは <code>chrome://browser/content/extension.css</code> または macOS の <code>chrome://browser/content/extension-mac.css</code> にあります。寸法を設定する場合、このスタイルシートが <code>box-sizing: border-box</code> を設定することに注意してください（<a href="/ja/docs/Web/CSS/Reference/Properties/box-sizing">box-sizing</a>を参照）。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>default_icon</code>
      <br />{{optional_inline}}</td>
      <td><code>Object</code> または <code>String</code></td>
      <td>
        <p>
          サイドバーのアイコンを指定します。アイコンはブラウザーの UI に表示され、サイドバーを開閉するために使用できます。
        </p>
        <p>
          アイコンは、manifest.json ファイル自体からの相対 URL として指定します。
        </p>
        <p>文字列を指定して単一のアイコンファイルを指定できます。</p>
        <pre class="brush: json">"default_icon": "path/to/geo.svg"</pre>
        <p>
          異なるサイズの複数のアイコンを指定するには、オブジェクトを指定します。
          各プロパティの名前はアイコンの高さ（ピクセル単位）で、整数に変換できる必要があります。値は URL です。例を示します。
        </p>
        <pre class="brush: json">
    "default_icon": {
      "16": "path/to/geo-16.png",
      "32": "path/to/geo-32.png"
    }</pre
        >
        <p>
          詳しくは<a
            href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action#アイコンサイズの選択"
            >アイコンサイズの選択</a
          >を参照してください。
        </p>
        <p>
          このプロパティは省略可能です。省略した場合、サイドバーにはアイコンが付きません。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>default_panel</code></td>
      <td><code>String</code></td>
      <td>
        <p>サイドバーのコンテンツを指定する HTML ファイルのパス。</p>
        <p>
          HTML ファイルには、普通のウェブページと同様に CSS と JavaScript ファイルを
          <code
            ><a href="/ja/docs/Web/HTML/Reference/Elements/link">&#x3C;link></a></code
          >
          と
          <code
            ><a href="/ja/docs/Web/HTML/Reference/Elements/script"
              >&#x3C;script></a
            ></code
          >
          要素を使って入れることができます。
        </p>
        <p>
          通常のウェブページとは異なり、パネル内で実行される JavaScript は、すべての
          <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/API"
            >WebExtension API</a
          > にアクセスするためには、
          拡張機能に適切な<a
            href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions"
            >権限</a
          >を持っている必要があります。
        </p>
        <p>このプロパティは必須です。</p>
        <p>
          これは<a
            href="/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json"
            >ローカライズ可能なプロパティです。</a
          >
        </p>
      </td>
    </tr>
    <tr>
      <td><code>default_title</code>
      <br />{{optional_inline}}</td>
      <td><code>String</code></td>
      <td>
        <p>
          サイドバーのタイトルです。ブラウザーの UI でサイドバーを一覧表示したり開いたりするために使用され、サイドバーを開いたときに上部に表示されます。
        </p>
        <p>
          このプロパティは省略可能です。省略した場合、サイドバーのタイトルは拡張機能の
          <code
            ><a
              href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/name"
              >name</a
            ></code
          >になります。
        </p>
        <p>
          これは<a
            href="/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json"
            >ローカライズ可能なプロパティ</a
          >です。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>open_at_install</code>
      <br />{{optional_inline}}</td>
      <td><code>Boolean</code></td>
      <td>
        省略可能。デフォルトは <code>true</code>です。インストール時にサイドバーを開くかどうかを指定します。デフォルトの動作では、インストール完了時にサイドバーが開きます。
      </td>
    </tr>
  </tbody>
</table>

## 例

```json
"sidebar_action": {
  "default_icon": "sidebar.svg",
  "default_title": "My sidebar!",
  "default_panel": "sidebar.html"
}
```

サイドバーを使用する拡張機能の簡単な例については、[annotate-page](https://github.com/mdn/webextensions-examples/tree/main/annotate-page)を参照してください。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`browser_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/browser_action)
- [`page_action`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/page_action)
- [ブラウザースタイル](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Browser_styles)
