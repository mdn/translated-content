---
title: object から iframe まで — 一般的な埋め込み技術
short-title: 埋め込み技術
slug: Learn_web_development/Core/Structuring_content/General_embedding_technologies
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

そろそろ、画像、動画、音声を含め、ウェブページに何かを埋め込むコツを実際に使用されていることでしょう。この点では、少し横道にそれて、様々な種類のコンテンツをウェブページに埋め込むことができる要素、{{htmlelement("iframe")}}、{{htmlelement("embed")}}、{{htmlelement("object")}} を見てみたいと思います。これらの要素を使用すると、他のウェブページや PDF ファイルなどの外部リソースを埋め込むことができます。

<table>
  <tbody>
    <tr>
      <th scope="row">前提条件:</th>
      <td>
        <a
          href="/ja/docs/Learn_web_development/Getting_started/Environment_setup/Installing_software"
          >インストール済みの基本的なソフトウェア</a
        >、基本的な
        <a
          href="/ja/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files"
          >ファイル操作</a
        >の知識、 HTML の基礎知識になじんでいること（<a href="/ja/docs/Learn_web_development/Core/Structuring_content"
          >HTML を始めよう</a
        >にあるような）、およびこのモジュールの前の記事。
      </td>
    </tr>
    <tr>
      <th scope="row">目的:</th>
      <td>
        {{htmlelement("object")}}, {{htmlelement("embed")}}, {{htmlelement("iframe")}} を使用して、ウェブページに PDF 文書や他のウェブページなどのアイテムを埋め込む方法を学ぶ。
      </td>
    </tr>
  </tbody>
</table>

## 埋め込みの略歴

一昔前のウェブでは、ウェブサイトを作成する際に**フレーム**がよく使用されていました。これは、ウェブサイトの小さな部分を個々の HTML ページに格納したものです。フレームは**フレームセット**と呼ばれるマスター文書に埋め込まれており、表の列や行のサイズを指定するように、画面の内側へフレームを配置する領域を指定することができました。 90 年代半ばから後半にかけては、このフレームセットはクールなものの代表格で、ウェブページを小さな塊に分割して保有した方が、ダウンロード速度が向上するという証拠もありました（当時はネットワーク接続が非常に遅かったので特に顕著でした）。しかし、多くの問題があり、ネットワーク速度が速くなるにつれて、積極的な利点よりもはるかに大きくなったため、現在では使用されているのを見ることはありません。

少し後で（90 年代後半から 2000 年代前半）、[Java アプレット](/ja/docs/Glossary/Java)や [Flash](/ja/docs/Glossary/Adobe_Flash) のようなプラグイン技術がとても普及し、これらの技術によってウェブ開発者は、動画やアニメーションなどの HTML だけでは得られないリッチコンテンツをウェブページに組み込むことができるようになりました。これらの技術を埋め込むには、 {{htmlelement("object")}} や、あまり使用されない {{htmlelement("embed")}} といった要素があり、当時はとても有用なものでした。その後、アクセシビリティ、セキュリティ、ファイルサイズなど、多くの問題を保有したため、流行遅れになったのです。最近では、主要なブラウザーは Flash などのプラグインに対応していません。

最後に、 {{htmlelement("iframe")}} 要素が（{{htmlelement("canvas")}} や {{htmlelement("video")}} などのコンテンツを埋め込む他の方法と一緒に）登場しました。これは、ウェブ文書全体を別の文書の中に、まるで {{htmlelement("img")}} や他の要素のように埋め込む方法を提供しており、今日も定期的に使用されています。

歴史の勉強はここまでにして、次にこれらのいくつかを使用する方法を見ていきましょう。

## 古典的埋め込みの用途の実践

