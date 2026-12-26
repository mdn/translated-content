---
title: 状態パーティショニング
slug: Web/Privacy/Guides/State_Partitioning
l10n:
  sourceCommit: fc801f51100908ad3f4471918cc634d767898874
---

**状態パーティショニング**は、ウェブサイトがクロスサイトトラッキング（すなわち[サードパーティクッキー](/ja/docs/Web/Privacy/Guides/Third-party_cookies)）のために状態を悪用する能力を低減するために、Firefox がクライアント側の状態（つまり、ブラウザーに保存されるデータ）の管理方法を再設計する Mozilla 主導の広範な取り組みです。

この取り組みは、ユーザーが訪問するウェブサイトごとに分割されたストレージの場所を提供することで達成することを目指しています。
この記事では、この仕組みの概要と影響を受ける API の一覧を示し、影響を受けるサイトのデバッグ方法を説明します。

Firefox 103 以降、状態パーティショニングはデフォルトで有効になります。

## 動機

### 共有状態を使用したクロスサイトトラッキング

ブラウザーは従来、クライアント側の状態を、リソースが読み込まれた場所のオリジン（または場合によっては登録可能ドメイン）でキー付けしていました。
例えば、`https://example.com/hello.html` から読み込まれた iframe で利用できるクッキー、localStorage オブジェクト、キャッシュは、`example.com` でキー付けされます。
これは、ブラウザーがファーストパーティリソースとして、そのドメインからリソースを読み込んでいる場合でも、埋め込まれたサードパーティリソースとして読み込んでいる場合でも同様です。
トラッカーはこのクロスサイト状態を利用して、ユーザー識別子を保存し、ウェブサイト間でその識別子にアクセスしてきました。
以下の例では、`example.com` がクロスサイト状態（この例ではクッキー）を使用して、自身のサイトだけでなく `A.example` および `B.example` においてもユーザーを追跡する方法を示しています。

![クロスサイト状態の例](example-cross-site-state.png)

### クロスサイトトラッキングをブロックする過去の方法

Firefox の過去のクッキーポリシーでは、特定の条件下で特定のドメインに対して一部のストレージ API（クッキーや localStorage など）へのアクセスをブロックすることで、トラッキングを軽減しようとしました。
例えば、「すべてのサードパーティクッキーをブロックする」ポリシーでは、サードパーティコンテキストで読み込まれた場合に、すべてのドメインが特定のストレージ API にアクセスすることを防ぎます。
現在の[デフォルトのクッキーポリシー](/ja/docs/Web/Privacy/Guides/Storage_Access_Policy)では、トラッカーに分類されたドメインに対してのみ、サードパーティコンテキストでのアクセスをブロックします。

## 状態パーティショニング

