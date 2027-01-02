---
title: web_accessible_resources
slug: Mozilla/Add-ons/WebExtensions/manifest.json/web_accessible_resources
l10n:
  sourceCommit: dde3b68583059fd7b6a43f844d7960f0eea8e562
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Array</code></td>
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
"web_accessible_resources": [
  "images/my-image.png"
]</pre
        >
      </td>
    </tr>
  </tbody>
</table>

## 解説

拡張機能に、画像、HTML、CSS、JavaScript などのリソースをパッケージし、それらをウェブページや他の拡張機能から利用できるようにしたい場合があります。

> [!NOTE]
> Firefox 105 より前は、拡張機能はデフォルトで他の拡張機能にパッケージされたリソースにアクセスできました。Firefox 105以降では、他の拡張機能からリソースにアクセスできるようにするには、他の拡張機能がこのキーにリソースを含める必要があります。

例えば、[Beastify サンプル拡張機能](https://github.com/mdn/webextensions-examples/tree/main/beastify)では、ウェブページの画像を、ユーザーが選択した動物の画像に置き換えます。動物の画像は拡張機能にパッケージされています。選択した画像を表示するには、拡張機能がその画像の `src` 属性を指定する [`<img>`](/ja/docs/Web/HTML/Reference/Elements/img) 要素を追加します。ウェブページが画像を読み込めるようにするには、ウェブからアクセス可能にする必要があります。

`web_accessible_resources` キーは、この方法でウェブページで利用可能にしたいすべてのパッケージされたリソースをリストします。manifest.json ファイルを基準としたパスを指定します。

コンテンツスクリプトは、ウェブアクセシブルリソースとしてリストする必要がないことに注意してください。

拡張機能が {{WebExtAPIRef("webRequest")}} または {{WebExtAPIRef("declarativeNetRequest")}} API を使用して、公開 URL（例: HTTPS）から拡張機能にパッケージされたページへリダイレクトする場合、拡張機能は `web_accessible_resources` キーにそのページを列挙する必要があります。

### マニフェスト V2 の構文

マニフェスト V2では、ウェブからアクセス可能なリソースをキー配下の配列として追加します。

```json
"web_accessible_resources": [
  "images/my-image.png"
]
```

### マニフェスト V3 の構文

マニフェスト V3では、`web_accessible_resources` キーはオブジェクトの配列です。

```json
{
  // …
  "web_accessible_resources": [
    {
      "resources": ["test1.png", "test2.png"],
      "matches": ["https://web-accessible-resources-1.example.com/*"]
    },
    {
      "resources": ["test3.png", "test4.png"],
      "matches": ["https://web-accessible-resources-2.example.com/*"],
      "use_dynamic_url": true
    }
  ]
  // …
}
```

各オブジェクトには、以下のプロパティから `"resources"` プロパティと、`"matches"` または `"extension_ids"` プロパティのいずれかを含める必要があります。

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
        <code>extension_ids</code>
      </td>
      <td><code>String</code> の配列 (<code>Array</code>)</td>
      <td>
        省略可能。デフォルトは <code>[]</code>で、他の拡張機能からリソースにアクセスできません。
        <p>
        リソースにアクセスできる拡張機能を拡張機能 ID のリストで指定します。"*" はすべての拡張機能に一致します。
      </td>
    </tr>
    <tr>
      <td><code>matches</code></td>
            <td><code>String</code> の配列 (<code>Array</code>)</td>
      <td>
        省略可能。デフォルトは <code>[]</code>で、他のウェブサイトからリソースにアクセスできません。
        <p>リソースにアクセスできるページを指定する URL <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns">マッチパターン</a>のリストです。URL の照合にはオリジンのみが使用されます。ただし、次のとおりです。</p>
        <ul>
          <li>Firefox と Safari では任意のパスを含めることができます。</li>
          <li>Chrome ではパスを <code>/*</code> に設定する必要があります。</li>
        </ul>
        オリジンにはサブドメイン照合が含まれます。
      </td>
    </tr>
    <tr>
      <td><code>resources</code></td>
      <td><code>String</code> の配列 (<code>Array</code>)</td>
      <td>
        公開するリソースの配列です。リソースは文字列で指定し、ワイルドカード一致には <code>*</code> を含めることができます。例えば、<code>"/images/*"</code> は拡張機能の <code>/images</code> ディレクトリー内のすべてを再帰的に公開し、<code>"*.png"</code> はすべての PNG ファイルを公開します。
      </td>
    </tr>
    <tr>
      <td><code>use_dynamic_url</code></td>
      <td><code>Boolean</code></td>
      <td>
        省略可能。デフォルトは <code>false</code>です。
        <p>
        動的 ID を介してリソースにアクセス可能にするかを指定します。動的 ID はセッションごとに生成され、ブラウザーの再起動または拡張機能の再読み込み時に再生成されます。
      </td>
    </tr>
  </tbody>
</table>

### web_accessible_resources を使用する

例えば、拡張機能に images/my-image.png にある画像ファイルを入れたい場合、このようにします:

```plain
my-extension-files/
    manifest.json
    my-background-script.js
    images/
        my-image.png
```

ウェブページに、この画像を指す `src` 属性のある [`<img>`](/ja/docs/Web/HTML/Reference/Elements/img) 要素を入れるには、 "web_accessible_resources" で次のように指定します:

```json
"web_accessible_resources": ["images/my-image.png"]
```

ファイルは URL を使用して利用できます。この URL はブラウザー固有のスキームを使用します。

- Chrome と Chromium ベースのブラウザーは `chrome-extension://` を使用します。
- Firefox は `moz-extension://` を使用します。
- Safari は `safari-web-extension://` を使用します（WebKit は `webkit-extension://` を使用します）。

例えば、Firefox でリソースの URL は次の形式になります。

```plain
moz-extension://<extension-UUID>/images/my-image.png
```

`<extension-UUID>` は拡張機能の ID **ではありません**。この ID はブラウザーインスタンスごとにランダムに生成されます。これにより、ウェブサイトがインストール済みの拡張機能を調べることによるフィンガープリンティングを防止します。

> [!NOTE]
> マニフェスト V2 の Chrome では、拡張機能の ID は固定です。リソースを `web_accessible_resources` に列挙すると、`chrome-extension://<your-extension-id>/<path/to/resource>` でアクセスできます。マニフェスト V3 の Chrome では、`use_dynamic_url` を `true` に設定すると動的 URL を使用できます。

この URL を取得する推奨される方法は、[`browser.runtime.getURL`](/ja/docs/Mozilla/Add-ons/WebExtensions/API/runtime/getURL) API を使用して、 manifest.json の相対パスとして渡すことです:

```js
browser.runtime.getURL("images/my-image.png");
// something like:
// moz-extension://944cfddf-7a95-3c47-bd9a-663b3ce8d699/images/my-image.png
```

この方法により、拡張機能を実行しているブラウザーに関係なく正しい URL を取得できます。

Chrome では、静的 CSS ファイルが `@@extension_id` メッセージを使用して拡張機能リソースの URL を構築できます。

```css
body {
  background-image: url("chrome-extension://__MSG_@@extension_id__/images/my-image.png");
}
```

### ワイルドカード

`web_accessible_resources`エントリーにはワイルドカードを含めることができます。たとえば下記のエントリーでも "images/my-image.png" のリソースを入れることができます:

```json
"web_accessible_resources": ["images/*.png"]
```

### セキュリティ

ページをウェブからアクセス可能にすると、任意のウェブサイトからそのページへリンクまたはリダイレクトできます。そのページは、通常のウェブページと同様に、すべての入力（例えば POST データ）を信頼できないソースからのものとして扱う必要があります。

ウェブからアクセス可能な拡張機能リソースは、[CORS](/ja/docs/Web/HTTP/Guides/CORS) や [CSP](/ja/docs/Web/HTTP/Guides/CSP) によってブロックされません。このセキュリティチェックをバイパスできるため、拡張機能では可能な限りウェブからアクセス可能なスクリプトの使用を避けるべきです。ウェブからアクセス可能な拡張機能スクリプトは、悪意あるウェブサイトによって予期せず悪用され、他のウェブサイトのセキュリティを弱める可能性があります。ウェブページへの moz-extension: URL の挿入を避け、サードパーティライブラリーを最新の状態に保つことで、[セキュリティのベストプラクティス](https://extensionworkshop.com/documentation/develop/build-a-secure-extension/)に従ってください。

## 例

### マニフェスト V2 の例

```json
"web_accessible_resources": ["images/my-image.png"]
```

`"images/my-image.png"` のファイルを任意のウェブサイトと拡張機能からウェブアクセス可能にします。

### マニフェスト V3 の例

```json
"web_accessible_resources": [
  {
    "resources": [ "images/my-image.png" ],
    "extension_ids": ["*"],
    "matches": [ "*://*/*" ]
  }
]
```

"images/my-image.png" のファイルを任意のウェブサイトと拡張機能からウェブアクセス可能にします。

必要な場合のみ `extension_ids` または `matches` を指定することを推奨します。例えば、リソースを example.com のウェブページだけにアクセス可能にする場合は、次のようにします。

```json
"web_accessible_resources": [
  {
    "resources": [ "images/my-image.png" ],
    "matches": [ "https://example.com/*" ]
  }
]
```

## サンプル拡張機能

<!-- Ideally we'd use the WebExtExamples template, but examples are not categorized by manifest keys yet - https://github.com/mdn/webextensions-examples/issues/524 -->

- [beastify](https://github.com/mdn/webextensions-examples/tree/main/beastify)
- [dnr-redirect-url](https://github.com/mdn/webextensions-examples/tree/main/dnr-redirect-url)

## ブラウザーの互換性

{{Compat}}
