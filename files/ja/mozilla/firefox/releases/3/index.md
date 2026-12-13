---
title: Firefox 3 開発者向けリリースノート
short-title: Firefox 3
slug: Mozilla/Firefox/Releases/3
l10n:
  sourceCommit: 61912f53d01e935aea926a2226130fb4587414a9
---

Firefox 3 の新機能をひととおり把握したい開発者は、まずこの記事をご覧ください。Firefox 3 に追加された機能を扱う新しい記事を一覧にしています。細かな変更をすべて網羅しているわけではありませんが、主な改善点を知るのに役立ちます。

## Firefox 3 の開発者向け新機能

### ウェブサイトとウェブアプリケーション開発者向け

- [Firefox 3 向けウェブアプリケーションの更新](/ja/docs/Mozilla/Firefox/Releases/3/Updating_web_applications)
  - : Firefox 3 における新機能を活用するためにウェブサイトやウェブアプリケーションで必要となるかもしれない変更についての情報を提供します。
- [オンライン・オフラインイベント](/ja/docs/Web/API/Navigator/onLine)
  - : Firefox 3 は WHATWG のオンライン・オフラインイベントに対応しており、ウェブアプリケーションや拡張機能から、インターネット接続の有無や接続の確立・切断を検出できます。
- [ウェブベースのプロトコルハンドラー](/ja/docs/Web/API/Navigator/registerProtocolHandler)
  - : `navigator.registerProtocolHandler()` メソッドを利用して、ウェブアプリケーションをプロトコルハンドラーとして登録できるようになりました。
- [キャンバスを使用したテキストの描画](/ja/docs/Web/API/Canvas_API/Tutorial/Drawing_text)
  - : Firefox 3 が対応する標準化されていない API を利用して、キャンバス内にテキストを描画できるようになりました。