状態パーティショニングは、クロスサイトトラッキングを防ぐための別の方法です。
サードパーティコンテキストで特定の状態を持つ API へのアクセスをブロックする代わりに、Firefox は埋め込まれたリソースに対して、最上位ウェブサイトごとに個別のストレージバケットを提供します。
より具体的には、Firefox は読み込まれるリソースの[オリジン](https://html.spec.whatwg.org/multipage/browsers.html#origin)と最上位の[サイト](https://html.spec.whatwg.org/multipage/browsers.html#site)によって、すべてのクライアント側の状態を二重キー付けします。
ほとんどの場合、最上位サイトは、ユーザーが訪問する最上位ページのスキームと{{glossary("registrable domain", "登録可能ドメイン")}}です。

以下の例では、`example.com` が `A.example` と `B.example` に埋め込まれています。
しかし、ストレージがパーティション化されているため、3 つの個別のストレージバケットがあります（1 つではありません）。
トラッカーはストレージにアクセスできますが、各ストレージバケットは最上位サイトでもキー付けされるため、A でアクセスできるデータは B でアクセスできるデータとは異なります。
これにより、トラッカーが直接訪問した際にクッキーに識別子を保存し、他のウェブサイトに埋め込まれた際にその識別子を取得することを防ぎます。

![状態パーティショニングの例](example-state-partitioning.png)

## 標準化

[Privacy Community Group](https://privacycg.github.io/)は、[クライアント側ストレージのパーティショニング](https://privacycg.github.io/storage-partitioning/)に関する作業項目を持っています。
これは、影響を受ける個々の標準におけるストレージパーティショニングの標準化の取り組みの概要として機能します。
作業項目が標準化される際に、私たちは状態パーティショニングの実装をこれらの取り組みに合わせる予定です。

### Firefox におけるパーティショニングの状況

- [**ネットワークパーティショニング**](#ネットワークパーティショニング): Firefox 85 以降、すべてのユーザーにデフォルトで有効化されています。
- [**動的パーティショニング**](#動的パーティショニング): Firefox 103 以降、すべてのユーザーにデフォルトで有効化されています。それ以前は次のとおりです。
  - Firefox 86 以降: [厳格な](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_strict-enhanced-tracking-protection)プライバシー保護を有効にしているユーザーに対して有効化。
  - Firefox 90 以降: プライベートブラウジングで有効化。

## 静的パーティショニング

### ストレージのパーティショニング

JavaScript からアクセス可能なストレージ API がクロスサイトトラッキングに使用されることを防ぐため、アクセス可能なストレージは最上位サイトごとにパーティション化されています。
この仕組みにより、一般に、ある最上位サイトに埋め込まれたサードパーティは、別の最上位サイトに保存されたデータにアクセスできなくなります。

### ストレージ API

- [localStorage](/ja/docs/Web/API/Window/localStorage)
- [sessionStorage](/ja/docs/Web/API/Window/sessionStorage)
- [DOM キャッシュ](/ja/docs/Web/API/Cache)
- [IndexedDB](/ja/docs/Web/API/IndexedDB_API)
- [ブロードキャストチャンネル](/ja/docs/Web/API/BroadcastChannel)
- [共有ワーカー](/ja/docs/Web/API/SharedWorker)
- [サービスワーカー](/ja/docs/Web/API/Service_Worker_API)

### ネットワークパーティショニング

ネットワーク関連の API はウェブサイトがデータを保存するためのものではありませんが、クロスサイトトラッキングに[悪用](https://blog.mozilla.org/security/2021/01/26/supercookie-protections/)される可能性があります。
そのため、以下のネットワーク API とキャッシュは、最上位サイトごとに**永続的に**パーティション化されています。

> [!NOTE]
> ネットワークパーティショニングは永続的です。
> ウェブサイトはこれらの制限を制御したり緩和したりできません。

### ネットワーク API

- [HTTP キャッシュ](/ja/docs/Web/HTTP/Guides/Caching)
- 画像キャッシュ
- ファビコンキャッシュ
- 接続プーリング
- スクリプトキャッシュ
- スタイルシートキャッシュ
- [DNS](/ja/docs/Glossary/DNS)
- HTTP 認証
- [Alt-Svc](/ja/docs/Web/HTTP/Reference/Headers/Alt-Svc)
- 推測的接続
- フォントとフォントキャッシュ
- [HSTS](/ja/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- OCSP
- 中間 CA キャッシュ
- TLS クライアント証明書
- TLS セッション識別子
- プリフェッチ
- プリコネクト
- [CORS プリフライト](/ja/docs/Glossary/Preflight_request)キャッシュ
- WebRTC deviceID
- {{glossary("bfcache","バック/フォワードキャッシュ (bfcache)")}}

## 動的パーティショニング

一般に、アクセス可能なストレージが最上位サイトごとにパーティション化されている場合でも、ストレージアクセス API に対応していれば、サードパーティのパーティション化されていないクッキーへのアクセスを許可できます。

- [ストレージアクセス API](#ストレージアクセス_api)を使用する。
- 連合ログインを提供するサードパーティなど、自動的に許可する。

自動許可の詳細については、[ストレージアクセス判定](#ストレージアクセス判定)の節を参照してください。

### 動的にパーティション化される API

- [クッキー](/ja/docs/Web/API/Document/cookie)

### ストレージアクセス判定

ウェブの互換性を向上させるため、Firefox は現在、ユーザー操作を受けるサードパーティに対して、パーティション化されていないクッキーへのアクセスを自動的に許可するための判定をいくつか含めています。
これらの判定は、ウェブで一般的な一部のサードパーティ統合を引き続き機能させることを目的としています。

> [!WARNING]
> ストレージアクセス判定は、ウェブサイトの機能不全を防ぐことを目的とした暫定的な機能です。
> 現在および将来のウェブ開発で、これに依存するべきではありません。

#### 開いたウィンドウの判定

パーティション化されたサードパーティが、元の文書への[オープナーアクセス](/ja/docs/Web/API/Window/opener)を持つポップアップウィンドウを開き、ユーザーがそのポップアップを操作した場合、サードパーティには埋め込み元へのストレージアクセスが 30 日間付与されます。

#### ナビゲーション判定

例えば、`a.example`でホストされているサイトが同じウィンドウでユーザーを `b.example` にナビゲートし、ユーザーが `b.example` を操作した後、すぐに `a.example` に戻る場合があります。この場合、`b.example` には `a.example` 上のサードパーティとして 30 日間ストレージアクセスが付与されます。

## ストレージアクセス API

サードパーティのフレームは、[ストレージアクセス API](/ja/docs/Web/API/Storage_Access_API) を通じてパーティション化されていないクッキーへのアクセスをリクエストするために、[document.requestStorageAccess](/ja/docs/Web/API/Document/requestStorageAccess) を使用できます。
許可されると、リクエスト元の主体はファーストパーティとして訪問した場合にアクセスできるクッキー、つまりファーストパーティクッキー全体にアクセスできるようになります。

> [!WARNING]
> ストレージアクセスが許可された場合でも、パーティション化されたストレージへの参照が残ることがあります。
> ただし、サイトはパーティション化されたクッキーとパーティション化されていないクッキーを同時に使用できると期待すべきではありません。

## デバッグ

サイト所有者には、特にサードパーティコンテンツ統合に依存するサイトについて、サイトのテストを推奨します。
Firefox にはテストを容易にするためのいくつかの機能があります。

### ログ

サードパーティコンテキストでストレージと対話する際にウェブコンソールへ記録されるメッセージの概要を次に示します。
以下の例では、`a.example` はサードパーティフレーム `b.example` を埋め込む最上位サイトです。

| 理由                                                                                                                                            | コンソールメッセージ                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| サードパーティフレームのストレージがパーティション化されています                                                                                | Partitioned cookie or storage access was provided to "b.example" because it is loaded in the third-party context and storage partitioning is enabled. |
| [ストレージアクセス判定](#ストレージアクセス判定)を通じて、パーティション化されていないクッキーへのアクセスが許可されています                   | Storage access automatically granted for First-Party isolation "b.example" on "a.example".                                                            |
| [StorageAccessAPI](/ja/docs/Web/API/Document/requestStorageAccess) を介して、パーティション化されていないクッキーへのアクセスが許可されています | Storage access granted for origin "b.example" on "a.example".                                                                                         |

### サードパーティストレージへのアクセスを消去する

サードパーティ iframe に親コンテキストへのストレージアクセスが許可されると、Firefox は権限を設定します。
アクセスを取り消すには、「オリジン間クッキー」の下にある権限セクションの[サイト情報パネル](https://support.mozilla.org/en-US/kb/site-information-panel)で権限を消去できます。

### テスト設定

> [!WARNING]
> テストには別の Firefox プロフィールを使用するか、テスト後に設定をリセットしてください。

#### ウェブ互換機能を無効にする

`privacy.antitracking.enableWebcompat` を `false` に設定すると、すべての ETP と状態パーティショニングのウェブ互換機能が**無効**になります。
テスト時にこれらの機能を無効にすると、ウェブサイトが Firefox の状態パーティショニング機構と完全に互換性があり、暫定的な判定に依存していないことを確認できます。

設定によって無効になる機能は次のとおりです。

- [ストレージアクセス判定](#ストレージアクセス判定): パーティション化されていないクッキーへのアクセスは、ストレージアクセス API を介してのみ取得できます。
- 自動ストレージアクセス許可: [document.requestStorageAccess](/ja/docs/Web/API/Document/requestStorageAccess) は常にユーザーに確認します。
- [SmartBlock の「オプトイン時にブロック解除」機能](https://blog.mozilla.org/security/2021/07/13/smartblock-v2/)。ユーザーが操作した特定のトラッカーを許可します。
- スキップリスト機能を介してウェブサイトに付与される、一時的な[アンチトラッキング例外](https://wiki.mozilla.org/Security/Anti_tracking_policy#Temporary_Web_Compatibility_Interventions)。

#### 判定を無効にする

以下の設定を使用すると、[設定エディター](https://support.mozilla.org/en-US/kb/about-config-editor-firefox)で個々のストレージアクセス判定を無効にできます。

- [ナビゲーション判定](#ナビゲーション判定)を有効／無効にする: `privacy.restrict3rdpartystorage.heuristic.navigation`
- [開いたウィンドウの判定](#開いたウィンドウの判定)を有効／無効にする: `privacy.restrict3rdpartystorage.heuristic.opened_window_after_interaction`

#### ネットワークパーティショニングを無効にする

ネットワークパーティショニングは、設定項目 `privacy.partition.network_state` で無効にできます。

#### 動的状態パーティショニングを無効にする

すべてのサイトで動的ストレージパーティショニングを無効にするには、`network.cookie.cookieBehavior` の設定項目を使用できます。

| 値  | 説明                                                                 |
| --- | -------------------------------------------------------------------- |
| 5   | サードパーティストレージをパーティション化する。                     |
| 4   | トラッカーを拒否する（ストレージパーティショニングは無効）。         |
| 0   | すべてのストレージを許可する（ストレージパーティショニングは無効）。 |

この設定項目の他の値では、サードパーティストレージが完全に無効になる場合があります。

#### 特定のオリジンをパーティショニングから除外する

動的状態パーティショニングは、`privacy.restrict3rdpartystorage.skip_list` の設定項目を使用して、特定のオリジンについても無効にできます。
この設定項目には、除外するオリジンのカンマ区切りリストが保持されます。
設定値は次の形式に従う必要があります: `first-party_origin_1,third-party_origin_1;first-party_origin_2,third-party_origin_2;...`。

例えば、`example.com` 上の `tracker.example` または `news.example` 上の `social.example` についてパーティショニングを無効にするには、設定項目を次のように設定します。

```plain
https://example.com,https://tracker.example;https://news.example,https://social.example
```

ファーストパーティまたはサードパーティのどちらでも `*` をワイルドカードとして使用できます。
例えば、すべてのサイトで `videos.example` のパーティショニングを無効にする場合、または `unpartitioned.example` 上のすべてのパーティショニングを無効にする場合、設定項目を次のように設定します。

```plain
*,https://videos.example;unpartitioned.example,*
```
