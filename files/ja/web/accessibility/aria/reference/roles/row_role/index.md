---
title: "ARIA: row ロール"
short-title: row
slug: Web/Accessibility/ARIA/Reference/Roles/row_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`role="row"` を持つ要素は、表形式の構造内のセルの行です。行には、[`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、[`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) 内で、1 つ以上のセル、グリッドセル、列ヘッダー、および場合によっては行ヘッダーが含まれ、任意で [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) 内に含まれることがあります。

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

`role="row"` を持つ要素は、静的な表形式構造内の [`cell`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)、[`gridcell`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)、[`columnheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)、または [`rowheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role) 要素を 1 つ以上含む、[`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、または [`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) 内の行であり、任意で [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) 内に含まれます。可能な限りネイティブな [HTML の `<tr>`](/ja/docs/Web/HTML/Reference/Elements/tr) 要素を使用することを強く推奨します。

ARIA の行を作成するには、コンテナー要素に `role="row"` を追加します。その行はグリッド、表、またはツリーグリッド内にネストしてください。行のグループは、グリッド、表、ツリーグリッド内に直接ネストするか、これらのコンテナー内の行グループにネストできます。各行には子セルが含まれます。これらのセルは、列ヘッダー、行ヘッダー、グリッドセル、通常のセルのいずれであるかによって、さまざまな種類になります。

行には、[`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex)、[`aria-level`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-level)、[`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex)、[`aria-selected`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected) など、行のロールを明確にするさまざまな属性を含めることができます。

行がツリーグリッド内にある場合、行は [`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded) 属性を含めることができます。この属性は現在の状態を示します。通常の表やグリッドでは `aria-expanded` 属性が存在しないため、この場合には当てはまりません。

表形式の構造を持つ対話的なウィジェットを作成するには、代わりにグリッドパターンを使用してください。対話に個々のセルの選択状態が含まれる場合、左から右へおよび上から下へ移動できる場合、またはユーザーインターフェイスでセルの並び替えや、ドラッグアンドドロップなどによる個々のセルの順序変更が可能な場合は、代わりに [`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) または [`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) を使用してください。

> [!NOTE]
> 可能な限り、ネイティブな HTML の表要素 ({{HTMLElement("table")}}) と表の行要素 ({{HTMLElement("tr")}}) を使用することを強く推奨します。

### 関連する WAI-ARIA のロール、ステート、プロパティ

#### コンテキストロール

- [role="rowgroup"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role)
  - : 任意のコンテキスト上の行の親であり、子孫の行との関係を確立します。HTML の表要素内の thead、tfoot、tbody 要素と構造的に同等です。
- [role="table"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)
  - : 行を見つけられる 3つのコンテキスト（table、grid、treegrid）のうちの 1つです。行と列に配置されたデータを含む非対話的な表構造の一部として行を識別します。ネイティブな {{HTMLElement("table")}} HTML 要素と同様です。
- [role="grid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
  - : 行を見つけられる 3つのコンテキスト（table、grid、treegrid）のうちの 1つです。行と列に配置されたデータを含む非対話的な表構造の一部として行を識別します。ネイティブな {{HTMLElement("table")}} HTML 要素と同様です。
- [role="treegrid"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)
  - : グリッドと似ていますが、ツリーと同じ方法で行を展開・折りたたみできます。

#### 子孫のロール

- [role="cell"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)
  - : 表形式のコンテナー内の行にあるセルです。
- [role="gridcell"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
  - : グリッドまたはツリーグリッド内の行にあるセルです。
- [role="columnheader"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)
  - : 列スコープを持つ HTML の {{HTMLElement("th")}} 要素 (`<tr scope="col">`) と構造的に同等なヘッダーセルです。通常のセルとは異なり、columnheader ロールは対応する列のすべてのセルとの関係を確立します。
- [role="rowheader"](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)
  - : 行スコープを持つ HTML の {{HTMLElement("th")}} 要素 (`<tr scope="row">`) と構造的に同等なヘッダーセルです。通常のセルとは異なり、rowheader ロールは対応する行のすべてのセルとの関係を確立します。

#### ステートとプロパティ

- [`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded) ステート
  - : 行の状態を定義する `aria-expanded` 属性は、次の 3つの値を取るか、省略できます。
    - `aria-expanded="true"`: 行は現在展開されています。
    - `aria-expanded="false"`: 行は現在折りたたまれています。
    - `aria-expanded="undefined"` または属性なし: 行は展開または折りたたみできません。

    `aria-expanded` 属性を持つ要素が、その要素が所有していない別のグループ化コンテナーの展開を制御する場合は、作成者は `aria-controls` 属性を使用してそのコンテナーを参照する**べき**です。

