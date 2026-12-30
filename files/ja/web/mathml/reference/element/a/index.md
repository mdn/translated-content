---
title: <a>
slug: Web/MathML/Reference/Element/a
l10n:
  sourceCommit: 7220cba37bea17e7e18a674ec730366e8af815ab
---

**`<a>`** は [MathML](/ja/docs/Web/MathML) の要素で、数式内にハイパーリンクを作成し、数式の各部分をそれぞれ異なる場所にリンクします。

MathML の `<a>` 要素はコンテナーであり、任意の MathML コンテンツをリンクで囲むことができます。レイアウト目的では、{{MathMLElement("mrow")}} 要素のように動作します。

`href` 属性が存在する場合、`<a>` 要素にフォーカスがあるときに Enter キーを押すと、その要素を有効化します。

## 属性

この要素の属性には、[グローバル MathML 属性](/ja/docs/Web/MathML/Reference/Global_attributes)に加え、以下の属性があります。

- `download`
  - : ブラウザーにリンク先の URL をダウンロードとして扱わせます。`filename` 値を指定する場合と指定しない場合があります。
    - 値なしの場合、ブラウザーはさまざまな情報源から生成したファイル名と拡張子を提案します。
      - HTTP {{HTTPHeader("Content-Disposition")}} ヘッダー
      - URL [パス](/ja/docs/Web/API/URL/pathname)の最後の部分
      - {{Glossary("MIME_type", "メディア種別")}}（{{HTTPHeader("Content-Type")}} ヘッダー、[`data:` URL](/ja/docs/Web/URI/Reference/Schemes/data)の先頭、[`blob:` URL](/ja/docs/Web/URI/Reference/Schemes/blob) の {{domxref("Blob.type")}}から取得）

    - `filename`: 値を指定すると、その値をファイル名として提案します。`/` と `\` の文字はアンダースコア (`_`) に変換されます。ファイルシステムによっては、ファイル名に使用できない文字があるため、ブラウザーは必要に応じて提案名を調整します。この調整はダウンロード開始時に行われ、{{domxref("MathMLAnchorElement.download")}} プロパティからは確認できません。

    > [!NOTE]
    >
    > - `download` は、[同一オリジン URL](/ja/docs/Web/Security/Defenses/Same-origin_policy)、同一オリジンの [`blob:`](/ja/docs/Web/URI/Reference/Schemes/blob)、[`data:`](/ja/docs/Web/URI/Reference/Schemes/data) スキームでのみ動作します。それ以外の URL では `download` 属性は無視され、通常の移動が行われます。ただし、リンク先のページがダウンロードを指示するために `Content-Disposition` を使用する場合があります。
    > - ブラウザーによるダウンロードの扱いは、ブラウザー、ユーザー設定、その他の要因によって異なります。ダウンロード開始前に確認が表示されたり、ファイルが自動保存されたり、外部アプリケーションまたはブラウザー自体で自動的に開いたりする場合があります。
    > - `download` 属性が有効な場合、`Content-Disposition: inline` の動作は上書きされますが、`Content-Disposition` の `filename` 引数が `download` 属性の名前を上書きします。

- `href`
  - : ハイパーリンクのリンク先 URL です。リンクは HTTP ベースの URL に限定されません。ブラウザーが対応している任意の URL スキームを使用できます。
    - `tel:` URL を使用した電話番号
    - `mailto:` URL を使用したメールアドレス
    - `sms:` URL を使用した SMS メッセージ
    - [`javascript:` URL](/ja/docs/Web/URI/Reference/Schemes/javascript) を使用した実行可能コード
    - ウェブブラウザーが対応していない URL スキームも、ウェブサイトから [`registerProtocolHandler()`](/ja/docs/Web/API/Navigator/registerProtocolHandler) を使用して登録できます。

    また、URL の機能を使用してリソース内の特定の部分を指定できます。
    - 文書フラグメントを使用してページ内の特定の節を指定
    - [テキストフラグメント](/ja/docs/Web/URI/Reference/Fragment/Text_fragments)を使用して特定の文字列を指定
    - メディアフラグメントを使用してメディアファイルの一部分を指定

- `hreflang`
  - : リンク先 URL の自然言語を示します。組み込みの機能はありません。許可される値は、[グローバル HTML `lang` 属性](/ja/docs/Web/HTML/Reference/Global_attributes/lang)と同じです。

- `ping`
  - : スペース区切りの URL リストです。リンクを辿ると、ブラウザーは本文が `PING` の {{HTTPMethod("POST")}} リクエストをこれらの URL に送信します。通常は追跡に使用します。

- `referrerpolicy`
  - : リンクを辿る際に送信する[リファラー](/ja/docs/Web/HTTP/Reference/Headers/Referer)の量と、送信する状況を指定します。
    - `no-referrer`: {{HTTPHeader("Referer")}} ヘッダーを送信しません。
    - `no-referrer-when-downgrade`: {{Glossary("TLS")}} ({{Glossary("HTTPS")}}) を使用しない{{Glossary("origin", "オリジン")}}には {{HTTPHeader("Referer")}} ヘッダーを送信しません。
    - `origin`: 送信するリファラーは、参照元ページのオリジン（[スキーム](/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)、{{Glossary("host", "ホスト")}}、{{Glossary("port", "ポート")}}）に限定されます。
    - `origin-when-cross-origin`: 他のオリジンに送信するリファラーは、スキーム、ホスト、ポートに限定されます。同一オリジンへの移動にはパスも含まれます。
    - `same-origin`: {{Glossary("Same-origin policy", "同一オリジン")}}にはリファラーを送信しますが、オリジンをまたぐリクエストにはリファラー情報を含めません。
    - `strict-origin`: プロトコルの保護レベルが同じ場合（HTTPS→HTTPS）のみ、文書のオリジンをリファラーとして送信し、保護レベルの低い宛先（HTTPS→HTTP）には送信しません。
    - `strict-origin-when-cross-origin` (デフォルト): 同一オリジンのリクエストでは完全な URL を送信し、プロトコルの保護レベルが同じ場合（HTTPS→HTTPS）はオリジンのみを送信し、保護レベルの低い宛先（HTTPS→HTTP）にはヘッダーを送信しません。
    - `unsafe-url`: リファラーにはオリジンとパスが含まれますが、[フラグメント](/ja/docs/Web/API/MathMLAnchorElement/hash)、[パスワード](/ja/docs/Web/API/MathMLAnchorElement/password)、[ユーザー名](/ja/docs/Web/API/MathMLAnchorElement/username)は含めません。**この値は安全ではありません**。TLS で保護されたリソースのオリジンとパスが保護されていないオリジンに漏洩します。

- `rel`
  - : リンク先 URL の関係を、スペース区切りのリンク種別で指定します。詳細は [`rel` HTML 属性](/ja/docs/Web/HTML/Reference/Attributes/rel)のページを参照してください。

- `target`
  - : リンク先 URL を表示する位置を、閲覧コンテキスト（タブ、ウィンドウ、{{HTMLElement("iframe")}}）の名前として指定します。URL の読み込み先を示す特殊なキーワードは以下の通りです。
    - `_self`: 現在の閲覧コンテキストです。（デフォルト）
    - `_blank`: 通常は新しいタブですが、ブラウザーの設定によっては新しいウィンドウを開く場合があります。
    - `_parent`: 現在の閲覧コンテキストの親コンテキストです。親がない場合は `_self` と同じように動作します。
    - `_top`: 最上位の閲覧コンテキストです。具体的には、現在のコンテキストの祖先である最上位のコンテキストです。祖先がない場合は `_self` と同じように動作します。

- `type`
  - : リンク先 URL の形式を {{Glossary("MIME type", "MIME タイプ")}}で示します。組み込みの機能はありません。

## 例

### 基本的な使い方

この例では、[ガンマ関数](https://en.wikipedia.org/wiki/Gamma_function)を MathML でマークアップします。数式の各部分を Wiki ページ上の対応する節にリンクするため、複数の MathML `<a>` 要素を使用しています。

#### MathML

```html live-sample___mathml-a
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"
  ><semantics
    ><mrow
      ><a href="https://en.wikipedia.org/wiki/Gamma_function"
        ><mrow
          ><mi mathvariant="normal">Γ</mi><mo stretchy="false">(</mo><mi>t</mi
          ><mo stretchy="false">)</mo></mrow
        ></a
      ><mo>=</mo
      ><a href="https://en.wikipedia.org/wiki/Gamma_function#Main_definition"
        ><mrow
          ><msubsup
            ><mo>∫</mo><mn>0</mn><mrow><mo>+</mo><mn>∞</mn></mrow></msubsup
          ><msup
            ><mi>x</mi><mrow><mi>t</mi><mo>−</mo><mn>1</mn></mrow></msup
          ><msup
            ><mi>e</mi><mrow><mo>−</mo><mi>x</mi></mrow></msup
          ><mi>d</mi><mi>x</mi></mrow
        ></a
      ><mo>=</mo
      ><a
        href="https://en.wikipedia.org/wiki/Gamma_function#Euler's_definition_as_an_infinite_product"
        ><mrow
          ><mfrac><mn>1</mn><mi>t</mi></mfrac
          ><munderover
            ><mo>∏</mo><mrow><mi>n</mi><mo>=</mo><mn>1</mn></mrow
            ><mn>∞</mn></munderover
          ><mfrac
            ><msup
              ><mrow
                ><mo>(</mo
                ><mrow
                  ><mn>1</mn><mo>+</mo><mfrac><mn>1</mn><mi>n</mi></mfrac></mrow
                ><mo>)</mo></mrow
              ><mi>t</mi></msup
            ><mrow
              ><mn>1</mn><mo>+</mo><mfrac><mi>t</mi><mi>n</mi></mfrac></mrow
            ></mfrac
          ></mrow
        ></a
      ><a href="https://en.wikipedia.org/wiki/Asymptotic_analysis#Definition"
        ><mo>∼</mo></a
      ><a href="https://en.wikipedia.org/wiki/Gamma_function#Stirling's_formula"
        ><mrow
          ><msqrt
            ><mfrac
              ><mrow><mn>2</mn><mi>π</mi></mrow
              ><mi>t</mi></mfrac
            ></msqrt
          ><msup
            ><mrow
              ><mo>(</mo><mfrac><mi>t</mi><mi>e</mi></mfrac
              ><mo>)</mo></mrow
            ><mi>t</mi></msup
          ></mrow
        ></a
      ></mrow
    ></semantics
  ></math
>
```

```css hidden live-sample___mathml-a
math {
  font-size: 4vw;
}
```

#### 結果

{{EmbedLiveSample("mathml-a", "100%", "200")}}

## 技術的な概要

<table class="properties">
  <tr>
    <th scope="row">
      <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles">暗黙の ARIA ロール</a>
    </th>
    <td>
      <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/generic_role">
        <code>generic</code>
      </a>
    </td>
  </tr>
  <tr>
    <th scope="row">DOM インターフェイス</th>
    <td>{{domxref("MathMLAnchorElement")}}</td>
  </tr>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MathMLAnchorElement")}}
