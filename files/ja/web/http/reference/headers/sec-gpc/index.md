---
title: Sec-GPC ヘッダー
short-title: Sec-GPC
slug: Web/HTTP/Reference/Headers/Sec-GPC
l10n:
  sourceCommit: 513146a616213fee548fdcf72dc1359030eb3395
---

HTTP の **`Sec-GPC`** {{Glossary("request header", "リクエストヘッダー")}}は、ユーザーがウェブサイトやサービスによる個人情報の第三者への販売または共有に同意しているかどうかを示す、[Global Privacy Control](https://globalprivacycontrol.org/) (GPC) の仕組みの一部です。

仕様では、ユーザーがウェブサイトに対する同意を撤回したり与えたりする方法は定義されていません。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Request header", "リクエストヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>はい（<code>Sec-</code> プレフィックス）</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Sec-GPC: <preference>
```

## ディレクティブ

- `<preference>`
  - : 値が `1` の場合、ユーザーは自分の情報を第三者と共有したり第三者に販売したりしないことを希望していると示しています。
    それ以外の場合、このヘッダーは送信されません。これは、ユーザーがまだ判断していないか、自分の情報を第三者と共有したり第三者に販売したりしてもよいと考えていることを示します。

## 例

### JavaScript から Global Privacy Control の状態を読み取る

ユーザーの GPC の優先設定は、JavaScript から {{domxref("Navigator.globalPrivacyControl")}} または {{domxref("WorkerNavigator.globalPrivacyControl")}} プロパティを使って読み取ることもできます。

```js
navigator.globalPrivacyControl; // "false" or "true"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Navigator.globalPrivacyControl")}}
- {{HTTPHeader("DNT")}} ヘッダー
- {{HTTPHeader("Tk")}} ヘッダー
- [globalprivacycontrol.org](https://globalprivacycontrol.org/)
- [Wikipedia の Do Not Track](https://en.wikipedia.org/wiki/Do_Not_Track)
