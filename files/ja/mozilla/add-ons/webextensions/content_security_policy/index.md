---
title: Content Security Policy
slug: Mozilla/Add-ons/WebExtensions/Content_Security_Policy
l10n:
  sourceCommit: f99d00a1c3697e26a679925954e26564e7e79b98
---

WebExtension API を使用して開発された拡張機能には、デフォルトでコンテンツセキュリティポリシー (CSP) が適用されます。これは、[\<script>](/ja/docs/Web/HTML/Reference/Elements/script) などから読み込むコードのソースを制限し、[`eval()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/eval) の使用など、潜在的に安全でない操作を許可しません。この記事では、CSP とは何か、デフォルトポリシーとは何か、それが拡張機能にとってどのような意味を持つか、拡張機能がデフォルト CSP を変更する方法について簡単に説明します。

[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Guides/CSP) (CSP) は、ウェブサイトが悪意のあるコンテンツを誤って実行することを防ぐ仕組みです。ウェブサイトは、サーバーから送信される HTTP ヘッダーを使用して CSP を指定します。CSP の主な目的は、スクリプトや埋め込みプラグインなど、さまざまな種類のコンテンツについて正当なソースを指定することです。例えば、ウェブサイトは、ウェブサイト自身から提供される JavaScript のみをブラウザーが実行し、他のソースからは実行しないよう指定できます。CSP は、[`eval()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/eval) の使用など、潜在的に安全でない操作をブラウザーに禁止させることもできます。

ウェブサイトと同様に、拡張機能はさまざまなソースからコンテンツを読み込むことができます。例えば、ブラウザーアクションのポップアップは HTML 文書として指定され、通常のウェブページと同様に、さまざまなソースから JavaScript と CSS を含めることができます。

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
  </head>
  <body>
    <!--ここに HTML コンテンツ-->
    <!--
      サードパーティーのスクリプトを読み込む。
      詳細は https://developer.mozilla.org/ja/docs/Web/Security/Subresource_Integrity を参照。
    -->
    <script
      src="https://code.jquery.com/jquery-2.2.4.js"
      integrity="sha256-iT6Q9iMJYuQiMWNd9lDyBUStIq/8PuOW33aOqmvFpqI="
      crossorigin="anonymous"></script>

    <!-- ポップアップ自身のスクリプトを読み込む -->
    <script src="popup.js"></script>
  </body>
</html>
```

ウェブサイトと比較すると、拡張機能は追加の特権 API にアクセスできるため、悪意のあるコードによって侵害された場合のリスクが大きくなります。そのため、次のようになっています。

- 拡張機能にはデフォルトでかなり厳格なコンテンツセキュリティポリシーが適用されます。[デフォルトのコンテンツセキュリティポリシー](#デフォルトのコンテンツセキュリティポリシー)を参照してください。
- 拡張機能の制作者は、`content_security_policy` manifest.json キーを使用してデフォルトポリシーを変更できますが、許可されるポリシーには制限があります。[`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) を参照してください。

## デフォルトのコンテンツセキュリティポリシー

Manifest V2 を使用する拡張機能のデフォルトのコンテンツセキュリティポリシーは、次のとおりです。

```plain
"script-src 'self'; object-src 'self';"
```

Manifest V3 を使用する拡張機能のデフォルトのコンテンツセキュリティポリシーは、次のとおりです。

```plain
"script-src 'self'; upgrade-insecure-requests;"
```

これらのポリシーは、独自のコンテンツセキュリティポリシーを明示的に設定していないすべての拡張機能に適用されます。[`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) manifest.json キーを使用します。このポリシーには、次のような結果があります。

- [\<script> および \<object> リソースは拡張機能内のローカルリソースのみ読み込めます](#スクリプトとオブジェクトリソースの場所)。
- [拡張機能は文字列を JavaScript として評価できません](#eval-とその仲間)。
- [インライン JavaScript は実行されません](#インライン-javascript)。
- [デフォルトでは WebAssembly を使用できません](#webassembly)。
- [Manifest V3 では保護されていないネットワークリクエストがアップグレードされます](#manifest-v3-で保護されていないネットワークリクエストをアップグレード)。

### スクリプトとオブジェクトリソースの場所

デフォルト CSP では、拡張機能内のローカルコードのみ読み込むことができます。CSP により、{{CSP("script-src")}} は安全なソースに限定されます。これには [\<script>](/ja/docs/Web/HTML/Reference/Elements/script) リソース、[ES6 モジュール](/ja/docs/Web/JavaScript/Guide/Modules)、[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API/Using_web_workers) が含まれます。廃止予定の[プラグイン](/ja/docs/Glossary/Plugin)に対応するブラウザーでは、{{CSP("object-src")}} ディレクティブも制限されます。拡張機能における object-src の詳細については、WECG の課題「[Remove object-src from the CSP (at least in MV3)](https://github.com/w3c/webextensions/issues/204)」を参照してください。

例えば、拡張機能の文書に次の行がある場合を考えます。

```html
<script src="https://code.jquery.com/jquery-2.2.4.js"></script>
```

要求されたリソースは読み込まれません。読み込みは暗黙に失敗し、リソースから存在が見込まれるオブジェクトは見つかりません。主に次の 2 つの解決策があります。

- リソースをダウンロードし、拡張機能にパッケージ化して、このリソースのバージョンを参照する。
- [`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) キーを使用して、必要なリモートオリジンを許可する。

