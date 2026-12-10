---
title: "`headingreset` グローバル属性"
short-title: headingreset
slug: Web/HTML/Reference/Global_attributes/headingreset
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

**`headingreset`** [グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)は、祖先要素の [`headingoffset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset) 値を、設定された要素内の[見出し要素](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)に適用するのを停止します。

## 値

これは[論理属性](/ja/docs/Glossary/Boolean/HTML)で、存在すると効果があります。値は無視されるため、`headingreset`、`headingreset=""`、`headingreset="false"` はすべて同じ効果があります。

## 解説

ブラウザーが見出し要素の[見出しレベル](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset#解説)を計算するとき、祖先要素をたどりながら、見つけた [`headingoffset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset) 値を加算します。`headingreset` 属性はそのたどり処理を停止します。要素自身に設定されたオフセットはカウントされますが、それより上位の祖先はオフセットに寄与しません。

この属性は、ダイアログやポップオーバー、別のソースから挿入されたマークアップなど、周囲の文書構造に含まれないコンテンツに使用します。これらの見出しは、要素名のレベルを使用します。

要素が `headingoffset` と `headingreset` の両方を持つ場合、要素自身のオフセットが適用され、その上位の要素はすべて破棄されます。

## 例

### ダイアログ内で見出しレベルをリセット

この例では、`<section>` は見出しを `2` レベルずらすため、直下の見出しはレベル `3` になります。`<dialog>` 要素には `headingreset` があるため、section のオフセットはダイアログ内の見出しには届きません。ダイアログ内の見出しはレベル `1` のままです。

```html
<section headingoffset="2">
  <h1>レベル 3</h1>

  <dialog headingreset>
    <h1>レベル 1</h1>
    <p>section のオフセットはここには適用されません。</p>
  </dialog>
</section>
```

### 同じ要素で `headingreset` と `headingoffset` を使用

この例では、外側のオフセット `3` は見出しには届きません。`headingreset` を持つ要素のオフセットだけが適用されるため、見出しはレベル `2` になります。

```html
<div headingoffset="3">
  <div headingreset headingoffset="1">
    <h1>レベル 2</h1>
  </div>
</div>
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`headingoffset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingoffset) グローバル属性
- [`<h1>`–`<h6>`](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements) 要素
- [`aria-level`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) 属性
