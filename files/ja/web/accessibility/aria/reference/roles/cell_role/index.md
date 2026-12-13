---
title: "ARIA: cell ロール"
short-title: cell
slug: Web/Accessibility/ARIA/Reference/Roles/cell_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`cell` は ARIA role 属性値で、要素を列ヘッダーや行ヘッダーの情報を含まない表形式コンテナー内のセルとして識別します。対応するには、セルが `row` ロールを持つ要素内にネストされている必要があります。

```html
<div role="row">
  <span role="cell">フランス</span>
  <span role="cell">6700 万</span>
</div>
```

上記のセルをより適切に、HTML の意味付けに沿って記述するには、ネイティブの `<td>` 要素を使用します。

```html
<tr role="row">
  <td role="cell">フランス</td>
  <td role="cell">6700 万</td>
</tr>
```

## 解説

`role="cell"` を持つ要素は、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role) 内の行にあるセルです。行は任意で [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) 内に置くことができます。セルが [`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) または [`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) 内にある場合は、代わりに [`gridcell`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role) を使用してください。
可能であれば、ネイティブの HTML の {{HTMLElement('td')}} 要素を使用することを強く推奨します。

`role="cell"` を持つ各要素は、[`role="row"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) を持つコンテナー要素内に入っていなければなりません (MUST)。この行は、[`role="rowgroup"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) を持つ要素内に入れることができ、`grid`、`table`、`treegrid` のいずれかの中に入れてください。セルに列または行のヘッダー情報が含まれている場合は、それぞれ `columnheader` または `rowheader` ロールを使用してください。セルにヘッダー情報が含まれておらず、`grid` や `treegrid` の中に入っている場合は、`gridcell` ロールの方が適切な場合があります。