> [!NOTE]
> 変更した CSP がリモートスクリプトの挿入を許可する場合、拡張機能は審査時に addons.mozilla.org (AMO) で拒否されます。詳細については、[セキュリティのベストプラクティス](https://extensionworkshop.com/documentation/develop/build-a-secure-extension/)を参照してください。

#### localhost からのスクリプト

デフォルト CSP は、localhost のスクリプトを含むすべてのリモートスクリプトをブロックします。ただし、ローカルでの拡張機能開発を支援するため、CSP は localhost ソースを例外として許可します。この機能は、[`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) キーで `http://localhost` または `http://127.0.0.1` に基づく CSP ソースを指定することで、Chrome 110 のパッケージ化されていない Manifest V3 拡張機能と Firefox 147 の一時的に読み込まれる拡張機能で使用できます。例えば、次のように指定します。

```json
{
  "manifest_version": 3,
  "name": "example",
  "version": "1.0.0",
  "content_security_policy": {
    "extension_pages": "script-src 'self' http://localhost:3000"
  }
}
```

### eval() とその仲間

デフォルト CSP では、拡張機能は文字列を JavaScript として評価できません。つまり、次の操作は許可されません。

```js
eval("console.log('some output');");
```

```js
setTimeout("alert('Hello World!');", 500);
```

```js
const f = new Function("console.log('foo');");
```

拡張機能でテンプレートライブラリーなどの `eval()` に類似した構造に依存するコードを実行する必要がある場合、拡張機能の CSP を緩和する代わりに、コードを[サンドボックス化されたページ](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sandbox)に分離できます。

### インライン JavaScript

デフォルト CSP では、インライン JavaScript は実行されません。これにより、`<script>` タグ内に直接配置された JavaScript とインラインイベントハンドラーの両方が禁止されます。つまり、次の操作は許可されません。

```html
<script>
  console.log("foo");
</script>
```

```html
<div onclick="console.log('click')">Click me!</div>
```

現在、ページの読み込み時にスクリプトを実行するために `<body onload="main()">` のようなコードを使用している場合は、代わりに [DOMContentLoaded](/ja/docs/Web/API/Document/DOMContentLoaded_event) または [load](/ja/docs/Web/API/Window/load_event) を待ち受けてください。

### WebAssembly

拡張機能で [WebAssembly](/ja/docs/WebAssembly) を使用するには、`script-src` ディレクティブで `'wasm-unsafe-eval'` を指定する必要があります。

Firefox 102 および Chrome 103 以降では、[`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) manifest.json キーに `'wasm-unsafe-eval'` を含めることで、拡張機能で WebAssembly を使用できます。

Firefox の Manifest V2 拡張機能は、後方互換性のため CSP に `'wasm-unsafe-eval'` を指定せずに WebAssembly を使用できます。ただし、この動作は保証されません。[Firefox バグ 1770909](https://bugzil.la/1770909) を参照してください。そのため、WebAssembly を使用する拡張機能は、CSP に `'wasm-unsafe-eval'` を宣言することを推奨します。

Chrome では、バージョン 101以前の拡張機能は WebAssembly を使用できません。バージョン 102では、Firefox 101以前と同じ動作になります。バージョン 103以降では、manifest キーの `content_security_policy` に `'wasm-unsafe-eval'` を含めれば、拡張機能で WebAssembly を使用できます。

### Manifest V3 で保護されていないネットワークリクエストをアップグレード

拡張機能は外部サーバーとの通信に `https:` と `wss:` を使用する必要があります。標準的な動作としてこれを推奨するため、デフォルトの Manifest V3 CSP に {{CSP("upgrade-insecure-requests")}} ディレクティブが含まれています。このディレクティブは、ネットワークリクエストを自動的に `http:` から `https:` にアップグレードします。

リクエストは自動的にアップグレードされますが、可能な場合は拡張機能のソースコードで `https:` の URL を使用することを推奨します。特に、manifest.json の [`host_permissions` セクション](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions)の項目は、`http://` のみでなく、`https://` または `*://` で始める必要があります。

`http:` または `ws:` リクエストを行う必要がある Manifest V3 拡張機能は、`upgrade-insecure-requests` ディレクティブを除外するポリシーでデフォルト CSP を上書きすることで、この動作を無効にできます。[`content_security_policy`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy) manifest.json キーを使用します。ただし、アドオンポリシーの[セキュリティ要件](https://extensionworkshop.com/documentation/publish/add-on-policies/#security-compliance-and-blocking)に準拠するには、すべてのユーザーデータを保護された方法で送信する必要があります。

## コンテンツスクリプト向けの CSP

Manifest V2 では、コンテンツスクリプトには CSP がありません。
Manifest V3 では、コンテンツスクリプトは拡張機能とデフォルト CSP を共有します。現在、コンテンツスクリプトに個別の CSP を指定することはできません（[出典](https://bugzil.la/1581611#c10)）。

CSP がコンテンツスクリプトからの読み込みを制御する範囲は、ブラウザーによって異なります。
Firefox では、eval などの JavaScript 機能は拡張機能の CSP によって制限されます。一般に、ほとんどの DOM ベースの API はウェブページの CSP の対象になります。
Chrome では、多くの DOM API はウェブページの CSP ではなく、拡張機能の CSP の対象になります（[crbug 896041](https://crbug.com/896041)）。
