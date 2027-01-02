---
title: "ARIA: gridcell ロール"
short-title: gridcell
slug: Web/Accessibility/ARIA/Reference/Roles/gridcell_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`gridcell` ロールは、[grid](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) または [treegrid](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role) 内のセルを作成するために使用します。これは、情報を表スタイルでグループ化する HTML の {{HTMLElement('td')}} 要素の機能を模倣することを意図しています。

```html
<div role="gridcell">ジャガイモ</div>
<div role="gridcell">キャベツ</div>
<div role="gridcell">タマネギ</div>
```

`role="gridcell"` が適用された要素は、[`row`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) ロールを持つ要素の子である必要があります。

```html
<div role="row">
  <div role="gridcell">ジェーン</div>
  <div role="gridcell">スミス</div>
  <div role="gridcell">496-619-5098</div>
  …
</div>
```

ARIA の第一のルールは、ネイティブな HTML 要素または属性に必要な意味と振る舞いがある場合、要素を再利用して ARIA を追加するのではなく、そのネイティブな要素を使用することです。代わりに HTML の {{HTMLElement('td')}} 要素を使用してください。

```html
<td>ジャガイモ</td>
<td>キャベツ</td>
<td>タマネギ</td>
```

## 解説

### 行や列が動的に追加、非表示、削除されるグリッドセル

`role="gridcell"` が適用された要素は、表、グリッド、またはツリーグリッドで行や列を動的に追加、非表示、削除できる場合、表スタイルのグループ化におけるその順序を ARIA を使用して説明する必要があります。

[`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex) を使用して列リスト内の `gridcell` の順序を、[`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex) を使用して行リスト内のグリッドセルの順序を説明します。[`role="grid"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) が適用された親要素で [`aria-colcount`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colcount) と [`aria-rowcount`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowcount) を使用し、列または行の総数を設定します。

次のサンプルコードは、第三列と第四列が削除された情報の表スタイルのグループ化を示しています。[`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex) を使用して行の位置を説明しており、支援技術を使用する人が特定の行が削除されたことを推測できるようにします。

```html
<div role="grid" aria-colcount="6">
  <div role="rowgroup">
    <div role="row">
      <div role="columnheader" aria-colindex="1">名</div>
      <div role="columnheader" aria-colindex="2">姓</div>
      <div role="columnheader" aria-colindex="5">市区町村</div>
      <div role="columnheader" aria-colindex="6">郵便番号</div>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <div role="gridcell" aria-colindex="1">デブラ</div>
      <div role="gridcell" aria-colindex="2">バークス</div>
      <div role="gridcell" aria-colindex="5">ニューヨーク</div>
      <div role="gridcell" aria-colindex="6">14127</div>
    </div>
  </div>
  …
</div>
```

### 全体的な構造が不明な場合のグリッドセルの位置の説明

コンテンツの表スタイルのグループ化から列や行の情報が得られない状況では、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) を使用して、グリッドセルの位置をプログラム的に説明しなければなりません。`aria-describedby` に指定する [`id`](/ja/docs/Web/HTML/Reference/Global_attributes/id) は、行と列であることを意図した親要素と対応付けます。

`aria-describedby` を介して [`rowheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role) ロールまたは [`columnheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role) ロールが適用された親要素を参照すると、支援技術は `gridcell` 要素の位置と、表スタイルでグループ化された残りのコンテンツとの関係を理解できます。

### インタラクティブなグリッドとツリーグリッド

#### 編集可能なセル

`<td>` 要素と `gridcell` ロールが適用された要素は、スプレッドシートを編集する場合と同様の機能を模倣するように編集可能にできます。これは、HTML の [`contenteditable`](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) 属性を適用することで実現します。

```html
<td contenteditable="true">メモ</td>

<div role="gridcell" contenteditable="true">アイテムのコスト</div>
```

`contenteditable` は、適用先の要素を <kbd>Tab</kbd> キーでフォーカス可能にします。グリッドセルの編集が禁止された状態に条件付きで切り替える場合は、グリッドセル要素の [`aria-readonly`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-readonly) を切り替えてください。

#### 展開可能なセル

[treegrid](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)では、[`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded) 属性を切り替えることで、グリッドセルの展開と折りたたみを示すことができます。この属性は個々のグリッドセルにのみ適用され、包含する行には適用されないことに注意してください。主な用途はピボットテーブルで、階層的な方法でグループ化されたデータを提示します。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- `grid`
  - : 親要素が情報を表またはツリー形式でグループ化したものであることを伝えます。
- `row`
  - : `gridcell` が表スタイルのグループ化した情報の行の一部であることを伝えるために必要です。
- `columnheader`
  - : 関連する列ヘッダーがどの要素であるかを指定します。
- [`aria-colindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-colindex)
  - : 表スタイルでグループ化した情報の他の列に対する要素の位置を識別します。
- `rowheader`
  - : 関連する行ヘッダーがどの要素であるかを指定します。
- [`aria-rowindex`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowindex)
  - : 表スタイルでグループ化した情報の他の行に対する要素の位置を識別します。

## アクセシビリティの注意事項

支援技術における `gridcell` と特定の `gridcell` 関連の ARIA ロールおよびプロパティの対応は十分ではありません。可能であれば、その代わりに [HTML の表マークアップ](/ja/docs/Web/HTML/Reference/Elements/table)を使用してください。

## ベストプラクティス

ARIA の第一のルールは、ネイティブな HTML 要素または属性に必要な意味と振る舞いがある場合、要素の用途を再定義して ARIA のロール、ステート、プロパティを追加してアクセス可能にするのではなく、その要素を使用することです。そのため、ARIA と JavaScript を使用して表の形式と機能を再作成するのではなく、[ネイティブな HTML の表マークアップ](/ja/docs/Web/HTML/Reference/Elements/table)を使用することを推奨します。

## 例

次の例は、情報を表スタイルでグループ化します。

```html
<h3 id="table-title">木星型ガス惑星</h3>
<div role="grid" aria-describedby="table-title">
  <div role="rowgroup">
    <div role="row">
      <div role="columnheader">名前</div>
      <div role="columnheader">直径 (km)</div>
      <div role="columnheader">1日の長さ (時間)</div>
      <div role="columnheader">太陽からの距離 (10<sup>6</sup>km)</div>
      <div role="columnheader">衛星の数</div>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <div role="gridcell">木星</div>
      <div role="gridcell">142,984</div>
      <div role="gridcell">9.9</div>
      <div role="gridcell">778.6</div>
      <div role="gridcell">67</div>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <div role="gridcell">土星</div>
      <div role="gridcell">120,536</div>
      <div role="gridcell">10.7</div>
      <div role="gridcell">1433.5</div>
      <div role="gridcell">62</div>
    </div>
  </div>
</div>
```

## 仕様書

{{Specifications}}

## 関連情報

- [表要素](/ja/docs/Web/HTML/Reference/Elements/table)
- [ARIA: grid ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
- [表の行要素](/ja/docs/Web/HTML/Reference/Elements/tr)
- [ARIA: row ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
- [ARIA: rowgroup ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/rowgroup_role)
- [表のヘッダー要素](/ja/docs/Web/HTML/Reference/Elements/th)
- [表のデータセル要素](/ja/docs/Web/HTML/Reference/Elements/td)
