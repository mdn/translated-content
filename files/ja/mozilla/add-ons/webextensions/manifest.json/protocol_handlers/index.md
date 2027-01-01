---
title: protocol_handlers
slug: Mozilla/Add-ons/WebExtensions/manifest.json/protocol_handlers
l10n:
  sourceCommit: 09109b6f9444d22215ba330ec1e64e73980b2a6c
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Array</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>いいえ</td>
    </tr>
    <tr>
      <th scope="row">マニフェストのバージョン</th>
      <td>2 またはそれ以降</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"protocol_handlers": [
  {
    "protocol": "ircs",
    "name": "IRC Mozilla Extension",
    "uriTemplate": "https://irccloud.mozilla.com/#!/%s"
  }
]</pre
        >
      </td>
    </tr>
  </tbody>
</table>

このキーを使用して、ウェブベースのプロトコルハンドラーを一つ以上登録します。

プロトコルハンドラーは、特定の種類のリンクを処理する方法を知るアプリケーションです。例えば、メールクライアントは `mailto:` リンクのプロトコルハンドラーです。ユーザーが `mailto:` リンクをクリックすると、ブラウザーは `mailto:` プロトコルのハンドラーとして選択されたアプリケーションを開きます。または、設定によってはハンドラーの選択肢を提示します。

> [!NOTE]
> デフォルトでは、拡張機能はプライベートブラウジングウィンドウで動作しません。プロトコルハンドラーは拡張機能の一部であるため、デフォルトではプライベートブラウジングウィンドウでは動作しません。拡張機能がプライベートブラウジングウィンドウにアクセスできるか、拡張機能のプロトコルハンドラーを有効にするかは、ユーザーが制御します。詳細については、[プライベートブラウジングでの拡張機能](https://support.mozilla.org/ja/kb/extensions-private-browsing)を参照してください。拡張機能は {{WebExtAPIRef("extension.isAllowedIncognitoAccess")}} を使用して、プライベートブラウジングウィンドウへのアクセスが許可されているか確認できます。

このキーを使用して、特定のプロトコルのハンドラーとしてウェブサイトを登録できます。このキーの構文と意味は [`Navigator.registerProtocolHandler()`](/ja/docs/Web/API/Navigator/registerProtocolHandler) 関数とよく似ていますが、違いは `registerProtocolHandler()` ではウェブサイト自身だけをハンドラーとして登録できる点です。

プロトコルハンドラーは 3 つのプロパティを持ち、すべて必須です:

- `protocol`
  - : プロトコルを定義する文字列。次のいずれか:
    - 次のいずれかです: "bitcoin", "dat", "dweb", "ftp", "geo", "gopher", "im", "ipfs", "ipns", "irc", "ircs", "magnet", "mailto", "matrix", "mms", "news", "nntp", "sip", "sms", "smsto", "ssb", "ssh", "tel", "urn", "webcal", "wtai", "xmpp"。
    - "web+" や "ext+"で始まるカスタム名からなる文字列。例えば: "web+foo" や "ext+foo"。カスタム名は小文字の ASCII 文字列でなければならない。拡張機能は "ext+" の形式を使うのが推奨です。

- `name`
  - : プロトコルハンドラーを表す文字列。これはユーザーがハンドラーにリンクを開くかどうか問い合わせた時に、ユーザーに表示されます。
- `uriTemplate`
  - : ハンドラーの URL を表す。この文字列はプレースホルダーとして "%s" を入れる必要があります: これは処理される文書の URL がエスケープされたもので置き換えられます。この URL は本当の URL や電話番号、電子メールアドレス、などです。これは[ローカライズ可能なプロパティ](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization#internationalizing_manifest.json)です。

## 例

```json
"protocol_handlers": [
  {
    "protocol": "magnet",
    "name": "Magnet Extension",
    "uriTemplate": "https://example.com/#!/%s"
  }
]
```

許可リストにないプロトコルの場合、'ext+' で始める必要があります。

```json
"protocol_handlers": [
  {
    "protocol": "ext+foo",
    "name": "Foo Extension",
    "uriTemplate": "https://example.com/#!/%s"
  }
]
```

ハンドラーには[拡張機能ページ](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Extension_pages)も指定できます。

```json
"protocol_handlers": [
  {
    "protocol": "magnet",
    "name": "Magnet Extension",
    "uriTemplate": "/example.xhtml#!/%s"
  }
]
```

## ブラウザーの互換性

{{Compat}}
