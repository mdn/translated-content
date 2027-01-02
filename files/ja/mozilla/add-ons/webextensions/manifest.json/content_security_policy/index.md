---
title: content_security_policy
slug: Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy
l10n:
  sourceCommit: ef11240e109e4b39ff9e8cac248d1c7d7c842112
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row" style="width: 30%">型</th>
      <td><code>String</code></td>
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
        マニフェスト V2:
        <pre class="brush: json">
"content_security_policy": "default-src 'self'"</pre>
        マニフェスト V3:
        <pre class="brush: json">
"content_security_policy": {
  "extension_pages": "default-src 'self'"
}</pre>
      </td>
    </tr>
  </tbody>
</table>

拡張機能には、コンテンツセキュリティポリシー (CSP) が既定で適用されます。既定のポリシーでは、拡張機能が読み込むことができるコードのソース（[\<script>](/ja/docs/Web/HTML/Reference/Elements/script) リソースなど）を制限し、[`eval()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/eval) の使用など、潜在的に安全でない慣行を禁止します。この影響について詳しくは、[既定のコンテンツセキュリティポリシー](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy#default_content_security_policy)を参照してください。

`"content_security_policy"` マニフェストキーを使用すると、既定のポリシーを緩和したり、制限を強めたりできます。このキーは、Content-Security-Policy HTTP ヘッダーと同じ方法で指定します。CSP 構文の一般的な説明は [CSP の使用](/ja/docs/Web/HTTP/Guides/CSP)を参照してください。

例えば、このキーを使用して次のことができます。

- 適切な[ポリシーディレクティブ](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)を使用し、画像やスタイルシートなど、ほかの種類のコンテンツで許可されるソースを制限します。
- {{CSP("script-src")}} ディレクティブに `'wasm-unsafe-eval'` ソースを含めて、拡張機能が [WebAssembly](/ja/docs/WebAssembly) を利用できるようにします。
- 既定の {{CSP("script-src")}} ポリシーを緩和します（マニフェスト V2 のみ）。
  - {{CSP("script-src")}} ディレクティブで URL を指定し、拡張機能がパッケージ外のスクリプトを読み込めるようにします。
  - [`script-src` ディレクティブでスクリプトのハッシュを指定し](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_inline_script)、拡張機能がインラインスクリプトを実行できるようにします。
  - {{CSP("script-src")}} ディレクティブに `'unsafe-eval'` を含めて、拡張機能が `eval()` や類似の機能を使用できるようにします。

このマニフェストキーで指定できるポリシーには、次の制限があります。

- {{CSP("script-src")}} ディレクティブには、少なくとも `'self'` キーワードを含めなければならず、保護されたソースだけを含めることができます。許可される保護されたソースの集合は、マニフェスト V2 とマニフェスト V3 で異なります。
- ソースが {{CSP("script-src")}} ディレクティブの要件を満たす場合、ポリシーには {{CSP("default-src")}} だけを含めることができます（{{CSP("script-src")}} なし）。
- {{CSP("object-src")}} キーワードが必要になる場合があります。詳細は [object-src ディレクティブ](#object-src_directive)を参照してください。
- コードを参照するディレクティブ（{{CSP("script-src")}}、{{CSP("script-src-elem")}}、{{CSP("worker-src")}}、および代替として使用される {{CSP("default-src")}}）では、保護されたソース要件が同じです。{{CSP("img-src")}}など、スクリプト以外のコンテンツを対象とする CSP ディレクティブには制限はありません。

マニフェスト V3 では、外部または静的でないコンテンツを参照するすべての CSP ソースは、スクリプトコンテンツを対象とする CSP ディレクティブで禁止されています。許可される値は `'none'`、`'self'`、`'wasm-unsafe-eval'` だけです。開発中にローカルホストからスクリプトを読み込む場合には例外があります。詳しくは、コンテンツセキュリティポリシーの記事の[ローカルホストからのスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy#scripts_from_localhost)を参照してください。

マニフェスト V2では、スクリプトディレクティブのソースが次の基準を満たす場合、保護されたソースとみなされます。

- ワイルドカードホストは許可されません（`"script-src 'self' *"` など）。
- リモートソースには `https:` スキームを使用しなければなりません。
- リモートソースでは、[公開サフィックスリスト](https://publicsuffix.org/list/)内のドメインにワイルドカードを使用できません（`*.co.uk` と `*.blogspot.com` は許可されませんが、`*.foo.blogspot.com` は許可されます）。
- すべてのソースでホストを指定しなければなりません。
- ソースに指定できるスキームは、`blob:`、`filesystem:`、`moz-extension:`、`https:`、`wss:` だけです。
- 許可される[キーワード](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#fetch_directive_syntax)は `'none'`、`'self'`、`'unsafe-eval'`、`'wasm-unsafe-eval'` だけです。

## object-src ディレクティブ

`{{CSP("object-src")}}` ディレクティブは、廃止された[プラグイン](/ja/docs/Glossary/Plugin)に対応するブラウザーで必要になる場合があり、必要な場合は `'none'` などの保護されたソースに設定しなければなりません。2022年までのブラウザーで必要になる場合があります。

- Firefoxでは、Firefox 106以降で `"object-src"` は任意です。それ以前のバージョンでは、`"object-src"` が指定されていない場合、`"content_security_policy"` は無視され、既定の CSP が使用されます。
- Chromeでは、`"object-src"` が必要です。指定されていない、または保護されていないと判断された場合、既定の（`"object-src 'self'"`）が使用され、警告メッセージが記録されます。
- Safariでは、`"object-src"` は必須ではありません。

詳しくは、W3C WebExtensions Community Group の [issue 204](https://github.com/w3c/webextensions/issues/204)、Remove object-src from the CSP を参照してください。

## マニフェスト V2 の構文

マニフェスト V2では、キーに対して次のようにコンテンツセキュリティポリシーを指定します。

```json
"content_security_policy": "default-src 'self'"
```

## マニフェスト V3 の構文

マニフェスト V3 では、`content_security_policy` キーはオブジェクトで、次のプロパティを持つことがあります。すべて省略可能です。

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
      <td><code>extension_pages</code></td>
      <td><code>String</code></td>
      <td>
        拡張機能ページに使用するコンテンツセキュリティポリシーです。<code>script-src</code> ディレクティブと <code>worker-src</code> ディレクティブには、次の値だけを指定できます。
        <ul>
          <li><code>'self'</code></li>
          <li><code>'none'</code></li>
          <li><code>'wasm-unsafe-eval'</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>sandbox</code></td>
      <td><code>String</code></td>
      <td>
        拡張機能の<a href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/sandbox">サンドボックス化されたページ</a>に使用するコンテンツセキュリティポリシーです。
      </td>
    </tr>
  </tbody>
</table>

## 例

### 有効な例

> [!NOTE]
> 有効な例は CSP でキーを正しく使用する方法を示しています。
> ただし、CSP に `'unsafe-eval'`、リモートスクリプト、blob、リモートソースを含む拡張機能は、重要なセキュリティ上の問題と [アドオンポリシー](https://extensionworkshop.com/documentation/publish/add-on-policies/)により、Firefox の拡張機能として許可されません。

> [!NOTE]
> 一部の例には古いブラウザーのバージョンとの後方互換性を提供する `{{CSP("object-src")}}` ディレクティブが含まれています。詳細は [object-src ディレクティブ](#object-src_directive)を参照してください。

すべての種類のコンテンツを拡張機能にパッケージ化するよう要求します。

- マニフェスト V2

  ```json
  "content_security_policy": "default-src 'self'"
  ```

- マニフェスト V3

  ```json
  "content_security_policy": {
    "extension_pages": "default-src 'self'"
  }
  ```

`https://example.com` からのリモートスクリプトを許可します。

- マニフェスト V2

  ```json
  "content_security_policy": "script-src 'self' https://example.com; object-src 'self'"
  ```

- マニフェスト V3では、`extension_pages` の `script-src` にリモート URL を含めることはできません。

`jquery.com` の任意のサブドメインからリモートスクリプトを許可します。

- マニフェスト V2

  ```json
  "content_security_policy": "script-src 'self' https://*.jquery.com; object-src 'self'"
  ```

- マニフェスト V3では、`extension_pages` の `script-src` にリモート URL を含めることはできません。

  ```json
  "content_security_policy": {
    "extension_pages": "script-src 'self' http://localhost:3000"
  }
  ```

  ただし、開発中にローカルホストからのスクリプトを、パッケージ化されていない Chrome 拡張機能では Chrome 110以降から、一時的に読み込まれた Firefox 拡張機能では Firefox 147以降から許可リストに登録できる場合があります。詳しくは、コンテンツセキュリティポリシーの記事の[ローカルホストからのスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy#scripts_from_localhost)を参照してください。

[`eval()` とその仲間](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy#eval_とその仲間)を許可します。

- マニフェスト V2

  ```json
  "content_security_policy": "script-src 'self' 'unsafe-eval'; object-src 'self';"
  ```

- マニフェスト V3では、`script-src` に `'unsafe-eval'` を含めることはできません。

インラインスクリプトを許可します。`"<script>alert('Hello, world.');</script>"`

- マニフェスト V2

  ```json
  "content_security_policy": "script-src 'self' 'sha256-qznLcsROx4GACP2dm0UCKCzCG+HiZ1guq6ZZDob/Tng='; object-src 'self'"
  ```

- マニフェスト V3では、`extension_pages` の `script-src` に CSP ハッシュを含めることはできません。

残りのポリシーは維持しつつ、画像を拡張機能にパッケージ化するよう要求します。

- マニフェスト V2

  ```json
  "content_security_policy": "script-src 'self'; object-src 'self'; img-src 'self'"
  ```

- マニフェスト V3

  ```json
  "content_security_policy": {
    "extension_pages": "script-src 'self'; img-src 'self'"
  }
  ```

[WebAssembly](/ja/docs/WebAssembly)の使用を有効にします。

- マニフェスト V2

  マニフェスト V2 拡張機能では、Firefox は後方互換性のため `'wasm-unsafe-eval'` を使用せずに WebAssembly を使用できる場合があります。ただし、この動作は保証されません。[Firefox バグ 1770909](https://bugzil.la/1770909)を参照してください。したがって、WebAssembly を使用する拡張機能では、CSP に `'wasm-unsafe-eval'` を宣言することを推奨します。詳しくは、コンテンツセキュリティポリシーの記事の[WebAssembly](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_Security_Policy#webassembly)を参照してください。

  ```json
  "content_security_policy": "script-src 'self' 'wasm-unsafe-eval'"
  ```

- マニフェスト V3

  ```json
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'wasm-unsafe-eval'"
  }
  ```

### 無効な例

`"object-src"` ディレクティブを省略したポリシーです。

```json example-bad
"content_security_policy": "script-src 'self' https://*.jquery.com;"
```

ただし、これは廃止された[プラグイン](/ja/docs/Glossary/Plugin)に対応するブラウザーでのみ無効です。詳細は [object-src ディレクティブ](#object-src_directive)を参照してください。

`"script-src"` ディレクティブで `"self"` キーワードを省略したポリシーです。

```json example-bad
"content_security_policy": "script-src https://*.jquery.com; object-src 'self'"
```

リモートソースのスキームが `https` ではありません。

```json example-bad
"content_security_policy": "script-src 'self' http://code.jquery.com; object-src 'self'"
```

汎用ドメインでワイルドカードを使用しています。

```json example-bad
"content_security_policy": "script-src 'self' https://*.blogspot.com; object-src 'self'"
```

ソースでスキームは指定されていますが、ホストがありません。

```json example-bad
"content_security_policy": "script-src 'self' https:; object-src 'self'"
```

ディレクティブに対応していないキーワード `'unsafe-inline'` が含まれています。

```json example-bad
"content_security_policy": "script-src 'self' 'unsafe-inline'; object-src 'self'"
```

## ブラウザーの互換性

{{Compat}}
