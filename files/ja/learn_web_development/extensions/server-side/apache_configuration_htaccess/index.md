---
title: "Apache Configuration: .htaccess"
short-title: Apache .htaccess
slug: Learn_web_development/Extensions/Server-side/Apache_Configuration_htaccess
l10n:
  sourceCommit: a4ff34eef85ccb654c5c3af7974caba396e8adcf
---

Apache の .htaccess ファイルを使用すると、ユーザーはメインの構成ファイルを変更せずに、管理するウェブサーバーのディレクトリーを構成できます。

これは便利ですが、`.htaccess` ファイルを使用すると Apache の動作が遅くなるため、メインサーバー構成ファイル（通常は `httpd.conf`）にアクセスできる場合は、そのロジックを `Directory` ブロック内に追加した方がよいことに注意が必要です。

.htaccess でできることについての詳細は、Apache HTTPD ドキュメントの [.htaccess](https://httpd.apache.org/docs/current/howto/htaccess.html)<sup>(英語)</sup>を参照してください。

このドキュメントの以下の部分では、`.htaccess` に追加できるさまざまな構成オプションとその動作について説明します。

以下のブロックの多くは、[IfModule](https://httpd.apache.org/docs/2.4/mod/core.html#ifmodule)<sup>(英語)</sup>ディレクティブを使用して、対応するモジュールが適切に構成され、サーバーが読み込んでいる場合にのみブロック内の指示を実行します。これにより、モジュールが読み込まれていない場合のサーバーの停止を防ぐことができます。

## リダイレクト

リソースが一時的または恒久的に移動したことをユーザーに伝える必要がある場合があります。その際は `Redirect` と `RedirectMatch` を使用します。

```apacheconf
<IfModule mod_alias.c>
  # 別のホストの URL にリダイレクト
  Redirect "/service" "http://foo2.example.com/service"

  # 同じホストの URL にリダイレクト
  Redirect "/one" "/two"

  # 同じホストの URL にリダイレクト（同等の指定）
  Redirect temp "/one" "/two"

  # 同じホストの URL に恒久的にリダイレクト
  Redirect permanent "/three" "/four"

  # 外部 URL にリダイレクト
  # 正規表現と RedirectMatch を使用
  RedirectMatch "^/oldfile\.html/?$" "http://example.com/newfile.php"
</IfModule>
```

第一引数に指定できる値を以下に示します。第一引数がない場合は、デフォルト値の `temp` になります。

- permanent
  - : リソースが恒久的に移動したことを示す、恒久的なリダイレクトステータス (301) を返します。
- temp
  - : 一時的なリダイレクトステータス (302) を返します。**これがデフォルト値です**。
- seeother
  - : リソースが置き換えられたことを示す、「See Other」ステータス (303) を返します。
- gone
  - : リソースが恒久的に削除されたことを示す、「Gone」ステータス (410) を返します。このステータスを使用する場合は、_URL_ 引数を省略してください。

## オリジンをまたぐリソース

最初のディレクティブ群は、サーバー上のリソースへの [CORS](https://fetch.spec.whatwg.org/) (オリジン間リソース共有) アクセスを制御します。CORS は、ブラウザーがリソースを読み込むことを許可する外部オリジン（ドメイン、プロトコル、ポート）をサーバーが示すことができる、HTTP ヘッダーベースの仕組みです。

セキュリティ上の理由から、ブラウザーはスクリプトから開始されるオリジン間 HTTP リクエストを制限します。例えば、XMLHttpRequest と Fetch API は同一オリジンポリシーに従います。これらの API を使用するウェブアプリケーションは、他のオリジンからのレスポンスに適切な CORS ヘッダーが含まれていない限り、アプリケーションを読み込んだ元のオリジンからのみリソースをリクエストできます。

### 一般的な CORS アクセス

このディレクティブは、ディレクトリー内のすべてのリソースに対して、任意のウェブサイトからの CORS ヘッダーを追加します。

```apacheconf
<IfModule mod_headers.c>
  Header set Access-Control-Allow-Origin "*"
</IfModule>
```

このディレクティブを設定した後の構成や、下位ディレクトリーの構成で上書きしない限り、外部サーバーからのすべてのリクエストが許可されます。これは通常望ましい動作ではありません。

別の方法として、サイトのコンテンツにアクセスできるドメインを明示的に指定できます。以下の例では、メインサイト (example.com) のサブドメインへのアクセスに制限しています。これはより安全で、目的に合っている可能性が高い方法です。

```apacheconf
<IfModule mod_headers.c>
  Header set Access-Control-Allow-Origin "subdomain.example.com"
</IfModule>
```

### オリジンをまたぐ画像

[Chromium Blog](https://blog.chromium.org/2011/07/using-cross-domain-images-in-webgl-and.html)<sup>(英語)</sup>で報告され、[画像と canvas のオリジン間使用の許可](/ja/docs/Web/HTML/How_to/CORS_enabled_image)で説明されているように、オリジンをまたぐ画像は[フィンガープリンティング](/ja/docs/Glossary/Fingerprinting)攻撃につながる可能性があります。

これらの攻撃の可能性を軽減するには、リクエストする画像で `crossorigin` 属性を使用し、サーバーから CORS ヘッダーを設定するために以下のコードスニペットを `.htaccess` に追加してください。

```apacheconf
<IfModule mod_setenvif.c>
  <IfModule mod_headers.c>
    <FilesMatch "\.(bmp|cur|gif|ico|jpe?g|a?png|svgz?|webp|heic|heif|avif)$">
      SetEnvIf Origin ":" IS_CORS
      Header set Access-Control-Allow-Origin "*" env=*IS_CORS*
    </FilesMatch>
  </IfModule>
</IfModule>
```

Google Chrome の [Google Fonts のトラブルシューティングガイド](https://fonts.google.com/faq#troubleshooting)<sup>(英語)</sup>によると、Google Fonts はすべてのレスポンスで CORS ヘッダーを送信する場合がありますが、一部のプロキシサーバーがブラウザーでフォントをレンダーする前にヘッダーを削除する可能性があります。

```apacheconf
<IfModule mod_headers.c>
  <FilesMatch "\.(eot|otf|tt[cf]|woff2?)$">
    Header set Access-Control-Allow-Origin "*"
  </FilesMatch>
</IfModule>
```

### オリジンをまたぐリソースタイミング

[リソースタイミング](https://w3c.github.io/resource-timing/)<sup>(英語)</sup>仕様は、ウェブアプリケーションが文書内のリソースに関する完全なタイミング情報にアクセスするためのインターフェイスを定義しています。

レスポンスヘッダー [`Timing-Allow-Origin`](/ja/docs/Web/HTTP/Reference/Headers/Timing-Allow-Origin) は、リソースタイミング API の機能によって取得した属性の値を参照できるオリジンを指定します。オリジン間制限により、通常はこれらの値がゼロとして報告されます。

リソースが `Timing-Allow-Origin` とともに提供されない場合、またはリクエスト後のヘッダーにオリジンが含まれていない場合、`PerformanceResourceTiming` オブジェクトの一部の属性がゼロに設定されます。

```apacheconf
<IfModule mod_headers.c>
  Header set Timing-Allow-Origin: "*"
</IfModule>
```

## カスタムエラーページ／メッセージ

Apache では、ユーザーが受け取るエラーの種類に応じてカスタムエラーページを提供できます。

エラーページは URL として提示されます。これらの URL は、ローカルウェブパス（DocumentRoot からの相対パス）にはスラッシュ (/)、クライアントが解決できる完全な URL の場合には完全な URL を指定できます。

詳細については、HTTPD 文書の [ErrorDocument ディレクティブ](https://httpd.apache.org/docs/current/mod/core.html#errordocument)<sup>(英語)</sup>を参照してください。

```apacheconf
ErrorDocument 500 /errors/500.html
ErrorDocument 404 /errors/400.html
ErrorDocument 401 https://example.com/subscription_info.html
ErrorDocument 403 "Sorry, can't allow you access today."
```

## エラー防止

この設定は、構成が適用されるディレクトリーで MultiViews がどのように動作するかに影響します。

`MultiViews` の効果は次のとおりです。サーバーが /some/dir/foo のリクエストを受け取ったとき、/some/dir で `MultiViews` が有効で、/some/dir/foo が存在しない場合、サーバーはディレクトリーを読み、foo.\* という名前のファイルを探し、それらのファイルをすべて列挙するタイプマップを事実上生成します。それらのファイルには、クライアントが名前を指定してリクエストした場合と同じメディア種別およびコンテンツエンコーディングが割り当てられます。その後、クライアントの要件に最も合うものを選択します。

この設定は、構成が適用されるディレクトリーで `MultiViews` を無効にし、同じ名前のディレクトリーが存在しない場合にリライトの結果として Apache が 404 エラーを返すことを防ぎます。

```apacheconf
Options -MultiViews
```

## メディア種別と文字エンコーディング

Apache は [mod_mime](https://httpd.apache.org/docs/current/mod/mod_mime.html#addtype)<sup>(英語)</sup>を使用して、URI またはファイル名のパターンをメタデータ値に対応付け、HTTP レスポンスで選択されたコンテンツにコンテンツメタデータを割り当てます。

例えば、コンテンツファイルのファイル名拡張子は、コンテンツのインターネットメディア種別、言語、文字セット、コンテンツエンコーディングを定義することがよくあります。この情報は、そのコンテンツを含む HTTP メッセージで送信され、代替コンテンツを選択する際のコンテンツネゴシエーションで使用され、提供可能な複数のコンテンツの中から選択するときにユーザーの設定が考慮されます。

**ファイルのメタデータを変更しても Last-Modified ヘッダーの値は変わりません。そのため、クライアントやプロキシーが以前のヘッダー付きでキャッシュされたコピーを使用し続ける可能性があります。メタデータ（言語、コンテンツ種別、文字セット、エンコーディング）を変更した場合は、影響を受けるファイルを「touch」して（最終更新日時を更新して）すべての訪問者が修正済みのコンテンツヘッダーを受け取るようにする必要があるかもしれません。**

### 適切なメディア種別 (MIME タイプ) でリソースを提供

リソースが適切に提供されるよう、メディア種別を 1 個以上の拡張子に関連付けます。

[HTML 仕様](https://html.spec.whatwg.org/multipage/scripting.html#scriptingLanguages)<sup>(英語)</sup>で示されているように、サーバーは JavaScript リソースに `text/javascript` を使用してください。

```apacheconf
<IfModule mod_mime.c>
  # データ交換
    AddType application/atom+xml      atom
    AddType application/json          json map topojson
    AddType application/ld+json       jsonld
    AddType application/rss+xml       rss
    AddType application/geo+json      geojson
    AddType application/rdf+xml       rdf
    AddType application/xml           xml
  # JavaScript
    AddType text/javascript           js mjs
  # マニフェストファイル
    AddType application/manifest+json     webmanifest
    AddType application/x-web-app-manifest+json         webapp
  # メディアファイル
    AddType audio/mp4                     f4a f4b m4a
    AddType audio/ogg                     oga ogg opus
    AddType image/bmp                     bmp
    AddType image/svg+xml                 svg svgz
    AddType image/webp                    webp
    AddType video/mp4                     f4v f4p m4v mp4
    AddType video/ogg                     ogv
    AddType video/webm                    webm
    AddType image/x-icon    cur ico
  # HEIF 画像
    AddType image/heic                    heic
    AddType image/heif                    heif
  # HEIF 画像シーケンス
    AddType image/heics                   heics
    AddType image/heifs                   heifs
  # AVIF 画像
    AddType image/avif                    avif
  # AVIF 画像シーケンス
    AddType image/avis                    avis
  # WebAssembly
    AddType application/wasm              wasm
  # ウェブフォント
    AddType font/woff                         woff
    AddType font/woff2                        woff2
    AddType application/vnd.ms-fontobject                eot
    AddType font/ttf                          ttf
    AddType font/collection                   ttc
    AddType font/otf                          otf
  # その他
    AddType application/octet-stream          safariextz
    AddType application/x-bb-appworld         bbaw
    AddType application/x-chrome-extension    crx
    AddType application/x-opera-extension     oex
    AddType application/x-xpinstall           xpi
    AddType text/calendar                     ics
    AddType text/markdown                     markdown md
    AddType text/vcard                        vcard vcf
    AddType text/vnd.rim.location.xloc        xloc
    AddType text/vtt                          vtt
    AddType text/x-component                  htc
</IfModule>
```

## デフォルト文字セット属性の設定

ウェブ上のすべてのコンテンツには文字セットがあります。ほとんど、またはすべてのコンテンツが UTF-8 Unicode です。

[AddDefaultCharset](https://httpd.apache.org/docs/current/mod/core.html#adddefaultcharset)<sup>(英語)</sup>を使用して、`text/html` または `text/plain` とラベル付けされたすべてのリソースを `UTF-8` 文字セットで提供します。

```apacheconf
<IfModule mod_mime.c>
  AddDefaultCharset utf-8
</IfModule>
```

## 特定のメディア種別の文字セット設定

`mod_mime` で利用できる [AddCharset](https://httpd.apache.org/docs/current/mod/mod_mime.html#addcharset)<sup>(英語)</sup>ディレクティブを使用して、次のファイルタイプを `charset` パラメーターを `UTF-8` に設定して提供します。

```apacheconf
<IfModule mod_mime.c>
  AddCharset utf-8 \
    .bbaw \
    .css \
    .htc \
    .ics \
    .js \
    .json \
    .manifest \
    .map \
    .markdown \
    .md \
    .mjs \
    .topojson \
    .vtt \
    .vcard \
    .vcf \
    .webmanifest \
    .xloc
</IfModule>
```

## `mod_rewrite` と `RewriteEngine` ディレクティブ

[mod_rewrite](https://httpd.apache.org/docs/current/mod/mod_rewrite.html)<sup>(英語)</sup>は、正規表現ルールに基づいて受信する URL リクエストを動的に変更する方法を提供します。これにより、任意の URL を好きな方法で内部 URL 構造に対応付けできます。

ルールは無制限に使用でき、ルールごとの条件も無制限に追加できるため、非常に柔軟で強力な URL 操作メカニズムを提供します。URL 操作は、サーバー変数、環境変数、HTTP ヘッダー、タイムスタンプ、外部データベース検索、さまざまな外部プログラムやハンドラーなど、さまざまな検査に依存させることができます。

### `mod_rewrite` の有効化

`mod_rewrite` を有効にするための基本パターンは、それを使用するすべてのほかのタスクの前提条件です。

必要な手順は次のとおりです。

1. リライトエンジンを有効にします（`RewriteRule` ディレクティブを動作させるために必要です）。詳細は [RewriteEngine](https://httpd.apache.org/docs/current/mod/mod_rewrite.html#RewriteEngine)<sup>(英語)</sup>文書を参照してください。
2. まだ有効になっていない場合は `FollowSymLinks` オプションを有効にします。[Core Options](https://httpd.apache.org/docs/current/mod/core.html#options)<sup>(英語)</sup>文書を参照してください。
3. ウェブホストで `FollowSymLinks` オプションが許可されていない場合は、その行をコメントアウトまたは削除し、`Options +SymLinksIfOwnerMatch` 行のコメントを外します。ただし、[パフォーマンスへの影響](https://httpd.apache.org/docs/current/misc/perf-tuning.html#symlinks)<sup>(英語)</sup>に注意してください。
   - 一部のクラウドホスティングサービスでは `RewriteBase` の設定が必要です。
   - [Rackspace FAQ](https://web.archive.org/web/20151223141222/http://www.rackspace.com/knowledge_center/frequently-asked-question/why-is-modrewrite-not-working-on-my-site)<sup>(英語)</sup>と [HTTPD 文書](https://httpd.apache.org/docs/current/mod/mod_rewrite.html#rewritebase)<sup>(英語)</sup>を参照してください。
   - サーバーの設定によっては、リライトエンジンの一部のオプションを有効にするために [`RewriteOptions`](https://httpd.apache.org/docs/current/mod/mod_rewrite.html#rewriteoptions)<sup>(英語)</sup>ディレクティブを使用する必要がある場合があります。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  Options +FollowSymlinks
  # Options +SymLinksIfOwnerMatch
  # RewriteBase /
  # RewriteOptions <options>
</IfModule>
```

### HTTPS の強制

これらのリライトルールは、[Apache HTTPD wiki](https://cwiki.apache.org/confluence/spaces/HTTPD/pages/115522478/RewriteHTTPToHTTPS)<sup>(英語)</sup>で説明されているように、URL の保護されていない `http://` バージョンから保護された `https://` バージョンへリダイレクトします。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} !=on
  RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
</IfModule>
```

TLS 証明書の作成に cPanel AutoSSL または Let's Encrypt の webroot 方式を使用している場合、検証リクエストが HTTPS にリダイレクトされると証明書の検証に失敗します。必要な条件を有効にしてください。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} !=on
  RewriteCond %{REQUEST_URI} !^/\.well-known/acme-challenge/
  RewriteCond %{REQUEST_URI} !^/\.well-known/cpanel-dcv/[\w-]+$
  RewriteCond %{REQUEST_URI} !^/\.well-known/pki-validation/[A-F0-9]{32}\.txt(?:\ Comodo\ DCV)?$
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
</IfModule>
```

### `www.` URL からのリダイレクト

これらのディレクティブは、`www.example.com` を `example.com` にリライトします。

同じコンテンツを複数のオリジン（www ありとなし）で重複して提供すべきではありません。これは SEO の問題（重複コンテンツ）を引き起こす可能性があるため、いずれかの形式を選択し、もう一方へリダイレクトしてください。また、検索エンジンが対応している場合は [正規 URL](https://www.semrush.com/blog/canonical-url-guide/) を使用して、検索エンジンがクロールする URL を示してください。

リライトが適切なスキーム（`http` または `https`）で自動的にリダイレクトできるよう、`%{ENV:PROTO}` 変数を設定します。

このルールはデフォルトで、リダイレクトに HTTP と HTTPS の両方の環境が利用できるものとして動作します。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} =on
  RewriteRule ^ - [E=PROTO:https]
  RewriteCond %{HTTPS} !=on
  RewriteRule ^ - [E=PROTO:http]

  RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
  RewriteRule ^ %{ENV:PROTO}://%1%{REQUEST_URI} [R=301,L]
</IfModule>
```

### URL の先頭への `www.` の挿入

これらのルールは、URL の先頭に `www.` を挿入します。同じコンテンツを 2 つの異なる URL で提供するべきではないことに注意してください。

これは SEO の問題（重複コンテンツ）を引き起こす可能性があるため、いずれかの形式を選択し、もう一方へリダイレクトしてください。対応する検索エンジンでは、検索エンジンがクロールする URL を示すために[正規 URL](https://www.semrush.com/blog/canonical-url-guide/)を使用してください。

リライトが適切なスキーム（`http` または `https`）で自動的にリダイレクトできるよう、`%{ENV:PROTO}` 変数を設定します。

このルールはデフォルトで、リダイレクトに HTTP と HTTPS の両方の環境が利用できるものとして動作します。リダイレクト時に使用するドメインの 1 つを TLS 証明書で処理できない場合は、条件を有効にしてください。

ウェブサイトの一部に「実在する」サブドメインを使用している場合、次の設定は推奨されない可能性があります。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} =on
  RewriteRule ^ - [E=PROTO:https]
  RewriteCond %{HTTPS} !=on
  RewriteRule ^ - [E=PROTO:http]

  RewriteCond %{HTTPS} !=on

  RewriteCond %{HTTP_HOST} !^www\. [NC]
  RewriteCond %{SERVER_ADDR} !=127.0.0.1
  RewriteCond %{SERVER_ADDR} !=::1
  RewriteRule ^ %{ENV:PROTO}://www.%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
</IfModule>
```

## フレームオプション

以下の例では、レスポンスヘッダー `X-Frame-Options` に値 `DENY` を設定し、ウェブページのコンテンツをいかなるフレームにも表示しないようブラウザーに通知して、ウェブサイトを[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)から保護します。

これはすべての人に最適な設定とは限りません。[`X-Frame-Options` ヘッダーのほかに使用可能な 2 つの値](https://datatracker.ietf.org/doc/html/rfc7034#section-2.1)<sup>(英語)</sup>、`SAMEORIGIN` と `ALLOW-FROM`についても確認してください。

ウェブサイトのすべてのページに `X-Frame-Options` ヘッダーを送信することもできますが、その場合、コンテンツをフレーム内に表示することも禁止されるという欠点があります（例えば、Google画像検索の結果ページからウェブサイトを訪問する場合など）。

それでも、ユーザーが状態を変更する操作を行えるすべてのページ（ワンクリック購入リンク、チェックアウト、銀行振込確認ページ、恒久的な構成変更を行うページなど）には、`X-Frame-Options` ヘッダーを送信してください。

```apacheconf
<IfModule mod_headers.c>
  Header always set X-Frame-Options "DENY" "expr=%{CONTENT_TYPE} =~ m#text/html#i"
</IfModule>
```

## コンテンツセキュリティポリシー (CSP)

[CSP (コンテンツセキュリティポリシー)](https://content-security-policy.com/) は、ウェブサイトで信頼できるコンテンツソースを許可する `Content-Security-Policy` を設定することで、クロスサイトスクリプティングやそのほかのコンテンツ挿入攻撃のリスクを軽減します。

すべてのウェブサイトに当てはまるポリシーはありません。以下の例は、サイトに合わせて変更するためのガイドラインです。

CSP の実装を容易にするため、オンラインの [CSP ヘッダー生成ツール](https://report-uri.com/tools/csp-builder)<sup>(英語)</sup>を使用できます。また、ヘッダーが意図した動作をすることを確認するために[検証ツール](https://csp-evaluator.withgoogle.com/)も使用してください。

```apacheconf
<IfModule mod_headers.c>
  Content-Security-Policy "default-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests" "expr=%{CONTENT_TYPE} =~ m#text\/(html|javascript)|application\/pdf|xml#i"
</IfModule>
```

この CSP は次の動作を行います。

1. `default-src` ディレクティブを `'self'` に設定して、デフォルトですべてのフェッチを現在のウェブサイトのオリジンに制限します。これは、すべての[フェッチディレクティブ](/ja/docs/Glossary/Fetch_directive)の代替として機能します。
   - サイトに適用するすべてのフェッチディレクティブを個別に指定する必要がないため便利です。例えば、`connect-src 'self'; font-src 'self'; script-src 'self'; style-src 'self'`などです。
   - この制限は、ウェブサイトがリソースを読み込むことを許可するサイトを明示的に定義する必要があることも意味します。定義しない場合、リクエスト元のページと同じオリジンに制限されます。

2. ウェブサイト上の `<base>` 要素を禁止します。これは、相対 URL から読み込まれるリソースの場所を攻撃者が変更することを防ぐためです。
   - `<base>` 要素を使用する場合は、代わりに `base-uri 'self'` を使用してください。

3. フォーム送信を現在のオリジンからのみ許可します。`form-action 'self'`
4. `frame-ancestors 'none'` を設定し、自分自身を含むすべてのウェブサイトによる、`<iframe>` または `<object>` 要素内へのウェブページ埋め込みを禁止します。
   - `frame-ancestors` ディレクティブは[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)攻撃の回避に役立ち、`X-Frame-Options` ヘッダーと似ています。
   - CSP ヘッダーに対応するブラウザーは、`frame-ancestors` も指定されている場合、`X-Frame-Options` を無視します。

5. `upgrade-insecure-requests` ディレクティブを設定し、HTTP で提供されたすべてのリソースを、HTTPS で安全に読み込まれたものとしてブラウザーに扱わせます。
   - **`upgrade-insecure-requests` は最上位ナビゲーションの HTTPS を保証しません。ウェブサイト自体を HTTPS で読み込ませる場合は、`Strict-Transport-Security` ヘッダーを含める必要があります。**

6. スクリプトを実行できるすべてのレスポンスに `Content-Security-Policy` ヘッダーを含めます。これには一般的に使用されるファイルタイプである HTML、XML、PDF 文書が含まれます。JavaScript ファイルはブラウジングコンテキストでスクリプトを実行できませんが、[ウェブワーカー](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#csp_in_workers)を対象に含められます。

## ディレクトリーアクセス

このディレクティブは、サーバーが使用する形式（`index.html`、`index.php`など）のインデックスファイルが存在しないディレクトリーへのアクセスを禁止します。

```apacheconf
<IfModule mod_autoindex.c>
    Options -Indexes
</IfModule>
```

## 隠しファイルと隠しディレクトリーへのアクセスをブロック

Macintosh および Linux システムでは、ピリオドから始まるファイルは表示されませんが、名前と場所が分かればアクセスできます。これらの種類のファイルには通常、ユーザー設定やユーティリティーの保存状態が含まれ、`.git` や `.svn` ディレクトリーなどの比較的プライベートな場所も含まれます。

`.well-known/` ディレクトリーは、[標準 (RFC 5785)](https://datatracker.ietf.org/doc/html/rfc5785)<sup>(英語)</sup>で定義された「既知の場所」（例: `/.well-known/manifest.json`、`/.well-known/keybase.txt`）のパス接頭辞であるため、その可視コンテンツへのアクセスをブロックすべきではありません。

```apacheconf
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_URI} "!(^|/)\.well-known/([^./]+./?)+$" [NC]
    RewriteCond %{SCRIPT_FILENAME} -d [OR]
    RewriteCond %{SCRIPT_FILENAME} -f
    RewriteRule "(^|/)\." - [F]
</IfModule>
```

## 機密情報を含むファイルへのアクセスをブロック

一部のテキストエディターが残すバックアップファイルやソースファイルへのアクセスをブロックします。誰でもアクセスできると、セキュリティリスクとなる可能性があります。

以下の例にある `<FilesMatch>` 正規表現を更新して、本番サーバーに配置される可能性があり、ウェブサイトに関する機密情報を公開し得るファイルをすべて含めてください。これには、構成ファイルやプロジェクトのメタデータを含むファイルなどが含まれます。

```apacheconf
<IfModule mod_authz_core.c>
  <FilesMatch "(^#.*#|\.(bak|conf|dist|fla|in[ci]|log|orig|psd|sh|sql|sw[op])|~)$">
    Require all denied
  </FilesMatch>
</IfModule>
```

## HTTP Strict Transport Security (HSTS)

ブラウザーに `example.com` と入力した場合、サーバーがウェブサイトの保護されたバージョンへリダイレクトしても、攻撃者がリクエストをダウングレードまたはリダイレクトできる機会（最初の HTTP 接続）が残ります。

次のヘッダーにより、ブラウザーはユーザーがアドレスバーに何を入力しても、HTTPS 経由でのみサーバーに接続します。

Strict Transport Security は取り消せません。`max-age` ディレクティブで指定した期間は、サイトを HTTPS で提供できることを確認する必要があります。有効な TLS 接続がない場合（例えば TLS 証明書の期限切れなど）、訪問者は HTTP で接続しようとした場合でもエラーメッセージを表示します。

```apacheconf
<IfModule mod_headers.c>
  # 常にヘッダーを設定
  Strict-Transport-Security "max-age=16070400; includeSubDomains" "expr=%{HTTPS} == 'on'"
  # (1) サイトを HSTSプリロードに登録できるようにする
  # 常にヘッダーを設定
  Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" "expr=%{HTTPS} == 'on'"
</IfModule>
```

## 一部のブラウザーによるレスポンスの MIME スニッフィングを防止

古いブラウザーの中には、サーバー構成で適切に設定されていない場合でもリソースのコンテンツ種別を推測しようとするものがあります。これにより、ドライブバイダウンロード攻撃やオリジン間データ漏えいへの露出を軽減できます。

```apacheconf
<IfModule mod_headers.c>
    Header always set X-Content-Type-Options "nosniff"
</IfModule>
```

## リファラーポリシー

ほかのリソースをリクエスト（またはナビゲート）できるリソースのレスポンスに、`Referrer-Policy` ヘッダーを含めます。

これには、一般的に使用されるリソースタイプである HTML、CSS、XML/SVG、PDF 文書、スクリプト、ワーカーが含まれます。

リファラー漏えいを完全に防ぐには、代わりに `no-referrer` 値を指定してください。この効果により、分析ツールに悪影響を与える可能性があることに注意してください。

`Referrer-Policy` を確認するには、次のようなサービスを使用します。

- [HTTP Observatory](/ja/observatory)
- [securityheaders.com](https://securityheaders.com/)

```apacheconf
<IfModule mod_headers.c>
  Header always set Referrer-Policy "strict-origin-when-cross-origin" "expr=%{CONTENT_TYPE} =~ m#text\/(css|html|javascript)|application\/pdf|xml#i"
</IfModule>
```

## `TRACE` HTTP メソッドの無効化

一見無害に見える [TRACE](/ja/docs/Web/HTTP/Reference/Methods/TRACE) メソッドでも、一部のシナリオでは正規ユーザーの資格情報を盗むために悪用できる可能性があります。[クロスサイトトレース (XST) 攻撃](https://community.owasp.org/attacks/Cross_Site_Tracing)<sup>(英語)</sup>と [OWASP Web Security Testing Guide](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/06-Test_HTTP_Methods/#testing-for-cross-site-tracing-potential)<sup>(英語)</sup>を参照してください。

現在のブラウザーでは JavaScript 経由の TRACE リクエストは防止されていますが、Java などを使用してブラウザーから TRACE リクエストを送信する方法が発見されています。

メインサーバー構成ファイルにアクセスできる場合は、代わりに [`TraceEnable`](https://httpd.apache.org/docs/current/mod/core.html#traceenable)<sup>(英語)</sup>ディレクティブを使用してください。

```apacheconf
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{REQUEST_METHOD} ^TRACE [NC]
  RewriteRule .* - [R=405,L]
</IfModule>
```

## `X-Powered-By` レスポンスヘッダーを削除

PHP や ASP.NET など一部のフレームワークは、名前やバージョン番号などの情報を含む `X-Powered-By` ヘッダーを設定します。

このヘッダーには価値がなく、場合によっては提供する情報が脆弱性を公開する可能性があります。

```apacheconf
<IfModule mod_headers.c>
  Header unset X-Powered-By
  Header always unset X-Powered-By
</IfModule>
```

可能であれば、言語／フレームワークレベルで `X-Powered-By` ヘッダーを無効にしてください。例えば PHPでは、`php.ini` に次の設定を追加できます。

```ini
expose_php = off;
```

## Apache が生成するサーバー情報フッターを削除

サーバー情報を含む末尾のフッター行を、サーバーが生成する文書（エラーメッセージ、ディレクトリー一覧など）に Apache が追加しないようにします。サーバーシグネチャーが提供する情報の詳細は [`ServerSignature` ディレクティブ](https://httpd.apache.org/docs/current/mod/core.html#serversignature)<sup>(英語)</sup>文書、シグネチャーで提供する情報を構成する方法については [`ServerTokens` ディレクティブ](https://httpd.apache.org/docs/current/mod/core.html#servertokens)<sup>(英語)</sup>を参照してください。

```apacheconf
ServerSignature Off
```

## 壊れた `AcceptEncoding` ヘッダーを修正

一部のプロキシーやセキュリティソフトウェアは、`Accept-Encoding` HTTP ヘッダーを不正な形に変更したり削除したりします。詳細については [Pushing Beyond Gzipping](https://calendar.perfplanet.com/2010/pushing-beyond-gzipping/)<sup>(英語)</sup>を参照してください。

```apacheconf
<IfModule mod_deflate.c>
  <IfModule mod_setenvif.c>
    <IfModule mod_headers.c>
      SetEnvIfNoCase ^(Accept-EncodXng|X-cept-Encoding|X{15}|~{15}|-{15})$ ^((gzip|deflate)\s*,?\s*)+|[X~-]{4,13}$ HAVE_Accept-Encoding
      RequestHeader append Accept-Encoding "gzip,deflate" env=HAVE_Accept-Encoding
    </IfModule>
  </IfModule>
</IfModule>
```

## メディア種別の圧縮

[AddOutputFilterByType ディレクティブ](https://httpd.apache.org/docs/current/mod/mod_filter.html#addoutputfilterbytype)<sup>(英語)</sup>を使用して、次のメディア種別のいずれかでラベル付けされたすべての出力を圧縮します。

```apacheconf
<IfModule mod_deflate.c>
  <IfModule mod_filter.c>
    AddOutputFilterByType DEFLATE "application/atom+xml" \
      "application/javascript" \
      "application/json" \
      "application/ld+json" \
      "application/manifest+json" \
      "application/rdf+xml" \
      "application/rss+xml" \
      "application/schema+json" \
      "application/geo+json" \
      "application/vnd.ms-fontobject" \
      "application/wasm" \
      "application/x-font-ttf" \
      "application/x-javascript" \
      "application/x-web-app-manifest+json" \
      "application/xhtml+xml" \
      "application/xml" \
      "font/eot" \
      "font/opentype" \
      "font/otf" \
      "font/ttf" \
      "image/bmp" \
      "image/svg+xml" \
      "image/vnd.microsoft.icon" \
      "text/cache-manifest" \
      "text/calendar" \
      "text/css" \
      "text/html" \
      "text/javascript" \
      "text/plain" \
      "text/markdown" \
      "text/vcard" \
      "text/vnd.rim.location.xloc" \
      "text/vtt" \
      "text/x-component" \
      "text/x-cross-domain-policy" \
      "text/xml"
  </IfModule>
</IfModule>
```

## 拡張子をメディア種別に対応付け

[AddEncoding](https://httpd.apache.org/docs/current/mod/mod_mime.html#addencoding)<sup>(英語)</sup>を使用して、次のファイル名拡張子を指定したエンコーディング種別に対応付け、Apache が適切な `Content-Encoding` レスポンスヘッダーでファイルを提供できるようにします（これにより Apache がファイルを圧縮するわけではありません）。これらのファイルが適切な `Content-Encoding` レスポンスヘッダーなしで提供されると、クライアントアプリケーション（ブラウザーなど）はレスポンスをまず展開する必要があることを認識できず、コンテンツを解釈できません。

```apacheconf
<IfModule mod_deflate.c>
  <IfModule mod_mime.c>
    AddEncoding gzip svgz
  </IfModule>
</IfModule>
```

## キャッシュの有効期限

[mod_expires](https://httpd.apache.org/docs/current/mod/mod_expires.html)<sup>(英語)</sup>モジュールと、[Cache-Control](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control) および [Expires](/ja/docs/Web/HTTP/Reference/Headers/Expires) ヘッダーを使用して、リソースを遠い将来の有効期限付きで提供します。

```apacheconf
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresDefault                                      "access plus 1 month"

  # CSS
    ExpiresByType text/css                              "access plus 1 year"
  # データ交換
    ExpiresByType application/atom+xml                  "access plus 1 hour"
    ExpiresByType application/rdf+xml                   "access plus 1 hour"
    ExpiresByType application/rss+xml                   "access plus 1 hour"
    ExpiresByType application/json                      "access plus 0 seconds"
    ExpiresByType application/ld+json                   "access plus 0 seconds"
    ExpiresByType application/schema+json               "access plus 0 seconds"
    ExpiresByType application/geo+json                  "access plus 0 seconds"
    ExpiresByType application/xml                       "access plus 0 seconds"
    ExpiresByType text/calendar                         "access plus 0 seconds"
    ExpiresByType text/xml                              "access plus 0 seconds"
  # ファビコン（名前変更不可）およびカーソル画像
    ExpiresByType image/vnd.microsoft.icon              "access plus 1 week"
    ExpiresByType image/x-icon                          "access plus 1 week"
  # HTML
    ExpiresByType text/html                             "access plus 0 seconds"
  # JavaScript
    ExpiresByType text/javascript                       "access plus 1 year"
  # マニフェストファイル
    ExpiresByType application/manifest+json             "access plus 1 week"
    ExpiresByType application/x-web-app-manifest+json   "access plus 0 seconds"
    ExpiresByType text/cache-manifest                   "access plus 0 seconds"
  # Markdown
    ExpiresByType text/markdown                         "access plus 0 seconds"
  # メディアファイル
    ExpiresByType audio/ogg                             "access plus 1 month"
    ExpiresByType image/bmp                             "access plus 1 month"
    ExpiresByType image/gif                             "access plus 1 month"
    ExpiresByType image/jpeg                            "access plus 1 month"
    ExpiresByType image/svg+xml                         "access plus 1 month"
    ExpiresByType image/webp                            "access plus 1 month"
    # PNG およびアニメーション PNG
    ExpiresByType image/apng                            "access plus 1 month"
    ExpiresByType image/png                             "access plus 1 month"
    # HEIF 画像
    ExpiresByType image/heic                            "access plus 1 month"
    ExpiresByType image/heif                            "access plus 1 month"
    # HEIF 画像シーケンス
    ExpiresByType image/heics                           "access plus 1 month"
    ExpiresByType image/heifs                           "access plus 1 month"
    # AVIF 画像
    ExpiresByType image/avif                            "access plus 1 month"
    # AVIF 画像シーケンス
    ExpiresByType image/avis                            "access plus 1 month"
    ExpiresByType video/mp4                             "access plus 1 month"
    ExpiresByType video/ogg                             "access plus 1 month"
    ExpiresByType video/webm                            "access plus 1 month"
  # WebAssembly
    ExpiresByType application/wasm                      "access plus 1 year"
  # ウェブフォント
    # コレクション
    ExpiresByType font/collection                       "access plus 1 month"
    # 埋め込み OpenType (EOT)
    ExpiresByType application/vnd.ms-fontobject         "access plus 1 month"
    ExpiresByType font/eot                              "access plus 1 month"
    # OpenType
    ExpiresByType font/opentype                         "access plus 1 month"
    ExpiresByType font/otf                              "access plus 1 month"
    # TrueType
    ExpiresByType application/x-font-ttf                "access plus 1 month"
    ExpiresByType font/ttf                              "access plus 1 month"
    # Web Open Font Format (WOFF) 1.0
    ExpiresByType application/font-woff                 "access plus 1 month"
    ExpiresByType application/x-font-woff               "access plus 1 month"
    ExpiresByType font/woff                             "access plus 1 month"
    # Web Open Font Format (WOFF) 2.0
    ExpiresByType application/font-woff2                "access plus 1 month"
    ExpiresByType font/woff2                            "access plus 1 month"
  # その他
    ExpiresByType text/x-cross-domain-policy            "access plus 1 week"
</IfModule>
```