- [キャンバスの変換への対応](/ja/docs/Web/API/Canvas_API/Tutorial/Transformations#transforms)
  - : Firefox がキャンバスの `transform()` メソッドと `setTransform()` メソッドに対応しました。
- [マイクロフォーマットの使用](/ja/docs/Web/HTML/Guides/Microformats)
  - : Firefox にマイクロフォーマットを扱うための API が実装されました。
- [ドラッグ & ドロップイベント](/ja/docs/Web/API/HTML_Drag_and_Drop_API)
  - : Firefox 3 は、ドラッグの開始時と終了時にドラッグ操作のソースノードへ送られる新しいイベントに対応しています。
- [HTML でのフォーカス管理](/ja/docs/Web/API/Document/hasFocus)
  - : 新しい HTML 5 の `activeElement` 属性と `hasFocus` 属性に対応しています。
- Firefox でのオフラインリソース
  - : Firefox で、ウェブアプリケーションがオフラインの間でも使えるようにするキャッシュリソースをリクエストできるようになりました。
- [Firefox 3 での CSS の改良](https://web.archive.org/web/20210224062716/https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/releases/3/CSS_improvements)<sup>(英語)</sup>
  - : Firefox 3 では、CSS への対応がいくつも改善されています。
- [Firefox 3 での DOM の改良](/ja/docs/Mozilla/Firefox/Releases/3/DOM_improvements)
  - : Firefox 3 は、DOM 実装において、いくつかの Internet Explorer 独自拡張を含む、多くの新機能を提供します。
- [JavaScript 1.8 対応](https://web.archive.org/web/20210224081539/https://developer.mozilla.org/en-US/docs/Archive/Web/JavaScript/New_in_JavaScript/1.8)<sup>(英語)</sup>
  - : Firefox 3 は JavaScript 1.8 に対応しています。
- [EXSLT 対応](/ja/docs/Web/XML/EXSLT)
  - : Firefox 3 は、[XSLT](/ja/docs/Web/XML/XSLT) の拡張である [EXSLT](/ja/docs/Web/XML/EXSLT) の大部分に対応しています。
- [Firefox 3 における SVG の改良](/ja/docs/Mozilla/Firefox/Releases/3/SVG_improvements)
  - : Firefox 3 では、24 を超える新しいフィルターや複数の新しい要素と属性などが追加され、SVG への対応が大幅に強化されました。
- [アニメーション PNG グラフィック](/ja/docs/Web/Media/Guides/Formats/Image_types#apng_animated_portable_network_graphics)
  - : Firefox 3 はアニメーション PNG (APNG) 画像形式に対応しています。

### XUL と拡張機能開発者向け

#### 重要な変更と改良

- [Firefox 3 のための拡張機能の更新](/ja/docs/Mozilla/Firefox/Releases/3/Updating_extensions)
  - : 拡張機能を Firefox 3 に対応させるにあたって必要となることのガイドを提供します。
- [Firefox 3 における XUL の改善](/ja/docs/Mozilla/Firefox/Releases/3/XUL_improvements_in_Firefox_3)
  - : Firefox 3 は、新しいスライドスケール、日付と時刻の選択ウィジェット、スピンボタンを含む、多くの新しい XUL 要素を提供します。
- [Firefox 3 のテンプレート](/ja/docs/Mozilla/Firefox/Releases/3/Templates)
  - : テンプレートは Firefox 3 で大幅に改善されました。主な改善は、独自のクエリープロセッサーを使って、RDF 以外の種類のデータソースも扱えるようになったことです。
- [更新の保護](https://web.archive.org/web/20201031093738/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Extension_Versioning,_Update_and_Compatibility#securing_updates)<sup>(英語)</sup>
  - : ユーザーがアドオンをより安全にアップグレードできるよう、アドオンはインストール前に、保護された方法で更新を取得できる必要があります。[AMO](https://addons.mozilla.org/)<sup>(英語)</sup> でホストされているアドオンは、この方法を自動的に提供します。Firefox 3 へのアップグレード時に保護された更新方法を提供していないアドオンは、自動的に無効化されます。ただし、Firefox は引き続き保護されていない経路で拡張機能の更新を確認し、提供されている更新のインストールを試みます（更新自体も保護された更新方法を提供していない場合、インストールは失敗します）。
- [Places のマイグレーションガイド](https://web.archive.org/web/20200621121524/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places/Places_Developer_Guide)<sup>(英語)</sup>
  - : 既存の拡張機能を Places API に対応させる方法についての記事。
- [Firefox 3 でのダウンロードマネージャーの改良](https://web.archive.org/web/20191009203342/https://developer.mozilla.org/en-US/docs/Archive/Mozilla/Download_Manager_improvements_in_Firefox_3)<sup>(英語)</sup>
  - : Firefox 3 のダウンロードマネージャーでは、複数の進捗リスナーへの対応など、新しい API や改良された API が利用できます。
- `nsILoginManager` の使用
  - : パスワードマネージャーは、新しいログインマネージャーに置き換えられました。
- [埋め込み XBL バインディング](https://web.archive.org/web/20190710111835/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XBL/XBL_1.0_Reference/Elements#binding)<sup>(英語)</sup>
  - : XBL バインディングを別の XML ファイルに記述する代わりに、chrome コードから `data:` URL スキームを使って直接埋め込めるようになりました。
- [拡張機能の説明のローカライズ](https://web.archive.org/web/20210126131244/https://developer.mozilla.org/en-US/docs/Mozilla/Localization/Localizing_extension_descriptions)<sup>(英語)</sup>
  - : Firefox 3 では、アドオンのメタデータをローカライズする新しい方法が導入されました。これにより、アドオンのダウンロード直後や無効時にローカライズされた詳細説明が表示されます。
- [ローカライズと複数形](https://web.archive.org/web/20210619213040/https://developer.mozilla.org/en-US/docs/Mozilla/Localization/Localization_and_Plurals)<sup>(英語)</sup>
  - : Firefox 3 では、新しい PluralForm モジュールが導入されました。このモジュールは、複数のローカライゼーションで単語の複数形を正しく扱うためのツールを提供します。
- [Firefox 3 でのテーマの変更](https://web.archive.org/web/20210518052656/https://developer.mozilla.org/en-US/docs/Archive/Themes/Theme_changes_in_Firefox_3)<sup>(英語)</sup>
  - : Firefox 3 向けのテーマを作成したい方々にとって役立つ注意と情報です。

#### 新しいコンポーネントと機能

- [FUEL Library](https://web.archive.org/web/20210516092241/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Toolkit_API/FUEL)<sup>(英語)</sup>
  - : FUEL は、XPCOM の形式的な手続きを減らし、JavaScript の「モダンな」アイデアを取り入れることで、拡張機能開発者の生産性を高めます。
- [Places](https://web.archive.org/web/20210620103113/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places)<sup>(英語)</sup>
  - : 履歴とブックマークの API は、新しい Places API に完全に置き換えられました。
- [アイドルサービス](https://web.archive.org/web/20210511041145/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIIdleService)<sup>(英語)</sup>
  - : Firefox 3 では、ユーザーが最後にキーを押すかマウスを動かしてからの経過時間を拡張機能が確認できる、新しい `nsIIdleService` インターフェイスが追加されました。
- [ZIP ライター](https://web.archive.org/web/20210619003034/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIZipWriter)<sup>(英語)</sup>
  - : 新しい `nsIZipWriter` インターフェイスによって、拡張機能から ZIP アーカイブを作成できるようになりました。
- [フルページズーム](/ja/docs/Mozilla/Firefox/Releases/3/Full_page_zoom)
  - : Firefox 3 では、テキストのみのズームに加えて、フルページズームが追加されたことで、ユーザー体験が改善されています。
- [XPCOM サイクルコレクターとの連携](https://web.archive.org/web/20210620195127/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Interfacing_with_the_XPCOM_cycle_collector)<sup>(英語)</sup>
  - : XPCOM コードからサイクルコレクターを利用できるようになり、使用されていないメモリーをリークさせずに解放しやすくなりました。
- [スレッドマネージャー](https://web.archive.org/web/20210419232321/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/The_Thread_Manager)<sup>(英語)</sup>
  - : Firefox 3 では、新しい `nsIThreadManager` インターフェイスと、スレッドおよびスレッドイベント用の新しいインターフェイスが提供され、コード内でスレッドを簡単に作成・管理できます。
- [JavaScript モジュール](https://web.archive.org/web/20210531090101/https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules)<sup>(英語)</sup>
  - : Firefox 3 は、共有ライブラリーのように、拡張機能やアプリケーションから読み込んで使える JavaScript モジュールを簡単に作成できる、新しい共有コードモジュール機構を提供します。
- [`nsIJSON` インターフェイス](https://web.archive.org/web/20210514110540/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIJSON)<sup>(英語)</sup>
  - : Firefox 3 には、[JSON](/ja/docs/Glossary/JSON) 文字列の高速なエンコードとデコードに対応する、新しい `nsIJSON` インターフェイスがあります。
- `nsIParentalControlsService` インターフェイス
  - : Firefox 3 は Microsoft Windows Vista の保護者による制限機能に対応し、コードからその機能を利用できるようにします。
- [コンテンツ設定の使用](https://web.archive.org/web/20210314182749/https://developer.mozilla.org/en-US/docs/Archive/Misc_top_level/Using_content_preferences)<sup>(英語)</sup>
  - : Firefox 3 には、任意のサイト固有の設定を取得・設定する新しいサービスが含まれています。拡張機能やコアコードから利用でき、各サイトのユーザー設定を管理できます。
- [プラグインモニタリング](https://web.archive.org/web/20160617124200/https://developer.mozilla.org/en-US/Add-ons/Plugins/Monitoring_plugins)<sup>(英語)</sup>
  - : プラグインシステムに新しいコンポーネントが加わり、プラグイン（例: Macromedia Flash）が処理の実行にかかる時間を測定できるようになりました。

#### 修正されたバグ

- [Firefox 3 で修正された重要なバグ](/ja/docs/Mozilla/Firefox/Releases/3/Notable_bugs_fixed)
  - : この記事は、Firefox 3 で修正されたバグについての情報を提供します。

## エンドユーザー向け新機能

### ユーザー体験

- **より簡単なパスワード管理** - ブラウザーウィンドウ上部に表示される情報バーから、ログイン成功後にパスワードを保存できるようになりました。
- **簡素化されたアドオンのインストール** - アドオンのダウンロードサイトのホワイトリストが削除されたため、サードパーティのダウンロードサイトからも、クリック回数を減らして拡張機能をインストールできるようになりました。
- **新しいダウンロードマネージャー** - ダウンロードしたファイルを見つけやすくなりました。
- **再開可能なダウンロード** - ブラウザーの再起動後や、ネットワーク接続をリセットした後、ダウンロードを再開できるようになりました。
- **フルページズーム** - ［表示］メニューから、あるいはキーボードショートカットを使って、ページのコンテンツ全体を拡大・縮小できるようになりました。文字だけでなく、レイアウト全体や画像も併せて拡大・縮小できます。
- **タブのスクロールとクイックメニュー** - 新しいタブのスクロールとクイックメニュー機能で、目的のタブをより簡単に探せるようになりました。
- **作業の保存と復元** - Firefox 3 は、終了時に現在のタブを保存するかどうか尋ねます。
- **タブを開く動作の最適化** - ブックマークフォルダーをタブに開く際、既存のタブを置き換える代わりに、新しいタブを追加するようになりました。
- **ロケーションバーと検索バーのサイズ調整** - ロケーションバーと検索バーの間にあるシンプルなリサイズハンドルを使って、両方の幅を簡単に変更できるようになりました。
- **テキスト選択の改善** - Ctrl キー（Mac では Command キー）を使って、テキストの複数の範囲を選択できるようになりました。また、テキストをダブルクリックしてドラッグすると、単語ごとに選択できます。トリプルクリックすると段落全体が選択されます。
- **ページ内検索バー** - ページ内検索バーを開くと、現在選択されているテキストが入力された状態になります。
- **プラグイン管理** - アドオンマネージャーでプラグインを個別に無効化できるようになりました。
- **Windows Vista との統合** - Firefox のメニューが Vista のネイティブテーマで表示されるようになりました。
- **Mac OS X との統合** - ダウンロード完了や更新を通知するために [Growl](https://growl.github.io/growl/) に対応しました。
- **スターボタン** - ロケーションバーの新しいスターボタンを使って、ワンクリックでブックマークを追加できるようになりました。もう一度クリックすると、新しいブックマークをフォルダーに整理したり、タグを付けたりできます。
- **タグ** - ブックマークにタグを関連付けて、トピックごとに簡単に分類できるようになりました。
- **ロケーションバーの自動補完** - ロケーションバーにページのタイトルやタグを入力するだけで、履歴やブックマークから目的のページをすばやく探し出せるようになりました。お気に入りアイコン、ブックマーク、タグも併せて表示されるので、それぞれの項目がどこから検索されたのかが分かりやすくなっています。
- **スマートブックマークフォルダー** - Firefox の新しい「スマートブックマークフォルダー」から、最近ブックマークしたりタグを付けたページ、あるいはよく訪れるページにすばやくアクセスできます。
- **ブックマークと履歴の整理** - 統合された新しいブックマークと履歴の管理画面では、複数の表示形式や、よく使う検索語を保存できるスマートフォルダーを使って、履歴やブックマークを簡単に検索できます。
- **ウェブベースのプロトコルハンドラー** - ページ上の `mailto:` リンクを開く際、デスクトップアプリケーションの代わりに、お気に入りのウェブメールサービスなどのウェブアプリケーションを使えるようになりました。他のプロトコルについても同様に対応しています。（なお、ウェブアプリケーションを連携させるには、あらかじめ Firefox に登録する必要があります。）
- **より便利になったダウンロードアクション** - 新しい「アプリケーション」設定パネルでは、様々なファイル形式やプロトコルスキームの処理方法を設定するための、改良されたユーザーインターフェイスを利用できます。
- **ルック＆フィールの改善** - グラフィックとフォントの処理が改良され、ウェブページが画面上でより美しく表示されるようになりました。例えば、テキストがより鮮明に描画され、合字や複雑な文字体系を含むフォントへの対応も向上しています。さらに、Mac と Linux (GNOME) のユーザーは、新しいネイティブな外観と操作感によって、Firefox が各プラットフォームのネイティブアプリケーションらしくなったと感じるでしょう。
- **カラーマネジメントへの対応** - `about:config` で `gfx.color_management.enabled` を設定すると、画像に埋め込まれたカラープロファイルを使って、コンピューターのディスプレイに合うよう Firefox が色を調整します。
- **オフラインへの対応** - ウェブアプリケーションは新機能を活用して、インターネットに接続していないときでも利用できるようになります。

### セキュリティとプライバシー

- **サイト情報をワンクリックで表示** - 訪れたサイトに関する詳しい情報を知りたいときは、ロケーションバーに表示されるサイトアイコンをクリックすると、サイトの所有者を確認できます。サイトの識別情報が目立つように表示され、従来より理解しやすくなりました。
- **悪意のあるソフトウェアからの保護** - ウイルス、スパイウェア、トロイの木馬などの危険なソフトウェア（総称してマルウェアと呼ばれます）をインストールさせることが知られているサイトを訪れると、Firefox 3 は警告を表示します。
- **ウェブ偽装からの保護の強化** - 偽装サイトの疑いがあるページを開くと、そのページの内容と警告を表示する代わりに、専用の警告ページが表示されるようになりました。
- **より分かりやすくなった SSL エラー** - 不正な SSL 証明書に遭遇したときに表示されるエラーの内容がより明確になり、どのような問題が起きているのか分かりやすくなりました。
- **古いアドオンへの対策** - Firefox 3 は、アドオンやプラグインのバージョンを自動的に確認し、古くて保護されていないバージョンを無効化します。
- **アドオン更新の保護** - 保護されていない更新方法を使うアドオンを許可しないことで、アドオンの更新の安全性が向上しました。
- **ウイルス対策ソフトとの統合** - Firefox 3 は、実行可能ファイルのダウンロード時にウイルス対策ソフトへ通知します。
- **Windows Vista の保護者による制限機能への対応** - Firefox 3 は、ファイルのダウンロードを無効にする Vista のシステム全体の保護者による制限設定に対応しています。

### パフォーマンス

- **信頼性** - Firefox 3 は、ブックマーク、履歴、Cookie、個人設定をトランザクション処理に対応したデータベース形式で保存します。これにより、システムがクラッシュしてもデータが失われないよう保護されます。
- **高速化** - Firefox 3 では、画面上の描画処理と、ページレイアウトの処理を行う部分を完全に書き換えることで、パフォーマンスが劇的に向上しました。
- **メモリー使用量の削減** - Firefox 3 では、300 件以上のメモリー「リーク」バグが修正され、リークしたメモリーブロックを自動的に特定して解放する機能も追加されました。これにより、メモリー効率が大幅に向上しています。
