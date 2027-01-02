---
title: referrerpolicy
slug: Web/SVG/Reference/Attribute/referrerpolicy
l10n:
  sourceCommit: 8ae90c06d95ae6d0ccae0feb06ccab676fafbd24
---

**`referrerpolicy`** 属性は、SVG の `<a>` 要素のリンクを使用してリソースを取得する、または移動する際に送信するリファラー情報を示します。この属性は次の SVG 要素で使用できます。

- {{SVGElement("a")}}

## 例

```html
<svg viewBox="0 0 150 20" xmlns="http://www.w3.org/2000/svg">
  <a href="https://example.com" referrerpolicy="origin">
    <text x="5" y="15">ウェブサイト</text>
  </a>
</svg>
```

{{EmbedLiveSample("例", "300", "100")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>no-referrer</code> | <code>no-referrer-when-downgrade</code> |
        <code>origin</code> | <code>origin-when-cross-origin</code> |
        <code>same-origin</code> | <code>strict-origin</code> |
        <code>strict-origin-when-cross-origin</code> | <code>unsafe-url</code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>strict-origin-when-cross-origin</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `no-referrer`
  - : {{HTTPHeader("Referer")}} ヘッダーは送信されません。
- `no-referrer-when-downgrade`
  - : プロトコルのセキュリティ水準が同等またはそれ以上の場合（HTTP→HTTP、HTTP→HTTPS、HTTPS→HTTPS）は完全な URL（{{glossary("origin", "オリジン")}}、パス、クエリー文字列）を送信しますが、安全性の低い宛先（HTTPS→HTTP）にはヘッダーを送信しません。
- `origin`
  - : {{HTTPHeader("Referer")}} ヘッダーは、URL のオリジンのみを送信します。例えば、`https://example.com/page.html` の文書は、リファラーとして `https://example.com/` を送信します。
- `origin-when-cross-origin`
  - : {{glossary("Same-origin policy", "同一オリジン")}}リクエストでは完全な URL を送信しますが、オリジン間リクエストではオリジンのみを送信し、安全性の低い宛先（HTTPS→HTTP）にはヘッダーを送信しません。
- `same-origin`
  - : {{glossary("Same-origin policy", "同一オリジン")}}リクエストには完全な URL のみを送信しますが、オリジン間リクエストにはヘッダーを送信しません。
- `strict-origin`
  - : プロトコルのセキュリティ水準が同等の場合はオリジンのみを送信しますが、安全性の低い宛先にはヘッダーを送信しません。
- `strict-origin-when-cross-origin`
  - : デフォルト値です。同一オリジンリクエストでは完全な URL を送信しますが、オリジン間リクエストではオリジンのみを送信し、安全性の低い宛先には {{HTTPHeader("Referer")}} ヘッダーを送信しません。
- `unsafe-url`
  - : セキュリティ水準にかかわらず、すべての処理で完全な URL を送信します。
    > [!WARNING]
    > このポリシーは、HTTPS から HTTP に移動する際に私的情報を漏洩する可能性があります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGAttr("href")}}
- {{HTTPHeader("Referrer-Policy")}} ヘッダー
- {{domxref("SVGAElement.referrerPolicy")}}
