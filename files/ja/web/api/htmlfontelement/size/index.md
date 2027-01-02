---
title: "HTMLFontElement: size プロパティ"
short-title: size
slug: Web/API/HTMLFontElement/size
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

廃止された **`HTMLFontElement.size`** プロパティは、HTML の [`size`](/ja/docs/Web/HTML/Reference/Elements/font#size) 属性を反映した文字列です。
これは 1 から 7 までのフォントサイズか、例えば -2 や +1 のようなデフォルト値 3 からの相対値を格納します。

文字列の形式は以下の HTML マイクロ構文のいずれかに従う必要があります。

<table class="no-markdown">
  <thead>
    <tr>
      <th scope="col">マイクロ構文</th>
      <th scope="col">説明</th>
      <th scope="col">例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>有効な数値のサイズ文字列</td>
      <td><em>1 ～ 7 の範囲の整数値</em></td>
      <td><code>6</code></td>
    </tr>
    <tr>
      <td>相対的なサイズ文字列</td>
      <td>
        <em>+x または -x、x は 3 に対する相対数（結果は 1 〜 7 の範囲でなければなりません）</em>
      </td>
      <td>
        <code>+2<br />-1</code>
      </td>
    </tr>
  </tbody>
</table>

## 値

文字列です。

## 例

```js
// HTML 内に <font id="f"> 要素があると仮定

const f = document.getElementById("f");
f.size = "6";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 所属先の {{domxref("HTMLFontElement")}} インターフェイス