この記事では、埋め込み技術がどのような用途に有益であるかをすぐに理解していただけるよう、さっそく演習に取り掛かります。ネットの世界では [YouTube](https://www.youtube.com/) がとても有名ですが、その共有機能が利用できることを知らない人がたくさんいます。

1. まず最初に、[MDN Playground](/ja/play) を開いてください。
2. それでは、YouTube が {{htmlelement("iframe")}} を使用して任意のページに動画を埋め込むことができる方法を説明します。
   1. まず、YouTubeにアクセスして、気に入った動画を探します。
   2. 動画の下に \[共有] ボタンがあるので、これを選択すると共有オプションが表示されます。
   3. \[埋め込む] ボタンを選択すると、いくつかの `<iframe>` コードが指定されます - これをコピーしてください。
   4. Playground の HTML ペインに貼り付け、出力に結果が表示されるのを確認してください。
3. ボーナスポイントとして、Playground の中に [Google マップ](https://www.google.com/maps/)を埋め込むこともできます。
   1. Google マップへ行き、好きな地図を見つけます。
   2. UI の左上にある「ハンバーガーメニュー」（3 本の水平線）をクリックします。
   3. \[地図を共有または埋め込む] オプションを選択します。
   4. \[地図を埋め込む] オプションを選択します。これは、`<iframe>` コードをいくつか提供します。これをコピーします。
   5. Playground の HTML ペインに貼り付け、出力に結果が表示されるのを確認してください。

間違えた場合は、Playground の _Reset_ ボタンを使用していつでもリセットできます。

## iframe を使用したウェブページの埋め込み

簡単で楽しかったでしょう？ {{htmlelement("iframe")}} 要素は、他のウェブ文書を現在の文書に埋め込むことができるように設計されています。これは、直接制御できない可能性のある第三者のコンテンツをウェブサイトに組み込むのに適していて、独自のバージョンを実装する必要はありません — オンライン動画プロバイダーの動画、 [Disqus](https://disqus.com/) のようなコメントシステム、オンライン地図プロバイダーの地図、広告バナーなど。このコースで使用しているライブ編集可能な例も、`<iframe>` を使用して実装されています。

`<iframe>` 要素を使用する前に、いくつかのセキュリティ上の懸念があります。
例えば、{{htmlelement("iframe")}} 要素を使用して、MDN 用語集をウェブページに記載するために、次のコード例のようなことを試みるとします。
下記のコードをページに追加した場合、用語集ページではなく、エラーメッセージが表示されることに驚くかもしれません。

```html
<iframe
  src="https://developer.mozilla.org/en-US/docs/Glossary"
  width="100%"
  height="500"
  allowfullscreen
  sandbox>
</iframe>
```

```css
iframe {
  border: none;
}
```

ブラウザーでコンソールを見ると、次のようなエラーメッセージが表示されているはずです。

```plain
Refused to display 'https://developer.mozilla.org/' in a frame because it set 'X-Frame-Options' to 'deny'.
```

後述の[セキュリティ](#セキュリティ上の懸念)の節では、このエラーが発生する原因について詳しく説明していますが、最初のうちは、このコードが何を行っているのかを見ていきましょう。

この例には、`<iframe>` の使用に必要な基本的な要素が含まれています。

- [`border: none`](/ja/docs/Web/CSS/Reference/Properties/border)
  - : 使用した場合、`<iframe>` は周囲の境界線なしで表示されます。そうでない場合、既定では、ブラウザーは `<iframe>` を境界線付きで表示します（これは一般的に望ましくありません）。
- [`allowfullscreen`](/ja/docs/Web/HTML/Reference/Elements/iframe#allowfullscreen)
  - : 設定されている場合、`<iframe>` は、[全画面 API](/ja/docs/Web/API/Fullscreen_API) を使用して全画面モードにすることができます（この記事の範囲外です）。
- [`src`](/ja/docs/Web/HTML/Reference/Elements/iframe#src)
  - : この属性は、 {{htmlelement("video")}} や {{htmlelement("img")}} と同様に、埋め込む文書の URL を指すパスを含んでいます。
- [`width`](/ja/docs/Web/HTML/Reference/Elements/iframe#width) と [`height`](/ja/docs/Web/HTML/Reference/Elements/iframe#height)
  - : これらの属性は、 iframe の幅と高さを指定します。
- [`sandbox`](/ja/docs/Web/HTML/Reference/Elements/iframe#sandbox)
  - : この属性は、他の `<iframe>` の機能よりも若干現代的なブラウザー(たとえば、IE 10 以上)で機能し、高度なセキュリティ設定を要求します。これについては、次のセクションで詳しく説明します。

> [!NOTE]
> 速度を向上させるためには、メインコンテンツの読み込みが完了した後に iframe の `src` 属性を JavaScript で設定することをお勧めします。これにより、ページがより早く使用できるようになり、公式ページの読み込み時間が短縮されます（重要な {{glossary("SEO")}} の測定基準）。

### セキュリティの考慮事項

上記で、セキュリティに関する懸念について触れましたが、ここでもう少し詳しく説明します。私たちは、この内容を最初から完璧に理解してもらうことを期待しているわけではありません。ただ、この懸念に気づいてもらい、経験を積んで `<iframe>` を実験や業務で使用することを考え始めたときに、参考になるような情報を提供したいだけなのです。また、怖がって `<iframe>` を使用しないようにする必要はなく、ただ注意する必要があるだけです。続きを読んでください...

ブラウザーメーカーやウェブ開発者は、 iframe がウェブ上の悪意ある人物（しばしば**ハッカー**、またはより正確には**クラッカー**と呼ばれます）の共通のターゲット（公式の用語: **攻撃ベクター**）であるということを苦労して学びました。悪意ある人物は、あなたのウェブページを悪意を持って改ざんすることや、ユーザー名やパスワードなどの機密情報を明らかにするなど、人を騙し望んでいないことを行います。このため、仕様技術者とブラウザー開発者は、`<iframe>` をより安全にするためのさまざまなセキュリティメカニズムを開発しました。また、考慮すべき最善の措置もあります。これらのいくつかを以下で説明します。

> [!NOTE]
> [クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)は、ハッカーが目に見えない iframe を文書に埋め込んだり（文書を自分の悪意のあるウェブサイトに埋め込んだり）して、ユーザーの操作を乗っ取るための一般的な iframe 攻撃の一種です。これは、ユーザーを誤解させたり機密データを盗む一般的な方法です。

簡単な例ですが、先ほど紹介した例をブラウザーに読み込んでみましょう。Github に[ライブ](https://mdn.github.io/learning-area/html/multimedia-and-embedding/other-embedding-technologies/iframe-detail.html)が公開されています（[ソースコード](https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/other-embedding-technologies/iframe-detail.html)も参照してください）。実際にページに何も表示されませんが、[ブラウザーの開発者ツール](/ja/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools)のコンソールに、理由を示すメッセージが表示されます。 Firefox では、`The loading of "https\://developer.mozilla.org/en-US/docs/Glossary" in a frame is denied by "X-Frame-Options" directive set to "DENY"` （フレーム内への `https://developer.mozilla.org/en-US/docs/Glossary` の読み込みは、 X-Frame-Options ディレクティブが "DENY" に設定されているため、拒否されました）というメッセージが表示されます。これは、MDN を作成した開発者が、`<iframe>` 内に埋め込まれないようにウェブサイトのページを提供する設定をサーバーに組み込んだためです（下記の [CSP ディレクティブの設定](#csp_ディレクティブの設定)を参照してください）。これは実に理にかなっています。MDN のページ全体を他のページに埋め込むことは、自分のサイトに埋め込んで自分自身で主張するようなことをしない限り、実に意味がありませんし、また[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)によってデータを盗もうとすることも、どちらも本当に悪いことです。さらに、もしみんながこれをやり始めたら、必要な通信帯域が増え、 Mozilla にたくさん課金されてしまうでしょう。

#### 必要なときのみ埋め込む

第三者のコンテンツを埋め込むことが理にかなっている場合もあります。 — youtube 動画や地図のようなものですが、完全に必要なときに第三者のコンテンツだけを埋め込むのであれば、頭を悩ますことはありません。ウェブセキュリティのための良い経験則は、「慎重すぎることは決してありません。もしあなたがそれを作ったら、とにかくそれをもう一度チェックしてください。他の誰かがそれを作ったら、そうでないと証明されるまでそれは危険です。」ということです。

セキュリティのほかに、知的財産の問題にも注意する必要があります。ほとんどのコンテンツは著作権で保護されており、オフラインでもオンラインでも、予期していないコンテンツ(例えば、[ウィキメディアコモンズ](https://commons.wikimedia.org/wiki/%E3%83%A1%E3%82%A4%E3%83%B3%E3%83%9A%E3%83%BC%E3%82%B8?uselang=ja)のほとんどの画像)でさえもあります。あなたが所有しているか、または所有者があなたに書面による明白な許可を与えていない限り、ウェブページにコンテンツを表示しないでください。著作権侵害に対する罰則は厳しいものです。繰り返しますが、決して慎重すぎることはありません。

コンテンツにライセンスが付与されている場合は、ライセンス条項に従わなければなりません。たとえば、MDN のコンテンツは [CC-BY-SA でライセンス](/ja/docs/MDN/Writing_guidelines/Attrib_copyright_license)されています。つまり、コンテンツを大幅に変更した場合でも、コンテンツを引用する際には、[適切にクレジットを表示する](https://wiki.creativecommons.org/Best_practices_for_attribution)<sup>(英語)</sup>必要があります。

#### HTTPS を使用する

{{Glossary("HTTPS")}} は {{Glossary("HTTP")}} の暗号化されたバージョンで、転送中にコンテンツが読まれたり改ざんされたりする可能性を減らします。

最近では、すべてのコンテンツを HTTPS 経由で配信する必要があります。ブラウザーでは HTTP で配信されるコンテンツに警告を表示することが増えています。HTTPS ページでは HTTP のサブリソースを読み込むことができず、多くのウェブ機能を動作させるには HTTPS が必要です。サイトで HTTPS を有効にするには、セキュリティ証明書をインストールする必要があります。ほとんどのホスティングプロバイダーは既定で HTTPS を提供しているため、自分で証明書を設定する必要はありません。

サイトの HTTPS 対応を自分で設定する必要がある場合、[Let's Encrypt](https://letsencrypt.org/) は、必要な証明書を自動的に作成してインストールするためのツールや手順を提供しています。Apache、Nginx など、多くのウェブサーバーに対応しています。Let's Encrypt のツールは、可能な限りこのプロセスを簡単にするように設計されています。

#### 常に `sandbox` 属性を使用する

攻撃者がウェブサイトで悪事を働く力をできるだけ小さくしたいので、埋め込みコンテンツには「その仕事をするために必要な権限」だけを与えるべきです。もちろん、これは自分自身のコンテンツにも当てはまります。コードが適切に使用できる、あるいはテストのために使用できる、しかしコードベースの残りの部分に（偶然であれ悪意であれ）害を発生させることができない、コードのためのコンテナーは[サンドボックス](<https://ja.wikipedia.org/wiki/サンドボックス_(セキュリティ)>)と呼ばれています。

サンドボックス化されていないコンテンツは、JavaScript の実行、フォームの送信、ポップアップウィンドウの起動などを行うことができます。既定では、前の例で示したように、引数なしの `sandbox` 属性を使用して、利用可能なすべての制限を課す必要があります。

絶対に必要な場合は、権限を（`sandbox=""` 属性値内に） 1 つずつ追加することができます。使用可能なすべてのオプションについては、 [`sandbox`](/ja/docs/Web/HTML/Reference/Elements/iframe#sandbox) のリファレンスの記事を参照してください。重要な注意点の 1 つは、埋め込みコンテンツが埋め込み側のページと同じオリジンである場合、 `sandbox` 属性に `allow-scripts` と `allow-same-origin` の両方を追加しないことです。この場合、埋め込みコンテンツは JavaScript を使用して属性を削除し、再読み込みすることで、サンドボックスを完全に無効にすることができます。

> [!NOTE]
> 攻撃者が欺いて悪意のあるコンテンツ（iframe 外にある）を直接訪問させることができれば、サンドボックスは保護を提供しません。特定のコンテンツが悪意のあるコンテンツ（ユーザー生成コンテンツなど）である可能性がある場合は、別の{{glossary("domain","ドメイン")}}からメインサイトへ配信してください。

#### CSP ディレクティブの設定

{{Glossary("CSP")}} は **[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Guides/CSP)** の略で、HTML 文書のセキュリティを強化するために設計された[一連の HTTP ヘッダー](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)（ウェブサーバーから配信されたときにウェブページとともに送信されるメタデータ）を提供します。`<iframe>` を保護する場合、[適切な X-Frame-Options ヘッダーを送信するようにサーバーを構成](/ja/docs/Web/HTTP/Reference/Headers/X-Frame-Options)できます。これにより、他のウェブサイトがそのウェブページにあなたのコンテンツを埋め込むのを防ぐことができます（[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)や他の攻撃のホストを可能にする）。以前に見たように、これはまさに MDN 開発者が行ったことです。

> [!NOTE]
> Frederik Braun 氏の投稿 [X-Frame-Options セキュリティヘッダーについて](https://blog.mozilla.org/security/2013/12/12/on-the-x-frame-options-security-header/)（英語）で、このトピックの背景情報を読むことができます。明らかに、これは、この記事の説明の範囲外です。

## \<embed> 要素と \<object> 要素

{{htmlelement("iframe")}} と同様に、{{htmlelement("embed")}} 要素や {{htmlelement("object")}} 要素も外部コンテンツを埋め込むことができます。埋め込むコンテンツによっては、ブラウザーが埋め込みコンテンツ用の完全な閲覧コンテキストを作成する必要がないため、より軽量な選択肢になります。

過去には、これらの要素は {{Glossary("Adobe Flash")}} のようなブラウザーのプラグインによって処理されるコンテンツを埋め込むためにも使用されましたが、この技術は現在では時代遅れであり、現代のブラウザーは対応していません。現在では、ほとんどの使用例を、より多くのセキュリティ機能を提供する `<iframe>` で代替できます。

これらの要素で外部コンテンツを埋め込む必要がある場合は、最低限次のような情報が必要になります。

<table class="standard-table no-markdown">
  <thead>
    <tr>
      <th scope="col"></th>
      <th scope="col">{{htmlelement("embed")}}</th>
      <th scope="col">{{htmlelement("object")}}</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>埋め込みコンテンツの {{glossary("URL")}}</td>
      <td><a href="/ja/docs/Web/HTML/Reference/Elements/embed#src"><code>src</code></a></td>
      <td><a href="/ja/docs/Web/HTML/Reference/Elements/object#data"><code>data</code></a></td>
    </tr>
    <tr>
      <td>
        埋め込みコンテンツの<em>正確な</em>{{glossary("MIME type", 'メディア種別')}}
      </td>
      <td><a href="/ja/docs/Web/HTML/Reference/Elements/embed#type"><code>type</code></a></td>
      <td><a href="/ja/docs/Web/HTML/Reference/Elements/object#type"><code>type</code></a></td>
    </tr>
    <tr>
      <td>
        埋め込みコンテンツのボックスの幅と高さ（CSS ピクセル単位）
      </td>
      <td>
        <a href="/ja/docs/Web/HTML/Reference/Elements/embed#height"><code>height</code></a><br /><a href="/ja/docs/Web/HTML/Reference/Elements/embed#width"><code>width</code></a>
      </td>
      <td>
        <a href="/ja/docs/Web/HTML/Reference/Elements/object#height"><code>height</code></a><br /><a href="/ja/docs/Web/HTML/Reference/Elements/object#width"><code>width</code></a>
      </td>
    </tr>
    <tr>
      <td>利用不可能なリソースに対する代替として独立した HTML コンテンツ</td>
      <td>対応なし（<code>&#x3C;noembed></code> は廃止）</td>
      <td>
        <code>&#x3C;object></code> の開始・終了タグの間に入れる
      </td>
    </tr>
  </tbody>
</table>

## PDF の埋め込み

ウェブでは、ほとんどのメディアに専用の要素がすでにあります。{{HTMLElement("audio")}}、{{HTMLElement("img")}}、{{HTMLElement("video")}}、{{SVGElement("svg")}}などです。ウェブページ以外で、`<iframe>`、`<object>`、`<embed>` 要素の主な用途は、PDF 文書を埋め込むことです。

現在のブラウザーはすべてネイティブの PDF レンダラーを備えています。これらのレンダラーは実行可能なコンテンツをすでにサンドボックス化しているため、PDF の埋め込みは既定で一般的に安全です。`<iframe>` を使用する場合は、`sandbox` 属性を指定する必要はありません。むしろ、`sandbox` を追加すると PDF ビューアーが動作しなくなる可能性があります。

ページに PDF プレビューが必要な場合は、必要な機能に応じて要素を選択してください。

- {{htmlelement("iframe")}} 要素を最初に選択すべきです。[`loading="lazy"`](/ja/docs/Web/HTML/Reference/Elements/iframe#loading) や [`referrerpolicy`](/ja/docs/Web/HTML/Reference/Elements/iframe#referrerpolicy) などの制御機能を提供します。
- リソースがレンダリングされない場合に代替コンテンツが必要な場合にのみ、{{htmlelement("object")}} を使用してください。
- {{htmlelement("embed")}} 要素には、PDF プレビューに利点はありません。

ブラウザーの PDF ビューアーは独自のサンドボックスをすでに提供しているため、要素にサンドボックス化は必要ありません。むしろ、`sandbox` を追加すると PDF ビューアーが動作しなくなる可能性があります。[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Guides/CSP)を使用する場合、`<iframe>` のソースは {{CSP("frame-src")}}、`<object>` と `<embed>` のソースは {{CSP("object-src")}}によって制御されます。`object-src` のリファレンスページにあるように、一般に `object-src 'none'` を指定すべきです。その場合、実行可能な選択肢は `<iframe>` だけになります。

次に、PDF をページに埋め込む `<object>` の例を見てみましょう。

```html
<object data="my-pdf.pdf" type="application/pdf" width="800" height="1200">
  <p>
    PDF プレビューを利用できません。
    <a href="my-pdf.pdf">PDF ファイルを開いてください。</a>
  </p>
</object>
```

PDF は紙とデジタルの間の必要な足がかりでしたが、多くの[アクセシビリティ上の課題](https://webaim.org/techniques/acrobat/acrobat)（英語）があり、小さな画面では読みにくい場合があります。まだいくつかのサークルで人気がある傾向がありますが、ウェブページに埋め込むのではなく、ダウンロードしたり、別のページで読むことができるように、リンクする方がはるかに優れています。

## まとめ

ウェブ文書に他のコンテンツを埋め込むという話題は、すぐに複雑になりがちです。そこでこの記事では、関連する技術のより高度な機能のいくつかを示唆しつつ、すぐに関連性が感じられるような、シンプルで身近な方法でそれを紹介しようと試みました。はじめのうちは、地図や動画のようなサードパーティーのコンテンツをページに記載する以上の目的で、埋め込みを使用することはあまりないと思われます。しかし、経験を積むにつれて、より多くの使用方法を見つけることができるようになるはずです。

ここで説明したもの以外にも、外部コンテンツの埋め込みを含む他の多くの技術があります。以前の記事では {{htmlelement("video")}}、{{htmlelement("audio")}}、{{htmlelement("img")}} などいくつかを見ましたが、JavaScript で生成された 2D および 3D グラフィックの場合は {{htmlelement("canvas")}}、ベクターグラフィックス埋め込む場合は {{SVGElement("svg")}} など、他にも見い出されるものがあります。
