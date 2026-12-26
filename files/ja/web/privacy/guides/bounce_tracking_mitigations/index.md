---
title: バウンストラッキング対策
slug: Web/Privacy/Guides/Bounce_tracking_mitigations
l10n:
  sourceCommit: d7a0ef33dfce20818a160557b5a72d6565cec254
---

**バウンストラッキング対策**（一部のブラウザーでは**バウンストラッキング保護**と呼ばれます）は、**バウンストラッキング**から保護することにより、ユーザーのプライバシーを強化する機能です。この記事では、バウンストラッキングとは何か、バウンストラッキング対策がどのように動作するかを説明します。

## バウンストラッキングの定義

バウンストラッキング（**リダイレクトトラッキング**とも呼ばれます）は、オリジンをまたぐナビゲーションを悪用する方法です。トラッカーはユーザーを自分のウェブサイトにリダイレクトし、ファーストパーティ Cookie を設定して、そのユーザーを他のサイトでも追跡します。このリダイレクトは非常に速く実行されるため、ユーザーが気づかないことがあります。

実際、バウンストラッキングは、ブラウザーで[サードパーティ Cookie](/ja/docs/Web/Privacy/Guides/Third-party_cookies) が無効になっている場合でも、トラッキング Cookie を設定できるようにします。

バウンストラッキングには、いくつかの方法があります。

1. 「バウンスバック」の方法です。この場合、ユーザーはウェブサイト (`site1.example`) からトラッカーサイト (`tracker.example`) に移動します。トラッカーサイトでトラッキング Cookie が設定された後、ユーザーは `site1.example` にリダイレクトされます。

   <!--

   Mermaid JS source:

   flowchart LR
      A["site1.example"] -- &nbsp;&nbsp;1: 移動&nbsp;&nbsp; --&gt; B["tracker.example"]
      B -- &nbsp;&nbsp;2: Cookie を保存&nbsp;&nbsp; --&gt; C[("ブラウザー")]
      B -- &nbsp;&nbsp;3: リダイレクト&nbsp;&nbsp; --&gt; A

   https://www.mermaidchart.com/ was used to generate the chart, with the "Default theme"

   -->

   ![バウンスバックの例の図](bounce-back.svg)

2. 「バウンススルー」の方法です。この場合、ユーザーはウェブサイト (`site1.example`) からトラッカーサイト (`tracker.example`) に移動します。トラッカーサイトでトラッキング Cookie が設定された後、ユーザーは別のサイト (`site2.example`) にリダイレクトされます。

      <!--
   
   Mermaid JS source:
   
   flowchart LR
     A["site1.example"] -- &nbsp;&nbsp;1: 移動&nbsp;&nbsp; --&gt; B["tracker.example"]
     B -- &nbsp;&nbsp;3: リダイレクト&nbsp;&nbsp; --&gt; C["site2.example"]
     B -- &nbsp;&nbsp;2: Cookie を保存&nbsp;&nbsp; --&gt; D[(ブラウザー)]
   https://www.mermaidchart.com/ was used to generate the chart, with the "Default theme"
   
   -->

   ![バウンススルーの例の図](bounce-through.svg)

いずれの場合も、ユーザーは `tracker.example` を訪問したことに気づかない可能性があります。ユーザーは `site1.example` のみを訪問したと思うか、`site2.example` に移動しようとしただけだと思うかもしれません。

## バウンストラッキング対策の仕組み

バウンストラッキング対策は、トラッカーサイトを判定して特定し、それらに関連する Cookie やその他の状態データを定期的に削除することで動作します（その他の例として、[`localStorage`](/ja/docs/Web/API/Web_Storage_API)、[IndexedDB](/ja/docs/Web/API/IndexedDB_API)、[Cache API](/ja/docs/Web/API/CacheStorage)、ネットワーク状態データがあります）。この機能では、ブロックリストや許可リストを使用して影響を受けるウェブサイトを決定しません。

