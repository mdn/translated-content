---
title: Speculation-Rules ヘッダー
short-title: Speculation-Rules
slug: Web/HTTP/Reference/Headers/Speculation-Rules
l10n:
  sourceCommit: 25abd448c8a088e9f333360dea0adbe8143e6b86
---

HTTP の **`Speculation-Rules`** {{Glossary("response header", "レスポンスヘッダー")}}は、投機ルールの JSON 定義を含むテキストリソースを指す 1 つ以上の URL を提供します。レスポンスが HTML 文書の場合、これらのルールは文書の投機ルールセットに追加されます。詳細は[投機ルール API](/ja/docs/Web/API/Speculation_Rules_API) を参照してください。

投機ルールの JSON を含むリソースファイルには、有効な任意の名前と拡張子を使用できますが、[`destination`](/ja/docs/Web/API/Request/destination) 型は [`speculationrules`](/ja/docs/Web/API/Request/destination#speculationrules) でリクエストされ、`application/speculationrules+json` の MIME タイプで提供される必要があります。

> [!NOTE]
> この仕組みは、インラインの [`<script type="speculationrules">`](/ja/docs/Web/HTML/Reference/Elements/script/type/speculationrules) 要素内に JSON 定義を指定する方法に代わるものです。開発者が文書自体を直接変更できない場合に、HTTP ヘッダーを指定すると便利です。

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
Speculation-Rules: <url-list>
```

## ディレクティブ

- `<url-list>`
  - : 投機ルールの JSON 定義を含むテキストリソースを指す URL のカンマ区切りリストです。テキストファイルに含まれる JSON は、インラインの `<script type="speculationrules">` 要素内に含まれるものと同じルールに従う必要があります。構文リファレンスは[投機ルールの JSON 表現](/ja/docs/Web/HTML/Reference/Elements/script/type/speculationrules#投機ルールの_json_表現)を参照してください。

## 例

### 単一ファイルを参照する Speculation-Rules フィールド

次のレスポンスには、1 つのファイル参照が含まれています。

```http
Speculation-Rules: "/rules/prefetch.json"
```

### 複数ファイルを参照する Speculation-Rules フィールド

次のレスポンスには、カンマ区切りリストとして複数のファイル参照が含まれています。

```http
Speculation-Rules: "/rules/prefetch.json","/rules/prerender.json"
```

> [!NOTE]
> URL の値は引用符で囲む必要があります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [投機ルール API](/ja/docs/Web/API/Speculation_Rules_API)
- [`<script type="speculationrules">`](/ja/docs/Web/HTML/Reference/Elements/script/type/speculationrules)
