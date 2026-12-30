---
title: Supports-Loading-Mode ヘッダー
short-title: Supports-Loading-Mode
slug: Web/HTTP/Reference/Headers/Supports-Loading-Mode
l10n:
  sourceCommit: 1474534461893381d54c502e655f334b5568e597
---

{{securecontext_header}}{{SeeCompatTable}}

HTTP の **`Supports-Loading-Mode`** {{Glossary("response header", "レスポンスヘッダー")}}は、レスポンスが、それがなければ読み込みに失敗するような、新しい、よりリスクの高いコンテキストで読み込まれることを明示的に許可できるようにします。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">
        {{Glossary("CORS-safelisted response header", "CORS セーフリストレスポンスヘッダー")}}
      </th>
      <td>いいえ</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Supports-Loading-Mode: <client-hint-headers>
```

## ディレクティブ

`Supports-Loading-Mode` ヘッダーの値は、1 つ以上のトークンのリストで、次の値を含めることができます。

- `credentialed-prerender` {{experimental_inline}}
  - : 宛先オリジンが、クロスオリジンで同一サイトの[事前レンダリング](/ja/docs/Web/API/Speculation_Rules_API#事前レンダリングの使用)による文書の読み込みを明示的に許可していることを示します。
- `fenced-frame` {{experimental_inline}}
  - : レスポンスを[フェンスフレーム](/ja/docs/Web/API/Fenced_frame_API)の中に読み込むことができます。この明示的な許可がない場合、フェンスフレーム内のすべてのナビゲーションは失敗します。

## 例

```http
Supports-Loading-Mode: fenced-frame
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [フェンスフレーム API](/ja/docs/Web/API/Fenced_frame_API)
- [投機ルール API](/ja/docs/Web/API/Speculation_Rules_API)
- [投機的読み込み](/ja/docs/Web/Performance/Guides/Speculative_loading)
- [Prerender pages in Chrome for instant page navigations](https://developer.chrome.com/docs/web-platform/prerender-pages) (developer.chrome.com)
