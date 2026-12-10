---
title: "ARIA: rowgroup ロール"
short-title: rowgroup
slug: Web/Accessibility/ARIA/Reference/Roles/rowgroup_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`role="rowgroup"` を持つ要素は、表形式の構造内の[行](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)のグループです。`rowgroup` には、[`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、または [`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) 内で、1 つ以上の[セル](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)、[グリッドセル](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)、[列ヘッダー](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)、[行ヘッダー](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)の行が含まれます。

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
      <span role="cell">フィンランド</span>
      <span role="cell">550万</span>
    </div>
    <div role="row">
      <span role="cell">フランス</span>
      <span role="cell">6700万</span>
    </div>
  </div>
</div>
```

## 解説

`rowgroup` は所有する行要素との関係を確立し、HTML の {{HTMLElement("thead")}}、{{HTMLElement("tfoot")}}、{{HTMLElement("tbody")}} 要素と構造的に同等です。ただし、異なる種類の行グループ間には区別がありません。これらの要素は、[table](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role) または [grid](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) ロールを持つ要素に含まれるか、それらによって所有される必要があります。可能な限り HTML のネイティブな {{HTMLElement("thead")}}、{{HTMLElement("tfoot")}}、{{HTMLElement("tbody")}} 要素を使用することを強く推奨します。

ARIA の表ヘッダー、表フッター、表本体を作成するには、要素に `role="rowgroup"` を追加します。その行グループは、グリッド、表、またはツリーグリッド内にネストし、1 つ以上の行のグループを含めるべきです。それぞれの行には子セルが含まれます。これらのセルは、列ヘッダー、行ヘッダー、通常のセル、グリッドセルのいずれであるかによって、さまざまな種類になります。

> [!NOTE]
> 可能な限り、ネイティブな HTML の表要素 ({{HTMLElement("table")}}) と、表ヘッダー ({{HTMLElement("thead")}})、フッター ({{HTMLElement("tfoot")}})、本体 ({{HTMLElement("tbody")}}) 要素を使用することを強く推奨します。

### 関連する WAI-ARIA のロール、ステート、プロパティ

#### コンテキストロール

- [role="table"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)
  - : 行を見つけられる 3 つのコンテキスト（table、grid、treegrid）のうちの 1 つです。ネイティブな {{HTMLElement("table")}} HTML 要素と同様に、行と列に配置されたデータを含む非対話的な表構造の一部として行を識別します。
- [role="grid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
  - : 行を見つけられる 3 つのコンテキスト（table、grid、treegrid）のうちの 1 つです。ネイティブな {{HTMLElement("table")}} HTML 要素と同様に、行と列に配置されたデータを含む非対話的な表構造の一部として行を識別します。
- [role="treegrid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)
  - : グリッドと似ていますが、ツリーと同じ方法で行を展開・折りたたみできます。

#### 子孫のロール

- [role="row"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
  - : 表形式の構造内のセルの行です。行には、1 つ以上の[セル](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)、[グリッドセル](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)、または[列ヘッダー](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)と、場合によっては[行ヘッダー](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)が含まれます。

### キーボード操作

なし。

### 必要な JavaScript 機能

なし。

> [!NOTE]
> ARIA 使用の第一のルールは、必要な意味と振る舞いがネイティブ機能に組み込まれている場合、要素の用途を再定義して ARIA ロール、ステート、プロパティを**追加**してアクセシブルにするのではなく、そのネイティブ機能を使用できることです。可能な限り、表の ARIA ロールの代わりに HTML の `<table>` 要素を使用してください。

## ベストプラクティス

データ表構造には、{{HTMLElement("table")}}、{{HTMLElement("tbody")}}、{{HTMLElement("thead")}}、{{HTMLElement("tr")}}、{{HTMLElement("th")}}、{{HTMLElement("td")}} などのみを使用してください。CSS などによって表のネイティブな意味が失われた場合でも、これらに ARIA ロールを追加してアクセシビリティを確保できます。表のネイティブな意味が CSS の display プロパティ（例: `display: grid`）によって上書きされた場合に、ARIA の表ロールが関係するユースケースとなります。この場合、ARIA の表ロールを使用して意味を再追加できます。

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
      <td role="cell">header</td>
      <td role="cell">h1</td>
    </tr>
    <tr role="row" aria-rowindex="16">
      <td role="cell">header</td>
      <td role="cell">h6</td>
    </tr>
  </tbody>
</table>
```

上記は表を意味的に記述する方法です。表のネイティブな意味、したがって表の行が、[display プロパティを flex または grid に設定する](/ja/docs/Web/CSS/Reference/Properties/display#アクセシビリティ)などして破壊された場合にのみ、ARIA ロールが必要になります。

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
      <span role="cell">header</span>
      <span role="cell">h1</span>
    </div>
    <div role="row" aria-rowindex="16">
      <span role="cell">header</span>
      <span role="cell">h6</span>
    </div>
    <div role="row" aria-rowindex="18">
      <span role="cell">rowgroup</span>
      <span role="cell">thead</span>
    </div>
    <div role="row" aria-rowindex="24">
      <span role="cell">term</span>
      <span role="cell">dt</span>
    </div>
  </div>
</div>
```

上記は、表ヘッダーと表本体を備えた非意味的な ARIA の表で、DOM 内に81行中5行が存在します。表ヘッダー内に1行、表本体内に4行があります。ヘッダー行はヘッダーの行グループ内に単独であり、2つの列ヘッダーを持ちます。列はソート可能ですが、[`aria-sort`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-sort) プロパティで示されているように、現在はソートされていません。表本体は別の行グループで、現在 DOM 内に4行あります。すべての行が DOM 内にあるわけではないため、すべての行に [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex) プロパティを含めています。

## 仕様書

{{Specifications}}

## 関連情報

- [HTML の table 要素](/ja/docs/Web/HTML/Reference/Elements/table)
- [HTML の tbody 要素](/ja/docs/Web/HTML/Reference/Elements/tbody)
- [HTML の tfoot 要素](/ja/docs/Web/HTML/Reference/Elements/tfoot)
- [HTML の thead 要素](/ja/docs/Web/HTML/Reference/Elements/thead)
