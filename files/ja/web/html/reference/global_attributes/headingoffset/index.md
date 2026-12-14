---
title: "`headingoffset` グローバル属性"
short-title: headingoffset
slug: Web/HTML/Reference/Global_attributes/headingoffset
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

**`headingoffset`** [グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)は、設定された要素内の[見出し要素](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)の計算済み見出しレベルを、見出しの記述に使用する要素を変更せずに増加させます。

## 値

`0` 以上 `8` 以下の有効な非負整数です。非負整数として構文解析できない値は、オフセット `0` として扱われます。

## 解説

各見出し要素には**計算済み見出しレベル**があり、支援技術がユーザーに公開するレベルです。`headingoffset` がない場合、そのレベルは要素名の数字です。[`<h1>`](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements) は `1`、`<h2>` は `2` のように続きます。

`headingoffset` 属性は、その数字に加算します。見出しのオフセットを求めるため、ブラウザーは見出し要素自体から開始し、祖先要素をたどります（シャドウ境界を越えてシャドウホストに移動します）。見つけたすべての `headingoffset` 値を加算します。オフセットは累積します。つまり、`headingoffset="1"` を持つ要素内にある `<h1>` が、さらに `headingoffset="2"` を持つ要素内にある場合、計算済み見出しレベルは `4` になります。

たどり始める位置は見出し要素自体なので、見出し自体のオフセットもカウントされます。`<h1 headingoffset="2">` の計算済み見出しレベルは `3` です。

祖先要素をたどる処理は、[`headingreset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingreset) 属性を持つ最初の要素で停止します。ただし、その要素自身の `headingoffset` は加算した後です。

オフセットを合計した結果がそれより大きくても、計算済み見出しレベルが `9` を超えることはありません。HTML に `<h6>` より上位の見出し要素がないため、レベル `7`、`8`、`9` は `headingoffset` 属性または [`aria-level`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) 属性によってのみ生成できます。

この属性は計算済み見出しレベルにのみ影響します。次の項目は変更しません。

- 要素名。したがって、`h1` などの CSS セレクターは一致したままになり、見出しの既定のスタイルも変更されません。
- 要素の [ARIA ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role)。ロールは `heading` のままです。
- 見出しに明示的に指定された `aria-level` 属性。これは計算済み見出しレベルより優先されます。

オフセットは見出しとその祖先から得られるため、再利用可能なコンポーネントでは、タイトルに `<h1>` を使用するなど、常に同じ見出しマークアップを使用できます。その後、見出しを編集せずに、ページ内の任意の階層で同じマークアップを使用できます。これにより、フォントサイズのために見出し要素を選択することによるアクセシビリティ上の問題も回避できます。

## アクセシビリティ

スクリーンリーダーのユーザーは見出しを使って移動し、見出しレベルを頼りにページの構造を理解します。`headingoffset` を使用してレベルをページの視覚的な構造に一致させ、スクリーンリーダーまたはブラウザーのアクセシビリティインスペクターで結果を確認してください。

この属性に対応していないブラウザーでは、見出しは要素名のレベルを維持するため、オフセットがなくてもマークアップが意味を成す必要があります。

## 例

### コンポーネント内の見出しオフセット

この例では、マークアップで同じコンポーネント構造を 2 回使用します。`<article>` に `<h1>` タイトルがあります。2 番目の構造は、見出しを 1 レベルずつずらす `<section>` 内に入れ子になっています。

```html
<h1>昆虫ガイド</h1>

<article>
  <h1>甲虫</h1>
  <p>甲虫の前翅は硬化しています。</p>
</article>

<section headingoffset="1">
  <h1>付録</h1>
  <article>
    <h1>甲虫再考</h1>
    <p>同じコンポーネントを 1 レベル深く置いています。</p>
  </article>
</section>
```

計算済み見出しレベルは次のとおりです。

- `昆虫ガイド`: レベル 1
- `甲虫`: レベル 1
- `付録`: レベル 2
- `甲虫再考`: レベル 2

### オフセットの累積

入れ子になった要素のオフセットは加算されるため、この `<h2>` の計算済み見出しレベルは `5` です。

```html
<article headingoffset="1">
  <section headingoffset="2">
    <h2>レベル 5</h2>
  </section>
</article>
```

### オフセットの停止

[`headingreset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingreset) 属性を持つ要素は、祖先要素のオフセットが子孫要素に適用されないようにします。これは、ダイアログのように周囲の文書構造に属さないコンテンツに便利です。

```html
<section headingoffset="2">
  <h1>レベル 3</h1>

  <dialog headingreset>
    <h1>レベル 1</h1>
  </dialog>
</section>
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`headingreset`](/ja/docs/Web/HTML/Reference/Global_attributes/headingreset) グローバル属性
- [`<h1>`–`<h6>`](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements) 要素
- [`aria-level`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level) 属性
- [ARIA: 見出しロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/heading_role)
