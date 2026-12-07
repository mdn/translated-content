---
title: "ARIA: columnheader ロール"
short-title: columnheader
slug: Web/Accessibility/ARIA/Reference/Roles/columnheader_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`columnheader` は ARIA role 属性値で、要素を列の見出し情報を含む行内のセルとして識別します。これは、列スコープを持つネイティブな {{HTMLElement('th')}} 要素と似ています。

## 解説

`role="columnheader"` を持つ要素は、`role="row"` を持つ要素の子孫として入れ子になっている場合、表、グリッド、またはデータの関係を示す必要があるその他のチャートなど、表形式のコンテナー内で列見出しセルを表す静的な役割です。このロールを使用する要素は、[`row`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) を持つ要素内に入れ子にする必要があります。

### 関連する WAI-ARIA のロール、ステート、プロパティ

すべての列見出しは [`row`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) 内に入れ子にするべきです。すべての行は [`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)、[`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)、または上記のいずれかに入れ子になった [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role) 内に入れ子にするべきです。

- [`aria-sort`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-sort)
  - : 一度に 1 つの列見出しにのみ指定できる属性で、列の並べ替え状態を示します。値は `ascending`（昇順）、`descending`（降順）、または並べ替えなしを示す `none` です。

### キーボード操作

このロールは、特定のキーボード操作に対応していません。

### 必要な JavaScript 機能

JavaScript は、`aria-sort` 属性が使用される場合のみ必要です。

## ベストプラクティス

列見出しには、列のタイトルまたは見出し情報を含める必要があります。

ARIA の第一の原則は、必要な意味と動作を持つネイティブ HTML 要素または属性がある場合は、要素を別の用途に転用し、アクセシビリティを確保するために ARIA ロール、ステート、プロパティを追加するのではなく、そのネイティブ要素を使用することです。`<div>` などの要素の代わりに、`scope` 属性の値を `col` にしたネイティブ HTML の `<th>` 要素 (`<th scope="col">`) を使用することを推奨します。意味を持つ HTML の `<th scope="col">` を使用する場合、`role` 属性は必要ありません。ただし、CSS の `display` プロパティの値によってデフォルトの意味がなくなった場合に表の意味を保てるよう、予備として指定できます。

`aria-sort` 属性は、ARIA の `role` 属性が指定されていない場合でも `<th scope="col">` に追加できます。

### 好ましい HTML

`columnheader` は `<th scope="col">` と同じ意味を持ちます。

## 例

```html
<table>
  <thead>
    <tr role="row">
      <th role="columnheader" scope="col">
        <button>名</button>
      </th>
      <th role="columnheader" scope="col">
        <button>姓</button>
      </th>
      <th role="columnheader" scope="col" aria-sort="ascending">
        <button>会社名</button>
      </th>
      <th role="columnheader" scope="col">
        <button>役職</button>
      </th>
    </tr>
  </thead>
  <tbody>
    …
  </tbody>
</table>
```

## 仕様書

{{Specifications}}

## 関連情報

- [`table`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)
- [`grid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
- [`treegrid`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)
- [`row`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
- [`rowgroup`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role)
- [`<th>` 要素](/ja/docs/Web/HTML/Reference/Elements/th)
- [`<table>` 要素](/ja/docs/Web/HTML/Reference/Elements/table)
- [`<tr>` 要素](/ja/docs/Web/HTML/Reference/Elements/tr)
- [`<td>` 要素](/ja/docs/Web/HTML/Reference/Elements/td)
