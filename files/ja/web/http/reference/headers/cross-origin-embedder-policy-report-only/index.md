---
title: Cross-Origin-Embedder-Policy-Report-Only (COEP) ヘッダー
short-title: Cross-Origin-Embedder-Policy-Report-Only
slug: Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy-Report-Only
l10n:
  sourceCommit: 6d2e3efdf9ac0f62935d504c1fe87f5128e81f37
---

HTTP の **`Cross-Origin-Embedder-Policy-Report-Only`** (COEP) {{Glossary("response header", "レスポンスヘッダー")}}は、`no-cors` モードでリクエストされる別なオリジンのリソースの読み込みおよび埋め込みについて、現在の文書の _レポートのみ_ のポリシーを構成します。

このヘッダーにより、ウェブサイトの管理者は、{{HTTPHeader("Cross-Origin-Embedder-Policy")}} によってブロックされるはずのリソースについて、実際に読み込みを妨げることなく報告を受けることができます。
これにより、強制適用をより緩やかに導入できます。

ポリシー違反は、[Reporting API](/ja/docs/Web/API/Reporting_API) を使用して報告できます。
レポートは、ポリシーを設定するページで [`ReportingObserver`](/en-US/docs/Web/API/ReportingObserver) を使用して観測でき、{{HTTPHeader("Reporting-Endpoints")}} HTTP レスポンスヘッダーで定義され、[`report-to`](#report-to_endpoint_name) パラメーターで選択されたサーバーエンドポイントへ送信できます。
詳しくは {{domxref("COEPViolationReport")}} を参照してください。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Cross-Origin-Embedder-Policy-Report-Only: <token>; <parameter>
```

### ディレクティブ

ヘッダーは、トークンを 1 つだけと `report-to` エンドポイントを指定して設定すべきです。

ヘッダーを複数回設定したり、複数のトークンを指定したりすることは、`unsafe-none` を設定することと等しくなります。
`report-to` を省略すると、ヘッダーは機能的には無効になります。

`<token>` の値は次のいずれかです。

- `unsafe-none`
  - : 文書が、`no-cors` モードでリクエストされた別なオリジンのリソースを、{{HTTPHeader("Cross-Origin-Resource-Policy")}} ヘッダーによる明示的な許可なしに読み込むことを許可します。
    これがデフォルト値です。

- `require-corp`
  - : 文書は、`no-cors` モードでリクエストされたリソースについては、同じオリジンからのものか、埋め込みを許可する値に {{HTTPHeader("Cross-Origin-Resource-Policy")}} ヘッダーを明示的に設定したリソースのみを読み込むことができます。

    別なオリジンのリソースの読み込みは、次の場合を除き COEP によってブロックされます。
    - リソースが `no-cors` モードでリクエストされ、レスポンスに、文書のオリジンへの読み込みを許可する {{HTTPHeader("Cross-Origin-Resource-Policy")}} ヘッダーが含まれている場合。
    - リソースが `cors` モードでリクエストされている場合。例えば、HTML で [`crossorigin`](/ja/docs/Web/HTML/Reference/Attributes/crossorigin) 属性を使用したり、JavaScript で [`{mode="cors"}`](/ja/docs/Web/API/RequestInit#cors) を指定してリクエストしたりする場合です。
      `cors` モードのリクエストは、COEP によってブロックされたり COEP 違反を引き起こしたりすることはありませんが、CORS によって許可されている必要はあります。

- `credentialless`
  - : 文書は、[`no-cors` モード](/ja/docs/Web/API/Request/mode)でリクエストされた別なオリジンからのリソースを、{{HTTPHeader("Cross-Origin-Resource-Policy")}} ヘッダーを介した明示的な許可を必要と**せずに**読み込むことができます。
    この場合、リクエストは資格情報なしで送信されます。リクエストではクッキーが省略され、レスポンスでは無視されます。

    他の[リクエストモード](/ja/docs/Web/API/Request/mode#cors)における別なオリジンからの読み込み動作は、[`require-corp`](#require-corp) の場合と同様です。
    例えば、`cors` モードでリクエストされた別なオリジンのリソースは、CORS に対応している（かつ許可されている）必要があります。

`<parameter>` は任意で、次の値を指定できます。

- `report-to <endpoint_name>` {{optional_inline}}
  - : `<endpoint_name>` は、ポリシー違反の送信先となるエンドポイントの名前です。
    名前と特定のエンドポイントとの対応付けは、{{httpheader("Reporting-Endpoints")}} HTTP ヘッダーで別途定義されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Cross-Origin-Embedder-Policy")}}
- {{HTTPHeader("Cross-Origin-Opener-Policy")}}
- {{domxref("Window.crossOriginIsolated")}} および {{domxref("WorkerGlobalScope.crossOriginIsolated")}}
- {{domxref("ReportingObserver")}}
- {{domxref("COEPViolationReport")}}
- [Reporting API](/ja/docs/Web/API/Reporting_API)
- [Cross Origin Opener Policy](https://web.dev/articles/why-coop-coep#coep)（_Why you need "cross-origin isolated" for powerful features_、web.dev、2020 年）
- [COOP and COEP explained: Artur Janc, Charlie Reis, Anne van Kesteren](https://docs.google.com/document/d/1zDlfvfTJ_9e8Jdc8ehuV4zMEu9ySMCiTGMS9y0GU92k/edit?tab=t.0)（2020 年）
