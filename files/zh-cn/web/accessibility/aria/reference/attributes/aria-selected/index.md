---
title: ARIA：aria-selected 属性
short-title: aria-selected
slug: Web/Accessibility/ARIA/Reference/Attributes/aria-selected
l10n:
  sourceCommit: d9e522ed63f204df4b9ab3ed6c8208ce089fa868
---

`aria-selected` 属性表示各种微件当前的选中状态。

## 描述

`aria-selected` 属性表示 [`gridcell`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)、[`option`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/option_role)、[`row`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/row_role) 和 [`tab`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role) 角色的当前选中状态。

此属性用于指明单选或多选复合微件中哪些元素已被选中。如果允许同时选中多个元素，请在网格、列表框、选项卡列表或其他拥有这些元素的角色上设置 `aria-multiselectable="true"`，并且只在可选的单元格、选项和选项卡上设置 `aria-selected`。

对于其他角色，请根据角色使用 [`aria-current`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current)、[`aria-checked`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked) 或 [`aria-pressed`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) 来设置当前的选中状态。

对于同时支持 `aria-selected` 和 `aria-current` 的微件，这两个属性的含义不同。例如，在导航树中，可以用 `aria-current="page"` 指明当前显示的页面，用 `aria-selected="true"` 指明用户激活该 `treeitem` 后将显示的页面。

### 网格

在可获得焦点的网格单元格上设置 `aria-selected="false"`，表示该单元格可供选择。如果网格允许同时选中多个单元格，请在角色为 [`grid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role) 的元素上设置 `aria-multiselectable="true"`。在充当列标题或行标题的网格单元格上设置 `aria-selected` 时，该状态不会传播到同一列或同一行的其他单元格。

### 选项

[`option`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/option_role) 同时支持 `aria-selected` 和 `aria-checked`。有些用户界面在单选列表框中用 `aria-selected` 表示选中状态，在多选列表框中则使用 `aria-checked`。

不要在同一个 `listbox` 中的 `option` 元素上同时指定 `aria-selected` 和 `aria-checked`，除非这两种状态在用户界面中的含义和用途有所不同，且各自的含义和用途都清晰明确，并且用户界面提供了分别控制这两种状态的方法。

### 行

`row` 支持 `aria-selected` 属性，`column` 则不支持。如果网格支持选择操作，当用户选中某个单元格或某一行时，选中的元素会设置 `aria-selected="true"`。

如果网格支持按列选择，当用户选中某一列时，该列所有单元格的 `aria-selected` 都会设置为 `true`。

### 选项卡

在选项卡列表中，选项卡上的 `aria-selected` 属性用于指明当前显示的 [`tabpanel`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tabpanel_role)。

应在 [`tablist`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tablist_role) 中选中的 [`tab`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role) 上设置 `aria-selected="true"`，并在列表中所有未激活的选项卡上设置 `aria-selected="false"`。设置此状态只会影响无障碍树，因此还应为当前激活的选项卡设置样式，让用户能从外观上看出它已被选中。对于 `tab` 角色，`aria-selected` 的默认值为 `false`。

如果允许同时选中多个选项卡，请在 `tablist` 上设置 `aria-multiselectable`。

## 值

- `true`
  - : 该元素可选且已选中。
- `false`
  - : 该元素可选但未选中。这是 [`tab`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role) 的隐式默认值。
- `undefined`（默认值）
  - : 该元素不可选。

## 关联接口

- {{domxref("Element.ariaSelected")}}
  - : {{domxref("Element")}} 接口的 [`ariaSelected`](/zh-CN/docs/Web/API/Element/ariaSelected) 属性反映了 `aria-selected` 属性的值。
- {{domxref("ElementInternals.ariaSelected")}}
  - : {{domxref("ElementInternals")}} 接口的 [`ariaSelected`](/zh-CN/docs/Web/API/ElementInternals/ariaSelected) 属性反映了 `aria-selected` 属性的值。

## 关联角色

用于以下角色：

- [`gridcell`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)
- [`option`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/option_role)
- [`row`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/row_role)
- [`tab`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role)

以下角色继承了此属性：

- [`columnheader`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/columnheader_role)
- [`rowheader`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/rowheader_role)
- [`treeitem`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/treeitem_role)

## 示例

在以下 `tablist` 示例中，第一个 `tab` 已被选中：

```html
<div class="tab-interface">
  <div role="tablist" aria-label="示例选项卡">
    <span
      role="tab"
      aria-selected="true"
      aria-controls="panel-1"
      id="tab-1"
      tabindex="0">
      第一个选项卡
    </span>
    <span
      role="tab"
      aria-selected="false"
      aria-controls="panel-2"
      id="tab-2"
      tabindex="-1">
      第二个选项卡
    </span>
    <span
      role="tab"
      aria-selected="false"
      aria-controls="panel-3"
      id="tab-3"
      tabindex="-1">
      第三个选项卡
    </span>
  </div>
  <div id="panel-1" role="tabpanel" tabindex="0" aria-labelledby="tab-1">
    <p>第一个面板的内容</p>
  </div>
  <div id="panel-2" role="tabpanel" tabindex="0" aria-labelledby="tab-2" hidden>
    <p>第二个面板的内容</p>
  </div>
  <div id="panel-3" role="tabpanel" tabindex="0" aria-labelledby="tab-3" hidden>
    <p>第三个面板的内容</p>
  </div>
</div>
```

> [!NOTE]
> ARIA 只会改变元素的无障碍树以及辅助技术向用户呈现内容的方式。ARIA 不会改变元素的功能或行为。

## 规范

{{Specifications}}

## 参见

- [`aria-pressed`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed)
- [`aria-checked`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked)
