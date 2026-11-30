---
title: "Deer Park Alpha の新機能"
slug: Mozilla/Firefox/Releases/1.5/What_s_new_in_1.5_alpha
l10n:
  sourceCommit: f5ea8950d5cc7bc42691e0bb8a3e634160814bac
---

この記事の大部分は [squarefree.com のリリース情報](https://www.squarefree.com/burningedge/releases/) に基づいています（Jesse に感謝します）。

## ウェブ開発者向けの新機能

### HTML

- `tabindex="-1"` を持つ要素をフォーカス可能に
  - : 負の値が設定された `tabindex` 属性を持つ要素は、タブ移動順に含まれていなくてもフォーカス可能になりました。
- `<object>` 要素のフォーム送信
  - : HTML 4 仕様に従い、`<object>` 要素をフォームの一部として送信できるようになりました。

### CSS

- CSS2 の引用符の入れ子
  - : このリリースから、CSS2 の [`quotes`](/ja/docs/Web/CSS/Reference/Properties/quotes) プロパティに完全対応しました。`open-quote` と `close-quote` には、入れ子の深さに応じて適切な引用符が使用されます。
- CSS3 の [`:only-child`](/ja/docs/Web/CSS/Reference/Selectors/:only-child) 擬似クラス
  - : この CSS3 セレクターを使うと、DOM 内で兄弟要素を持たない要素を選択できます。
- CSS3 の段組み
  - : 提案されている [CSS3 複数段組みレイアウト](https://drafts.csswg.org/css-multicol/)草案の実験的な実装です。新聞のような複数段組みの表示を簡単に作成できます。
- CSS3 の `overflow-x` および `overflow-y` プロパティ
  - : これらのプロパティを使うと、水平方向と垂直方向のオーバーフローの動作をある程度個別に制御できます。たとえば、水平方向のオーバーフローを隠し、垂直方向をスクロール可能にできます。
- CSS3 のマウスカーソル
  - : [マウスカーソルの名前](/ja/docs/Web/CSS/Reference/Properties/cursor)にさらに対応しました。
- CSS の `cursor` プロパティで URI 値を使用
  - : Windows、OS/2、Linux (Gtk+ 2.x) では、DOM ノードにポインターを合わせている間、任意の画像をマウスカーソルとして使用できるようになりました。
    Gecko が対応する画像形式であれば、どれでも使用できます。
    （SVG、アニメーション GIF、ANI カーソルには対応していません。）
    この機能の説明は {{CSSxRef("cursor")}} を参照してください。
- `-moz-outline-radius`
  - : CSS アウトラインの角を丸くできるようになりました。
- CSS の `outline` プロパティ
  - : [CSS アウトライン](/ja/docs/Web/CSS/Reference/Properties/outline)を使用できるようになりました。アウトラインは境界線と異なり、ページレイアウトに影響しません。
- CSS 生成コンテンツ内のカウンター
  - : [CSS2 カウンター](/ja/docs/Web/CSS/Guides/Lists)に完全対応しました（実装は現在の CSS 2.1 草案とは一致せず、次期草案に一致します）。これにより、スタイルシートを使ってセクションや見出しなどに自動で番号を付けられます。

### JavaScript と DOM

- Array の追加メソッド
  - : よく使われる処理を簡単に行えるよう、Array オブジェクトに新しいメソッドが追加されました。[JavaScript 1.5 の Array オブジェクト](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array)を参照してください。
- `document.open("text/plain")`
  - : `document.open("text/plain")` で作成した新しい文書に書き込まれたテキストは、HTML ではなくテキストとして扱われるようになりました。そのため改行は保持され、タグは構文解析されません。
- XML Events
  - : "XML Events" は、XML 言語に宣言的なイベントリスナーとイベントハンドラーを組み込む機能を提供する W3C 仕様です。
- keydown のキャンセル
  - : DOM 仕様に従い、keydown イベントをキャンセルすると、対応する keyup および keypress イベントも正しくキャンセルされるようになりました。
- DHTML のアクセシビリティ API
  - : Mozilla では、DHTML の作成者が独自の要素にロールや状態の意味的な情報を追加できるようになり、その情報は MSAA と ATK を介して公開されます。
- DHTML のパフォーマンス改善
  - : DHTML の速度と滑らかさを大幅に向上させる変更がいくつか行われました。

### グラフィック

- SVG 対応
  - : SVG は、解像度に依存しないスケーラブルベクターグラフィックと DOM を提供する W3C 仕様です。このリリースにはネイティブ SVG 対応の技術プレビューが含まれています。現時点では SVG 1.1 Full のサブセットであり、フィルター、宣言型アニメーション、SVG で定義されたフォントなどの機能は含まれていません。
- `<canvas>` 対応
  - : `<canvas>` は、スクリプトで操作してビットマップ画像を動的に作成するための描画領域です。詳しくは[キャンバスを使ったグラフィックの描画](/ja/docs/Web/API/Canvas_API/Tutorial)を参照してください。

### その他

- HTTP/1.1 の 408 レスポンスコードに対応
  - : 408（リクエストタイムアウト）レスポンスコードを受信すると、持続的接続が正しく閉じられ、新しい接続でリクエストが再試行されるようになりました。
- URI を常に UTF-8 で送信
  - : リンク元ページのエンコーディングにかかわらず、URI は常に UTF-8 でサーバーに送信されるようになりました。これにより、ファイル名に非 ASCII 文字を含むサイト上の画像やリンクの問題が修正されます。
- XForms 対応
  - : [W3C の XML Forms](https://www.w3.org/MarkUp/Forms/) 言語では、XML で複雑なフォームを記述できます。また、[XML Schema](https://www.w3.org/XML/Schema) に対するクライアント側の検証や XML の送受信など、通常の HTML フォームにはない機能も備えています。XForms への対応は拡張機能として提供されます。詳しくは [Mozilla XForms プロジェクトページ](https://www-archive.mozilla.org/projects/xforms/) を参照してください。

## 拡張機能開発者向けの新機能

- 履歴の非表示リファラー列
  - : 拡張機能から、ブラウザーの履歴に保存されているページのリファラー情報にアクセスできるようになりました。この機能を使うと、別の形式の履歴表示など、便利な機能を提供できます。[Firefox バグ 128398](https://bugzil.la/128398)

- HTTP 接続の優先度を設定する API
  - : Mozilla のネットワークライブラリーで、`nsISupportsPriority` を使って特定のサーバーへの接続に優先度を設定できるようになりました。[Firefox バグ 278531](https://bugzil.la/278531)

- ユーザーおよび UA スタイルシートを管理する API
  - : 拡張機能から、スタイルシート URI を追加のユーザースタイルシートや UA スタイルシートとして登録できるようになりました。これにより、ウェブページにスタイルを追加する（たとえば XBL バインディングを適用する）ために `userContent.css` を編集する必要がなくなります。[スタイルシートサービスの使用](https://web.archive.org/web/20210413211020/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Using_the_Stylesheet_Service)<sup>(英語)</sup>を参照してください。

- プロキシを設定する API
  - : 拡張機能から、ユーザーに表示される設定に影響を与えずにプロキシ設定を簡単に上書きできるようになりました。`nsIProtocolProxyService`、`nsIProtocolProxyFilter`、`nsIProtocolProxyCallback` を参照してください。[Firefox バグ 282442](https://bugzil.la/282442)

- 動的オーバーレイ
  - : 文書の表示後に XUL オーバーレイを読み込めるようになりました。`nsIDOMXULDocument` を参照してください。[Firefox バグ 282103](https://bugzil.la/282103)

- XML 用 ECMAScript (E4X)
  - : Mozilla の JavaScript エンジンが、XML 用 ECMAScript (E4X) に対応しました。これは言語にネイティブな XML データ型を追加し、一般的な XML 操作のための演算子を提供する ECMA 規格の草案です。[ECMA 仕様](https://ecma-international.org/publications-and-standards/standards/ecma-357/)を参照してください。[Firefox バグ 246441](https://bugzil.la/246441)

- 半透明ウィンドウ (Windows/Linux)
  - : Windows と Linux で、背景が透明な XUL ウィンドウに対応しました。これにより、ウィンドウの背景を通してその下にあるものが見えるようになります。

- User-Agent 文字列へのトークン追加
  - : アプリケーション、拡張機能、ベンダーが互いに上書きすることなく、デフォルト設定を使って User-Agent 文字列にトークンを追加できるようになりました。
    [解説](/ja/docs/Web/HTTP/Reference/Headers/User-Agent)を参照してください。[Firefox バグ 274928](https://bugzil.la/274928)

- ツールキットの chrome レジストリー
  - : chrome の登録機構は、単純なプレーンテキストの登録マニフェストを使うよう大幅に改善され、`chrome.rdf` と `overlayinfo` のキャッシュを保持しなくなりました。
    [Chrome の登録](https://web.archive.org/web/20191029205045/https://developer.mozilla.org/en-US/docs/Mozilla/Chrome_Registration)<sup>(英語)</sup>を参照してください。

- 拡張機能マネージャー
  - : 次の機能が追加されました。
    - プロファイルやアプリケーションの拡張機能ディレクトリー以外に、拡張機能を配置できるようになりました。
    - XPI をプロファイルまたはアプリケーションの拡張機能ディレクトリーに置くことで、拡張機能をインストールできるようになりました。
    - 拡張機能をアンインストールすると、そのフォルダーがプロファイルまたはアプリケーションの拡張機能ディレクトリーから削除されるようになりました。

- 新しい設定バインディング
  - : この[新しいバインディング](https://forums.mozillazine.org/viewtopic.php?t=263028)により、拡張機能の設定ウィンドウを作成しやすくなりました。新しい設定ウィンドウは即時適用に対応しており、Mac と Linux ではデフォルトで有効です。

- 新しいコマンドラインスイッチを実装する API
  - : 拡張機能が複雑なコマンドラインフラグを簡単に処理できるようにする API が導入されました。この API は 1.1 で安定版となり、仕様が凍結される予定です。`nsICommandLine` と `nsICommandLineHandler` インターフェイスを参照してください。

- XTF 対応
  - : 拡張可能タグフレームワーク（XTF）を使うと、JavaScript または C++ で記述された XPCOM コンポーネントにより、Mozilla に新しい名前空間への対応を追加できます。[XTF のホームページ](https://web.archive.org/web/20070527160710/http://www.croczilla.com/xtf)を参照してください。

## ブラウザーの新機能

### 設定の改善

- Linux と Mac での即時適用
  - : 設定ウィンドウでの変更がすぐに適用されるようになりました。これは他の Mac OS X や GNOME アプリケーションで一般的な動作に合わせたものです。この変更は Apple および GNOME のヒューマンインターフェイスガイドラインに準拠しています。
- ダウンロードアクションマネージャーの検索
  - : ファイル拡張子または説明で、ダウンロードアクションマネージャーを検索できるようになりました。
- Cookie マネージャーの検索
  - : Cookie をホスト名またはドメイン名、Cookie 名で検索できるようになりました。また、フラットな一覧ではなく、ホスト名ごとのツリー形式で表示されます。

### 配備

- Firefox MSI パッケージ
  - : 新しい MSI インストールパッケージにより、分散インストールが容易になり、企業環境に Firefox を配備するネットワーク管理者の柔軟性が高まりました。
- プロファイルの `temp` ディレクトリーをローカルファイルシステムに配置
  - : プロファイルの残りのデータをネットワークドライブに置いたまま、ネットワークキャッシュ（訪問済みウェブページのコピー）と XUL の高速読み込みキャッシュ（コンパイル済みのユーザーインターフェイスコード）をローカルディスクに保存できるようになりました。これにより、ネットワーク環境のユーザーのパフォーマンスが向上し、ネットワークトラフィックが減少します。

### その他

- 「無害化」プライバシー機能
  - : 「無害化」機能を使うと、閲覧履歴、Cookie、キャッシュ、保存されたフォーム情報、その他の個人データをすばやく簡単に削除できます。削除する項目はカスタマイズでき、キーボードショートカットまたはメニュー項目から実行できます。
- タブアイコンとしての画像サムネイル
  - : 画像を表示すると、タブアイコンにその画像のサムネイルが表示されるようになりました。
- 戻る/進むの高速化
  - : このとても実験的な機能により、セッション履歴をはるかに速く移動できます。デフォルトでは無効ですが、`browser.sessionhistory.max_viewers` 設定を 0 以外の値にすると、テスト用に有効化できます。
- 匿名 FTP ログイン失敗時の動作
  - : 匿名アクセスに失敗すると、FTP ユーザーにユーザー名とパスワードの入力が求められるようになりました。
- サイトまたは文書の URL に応じて適用する CSS アットルール
  - : 新しい `@-moz-document` ルールにより、CSS を使ってサイトごとにページ上のオブジェクトを対象にできるようになりました。これにより、ユーザースタイルシート（`userContent.css`）にサイト固有のルールを含められます。[David Baron による `www-style` への投稿](https://lists.w3.org/Archives/Public/www-style/2004Aug/0135.html)で、このルールの使用方法が説明されています。