- [`aria-selected`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected) ステート
  - : 行がグリッドやツリーグリッドなどの対話的なコンテナー内にある場合にのみ関係します。行が表内にある場合は関係ありません。`aria-selected` 属性は、次の 3つの値を取るか、省略できます。
    - `aria-selected="true"`: 行は現在選択されています。
    - `aria-selected="false"`: 行は現在選択されていません。
    - `aria-selected="undefined"` または属性なし: 行は選択できません。

- [`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex) 属性
  - : `aria-colindex` 属性は、列が DOM から隠されている場合にのみ必要です。通常は行自身ではなく、行の子に配置します。表示される列が連続している場合は、行に配置できます。

    この属性の値は、1 から表、グリッド、ツリーグリッド内の列の総数までの整数です。行に配置すると、`aria-colindex` は行内の列の総数に対する要素の列インデックスまたは位置を定義します。例えば、15 列ある表で、4、5、6 列目が DOM にある場合、すべての行に `aria-colindex="4"` を設定できます。

    DOM に存在する列が連続して**いない**場合、またはセルが複数の行または列にまたがっている場合は、行自身ではなく各行のすべての子に `aria-colindex` を配置します。

    すべての列が DOM にある場合、この属性は必要ありません。

- [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex) 属性
  - : `aria-rowindex` 属性は、読み込まれている行が全行リストのどこにあるかを示すため、行が DOM から隠されている場合にのみ必要です。各行に固有の値を設定し、1から表、グリッド、ツリーグリッド内の行の総数までの整数を値として取り、各行の位置またはインデックスを示します。例えば、1,500 行ある表で、ヘッダーと 47、52 行目だけが DOM にある場合、ヘッダー行に `aria-rowindex="1"` を、47、52 行目にそれぞれ `aria-rowindex="47"` と `aria-rowindex="52"` を設定します。

    すべての行が DOM に存在する場合、この属性は必要ありません。

### キーボード操作

なし。

### 必要な JavaScript 機能

なし。ソート可能な列については、[`columnheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role) ARIA ロールを参照してください。

> [!NOTE]
> ARIA 使用の第一のルールは、必要な意味と振る舞いがネイティブ機能に組み込まれている場合、要素の用途を再定義して ARIA ロール、ステート、プロパティを**追加**してアクセシブルにするのではなく、そのネイティブ機能を使用できることです。可能な限り、表の ARIA ロールの代わりに HTML の {{HTMLElement("table")}} 要素を使用してください。

## ベストプラクティス

データ表構造には、{{HTMLElement("table")}}、{{HTMLElement("tbody")}}、{{HTMLElement("thead")}}、{{HTMLElement("tr")}}、{{HTMLElement("th")}}、{{HTMLElement("td")}} などのみを使用してください。CSS により表のネイティブな意味が失われた場合でも、これらに ARIA ロールを追加してアクセシビリティを確保できます。表のネイティブな意味が CSS の display プロパティ（例: `display: grid`）によって上書きされた場合に、ARIA の表ロールが関係するユースケースとなります。この場合、ARIA の表ロールを使用して意味を再追加できます。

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
    <tr role="row" aria-rowindex="18">
      <td role="cell">rowgroup</td>
      <td role="cell">thead</td>
    </tr>
    <tr role="row" aria-rowindex="24">
      <td role="cell">term</td>
      <td role="cell">dt</td>
    </tr>
  </tbody>
</table>
```

上記は、表を意味的に記述する方法です。表のネイティブな意味、したがって表の行が、[display プロパティを flex または grid に設定する](/ja/docs/Web/CSS/Reference/Properties/display#アクセシビリティ)などして破壊された場合にのみ、ARIA ロールが必要になります。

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

上記は、DOM 内に 81 行中 5 行が存在する非意味的な ARIA の表です。表のヘッダー内に 1 行、表の本体内に 4 行があります。ヘッダー行はヘッダーの行グループ内に単独であり、2 つの列ヘッダーを持ちます。列はソート可能ですが、`aria-sort` プロパティで示されているように、現在はソートされていません。表の本体は別の行グループにあり、現在 DOM 内に 4 行あります。すべての行が DOM 内にあるわけではないため、すべての行に `aria-rowindex` プロパティを含めています。

## 仕様書

{{Specifications}}

## 関連情報

- HTML の {{HTMLElement("tr", "<code>&lt;tr&gt;</code> 表の行")}} 要素
- {{HTMLElement("table")}}
- [`rowgroup` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role)
- [`table` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)
- [`grid` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
- [`treegrid` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)
- [`cell` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/cell_role)
- [`gridcell` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
- [`columnheader` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)
- [`rowheader` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)
