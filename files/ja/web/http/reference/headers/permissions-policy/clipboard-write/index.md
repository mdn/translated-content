---
title: "Permissions-Policy: clipboard-write ディレクティブ"
short-title: clipboard-write
slug: Web/HTTP/Reference/Headers/Permissions-Policy/clipboard-write
l10n:
  sourceCommit: 9274067a31863bf4ce49bd8dc3a2623e1f3f7590
---

HTTP の {{HTTPHeader("Permissions-Policy")}} ヘッダーの `clipboard-write` ディレクティブは、現在の文書が[クリップボード API](/ja/docs/Web/API/Clipboard_API) の {{domxref("Clipboard.write", "write()")}} メソッドおよび {{domxref("Clipboard.writeText", "writeText()")}} メソッドを使用してシステムクリップボードへデータを書き込めるかどうかを制御します。

定義されたポリシーによってこの機能の使用がブロックされている場合、`write()` および `writeText()` の呼び出しは `NotAllowedError` の {{domxref("DOMException")}} で拒否されます。

## 構文

```http
Permissions-Policy: clipboard-write=<allowlist>;
```

- `<allowlist>`
  - : この機能を使用する権限が与えられたオリジンのリストです。
    詳しくは、[`Permissions-Policy` の構文](/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy#構文)を参照してください。

## デフォルトのポリシー

`clipboard-write` のデフォルトの許可リストは `self` です。

## 例

### 基本的な用途

SecureCorp Inc. は、オリジンが `https://example.com` のものを除き、オリジンをまたぐすべての iframe 内で `clipboard-write` を無効にしたいとします。
権限ポリシーを定義するため、次の HTTP レスポンスヘッダーを送信します。

```http
Permissions-Policy: clipboard-write=(self "https://example.com")
```

SecureCorp Inc. は、クリップボードへ書き込む必要がある `https://example.com` からのコンテンツをホストする各 `<iframe>` 要素に、{{HTMLElement("iframe", "allow", "#属性")}} 属性も指定する必要があります。

```html
<iframe src="https://example.com/copy-widget" allow="clipboard-write"></iframe>
```

このヘッダーと `allow` 属性を使用すると、次のようになります。

- 最上位の文書と同一オリジンの iframe では、クリップボードへ書き込むことができます。
  同一オリジンの iframe では `allow` 属性は不要です。
- `https://example.com` からのコンテンツをホストする iframe では、クリップボードへ書き込むことができます。
  デフォルトの許可リスト (`self`) に `https://example.com` が含まれていないため、`allow` 属性がない場合は書き込めません。
- その他のオリジンからのコンテンツをホストする iframe では、たとえ `allow="clipboard-write"` を設定していてもクリップボードへ書き込めません。そのオリジンがヘッダーの許可リストに含まれていないためです。

詳しくは、権限ポリシーガイドの[許可リスト](/ja/docs/Web/HTTP/Guides/Permissions_Policy#許可リスト)と[埋め込みコンテンツのポリシーの継承](/ja/docs/Web/HTTP/Guides/Permissions_Policy#埋め込みコンテンツのポリシーの継承)を参照してください。

### デフォルトのポリシーの使用

`Permissions-Policy` ヘッダーで `clipboard-write` の許可リストが設定されていない場合、デフォルトの許可リスト `self` が適用されます。
これにより、最上位の文書と同一オリジンの iframe で機能を使用できます。また、オリジンをまたぐ iframe でも `allow` 属性が設定されていれば使用できます。

```html
<iframe src="https://other.com/share-widget" allow="clipboard-write"></iframe>
```

## 仕様書

この機能はどの仕様にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [クリップボード API のセキュリティの考慮事項](/ja/docs/Web/API/Clipboard_API#セキュリティの考慮事項)
- [権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)
- {{domxref("Clipboard.write()")}}
- {{domxref("Clipboard.writeText()")}}
