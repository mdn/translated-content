---
title: ウェブサイトの公開
short-title: 公開
slug: Learn_web_development/Getting_started/Your_first_website/Publishing_your_website
l10n:
  sourceCommit: 2a563c927890794b513523649ccfbbe48d336465
---

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/Adding_interactivity", "Learn_web_development/Getting_started/Web_standards", "Learn_web_development/Getting_started/Your_first_website")}}

ウェブサイトを構成するコードやファイルの整理が終わったら、それをオンラインで公開して、人々が見つけられるようにする必要があります。この記事では、[サンプルウェブサイト](/ja/docs/Learn_web_development/Getting_started/Your_first_website/What_will_your_website_look_like)をオンラインに公開する方法を説明します。

<table>
  <tbody>
    <tr>
      <th scope="row">前提条件:</th>
      <td>
        コンピューターのオペレーティングシステム、ウェブサイトを構築する際に使用する基本ソフトウェア、およびファイルシステムに概ね慣れておくこと。
      </td>
    </tr>
    <tr>
      <th scope="row">学習成果:</th>
      <td>
        <ul>
          <li>ウェブサイトを公開すべき基本的なツールと概念 — ホスト、ドメイン、 FTP プログラム。</li>
          <li>他のホストオプションにはどのようなものがあるか。例えば、GitHub や CodePen など。</li>
          <li>GitHub Pages を使用したウェブサイトの公開。</li>
          <li>ホスティング、支払方法、ウェブサイトをオンラインで公開する方法。</li>
          <li>ドメインの登録方法。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## 選択肢

ウェブサイトの公開にはさまざまな方法があるため、複雑なテーマです。この記事では、最も一般的な方法を説明します。

- ホスティングとドメイン名を取得する（小規模なプロジェクトでは低コスト）
- ウェブベースの IDE を使用する（基本的なウェブサイトでは無料）
- オンライン公開ツールを使用する（基本的なウェブサイトでは無料）

## ホスティングとドメイン名を取得する

コンテンツやウェブサイトの外観をより自由に制御するために、プロフェッショナルや企業の多くはウェブホスティングとドメイン名を購入します。

- ウェブホスティングとは、ホスティング会社の[ウェブサーバー](/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_web_server)上のファイルスペースを借りることです。ウェブサイトのファイルはウェブサーバーに置きます。ウェブサーバーは、ウェブサイトのコンテンツを訪問者に提供します。基本的な静的ファイルのホスティングでは無料のウェブホスティングサービスもあれば、月額で小額（たとえば 5～10 ドル）の料金を請求するものもあります。
- [ドメイン名](/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name)は、`https://www.mozilla.org` や `https://www.bbc.co.uk` のように、ウェブサイトを見つけるための固有のウェブアドレスです。ドメイン名は、**ドメインレジストラー**から必要な年数だけ借りることができます。通常、ドメイン名は年間 5～15 ドルです。価格は次の要因によって異なります。
  - トップレベルドメインレジストリー: `.com`、`.org`、`.io` などのトップレベルドメイン (TLD) は、レジストラーの料金を設定する異なるレジストリーによって管理されています。一部の国では、レジストリー料金を収入源として高い価格を設定しています。`.io` や `.ai` などの人気の TLD は、標準的な `.com` よりもはるかに高額になる場合があります。
  - レジストラーの価格設定: 一部のレジストラーは特定のドメイン名を高く売る場合があります。たとえば、需要と供給によって同じ TLD がレジストラーごとに異なる価格になる場合があります。また、特に `ai.com` のような短い名前では、一部の「プレミアム」ドメイン名はより高額になる場合があります。
  - ドメイン名に関連するサービス: 一部のレジストラーは、初年度のみ割引価格で更新時に値上げする価格や、レジストラーが提供するメールサービスなどの追加オプションを提供しています。

ウェブホスティングとドメイン名を同じ会社から取得すると、自動的に関連付けられる場合があります。ただし、別々の会社から取得したり、ホスティングを変更したりする場合は、ドメイン名を正しいサーバーに関連付けるように、ドメイン名が示すウェブアドレスをブラウザーに入力したときにウェブサイトが表示されるように設定する必要があります。ホスティングプロバイダーは、`my-app.pages.dev` や `my-app.github.io` のようなドメインのサブドメイン、または公開 IP アドレスの形でウェブアドレスを提供します。DNS レコードを設定して、A レコードまたは CNAME レコードを追加します。

