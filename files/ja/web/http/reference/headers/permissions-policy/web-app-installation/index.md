---
title: "Permissions-Policy: web-app-installation ディレクティブ"
short-title: web-app-installation
slug: Web/HTTP/Reference/Headers/Permissions-Policy/web-app-installation
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

HTTP の {{HTTPHeader("Permissions-Policy")}} ヘッダーの `web-app-installation` ディレクティブは、現在の文書が {{domxref("Navigator.install()")}} メソッドを介して[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) をインストールすることを許可するかどうかを制御します。

具体的には、定義されたポリシーが使用をブロックする場合、インストールは失敗します。

## 構文

```http
Permissions-Policy: web-app-installation=<allowlist>;
```

- `<allowlist>`
  - : この機能を使用する権限が付与されるオリジンのリストです。詳しくは [`Permissions-Policy` の構文](/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy#構文)を参照してください。

## デフォルトポリシー

`web-app-installation` のデフォルトの許可リストは `self` です。トップレベルの閲覧コンテキストは、デフォルトで `Navigator.install()` メソッドへアクセスすることができます。

> [!NOTE]
> {{htmlelement("iframe")}} 要素内で実行されるコードは、`Navigator.install()` を使用することを許可されません。したがって、このポリシーディレクティブの唯一の用途は、値を `()` に設定することで、自分自身の文書による `install()` の使用をブロックすることです。

## 例

### ウェブアプリのインストールをブロック

トップレベルの文書が `Navigator.install()` メソッドを使用して PWA をインストールできないようにするには、`Permissions-Policy` ヘッダーで空の許可リストを設定します。

```http
Permissions-Policy: web-app-installation=();
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Navigator.install()")}}
- {{HTTPHeader("Permissions-Policy")}} ヘッダー
- [権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)
