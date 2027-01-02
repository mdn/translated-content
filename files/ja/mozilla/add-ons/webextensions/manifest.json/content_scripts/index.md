---
title: content_scripts
slug: Mozilla/Add-ons/WebExtensions/manifest.json/content_scripts
l10n:
  sourceCommit: 2e0b9415ed31484a4830e214eff9e06e408c7261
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
      <th scope="row">マニフェストバージョン</th>
      <td>2 以上</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"content_scripts": [
  {
    "matches": ["*://*.mozilla.org/*"],
    "js": ["borderify.js"]
  }
]</pre
        >
      </td>
    </tr>
  </tbody>
</table>

URL がパターンに一致するウェブページに、[コンテンツスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_scripts)を読み込むようブラウザーに指示します。

このキーは配列です。各項目はオブジェクトで、次の条件があります。

- スクリプトを読み込む URL パターンを指定する、**`matches`** という名前のプロパティを**含めなければならない**。
- 一致するページに読み込むスクリプトとスタイルシートを列挙する、**`js`** プロパティおよび **`css`** プロパティを含めてもよい。
- コンテンツスクリプトをいつどのように読み込むかを制御する、その他のプロパティを含めてもよい。

この表は、含めることができるすべてのプロパティを詳しく説明します。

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
        <a id="all_frames" href="#all_frames"><code>all_frames</code></a>
      </td>
      <td><code>Boolean</code></td>
      <td>
        <dl>
          <dt><code>true</code></dt>
          <dd>
            <p>
              <code><a href="#js">js</a></code> および
              <code><a href="#css">css</a></code> で指定したすべてのスクリプトを、指定した URL 要件に一致するすべてのフレームに挿入します。フレームがタブの最上位フレームでなくても挿入します。親フレームのみが URL 要件に一致し、子フレームは一致しない場合は、子フレームには挿入しません。URL 要件はフレームごとに個別に照合します。
            </p>
            <div class="notecard note">
              <p><strong>注:</strong> iframe を使用するトラッカーや広告にも適用されます。これにより、有効にした場合、コンテンツスクリプトが一部のページで何十回も呼び出される可能性があります。</p>
            </div>
          </dd>
          <dt><code>false</code></dt>
          <dd>
            タブ内の最上位フレームであり、URL 要件に一致するフレームだけに挿入します。
          </dd>
        </dl>
        <p>デフォルトは <code>false</code>。</p>
      </td>
    </tr>
    <tr>
      <td>
        <a id="css" href="#css"><code>css</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        <p>
          一致するページに挿入する CSS ファイルを参照する、<code>manifest.json</code> からの相対パスの配列です。ファイルの挿入順序については、<a href="#読み込み順序">読み込み順</a>を参照してください。
        </p>
        <div class="notecard note">
          <p><strong>注:</strong> Firefox は、挿入先のページではなく CSS ファイル自体からの相対パスとして、挿入された CSS ファイル内の URL を解決します。</p>
        </div>
      </td>
    </tr>
    <tr>
      <td>
        <a id="css_origin" href="#css_origin"><code>css_origin</code></a>
        <br />{{optional_inline}}
      </td>
      <td><code>String</code></td>
      <td>
        <p>CSS の挿入元です。</p>
        <ul>
          <li><code>"user"</code>: ユーザースタイルシートとして追加します。</li>
          <li><code>"author"</code>: 作者スタイルシートとして追加します。</li>
        </ul>
        <p>デフォルトは <code>"author"</code>。</p>
        <p>Firefox と Safari では、このプロパティは大文字・小文字を区別しません。</p>
      </td>
    </tr>
    <tr>
      <td>
        <a id="exclude_globs" href="#exclude_globs"><code>exclude_globs</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        ワイルドカードを含む文字配列。下記の
        <a href="#url_パターンに照合する">URL パターンに照合する</a>
        を見てください。
      </td>
    </tr>
    <tr>
      <td>
        <a id="exclude_matches" href="#exclude_matches"><code>exclude_matches</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns">マッチパターン</a
        >の配列。下記の
        <a href="#url_パターンに照合する">URL パターンに照合する</a
        >を見てください。
      </td>
    </tr>
    <tr>
      <td>
        <a id="include_globs" href="#include_globs"><code>include_globs</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        ワイルドカードを含む文字配列。下記の
        <a href="#url_パターンに照合する">URL パターンに照合する</a>
        を見てください。
      </td>
    </tr>
    <tr>
      <td>
        <a id="js" href="#js"><code>js</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        <p>
          一致するページに挿入する JavaScript ファイルを参照する、<code>manifest.json</code> からの相対パスの配列です。ファイルの挿入順序については、<a href="#読み込み順序">読み込み順</a>を参照してください。
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code><a id="match_about_blank" href="#match_about_blank">match_about_blank</a></code>
      </td>
      <td><code>Boolean</code></td>
      <td>
        <p>
          このページを開いた、または作成したページの URL が、<code>content_scripts</code> キーの残りの部分で指定された<a href="#url_パターンに照合する">パターンに一致する</a>場合、URL が <code>"about:blank"</code> または <code>"about:srcdoc"</code> のページにコンテンツスクリプトを挿入します。
        </p>
        <p>
          URL が <code>"about:blank"</code> の空の iframe でスクリプトを実行する場合に特に便利です。この場合も、<code>all_frames</code> キーを設定してください。
        </p>
        <p>
          例えば、次のような <code>content_scripts</code> キーがあるとします。
        </p>
        <pre class="brush: json">
  "content_scripts": [
    {
      "js": ["my-script.js"],
      "matches": ["https://example.org/"],
      "match_about_blank": true,
      "all_frames": true
    }
  ]</pre
        >
        <p>
          ユーザーが <code>https://example.org/</code> を読み込むと、このページに空の iframe が埋め込まれ、<code>"my-script.js"</code> がその iframe 内に読み込まれます。
        </p>
        <div class="notecard note">
          <p>
            <strong>注:</strong> <code>match_about_blank</code> は Firefox 52 以降で対応しています。
          </p>
          <p>
            Firefox では、<code>"document_start"</code> を <code><a href="#run_at">run_at</a></code> に指定しても、コンテンツスクリプトは空の iframe に挿入されません。
          </p>
        </div>
      </td>
    </tr>
    <tr>
      <td>
        <code><a id="match_origin_as_fallback" href="#match_origin_as_fallback">match_origin_as_fallback</a></code>
      </td>
      <td><code>Boolean</code></td>
      <td>
        <code>true</code> の場合、文書のオリジンが不透明であっても（CSP または iframe のサンドボックスを使用したため）、オリジンが <code>matches</code> 内のパターンに一致すると、<code>about:</code>、<code>data:</code>、<code>blob:</code> ページにコードが挿入されます。<code>matches</code> 内のマッチパターンでは、ワイルドカードパス glob を指定しなければなりません。デフォルトは <code>false</code>。
      </td>
    </tr>
    <tr>
      <td>
        <a id="matches" href="#matches"><code>matches</code></a>
      </td>
      <td><code>Array</code></td>
      <td>
        <p>
          <a href="/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns"
            >マッチパターン</a
          >の配列。下記の
          <a href="#url_パターンに照合する">URL パターンに照合する</a>
          を見てください。
        </p>
        <p>これは唯一の必須キーです。</p>
      </td>
    </tr>
    <tr>
      <td>
        <a id="run_at" href="#run_at"><code>run_at</code></a>
      </td>
      <td><code>String</code></td>
      <td>
        <p>
          このオプションは、<code><a href="#css">css</a></code> および
          <code><a href="#js">js</a></code> で指定したファイルを挿入するタイミングを決定します。文書の読み込みプロセスにおける状態を示す、次の三つの文字列のいずれかを指定できます。これらの状態は {{domxref("Document/readyState", "Document.readyState")}} に直接対応します。
        </p>
        <dl>
          <dt><code>"document_start"</code></dt>
          <dd><code>loading</code> に対応します。DOM はまだ読み込み中です。</dd>
          <dt><code>"document_end"</code></dt>
          <dd><code>interactive</code> に対応します。DOM の読み込みは完了していますが、スクリプトや画像などのリソースがまだ読み込み中の場合があります。</dd>
          <dt><code>"document_idle"</code></dt>
          <dd><code>complete</code> に対応します。文書とそのリソースの読み込みがすべて完了しています。</dd>
        </dl>
        <p>デフォルト値は <code>"document_idle"</code>です。</p>
        <p>どの場合でも、<code><a href="#js">js</a></code> 内のファイルは、<code><a href="#css">css</a></code> 内のファイルより後に挿入されます。</p>
      </td>
    </tr>
    <tr>
      <td>
        <a id="world" href="#world"><code>world</code></a>
      </td>
      <td><code>String</code></td>
      <td>
        <p>スクリプトを実行する JavaScript の環境です。</p>
        <dl>
          <dt><code>"ISOLATED"</code></dt>
          <dd>デフォルトの<a href="/ja/docs/Mozilla/Add-ons/WebExtensions/Content_scripts">コンテンツスクリプト</a>実行環境です。この環境はページのコンテキストから隔離されています。同じ文書を共有していても、グローバルスコープと利用可能な API は異なります。</dd>
          <dt><code>"MAIN"</code></dt>
          <dd>
            ウェブページの実行環境です。この環境はウェブページと共有され、隔離されません。この環境のスクリプトは、コンテンツスクリプトだけが利用できる API にアクセスできません。
            <div class="notecard warning" id="sect1">
              <p><strong>警告:</strong> 隔離されていないため、ウェブページは実行コードを検出して干渉することがあります。ウェブページに実行コード内を通過するロジックやデータの読み取り、アクセス、変更を許容できる場合を除き、<code>MAIN</code> 環境を使用しないでください。</p>
            </div>
          </dd>
        </dl>
        <p>デフォルト値は <code>"ISOLATED"</code>です。</p>
      </td>
    </tr>
  </tbody>
