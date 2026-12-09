---
title: "ARIA: rowheader ロール"
short-title: rowheader
slug: Web/Accessibility/ARIA/Reference/Roles/rowheader_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`role="rowheader"` を持つ要素は、[`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、[`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) の表形式構造内で、[row](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) の見出し情報を含む [cell](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role) です。

## 解説

`rowheader` は行の見出し [`cell`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role) で、同じ [`row`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) 内の他のセルとの関係を確立します。

```html
<div role="table" aria-label="人口" aria-describedby="country_population_desc">
  <div id="country_population_desc">国別世界人口</div>
  <div role="rowgroup">
    <div role="row">
      <span role="columnheader" aria-sort="descending">国</span>
      <span role="columnheader" aria-sort="none">人口</span>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <span role="rowheader">フィンランド</span>
      <span role="cell">550万</span>
    </div>
    <div role="row">
      <span role="rowheader">フランス</span>
      <span role="cell">6700万</span>
    </div>
  </div>
</div>
```

これは、`row` のスコープを持つ {{HTMLElement('th')}} 要素である `<th scope="row">` と構造的に同等です。ネイティブの {{HTMLElement('th')}} HTML 要素の使用を強く推奨します。

ARIA 行見出しを作成するには、要素に `role="rowheader"` を追加します。その行見出しは `row` 内にネストされ、さらに `rowgroup` 内にネストされるか、`grid`、`table`、`treegrid` 内に直接ネストされる必要があります。

> [!NOTE]
> 可能な限り、ネイティブの[表要素](/ja/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)を使用することを強く推奨します。

### 関連する WAI-ARIA のロール、ステート、プロパティ

#### コンテキストロール

- [role="row"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
  - : 行を見つけることができる唯一のコンテキストです。これはセルまたはセルのグループの行を包含し、そのうち rowheader タイプは一つだけであるべきです。ネイティブの {{HTMLElement('tr')}} HTML 要素と同様です。

### キーボードインタラクション

なし。

### 必要な JavaScript 機能

なし。

> [!NOTE]
> ARIA 使用の最初のルールは、必要なセマンティクスと動作が既に組み込まれているネイティブ機能を使用できる場合、要素を再利用して ARIA ロール、ステート、プロパティを**追加**してアクセシブルにするのではなく、そのネイティブ機能を使用することです。可能な限り、ARIA 表ロールの代わりに HTML の `<table>`、`<tr>`、`<th>`、`<td>`、およびその他の [表要素](/ja/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics) を使用してください。

## ベストプラクティス

データ表の構造には、{{HTMLElement("table")}}、{{HTMLElement("tbody")}}、{{HTMLElement("thead")}}、{{HTMLElement("tr")}}、{{HTMLElement("th")}}、{{HTMLElement("td")}} などのみを使用してください。CSS などにより表のネイティブな意味が失われた場合でも、これらに ARIA ロールを追加してアクセシビリティを確保できます。すべての ARIA 表ロールに関係するユースケースは、CSS の `display` プロパティ（例: `display: grid`）によって表のネイティブな意味が上書きされる場合です。この場合、ARIA の表ロールを使用して意味を再追加できます。

```html
<table
  role="table"
  aria-label="意味的な要素"
  aria-describedby="semantic_elements_table_desc"
  aria-rowcount="81">
  <caption id="semantic_elements_table_desc">
    ARIA ロールの代わりに使用する意味的な要素
  </caption>
  <thead role="rowgroup">
    <tr role="row">
      <th role="columnheader" aria-sort="none">ARIA ロール</th>
      <th role="columnheader" aria-sort="none">意味的な要素</th>
    </tr>
  </thead>
  <tbody role="rowgroup">
    <tr role="row" aria-rowindex="11">
      <th role="rowheader">ヘッダー</th>
      <td role="cell">h1</td>
    </tr>
    <tr role="row" aria-rowindex="16">
      <th role="rowheader">ヘッダー</th>
      <td role="cell">h6</td>
    </tr>
  </tbody>
</table>
```

上記は表を意味的に記述する方法です。表のネイティブな意味、したがって表の行ヘッダーが、[display プロパティを flex または grid に設定する](/ja/docs/Web/CSS/Reference/Properties/display#アクセシビリティ)などして破壊された場合にのみ、ARIA ロールが必要になります。

### 追加された利点

なし。

## 例

```html
<div
  role="table"
  aria-label="意味的な要素"
  aria-describedby="semantic_elements_table_desc"
  aria-rowcount="81">
  <div id="semantic_elements_table_desc">
    ARIA ロールの代わりに使用する意味的な要素
  </div>
  <div role="rowgroup">
    <div role="row">
      <span role="columnheader" aria-sort="none">ARIA ロール</span>
      <span role="columnheader" aria-sort="none">意味的な要素</span>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row" aria-rowindex="11">
      <span role="rowheader">ヘッダー</span>
      <span role="cell">h1</span>
    </div>
    <div role="row" aria-rowindex="16">
      <span role="rowheader">ヘッダー</span>
      <span role="cell">h6</span>
    </div>
    <div role="row" aria-rowindex="18">
      <span role="rowheader">rowgroup</span>
      <span role="cell">thead</span>
    </div>
    <div role="row" aria-rowindex="24">
      <span role="rowheader">term</span>
      <span role="cell">dt</span>
    </div>
  </div>
</div>
```

上記は、表ヘッダーと表本体を持つ、意味を持たない ARIA の表です。
DOM に存在する 81 行のうち 5 行があり、表ヘッダー内に 1 行、表本体内に 4 行あります。ヘッダー行はヘッダーの行グループ内に単独で存在し、2 つの列ヘッダーを持ちます。[`aria-sort`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-sort) プロパティで示されているように、列はソート可能ですが、現在はソートされていません。表本体は別の行グループで、現在 DOM に 4 行あります。各データ表の行には行ヘッダーがあります。すべての行が DOM にあるわけではないため、すべての行に [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex) プロパティを含めています。

## 仕様書

{{Specifications}}

## 関連情報

- [HTML の `<table>` 要素](/ja/docs/Web/HTML/Reference/Elements/table)
- [HTML の `<th>` 要素](/ja/docs/Web/HTML/Reference/Elements/th)
- [HTML 表のチュートリアル](/ja/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
- [ARIA `cell` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)
- [ARIA `row` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
- [ARIA `gridcell` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
