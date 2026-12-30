---
title: "Window: external プロパティ"
short-title: external
slug: Web/API/Window/external
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`external`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、`External` インターフェイスのインスタンスを返します。このインターフェイスは外部の検索プロバイダーをブラウザーに追加する関連の関数を格納するように意図されていました。しかし、これは現在非推奨のものであり、含まれるメソッドは仕様通り何もしないダミー関数になっています。

## インスタンスメソッド

`External` オブジェクトで、以下のメソッドがあります。

<table class="fullwidth-table">
  <tbody>
    <tr>
      <th>メソッド</th>
      <th>説明</th>
    </tr>
    <tr>
      <td>
        <code>AddSearchProvider(descriptionURL)</code>
      </td>
      <td>
        ダミー関数。何もしません。検索説明の<a href="/ja/docs/Web/XML/Guides/OpenSearch">登録</a>に使用されました。
      </td>
    </tr>
    <tr>
      <td><code>IsSearchProviderInstalled()</code></td>
      <td>ダミー関数。何もしません。</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