### ホスティングとドメイン名を見つけるためのヒント

- MDN は、特定の商用ホスティング会社やドメイン名レジストラーを推奨していません。ホスティング会社やレジストラーを見つけるには、「ウェブホスティング」や「ドメイン名」で検索してください。すべてのレジストラーに、希望するドメイン名が利用可能か確認する機能があります。
- 自宅やオフィスの{{Glossary("ISP", "インターネットサービスプロバイダー")}}が、小規模なウェブサイト向けに限定的なホスティングを提供している場合があります。利用可能な機能は限定的ですが、最初の実験には十分な場合があります。
- [Neocities](https://neocities.org/)、[Google Sites](https://sites.google.com/)、[WordPress](https://wordpress.com/) のような無料サービスもあります。利用範囲は限定される場合がありますが、最初の実験には十分です。

## サーバーへの公開

企業は、静的ファイルをウェブサーバーに転送するためにさまざまな仕組みを使用します。多くの企業では複数の選択肢があります。代表的なものには、[(S)FTP クライアント](/ja/docs/Glossary/FTP)や [RSync](https://ja.wikipedia.org/wiki/Rsync) の使用、ウェブサイトのソースコードを [GitHub リポジトリー](https://github.com/)に保管し、ホスティング会社にソースコードを取得して必要に応じてビルドし公開するアクセス権を付与する方法があります。

以降の節で、(S)FTP と RSync について詳しく説明します。

### (S)FTP

各オペレーティングシステムには、ファイルマネージャーの一部として (S)FTP クライアントが含まれています。Windows エクスプローラー、Nautilus（一般的な Linux ファイルマネージャー）、Mac Finder はすべてこの機能を備えています。ただし、サーバーパスワードを保存できる専用の (S)FTP クライアントを選ぶ人もよくいます。ローカルディレクトリーとリモートディレクトリーを左右に並べて表示できます。

(S)FTP クライアントをインストールする場合は、次のような信頼性が高く無料の選択肢があります。すべてのプラットフォーム向けの [FileZilla](https://filezilla-project.org/)、Windows 向けの [WinSCP](https://winscp.net/eng/index.php)、Mac または Windows 向けの [Cyberduck](https://cyberduck.io/) などです。

一般に、ホスティングプロバイダーから FTP 接続のための次のような情報が提供されます。

> - SFTP サーバー: `sftp://demozilla.examplehostingprovider.net`
> - ユーザー名: `demozilla`
> - パスワード: `quickbrownfox`
> - ポート: `5548`
> - ウェブ上に公開するには、ファイルを `Public/htdocs` ディレクトリーに置きます。

選択したクライアントでこの情報をどこに入力するかは、クライアントのドキュメントを参照してください。

接続すると、(S)FTP クライアントは通常、リモート FTP サーバーのファイルシステムを表示する単一ペインビュー、または片側にリモート、反対側にローカルのファイルシステムを表示する2ペインビューを提供します。情報の表示方法にかかわらず、通常はローカルのサイトファイルをリモート側にドラッグ＆ドロップして、正しい場所に置きます。前述のように、（少なくとも静的ファイルの場合の）既定の場所は通常 `Public/htdocs` です。

### Rsync

{{Glossary("Rsync")}} はローカルとリモートの間でファイルを同期するツールです。通常はコマンドラインで使用されるため、(S)FTP より高度なツールとされていますが、Windows と macOS 向けの [Acrosync](https://acrosync.com/mac.html)、すべてのプラットフォーム向けの [Grsync](https://www.opbyte.it/grsync/) などの GUI クライアントもあります。

基本的なコマンドは次の形です。

```bash
rsync [-options] -e "ssh [SSH DETAILS GO HERE]" SOURCE user@x.x.x.x:DESTINATION
```

- `-options` はダッシュに続く 1 文字以上のオプションです。たとえば、詳細なエラーメッセージには `-v`、バックアップを作成するには `-b` を使用します。完全な一覧は [rsync man page](https://linux.die.net/man/1/rsync) を参照してください（「Options summary」を検索してください）。
- `-e "ssh [SSH DETAILS GO HERE]"` は、保護された接続を提供する SSH の詳細を含みます。
- `SOURCE` は、ファイルをコピー元とするローカルファイルまたはディレクトリーへのパスです。
- `user@` は、ファイルをコピー先のリモートサーバー上のユーザーの資格情報です。
- `x.x.x.x` はリモートサーバーの IP アドレスです。
- `DESTINATION` は、ディレクトリーやファイルをリモートサーバー上でコピーする場所へのパスです。

このような詳細はホスティングプロバイダーから提供されます。

詳細とその他の例:

- [How to Use Rsync to Copy/Sync Files Between Servers](https://www.atlantic.net/vps-hosting/how-to-use-rsync-copy-sync-files-servers/) を参照してください。
- 必要事項の詳細は [How To Copy Files With Rsync Over SSH](https://www.digitalocean.com/community/tutorials/how-to-copy-files-with-rsync-over-ssh) にあります。

## CodePen などのウェブベースの IDE の利用

ウェブサイト開発環境をエミュレートするウェブアプリは多数あり、HTML、CSS、JavaScript を記述すると、レンダリングした結果を出力ペインに表示できます。一般的に、これらのツールは使いやすく、学習やコード共有（たとえば別のオフィスにいる同僚と技術を共有したり、デバッグの助けを求めたりする場合）に適しており、基本機能については無料です。レンダリングされたページは固有のウェブアドレスでホスティングされます。ただし、機能は限られており、これらのアプリは画像などのアセットをホスティングする領域を提供しないことがよくあります。

いくつか試して、どれが最も合うか確認してください。

- [Scrimba](https://scrimba.com/new?via=mdn) <sup>[_MDN 学習パートナー_](/ja/docs/MDN/Writing_guidelines/Learning_content#パートナーリンクと埋め込み)</sup>
- [JSFiddle](https://jsfiddle.net/)
- [JSBin](https://jsbin.com/)
- [CodePen](https://codepen.io/)

## オンライン公開ツールの利用

ウェブサイトをオンライン公開できるツールがあります。

- [GitHub](https://github.com/) は「ソーシャルコーディング」サイトです。[Git](https://git-scm.com/) **バージョン管理システム**にコードリポジトリーをアップロードして保存できます。その後、コードプロジェクトで共同作業できます。既定でオープンソースなので、世界中の誰も GitHub のコードを見つけて利用、学習、改善できます。[GitHub Pages](https://pages.github.com/) は、ウェブサイトのコードをウェブ上で公開できる便利な機能です。
- [Netlify](https://www.netlify.com/) は、GitHub リポジトリーから直接静的ウェブサイトをホスティングできるウェブホスティングプラットフォームです。デプロイプレビュー、サーバーレス関数、フォーム処理などの追加機能もいくつか提供しています。

これらのオプションは、一般的に機能が限定された無料プランがあります。

## 推奨する方法

初心者の場合は、使いやすさから GitHub Pages をおすすめします。

1. アカウントをお持ちでない場合は、[GitHub に登録](https://github.com/)してください。
2. [サイト用リポジトリーの作成](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#creating-a-repository-for-your-site)にある手順に従って、サイトを保存するリポジトリーを作成します。
3. GitHub UI を使用して、新しいリポジトリーにサイトファイルをアップロードします。[GitHub リポジトリーへのファイルの追加](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository#adding-a-file-to-a-repository-on-github)で手順を確認できます。
4. リポジトリーを GitHub Pages でコンテンツを公開するように設定します。手順は[ブランチから公開](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-from-a-branch)を参照してください。
5. しばらくすると、`https://username.github.io/repositoryname/` にサイトが公開されましたというメモが表示されます。たとえば GitHub ユーザー名が `bobsmith` でリポジトリー名が `my-first-website` の場合、`https://bobsmith.github.io/my-first-website/` にサイトが公開されましたというメモが表示されます。「Visit site」ボタンが表示されるので、クリックするとサイトを閲覧できます。

> [!NOTE]
> 独自ドメインをお持ちで、それを GitHub Pages サイトに関連付けたい場合は、[GitHub Pages サイトのカスタムドメインを設定する](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)ガイドを参照してください。

## 参考文献

- [ウェブサーバーとは何か](/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_web_server)
- [ドメイン名を理解する](/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name)
- [Deploy a Website](https://www.codecademy.com/learn/deploy-a-website): Codecademy の良いチュートリアルで、もう少し詳しく追加のテクニック含めて示しています。

{{PreviousMenuNext("Learn_web_development/Getting_started/Your_first_website/Adding_interactivity", "Learn_web_development/Getting_started/Web_standards", "Learn_web_development/Getting_started/Your_first_website")}}
