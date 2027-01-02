---
title: Integrity-Policy-Report-Only ヘッダー
short-title: Integrity-Policy-Report-Only
slug: Web/HTTP/Reference/Headers/Integrity-Policy-Report-Only
l10n:
  sourceCommit: ea7722e995404f47bfaa0d7d0c011472d85aa972
---

HTTP の **`Integrity-Policy-Report-Only`** レスポンスヘッダーは、ウェブサイトの管理者が、ユーザーエージェントが読み込むリソースのうち、完全性ポリシーが強制適用されていた場合（{{HTTPHeader("Integrity-Policy")}} ヘッダーを使用）に[サブリソース完全性](/ja/docs/Web/Security/Defenses/Subresource_Integrity)の保証に違反することになるものを報告できるようにします。

ポリシー違反は、[レポート API](/ja/docs/Web/API/Reporting_API) を使用して報告できます。
レポートは、ポリシーが強制適用されるページで [`ReportingObserver`](/ja/docs/Web/API/ReportingObserver) を使用して観測でき、{{HTTPHeader("Reporting-Endpoints")}} HTTP レスポンスヘッダーで定義され、[`endpoints`](#endpoints) フィールドで選択されたサーバーエンドポイントへ送信できます。
詳しくは {{domxref("IntegrityViolationReport")}} を参照してください。

このヘッダーにより、開発者は[完全性ポリシー](/ja/docs/Web/Security/Defenses/Subresource_Integrity#integrity_policy)をテストし、コンテンツの問題を修正してから、最終的にポリシーを強制適用する {{HTTPHeader("Integrity-Policy")}} ヘッダーを導入できます。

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
Integrity-Policy-Report-Only: blocked-destinations=(<destination>),sources=(<source>),endpoints=(<endpoint>)
```

ヘッダーの値は、次のキーを持つ構造化フィールドの辞書として定義されます。

- `blocked-destinations`
  - : 有効な完全性メタデータを含まなければならない[リクエストの宛先](/ja/docs/Web/API/Request/destination)のリストです。
    許可される値は次のとおりです。
    - `script`
      - : スクリプトのリソースです。
    - `style`
      - : スタイルシートのリソースです。

- `sources` {{optional_inline}}
  - : 完全性メタデータを含まなければならない完全性のソースのリストです。
    許可される値は次のとおりです。
    - `inline`
      - : 完全性メタデータのソースがコンテンツにインラインで含まれているもので、例えば [integrity 属性](/ja/docs/Web/API/HTMLScriptElement/integrity)です。
        これがデフォルト値です。

        これはデフォルト値であり唯一の値であるため、`sources` を省略することは `sources=(inline)` を指定することと等価です。

- `endpoints` {{optional_inline}}
  - : レポートの送信先を示す[レポートエンドポイント名](/ja/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints#endpoint)のリストです。
    レポートエンドポイントは、{{httpheader("Reporting-Endpoints")}} ヘッダーで定義しなければなりません。

## 例

### スクリプトに完全性メタデータがない場合に報告する

この例では、{{htmlelement("script")}}（または `HTMLScriptElement`）が `integrity` 属性を指定していない場合、またはスクリプトのリソースが [no-cors](/ja/docs/Web/API/Request/mode#no-cors) モードでリクエストされた場合に、サーバーエンドポイントへ報告する文書を示します。

`Integrity-Policy-Report-Only` で使用される `integrity-endpoint` は、{{httpheader("Reporting-Endpoints")}} ヘッダーで定義されていることに注意してください。

```http
Reporting-Endpoints: integrity-endpoint="https://example.com/integrity", backup-integrity-endpoint="https://report-provider.example/integrity"
Integrity-Policy-Report-Only: blocked-destinations=(script), endpoints=(integrity-endpoint backup-integrity-endpoint)
```

[レポートのペイロード](/ja/docs/Web/API/Reporting_API#reporting_server_endpoints)は、次のようになります。
`body.reportOnly` プロパティが `true` であることに注意してください。これは、レポートが `Integrity-Policy-Report-Only` の違反によって発生したためです。

```json
[
  {
    "age": 176279,
    "type": "integrity-violation",
    "url": "https://example.com",
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36",
    "body": {
      "documentURL": "https://example.com",
      "blockedURL": "https://example.com/main.js",
      "destination": "script",
      "reportOnly": true
    }
  }
]
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Integrity-Policy")}}
- {{HTTPHeader("Reporting-Endpoints")}}
- {{domxref("ReportingObserver")}}
- {{domxref("IntegrityViolationReport")}}
- [サブリソース完全性](/ja/docs/Web/Security/Defenses/Subresource_Integrity#integrity_policy)の[完全性ポリシー](/ja/docs/Web/Security/Defenses/Subresource_Integrity#integrity_policy)
- [レポート API](/ja/docs/Web/API/Reporting_API)