バウンストラッキングから保護する際、ブラウザーが正当な、トラッキングを伴わないリダイレクトフローの使用を妨げないことが重要です。例えば、シングルサインオン (SSO)、[ID 連携](/ja/docs/Web/API/FedCM_API#fedcm_concepts)、決済サービスでは、一般にユーザーを別のサイトにリダイレクトし、そこで何らかの操作を行い、その結果として状態情報を更新した後、元のサイトにリダイレクトします。

処理は次のとおりです。

1. ブラウザーはナビゲーションを監視し、ナビゲーションがリダイレクトされた経路である「バウンス」の一部に該当するサイトをフラグ付けします。これには、サーバーが開始したリダイレクトと、JavaScript がプログラムからナビゲーションを開始するクライアント側リダイレクトの両方が含まれます。
2. ブラウザーはフラグ付けされたサイトのリストを定期的に確認し、過去 45 日以内にユーザーが操作したかどうかを確認します。操作の例としては、ボタンをクリックする、フォームにデータを入力する、サイトをスクロールするなどがあります。操作は、バウンスを検出する前、検出中、検出後に行われる場合があります。
3. サイトにユーザー操作がなく、サードパーティ Cookie がブロックされている場合、その状態は削除されます。

判定は {{glossary("site", "サイト")}} 単位で行われます。そのため、`foo.site1.example` と `bar.site1.example` はどちらも `site1.example` として扱われます。

### 状態を伴うバウンスと状態を伴わないバウンス

以前の実装では、「状態を伴うバウンス」、つまりリダイレクト先のサイトが状態情報（Cookie など）を設定する「バウンス」の一部に該当するサイトだけをフラグ付けしていました。この方法が変更されたのは、ネットワーク状態などの他の種類の状態は自動的に設定されるものの、ユーザーを追跡するために操作できるからです。これらの種類の状態を考慮すると、すべてのバウンスは事実上状態を伴うものとなるため、「状態を伴うバウンス」を別のグループとして考えても意味がありません。

したがって、実装は「状態なしモード」で動作するよう更新されました。

## 仕様書

{{specifications}}

## ブラウザーの対応

- Chromium のバウンストラッキング対策の実装はバージョン 116 で提供され、ユーザー設定でサードパーティ Cookie をブロックしている場合に動作します。Chromium では、サードパーティ Cookie が既定で無効になるのは Chrome のシークレットモード（または Microsoft Edge の InPrivate モードなど、他のブラウザーで同等のモード）の場合だけです。Chromium 以外のレンダリングエンジンをベースにしたブラウザーは、サードパーティ Cookie を既定で常にブロックします。
- Firefox は、[Enhanced Tracking Protection](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop)<sup>(英語)</sup>が厳格モードに設定されている場合、[バウンストラッキング保護に対応](https://firefox-source-docs.mozilla.org/toolkit/components/antitracking/anti-tracking/bounce-tracking-protection/)<sup>(英語)</sup>します。
  - Firefox は既存の[リダイレクトトラッキング保護](/ja/docs/Web/Privacy/Guides/Redirect_tracking_protection)機能もバウンストラッキング保護と併用しています。既知のトラッカーリストに依存せずブラウザー間で共通の方法を提供するためです。
  - Firefox は実装を更新し、[バージョン 145](/ja/docs/Mozilla/Firefox/Releases/145)で状態なしモードで動作するようになりました。
- Safari は[仕様書](#仕様書)で定義されているバウンストラッキング対策を実装していません。Safari は独自のリストベースのバウンストラッキング保護を使用しており、[ITP 2.0](https://webkit.org/blog/8311/intelligent-tracking-prevention-2-0/)<sup>(英語)</sup>で最初に提供されました。また、仕様書の [Safari](https://privacycg.github.io/nav-tracking-mitigations/#mitigations-safari)<sup>(英語)</sup>の説明も参照してください。