セルには、 [`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex), [`aria-colspan`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colspan), [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex), [`aria-rowspan`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowspan) など、表形式データ構造内のセルの位置を明確にする多数のプロパティ属性を含めることができます。

> [!NOTE]
> ネイティブの HTML 表要素である {{HTMLElement('table')}} を、表の行要素である {{HTMLElement('tr')}} および表のセル要素である {{HTMLElement('td')}} と共に、可能な限り使用することを強く推奨します。

### 関連する WAI-ARIA のロール、ステート、プロパティ

#### コンテキストのロール

- [role="row"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
  - : `role="row"` の要素は、表形式構造内のセルの行です。行には、[`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、`treegrid` の中に、また任意で [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) の中に、1 つ以上の `cell`、`gridcell`、`columnheader`、`rowheader` が含まれます。
- [role="rowgroup"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role)
  - : `row` は `cell` の必須の親です。`rowgroup` は任意のコンテキスト上の `row` の親で、子孫の行との関係を確立します。これは、[HTML の `table` 要素](/ja/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)における [`thead`](/ja/docs/Web/HTML/Reference/Elements/thead)、[`tfoot`](/ja/docs/Web/HTML/Reference/Elements/tfoot)、[`tbody`](/ja/docs/Web/HTML/Reference/Elements/tbody) 要素と構造的に同等です。
- [role="table"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)
  - : `grid` と `treegrid` と共に、セルを含む行を見つけることができる 3 つのコンテキストの 1 つです。`table` は、セルを、ネイティブ HTML の [`<table>`](/ja/docs/Web/HTML/Reference/Elements/table) 要素と同様に、行と列にデータを配置した非インタラクティブな表構造の一部として識別します。
- [role="grid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
  - : `table` と `treegrid` と共に、`cell` や `gridcell` を含む行がある 3 つのコンテキストの 1 つです。`grid` は、セルを、ネイティブ HTML の [`<table>`](/ja/docs/Web/HTML/Reference/Elements/table) 要素と同様に、行と列にデータを配置した、インタラクティブな場合もある表構造の一部として識別します。
- [role="treegrid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)
  - : `grid` に似ていますが、`tree` と同じ方法で展開や折りたたみができる行があります。

#### サブクラスのロール

- [role="gridcell"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
  - : `grid` や `treegrid` 内の行にあるセルです。
- [role="columnheader"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)
  - : 列スコープを持つ HTML [`<th>`](/ja/docs/Web/HTML/Reference/Elements/th) 要素と構造的に同等なヘッダーセルです。通常のセルとは異なり、`columnheader` ロールは対応する列のすべてのセルとの関係を確立します。
- [role="rowheader"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)
  - : 行スコープを持つ HTML [`<th>`](/ja/docs/Web/HTML/Reference/Elements/th) 要素と構造的に同等なヘッダーセルです。通常のセルとは異なり、`rowheader` ロールは対応する行のすべてのセルとの関係を確立します。

#### ステートとプロパティ

- [`aria-colspan`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colspan)
  - : HTML の [`<th>`](/ja/docs/Web/HTML/Reference/Elements/th) と [`<td>` 要素の `colspan` 属性](/ja/docs/Web/HTML/Reference/Elements/td)と同様に、セルにまたがる列数を定義します。
- [`aria-rowspan`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowspan)
  - : HTML の [`<th>`](/ja/docs/Web/HTML/Reference/Elements/th) と [`<td>` 要素の `rowspan` 属性](/ja/docs/Web/HTML/Reference/Elements/td)と同様に、セルにまたがる行数を定義します。
- [`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex) 属性
  - : `aria-colindex` 属性は、列が DOM から隠されている場合にのみ必要です。この属性には、`table`、`grid`、`treegrid` 内の総列数までの整数を指定します。`aria-colindex` は、行内の総列数に対する要素の列インデックスまたは位置を定義します。すべての列が DOM 内にある場合、この属性は必要ありません。
- [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex) 属性
  - : `aria-rowindex` 属性は、行が DOM から隠されている場合にのみ必要で、すべての行の一覧のうち、現在のセルがどの行にあるかを示します。この属性には、`table`、`grid`、`treegrid` 内の行数に対して、1 から総行数までの整数を指定し、セルの位置またはインデックスを示します。たとえば、最初のヘッダー内の最初の行のセルには `aria-rowindex="1"` を指定します。また、DOM 内にすべての行が存在せず、`aria-rowindex` が必要な場合、47 行目のセルには `aria-rowindex="47"` を指定します。表示されている行が連続していて、`colspan` や `rowspan` が 1 より大きいセルがない場合、このプロパティは各セルではなく親の行に追加できます。

### キーボード操作

なし。

### 必要な JavaScript 機能

ARIA を使用する際の第一のルールは、要素を転用して ARIA のロール、ステート、プロパティを**追加**するのではなく、必要な意味や振る舞いが組み込まれたネイティブ機能を利用できるなら、それを使うことです。可能な限り、ARIA の `cell` ロールではなく HTML の [`<td>` 要素](/ja/docs/Web/HTML/Reference/Elements/td)を使用してください。

## ベストプラクティス

データ表の構造には、{{HTMLElement('table')}}、{{HTMLElement('tbody')}}、{{HTMLElement('thead')}}、{{HTMLElement('tr')}}、{{HTMLElement('th')}}、{{HTMLElement('td')}} などのみを使用してください。CSS などによって表のネイティブな意味付けを取り除かなければならない場合は、ARIA ロールを追加してアクセシビリティを確保できます。ARIA の `table` ロールが必要となる例は、[CSS の `display` プロパティ（`display: grid` など）](/ja/docs/Web/CSS/Reference/Properties/display#accessibility)によって表のネイティブな意味付けが上書きされる場合です。この場合、ARIA の `table` ロールを使用して意味付けを戻せます。

```html
<table
  role="table"
  aria-label="意味を持つ要素"
  aria-describedby="semantic_elements_table_desc"
  aria-rowcount="81">
  <caption id="semantic_elements_table_desc">
    ARIA ロールの代わりに使用する意味を持つ要素
  </caption>
  <thead role="rowgroup">
    <tr role="row">
      <th role="columnheader" aria-sort="none" aria-rowindex="1">
        ARIA ロール
      </th>
      <th role="columnheader" aria-sort="none" aria-rowindex="1">
        意味を持つ要素
      </th>
    </tr>
  </thead>
  <tbody role="rowgroup">
    <tr role="row">
      <td role="cell" aria-rowindex="11">ヘッダー</td>
      <td role="cell" aria-rowindex="11">h1</td>
    </tr>
    <tr role="row">
      <td role="cell" aria-rowindex="16">ヘッダー</td>
      <td role="cell" aria-rowindex="16">h6</td>
    </tr>
    <tr role="row">
      <td role="cell" aria-rowindex="18">行グループ</td>
      <td role="cell" aria-rowindex="18">thead</td>
    </tr>
    <tr role="row">
      <td role="cell" aria-rowindex="24">用語</td>
      <td role="cell" aria-rowindex="24">dt</td>
    </tr>
  </tbody>
</table>
```

上記は、表の意味を適切に表す書き方です。表のネイティブな意味付け、つまり表の行が、[`display` プロパティ](/ja/docs/Web/CSS/Reference/Properties/display#accessibility)などによって変更されていない場合、ARIA ロールは必要ありません。

### 追加の利点

{{HTMLElement('td')}} に適用すると、`display: grid;` などによって意味付けが失われた場合に、その要素にセルとしての意味付けを戻せます。

## 例

```html
<div
  role="table"
  aria-label="意味を持つ要素"
  aria-describedby="semantic_elements_table_desc"
  aria-rowcount="81">
  <div id="semantic_elements_table_desc">
    ARIA ロールの代わりに使用する意味を持つ要素
  </div>
  <div role="rowgroup">
    <div role="row">
      <span role="columnheader" aria-sort="none" aria-rowindex="1"
        >ARIA ロール</span
      >
      <span role="columnheader" aria-sort="none" aria-rowindex="1"
        >意味を持つ要素</span
      >
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <span role="cell" aria-rowindex="11">ヘッダー</span>
      <span role="cell" aria-rowindex="11">h1</span>
    </div>
    <div role="row">
      <span role="cell" aria-rowindex="16">ヘッダー</span>
      <span role="cell" aria-rowindex="16">h6</span>
    </div>
    <div role="row">
      <span role="cell" aria-rowindex="18">行グループ</span>
      <span role="cell" aria-rowindex="18">thead</span>
    </div>
    <div role="row">
      <span role="cell" aria-rowindex="24">用語</span>
      <span role="cell" aria-rowindex="24">dt</span>
    </div>
  </div>
</div>
```

上記は、DOM に 81 行中 5 行だけが存在する、意味を持たない ARIA の表です。ヘッダーに 1 行、表の本体に 4 行あります。すべての行が DOM に存在するわけではないため、各セルに `aria-rowindex` プロパティを含めています。複数の行や列にまたがるセルがない場合は、各セルではなく行に `aria-rowindex` を指定できます。

## 仕様書

{{Specifications}}

## 関連情報

- [role="row"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
- [`role="gridcell"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
- [HTML `<td>` 要素](/ja/docs/Web/HTML/Reference/Elements/td)
- [HTML `<th>` 要素](/ja/docs/Web/HTML/Reference/Elements/th)
- [HTML 表の高度な機能とアクセシビリティ](/ja/docs/Learn_web_development/Core/Structuring_content/Table_accessibility)
- [HTML の表の基本](/ja/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