</table>

## 読み込み順序

`content_scripts` に登録されたオブジェクトは、`run_at` で指定したタイミング（最初に `document_start`、次に `document_end`、最後に `document_idle`）で、一致するウェブページに挿入されます。

- `content_scripts` 配列で指定された順序に従い、`run_at` の値が一致する各オブジェクトについて、次の順で処理します。
  - CSS は `css` 配列で指定された順に適用します。デフォルトでは、`css_origin` が `"user"` に設定されていない限り、`"author"` オリジンの CSS が優先されます。
  - JavaScript コードは `js` 配列で指定された順に実行します。

たとえば、次のキー指定を考えてみましょう。

```json
"content_scripts": [
    {
    "matches": ["*://*.mozilla.org/*"],
    "js": ["jquery.js", "my-content-script.js"],
    "run_at": "document_idle"
  },
  {
    "matches": ["*://*.mozilla.org/*"],
    "css": ["my-css.css"],
    "js": ["another-content-script.js", "yet-another-content-script.js"],
    "run_at": "document_idle"
  },
  {
    "matches": ["*://*.mozilla.org/*"],
    "js": ["run-first.js"],
    "run_at": "document_start"
  }
]
```

mozilla.org ドメインが開かれると、ファイルは次のように読み込まれます。

- `"run-first.js"`: `"document_start"` で実行するよう指定されているため。
- `"jquery.js"`: `"document_idle"` で実行するよう指定した最初の配列に含まれているため。
- `"my-content-script.js"`: `"document_idle"` で実行するよう指定した最初の配列の第二項目であるため。
- `"my-css.css"`: オブジェクトの CSS は JavaScript より先に読み込まれるため。
- `"another-content-script.js"`: `js` プロパティの最初の項目であるため。
- `"yet-another-content-script.js"`

