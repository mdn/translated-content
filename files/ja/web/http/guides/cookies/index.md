---
title: HTTP Cookie の使用
slug: Web/HTTP/Guides/Cookies
l10n:
  sourceCommit: 0a0fab4b331a0bbe414933e9ca71568e5ff1dffa
---

**Cookie**（ウェブ Cookie、ブラウザー Cookie とも呼ぶ）は、サーバーがユーザーのウェブブラウザーに送信する小さなデータです。ブラウザーは Cookie を保存したり、新しい Cookie を作成したり、既存の Cookie を変更したり、後でリクエストされたときに同じサーバーに送り返したりします。Cookie により、ウェブアプリケーションは限られた量のデータを格納し、状態についての情報を記憶することができます。デフォルトでは HTTP プロトコルは[ステートレス](/ja/docs/Web/HTTP/Guides/Overview#http_はステートレスであるがセッションレスではない)だからです。

この記事では、Cookie の主な用途を調べ、使用する際のベストプラクティスを説明し、プライバシーとセキュリティへの影響について考察します。

## Cookie の用途

通常、サーバーは HTTP Cookie の内容を使用して、さまざまなリクエストが同じブラウザーまたはユーザーから送られたものかどうかを判断し、その後、必要に応じて個人設定または一般的なレスポンスを発行します。以下では、基本的なログインシステムについて説明します。

1. ユーザーは、例えばフォーム送信により、ログイン資格情報をサーバーに送信します。
2. 資格情報が正しい場合、サーバーはユーザーがログインしたことを示すように UI を更新し、ブラウザー上のログイン状態を記録するセッション ID を含む Cookie を返します。
3. 後日、ユーザーは同じサイトの別のページに移動します。ブラウザーは、ユーザーがまだサインインしていると認識していることを示すために、セッション ID を含む Cookie を、対応するリクエストとともに送信します。
4. サーバーはセッション ID をチェックし、有効であれば、ユーザーに新しいページの個人設定版を送信します。無効であれば、セッション ID を削除し、ユーザーにはページの一般版を表示します（または、"access denied" メッセージを表示して、再度サインインするよう求める場合もあります）。

![上記のログインシステムの説明の視覚表現](/shared-assets/images/diagrams/http/cookies/cookie-basic-example.png)

Cookie は、主に次の 3 つの用途で使用されます。

- **セッション管理**: ユーザーのログイン状態、ショッピングカート、ゲームのスコア、またはその他のユーザーセッションに関するサーバーが覚えておくべきその他のもの。
- **パーソナライズ**: 表示言語や UI テーマのようなユーザー設定。
- **トラッキング**: ユーザーの行動の記録および分析。

### データストレージ

ウェブの初期には、ほかに選択肢がなかったため、Cookie は汎用的なクライアント側データストレージとして使用されました。現在では、[ウェブストレージ API](/ja/docs/Web/API/Web_Storage_API) (`localStorage` および `sessionStorage`) や [IndexedDB](/ja/docs/Web/API/IndexedDB_API) など、より新しいストレージ API が推奨されています。

これらはストレージを前提に設計されており、サーバーにデータを送信せず、Cookie をストレージとして使用する際に発生する、次のようなほかの欠点もありません。

- ブラウザーは一般的に、ドメインごとの Cookie の最大数（ブラウザーによって異なりますが、通常は数百）と、Cookie ごとの最大サイズ（通常は 4KB）に制限されています。ストレージ API は、より大量のデータを格納できます。
- Cookie はリクエストのたびに送信されるため、パフォーマンスを低下させる可能性があります（例えば、モバイルの低速データ接続の場合）。特に、多くの Cookie を設定している場合はその傾向が強くなります。

> [!NOTE]
> 保存された Cookie（ウェブページが使用できるほかのストレージを含む）を確認するには、Firefox 開発ツールの[ストレージインスペクター](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html)<sup>(英語)</sup>、または Chrome 開発者ツールの[アプリケーションパネル](https://developer.chrome.com/docs/devtools/progressive-web-apps)<sup>(英語)</sup>を利用できます。

## Cookie の作成、削除、更新

HTTP リクエストを受信した後、サーバーはレスポンスで 1 つまたは複数の {{HTTPHeader("Set-Cookie")}} ヘッダーを送信でき、それぞれのヘッダーが別個の Cookie を設定します。Cookie は、次のように名前付きの値のペアを指定することで設定されます。

```http
Set-Cookie: <cookie-name>=<cookie-value>
```

次の HTTP レスポンスは、受信側のブラウザーに Cookie のペアを格納するように指示します。

```http
HTTP/2.0 200 OK
Content-Type: text/html
Set-Cookie: yummy_cookie=chocolate
Set-Cookie: tasty_cookie=strawberry

[ページの内容]
```

> [!NOTE]
> さまざまなサーバーサイド言語／フレームワークで `Set-Cookie` ヘッダーを使用する方法を調べてみましょう。[PHP](https://www.php.net/manual/ja/function.setcookie.php)、[Node.js](https://nodejs.org/docs/latest-v19.x/api/http.html#responsesetheadername-value)<sup>(英語)</sup>、[Python](https://docs.python.org/ja/3/library/http.cookies.html)、[Ruby on Rails](https://api.rubyonrails.org/classes/ActionDispatch/Cookies.html)<sup>(英語)</sup>

新しいリクエストが行われると、ブラウザーは通常、HTTP ヘッダー内の {{HTTPHeader("Cookie")}} で、前回格納された Cookie を現在のドメイン用にサーバーに送信します。

```http
GET /sample_page.html HTTP/2.0
Host: www.example.org
Cookie: yummy_cookie=chocolate; tasty_cookie=strawberry
```

### 削除: Cookie の持続時間の定義

有効期限日または期間を指定すると、それ以降は Cookie が削除され、送信されなくなります。Cookie を作成する際に {{HTTPHeader("Set-Cookie")}} ヘッダーに設定する属性に応じて、永続的 Cookie またはセッション Cookie のどちらかになります。

- 永続的 Cookie は、`Expires` 属性で指定された日時が過ぎると削除されます。

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 31 Oct 2021 07:28:00 GMT;
  ```

  または、`Max-Age` 属性で指定した期間が経過した後に削除されます。

  ```http
  Set-Cookie: id=a3fWa; Max-Age=2592000
  ```

  > [!NOTE]
  > `Expires` は `Max-Age` よりも以前から利用できますが、`Max-Age` のほうがエラーが起こりにくく、両方が設定されている場合は `Max-Age` が優先されます。これは、`Expires` の日時が Cookie を設定するクライアントの日時に対する相対値だからです。サーバーの日時がクライアントと異なる場合、エラーが発生する可能性があります。

- セッション Cookie（`Max-Age` または `Expires` 属性のない Cookie）は、現在のセッションが終了すると削除されます。ブラウザーが「現在のセッション」がいつ終わるかを定義し、ブラウザーによっては再起動時にセッションを復元します。そのため、セッション Cookie が無期限に存続する可能性があります。

  > [!NOTE]
  > ユーザー認証を行うウェブサイトでは、ユーザーが認証を行うたびに、すでに存在するセッション Cookie も含めて、再生成して再送信する必要があります。この手法は、サードパーティがユーザーのセッションを再利用する「[セッション固定攻撃](https://community.owasp.org/attacks/Session_fixation)<sup>(英語)</sup>」を防ぐのに役立ちます。

Cookie を直ちに削除するには、同じ名前、パス、ドメイン（指定されている場合）を使用して Cookie を再設定し、`Expires` 属性に過去の日付を、または `Max-Age` 属性に `0` または負の値を設定します。これによりブラウザーは直ちに Cookie を削除します。例えば、次のようになります。

```http
Set-Cookie: id=a3fWa; Max-Age=0
```

登録可能なドメインに関連するすべての Cookie は、{{httpheader("Clear-Site-Data")}} レスポンスヘッダーを使用して削除できます。
例えば、`https://foo.example.com/` から送信される次のヘッダーは、`example.com` と `all.bar.example.com` など、そのサブドメインから送信されるすべての Cookie を削除します。

```http
Clear-Site-Data: "cookies"
```

Cookie が削除された後に Cookie を再作成する技術がいくつかあります。これらは「ゾンビ Cookie」として知られています。これらの技術は、ユーザーの[プライバシー](#プライバシーとトラッキング)と制御の原則に違反し、[データプライバシー規制](#cookie_に関する規制)に違反する可能性があります。また、それらを使用するウェブサイトは法的責任を負う可能性があります。

### Cookie の値の更新

HTTP 経由で Cookie を更新するには、サーバーが既存の Cookie の名前と新しい値を指定した {{HTTPHeader("Set-Cookie")}} ヘッダーを送信します。例えば、次のようになります。

```http
Set-Cookie: id=new-value
```

更新する理由はいくつかあります。例えば、ユーザーが環境設定を更新し、アプリケーションがクライアント側データに変更を反映させたい場合があります。[ウェブストレージ](/ja/docs/Web/API/Web_Storage_API)などのクライアント側ストレージメカニズムを使用して更新することもできます。

#### JavaScript からの Cookie の更新

ブラウザーでは、JavaScript の {{domxref("Document.cookie")}} プロパティ、または非同期の {{domxref("Cookie_Store_API", "Cookie Store API", "", "nocode")}} を使用して新しい Cookie を作成できます。以下の例ではすべて `Document.cookie` を使用しています。これは、最も広く対応され確立しているオプションだからです。

```js
document.cookie = "yummy_cookie=chocolate";
document.cookie = "tasty_cookie=strawberry";
```

既存の Cookie にアクセスし、新しい値を設定することもできます。

```js
console.log(document.cookie);
// 出力結果: "yummy_cookie=chocolate; tasty_cookie=strawberry"

document.cookie = "yummy_cookie=blueberry";

console.log(document.cookie);
// 出力結果: "tasty_cookie=strawberry; yummy_cookie=blueberry"
```

セキュリティ上の理由により、リクエストを開始する際に更新された `Cookie` ヘッダーを直接送信して、Cookie の値を変更することはできません。例えば、{{domxref("Window/fetch", "fetch()")}} や {{domxref("XMLHttpRequest")}} を使用する場合です。

JavaScript に Cookie を変更させない方がよい理由は数多くあります。作成時に [`HttpOnly`](/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie#httponly) 属性を指定すると、JavaScript が Cookie にアクセスすることを防ぐことができます。詳しくは[セキュリティ](#セキュリティ)の節を参照してください。

## セキュリティ

Cookie に情報を格納した場合、既定ではすべての Cookie 値がエンドユーザーから参照、変更できます。悪意のある人物によるアクセス、変更、本来送信されるべきでないドメインへの送信など、Cookie の悪用を防ぐ必要があります。影響は、アプリケーションが動作しない、または奇妙な動作をするなどの軽微なものから、壊滅的なものまでさまざまです。例えば、犯罪者がセッション ID を盗み、それを使用してほかの人物としてログインしているように見せかける Cookie を設定し、銀行口座や e コマースのアカウントを制御できる可能性があります。

Cookie を保護する方法はいくつかあり、この節で説明します。

### Cookie へのアクセスをブロック

Cookie を安全に送信し、意図しない第三者やスクリプトからアクセスされないようにするには、`Secure` 属性と `HttpOnly` 属性を使用します。

```http
Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly
```

- `Secure` 属性がついた Cookie は、HTTPS プロトコル上の暗号化されたリクエストでのみサーバーに送信されます。保護されていない HTTP では決して送信されませんが、localhost は例外です（ただし、この例外は Safari では対応していません）。そのため、[中間者攻撃 (MITM)](/ja/docs/Web/Security/Attacks/MITM) の攻撃者が簡単にアクセスすることはできません。URL に `http:` のついた保護されていないサイトは、`Secure` 属性を使用して Cookie を設定できません。ただし、`Secure` によって Cookie 内の機密情報へのアクセスをすべて防げると思ってはいけません。例えば、クライアントのハードディスクへアクセスすることで（また、`HttpOnly` 属性が設定されていない場合は JavaScript から）Cookie を読み取りや変更できます。

- `HttpOnly` 属性を持つ Cookie は、JavaScript の {{domxref("Document.cookie")}} API からアクセスできません。サーバーへの送信時にのみアクセスできます。例えば、サーバー側でセッションを継続する Cookie は JavaScript に公開する必要がないため、`HttpOnly` 属性を設定すべきです。この予防策は、クロスサイトスクリプティング ([XSS](/ja/docs/Web/Security/Attacks/XSS)) 攻撃を緩和するのに役立ちます。

> [!NOTE]
> アプリケーションによっては、機密情報を直接 Cookie に格納するのではなく、サーバーが照合する不透明な識別子を使用したり、[JSON Web Token](https://www.jwt.io/)<sup>(英語)</sup> などの代替の認証／機密性メカニズムを調べたりしたほうがいいかもしれません。

### Cookie の送信先の定義

`Domain` および `Path` 属性は、Cookie のスコープ、つまり Cookie を送信する対象の URL を定義します。

- `Domain` 属性は、Cookie を受信できるサーバーを指定します。指定された場合、指定されたサーバーとサブドメインで Cookie を利用できます。例えば、`mozilla.org` から `Domain=mozilla.org` を設定すると、`developer.mozilla.org` のようなサブドメインも含めて、そのドメインで Cookie を利用できます。

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly; Domain=mozilla.org
  ```

  `Set-Cookie` ヘッダーで `Domain` 属性が指定されていない場合、Cookie を設定したサーバーでは利用できますが、サブドメインでは利用できません。そのため、`Domain` を指定することは、指定しない場合よりも制限が*少なくなります*。
  サーバーは、`Domain` 属性に自身のドメインまたは親ドメインを設定できますが、サブドメインやほかのドメインには設定できないことに注意してください。
  例えば、ドメインが `foo.example.com` のサーバーは、この属性を `example.com` または `foo.example.com` に設定できますが、`bar.foo.example.com` や `elsewhere.com` には設定できません（ただし、`bar.foo.example.com` などのサブドメインには Cookie が*送信されます*）。
  詳細は[不正なドメイン](/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie#不正なドメイン)を参照してください。

- `Path` 属性は、`Cookie` ヘッダーを送信するためにリクエストされた URL に含まれる必要がある URL パスを示します。

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly; Path=/docs
  ```

  `%x2F` ("/") の文字はディレクトリー区切り文字として解釈され、サブディレクトリーにも一致します。例えば、`Path=/docs` を設定すると、次のリクエストパスに一致します。
  - `/docs`
  - `/docs/`
  - `/docs/Web/`
  - `/docs/Web/HTTP`

  ただし、次のリクエストパスには一致しません。
  - `/`
  - `/docsets`
  - `/fr/docs`

  > [!NOTE]
  > `Path` 属性を使用すると、サイト内のさまざまなパスに応じて、ブラウザーが送信する Cookie を制御できます。
  > これはセキュリティ対策として意図されたものではなく、ほかのパスからの Cookie の不正な読み取りを[保護しません](/ja/docs/Web/API/Document/cookie#security)。

#### `SameSite` 属性によるサードパーティ Cookie の制御

[`SameSite`](/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value) 属性は、サーバーがオリジンをまたぐリクエストとともに Cookie を送信するタイミングを指定します。オリジンをまたぐリクエストとは、{{Glossary("Site", "サイト")}}（登録可能なドメイン）またはスキーム（`http` または `https`）が、ユーザーが現在いるサイトと一致しないリクエストです。これには、ほかのサイト上のリンクをクリックしてそのサイトに移動する際に送信されるリクエストや、埋め込まれたサードパーティコンテンツから送信されるリクエストが含まれます。

`SameSite` は、情報の漏洩を防止し、ユーザーの[プライバシー](#プライバシーと追跡)を保護し、{{Glossary("CSRF", "クロスサイトリクエストフォージェリー")}}攻撃に対して一定の防御となります。設定できる値は `Strict`、`Lax`、`None` のいずれかです。

- `Strict` は、ブラウザーが Cookie の発行元サイトからのリクエストに対してのみ、レスポンスで Cookie を送信するようにします。これは、認証やショッピングカート情報の格納など、常に最初のナビゲーションの後にある機能に関連する Cookie がある場合に使用すべきです。

  ```http
  Set-Cookie: cart=110045_77895_53420; SameSite=Strict
  ```

  > [!NOTE]
  > 機密情報を使用する Cookie は、[有効期限](#削除_cookie_の持続時間の定義)も短く指定しましょう。

- `Lax` も同様ですが、ユーザーが Cookie の発行元サイトに移動（ユーザーが別のサイトから移動してくる場合でも）した際にも、ブラウザーが Cookie を送信します。これは、サイトの表示に影響を与える Cookie に役立ちます。例えば、ウェブサイトにアフィリエイトリンク付きの提携製品情報を持たせることができます。そのリンクで提携サイトに移動すると、アフィリエイトリンクを辿ったことを示す Cookie を設定し、報酬バナーを表示したり、製品購入時に割引を指定したりすることができます。

  ```http
  Set-Cookie: affiliate=e4rt45dw; SameSite=Lax
  ```

- `None` は、Cookie がオリジンサイトとオリジンをまたぐリクエストの両方で送信されることを指定します。これは、広告技術や分析ツールのプロバイダーなど、ほかのサイトに埋め込まれたサードパーティコンテンツから送信されたリクエストとともに Cookie を送信したい場合に便利です。`SameSite=None` が設定されている場合は、`Secure` 属性も設定する必要があります。`SameSite=None` では、保護されたコンテキストが必要です。

  ```http
  Set-Cookie: widget_session=7yjgj57e4n3d; SameSite=None; Secure; HttpOnly
  ```

`SameSite` 属性が設定されていない場合、一部のブラウザーでは Cookie を既定で `Lax` として扱います。

#### Cookie の接頭辞

Cookie の仕組みの設計上、サーバーは、Cookie が安全なオリジンから設定されたことを確認することはできず、Cookie が元々どこで設定されたのかを見分けることさえできません。

サブドメイン上のアプリケーションが `Domain` 属性を使用して Cookie を設定すると、ほかのすべてのサブドメインで Cookie にアクセスできるようになります。この仕組みは「[セッション固定攻撃](https://community.owasp.org/attacks/Session_fixation)<sup>(英語)</sup>」で悪用される可能性があります。

[多層防御](<https://ja.wikipedia.org/wiki/%E5%A4%9A%E5%B1%A4%E9%98%B2%E5%BE%A1_(%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3)>)として、対応しているユーザーエージェントでは Cookie の接頭辞を使用して Cookie の属性に特定の制限を課すことができます。すべての Cookie 接頭辞は二重アンダースコア (`__`) で始まり、ダッシュ (`-`) で終わります。利用可能な接頭辞は 4 つです。

- **`__Secure-`**: 名前が `__Secure-` で始まる Cookie は、保護されたページ (HTTPS) によって `Secure` 属性が設定されている必要があります。
- **`__Host-`**: 名前が `__Host-` で始まる Cookie は、保護されたページ (HTTPS) によって `Secure` 属性が設定されている必要があります。加えて、`Domain` 属性を指定してはならず、`Path` 属性を `/` に設定しなければなりません。これにより、このような Cookie が、ドメイン上のほかのホストではなく、それを設定したホストにのみ送信されることが保証されます。また、ホスト全体で設定され、ホスト上のどのパスでも上書きできないことも保証されます。この組み合わせにより、オリジンをセキュリティ境界として扱える状態に、可能な限り近づけます。
- **`__Http-`**: 名前が `__Http-` で始まる Cookie は、保護されたページ (HTTPS) によって `Secure` フラグが設定されている必要があります。さらに、`Set-Cookie` ヘッダー経由で設定されたことを証明するために `HttpOnly` 属性が設定されている必要があります ({{domxref("Document.cookie")}} や [Cookie Store API](/ja/docs/Web/API/Cookie_Store_API) などの JavaScript 機能で設定または変更することはできません)。
- **`__Host-Http-`**: 名前が `__Host-Http-` で始まる Cookie は、保護されたページ (HTTPS) によって `Secure` フラグが設定されている必要があります。また、`Set-Cookie` ヘッダー経由で設定されたことを証明するために `HttpOnly` 属性が設定されている必要があります。加えて、`__Host-` 接頭辞が付いた Cookie と同じ制限があります。この組み合わせにより、オリジンをセキュリティ境界として扱える状態に可能な限り近づけるとともに、そのスコープが HTTP リクエストに限定されることを開発者やサーバー運用者が把握できるようになります。

これらの接頭辞が付いていて、制約に適合していない Cookie は、ブラウザーによって拒否されます。アプリケーションサーバーは、ユーザーが認証されているか、または CSRF トークンが正しいかを判断する際に特定の Cookie 名をチェックするだけなので、これは[セッション固定攻撃](https://community.owasp.org/attacks/Session_fixation)<sup>(英語)</sup>に対する防御手段として効果的に機能します。

> [!NOTE]
> アプリケーションサーバー上では、ウェブアプリケーションは接頭辞を含む完全な Cookie 名をチェックしなければなりません。ユーザーエージェントは、リクエストの {{HTTPHeader("Cookie")}} ヘッダーを送信する前に Cookie から接頭辞を削除しません。

Cookie の接頭辞とブラウザー対応の現在の状態については、[Set-Cookie リファレンス記事のクッキーの接頭辞の節](/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie#クッキーの接頭辞)を参照してください。

## プライバシーとトラッキング

サードパーティ Cookie を送信するタイミングを制御できる `SameSite` 属性については、前述のとおりです。この属性はユーザーのプライバシー保護に役立ちます。プライバシーはウェブサイトを構築する上でとても重要な考慮事項です。適切に配慮すればユーザーとの信頼関係を築くことができます。しかし、適切に配慮しなければ、信頼関係を完全に損ない、ほかにもさまざまな問題を引き起こす可能性があります。

サードパーティ Cookie は、{{htmlelement("iframe")}} を使用してサイトに埋め込まれたサードパーティコンテンツによって設定できます。サードパーティ Cookie には、ユーザープロファイル情報の共有、広告の表示回数のカウント、または関連する別のドメインにわたる分析情報の収集など、正当な用途が数多くあります。

しかし、サードパーティ Cookie を使用すると、不快で侵襲的なユーザー体験を生み出すこともあります。サードパーティのサーバーは、複数のサイトにアクセスする際に同じブラウザーから送信された Cookie に基づいて、ユーザーの閲覧履歴や習慣のプロファイルを作成できます。例えば、あるサイトで製品情報を検索した後、ほかのウェブサイトに移動しても、類似製品の広告が表示される場合があります。

一部のブラウザーは、サードパーティ Cookie を既定でブロックします。サードパーティ Cookie（または単にトラッキング Cookie）は、ほかのブラウザー設定や拡張機能によってもブロックできます。

> [!NOTE]
> Cookie をブロックすると、サードパーティコンポーネント（ソーシャルメディアウィジェットなど）が意図したとおりに機能しなくなる場合があります。ブラウザーがサードパーティ Cookie にさらに制限を課す中で、開発者はサードパーティ Cookie への依存を削減する方法を検討し始める必要があります。

サードパーティ Cookie の詳細、それに関連する課題、利用できる代替策については、[サードパーティ Cookie](/ja/docs/Web/Privacy/Guides/Third-party_cookies)の記事を参照してください。プライバシー全般の詳細については、[プライバシー](/ja/docs/Web/Privacy)のランディングページを参照してください。

### Cookie に関する規制

Cookie の使用を対象とした法規制には、以下のようなものがあります。

- EU の一般データ保護規則 (GDPR)
- EU の ePrivacy 指令
- カリフォルニア州消費者プライバシー法

これらの規制は、世界的な適用範囲があります。管轄区域（EU とカリフォルニア州。ただし、カリフォルニア州の法律は、総収入が 2,500 万ドルを超える事業体にのみ適用されるなどの注意事項があります）のユーザーがアクセスする、ワールドワイドウェブ上のすべてのサイトに適用されます。

これらの規制の要件には次のようなものがあります。

- サイトが Cookie を使用することをユーザーに通知すること。
- ユーザーが一部またはすべての Cookie をオプトアウトできるようにすること。
- ユーザーが Cookie を受け取らなくても、サービスの大部分を利用できるようにすること。

地域によっては、他にも Cookie の使用を管理する規制があるかもしれません。これらの規制を理解し遵守する責任があります。規制への遵守を支援する「Cookie バナー」コードを提供する企業があります。

> [!NOTE]
> 企業は、透明性を高め、規制を遵守するため、サイトで使用する Cookie の種類を開示すべきです。例えば、[Google が使用する Cookie の種類に関する通知](https://policies.google.com/technologies/cookies#types-of-cookies)<sup>(英語)</sup>や Mozilla の[ウェブサイト、通信、Cookie のプライバシーに関する通知](https://www.mozilla.org/en-US/privacy/websites/#cookies)<sup>(英語)</sup>を参照してください。

## 関連情報

- 関連する HTTP ヘッダー: {{HTTPHeader("Set-Cookie")}}, {{HTTPHeader("Cookie")}}
- 関連する JavaScript API: {{domxref("Document.cookie")}}, {{domxref("Navigator.cookieEnabled")}}, {{domxref("Cookie_Store_API", "クッキーストア API", "", "nocode")}}
- [サードパーティ Cookie](/ja/docs/Web/Privacy/Guides/Third-party_cookies)
- [Cookie の仕様: RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265)<sup>(英語)</sup>
- [Cookie、GDPR、ePrivacy 指令](https://gdpr.eu/cookies/)<sup>(英語)</sup>
