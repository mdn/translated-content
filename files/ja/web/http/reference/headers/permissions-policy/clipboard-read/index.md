---
title: "Permissions-Policy: clipboard-read ディレクティブ"
short-title: clipboard-read
slug: Web/HTTP/Reference/Headers/Permissions-Policy/clipboard-read
l10n:
  sourceCommit: 9274067a31863bf4ce49bd8dc3a2623e1f3f7590
---

HTTP の {{HTTPHeader("Permissions-Policy")}} ヘッダーの `clipboard-read` ディレクティブは、現在の文書が[クリップボード API](/ja/docs/Web/API/Clipboard_API) の {{domxref("Clipboard.read", "read()")}} メソッドおよび {{domxref("Clipboard.readText", "readText()")}} メソッドを使用してシステムクリップボードからデータを読み取れるかどうかを制御します。

定義されたポリシーによってこの機能の使用がブロックされている場合、`read()` および `readText()` の呼び出しは `NotAllowedError` の {{domxref("DOMException")}} で拒否されます。

## 構文

```http
Permissions-Policy: clipboard-read=<allowlist>;
```

- `<allowlist>`
  - : この機能を使用する権限が与えられたオリジンのリストです。
    詳しくは、[`Permissions-Policy` の構文](/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy#構文)を参照してください。

## デフォルトのポリシー

`clipboard-read` のデフォルトの許可リストは `self` です。

## 例

### 基本的な用途

SecureCorp Inc. は、オリジンが `https://example.com` のものを除き、オリジンをまたぐすべての iframe 内で `clipboard-read` を無効にしたいとします。
権限ポリシーを定義するため、次の HTTP レスポンスヘッダーを送信します。

```http
Permissions-Policy: clipboard-read=(self "https://example.com")
```

SecureCorp Inc. は、クリップボードを読み取る必要がある `https://example.com` からのコンテンツをホストする各 `<iframe>` 要素に、{{HTMLElement("iframe", "allow", "#属性")}} 属性も指定する必要があります。

```html
<iframe src="https://example.com/notes-app" allow="clipboard-read"></iframe>
```

このヘッダーと `allow` 属性を使用すると、次のようになります。

- 最上位の文書と同一オリジンの iframe では、クリップボードを読み取ることができます。
  同一オリジンの iframe では `allow` 属性は不要です。
- `https://example.com` からのコンテンツをホストする iframe では、クリップボードを読み取ることができます。
  デフォルトの許可リスト (`self`) に `https://example.com` が含まれていないため、`allow` 属性がない場合は読み取れません。
- その他のオリジンからのコンテンツをホストする iframe では、たとえ `allow="clipboard-read"` を設定していてもクリップボードを読み取れません。そのオリジンがヘッダーの許可リストに含まれていないためです。

詳しくは、権限ポリシーガイドの[許可リスト](/ja/docs/Web/HTTP/Guides/Permissions_Policy#許可リスト)と[埋め込みコンテンツのポリシーの継承](/ja/docs/Web/HTTP/Guides/Permissions_Policy#埋め込みコンテンツのポリシーの継承)を参照してください。

### デフォルトのポリシーの使用

`Permissions-Policy` ヘッダーで `clipboard-read` の許可リストが設定されていない場合、デフォルトの許可リスト `self` が適用されます。
これにより、最上位の文書と同一オリジンの iframe で機能を使用できます。また、オリジンをまたぐ iframe でも `allow` 属性が設定されていれば使用できます。

```html
<iframe src="https://other.com/paste-tool" allow="clipboard-read"></iframe>
```

## 仕様書

この機能はどの仕様にも含まれていません。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [クリップボード API のセキュリティの考慮事項](/ja/docs/Web/API/Clipboard_API#セキュリティの考慮事項)
- [権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)
- {{domxref("Clipboard.read()")}}
- {{domxref("Clipboard.readText()")}}