## URL パターンに照合する

`"content_scripts"` キーは URL の一致に基づいて、コンテンツスクリプトを文書に挿入します。文書の URL がキーで指定されたものに一致した場合、スクリプトが挿入されます。`"content_scripts"` 内には、この指定に使用できる四つのプロパティがあります。

- `matches`: [マッチパターン](/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns)の配列
- `exclude_matches`: [マッチパターン](/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns)の配列
- `include_globs`: [globs](#globs) の配列
- `exclude_globs`: [globs](#globs) の配列

これらのプロパティに一致させるには、URL が配列内の少なくとも一つの項目に一致しなければなりません。例えば、次のようなプロパティが指定された場合、

```json
"matches": ["*://*.example.org/*", "*://*.example.com/*"]
```

`http://example.org/` と `http://example.com/` の両方が一致します。

`matches` は唯一の必須キーであるため、ほかの三つのキーは一致する URL をさらに絞り込むために使用します。キー全体に一致させるには、URL が次の条件を満たさなければなりません。

- `matches` プロパティに一致する
- `include_globs` が指定されている場合は、それに一致する
- `exclude_matches` が指定されている場合は、それに一致しない
- `exclude_globs` が指定されている場合は、それに一致しない

### globs

glob はワイルドカードを含むことがある文字列です。

glob には次の二種類のワイルドカードがあり、組み合わせることができます。

1. `*` は零文字以上の文字列に一致します
2. `?` はちょうど一文字に一致します

例えば、`"*na?i"` は `"illuminati"` と `"annunaki"` に一致しますが、`"sagnarelli"` には一致しません。

## 例

```json
"content_scripts": [
  {
    "matches": ["*://*.mozilla.org/*"],
    "js": ["borderify.js"]
  }
]
```

これは、HTTP または HTTPS で配信される `mozilla.org` またはそのサブドメインのすべてのページに、単一のコンテンツスクリプト `borderify.js` を挿入します。

```json
  "content_scripts": [
    {
      "exclude_matches": ["*://developer.mozilla.org/*"],
      "matches": ["*://*.mozilla.org/*"],
      "js": ["jquery.js", "borderify.js"]
    }
  ]
```

これは、HTTP または HTTPS で配信される `mozilla.org` またはそのサブドメイン（`developer.mozilla.org` を除く）のすべてのページに、二つのコンテンツスクリプトを挿入します。

コンテンツスクリプトは同じ DOM を見て、配列の順番どおりに挿入されます。したがって、`borderify.js` は `jquery.js` によって追加されたグローバル変数を参照できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
