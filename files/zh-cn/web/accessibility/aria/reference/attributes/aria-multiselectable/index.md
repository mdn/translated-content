---
title: ARIA：aria-multiselectable 属性
short-title: aria-multiselectable
slug: Web/Accessibility/ARIA/Reference/Attributes/aria-multiselectable
l10n:
  sourceCommit: d9e522ed63f204df4b9ab3ed6c8208ce089fa868
---

`aria-multiselectable` 属性表示用户是否可以在当前可选的后代元素中同时选中多项。

## 描述

默认情况下，选择列表（如 {{HTMLElement('select')}}）只允许用户选择一项。用户看到需要从中选择一项的列表时，通常也会认为只能单选，除非另有提示。你可以使用 `aria-multiselectable` 属性告知辅助技术用户，他们可以根据需要从当前可选的项目中选择多项。例如，列表和树这两种角色都可能允许用户同时选择多项。

> [!NOTE]
> 如果允许多选，请告知用户可以选择多个值，并说明如何操作。例如，“要选择多个值，请在选择时按住 Ctrl 键。”

### 与 `aria-selected` 配合使用

当用户选中一项或多项时，请记得为已选中的后代元素设置 [`aria-selected="true"`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected)，并为可选但未选中的后代元素设置 `aria-selected="false"`。如果某个元素不可选，请完全省略 `aria-selected` 属性，因为只要存在该属性，就表示该项可供选择。

如果树、网格、选项卡列表或列表框支持同时选中多个节点，请在角色为 [`grid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)、[`listbox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)、[`tablist`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tablist_role) 或 [`tree`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tree_role) 的相应元素上将 `aria-multiselectable` 设置为 `true`。否则，可以将 `aria-multiselectable` 设置为 `false`，也可以省略该属性，使用默认值 `false`。

## 值

- `true`
  - : 可以同时选中微件中的多项。
- `false`
  - : 只能选中一项。

## 关联接口

- {{domxref("Element.ariaMultiSelectable")}}
  - : {{domxref("Element")}} 接口的 [`ariaMultiSelectable`](/zh-CN/docs/Web/API/Element/ariaMultiSelectable) 属性反映了 `aria-multiselectable` 属性的值。
- {{domxref("ElementInternals.ariaMultiSelectable")}}
  - : {{domxref("ElementInternals")}} 接口的 [`ariaMultiSelectable`](/zh-CN/docs/Web/API/ElementInternals/ariaMultiSelectable) 属性反映了 `aria-multiselectable` 属性的值。

## 关联角色

用于以下角色：

- [`grid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role)
- [`listbox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)
- [`tablist`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tablist_role)
- [`tree`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tree_role)

以下角色继承了此属性：

- [`treegrid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/treegrid_role)

## 示例

```html
<p id="colorOptions">请选择旗帜的颜色。</p>
<ul
  tabindex="0"
  role="listbox"
  aria-labelledby="colorOptions"
  aria-multiselectable="true">
  <li id="red" role="option" aria-selected="false">红色</li>
  <li id="orange" role="option" aria-selected="false">橙色</li>
  <li id="yellow" role="option" aria-selected="false">黄色</li>
  <li id="green" role="option" aria-selected="false">绿色</li>
  <li id="blue" role="option" aria-selected="false">蓝色</li>
  <li id="purple" role="option" aria-selected="false">紫色</li>
  <li id="magenta" role="option" aria-selected="false">亮粉色</li>
  <li id="lightpink" role="option" aria-selected="true">浅粉色</li>
  <li id="white" role="option" aria-selected="true">白色</li>
  <li id="lightblue" role="option" aria-selected="true">浅蓝色</li>
  <li id="black" role="option" aria-selected="false">黑色</li>
  <li id="brown" role="option" aria-selected="false">棕色</li>
</ul>
```

此列表框支持多选，因此我们在角色为 `listbox` 的元素上设置了 `aria-multiselectable="true"`。所有已选中选项的 `aria-selected` 属性值均为 `true`，所有可选但未选中的选项的属性值均为 `false`。如果列表中有已禁用或因其他原因不可选的选项，我们就会在这些选项上完全省略 `aria-selected` 属性。只要存在该属性，即使没有为其赋值或显式将其设置为 `false`，辅助技术用户也会得知该项可供选择。

使用 ARIA 的首要原则是：“如果原生功能已具备所需的语义和行为，就应使用该功能，无需改变其他元素的用途并为其**添加** ARIA 角色、状态或属性来实现无障碍访问。”我们本可以直接使用原生多选列表，无需创建无序列表，再借助 [`tabindex`](/zh-CN/docs/Web/HTML/Reference/Global_attributes/tabindex)、ARIA 和 JavaScript 将文本变成可供选择的选项。{{htmlelement('select')}} 元素具有布尔属性 [`multiple`](/zh-CN/docs/Web/HTML/Reference/Elements/select#multiple)。设置该属性后，用户可以选择多个选项。省略该属性时，用户只能选择一个选项。

```html
<label for="flagcolors"> 请选择旗帜的颜色。 </label>
<select multiple id="flagcolors">
  <option value="red">红色</option>
  <option value="orange">橙色</option>
  <option value="yellow">黄色</option>
  <option value="green">绿色</option>
  <option value="blue">蓝色</option>
  <option value="purple">紫色</option>
  <option value="magenta">亮粉色</option>
  <option value="lightpink" selected>浅粉色</option>
  <option value="white" selected>白色</option>
  <option value="lightblue" selected>浅蓝色</option>
  <option value="black">黑色</option>
  <option value="brown">棕色</option>
</select>
```

这个使用 HTML `<select>` 元素的版本本身就支持无障碍访问和用户交互，无需借助 ARIA 或 JavaScript 即可正常工作。

如果上述方案无法实现你想要的样式，还可以用 HTML 复选框创建一个选项列表。复选框同样具有明确的语义，可以获得焦点，还可以用 CSS 灵活地设置样式。

```html
<fieldset>
  <legend>请选择旗帜的颜色。</legend>
  <ul>
    <li>
      <label><input type="checkbox" name="fc" value="red" />红色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="orange" />橙色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="yellow" />黄色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="green" />绿色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="blue" />蓝色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="purple" />紫色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="magenta" />亮粉色</label>
    </li>
    <li>
      <label
        ><input
          type="checkbox"
          name="fc"
          value="lightpink"
          checked />浅粉色</label
      >
    </li>
    <li>
      <label
        ><input type="checkbox" name="fc" value="white" checked />白色</label
      >
    </li>
    <li>
      <label
        ><input
          type="checkbox"
          name="fc"
          value="lightblue"
          checked />浅蓝色</label
      >
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="black" />黑色</label>
    </li>
    <li>
      <label><input type="checkbox" name="fc" value="brown" />棕色</label>
    </li>
  </ul>
</fieldset>
```

使用 [`checked`](/zh-CN/docs/Web/HTML/Reference/Elements/input/checkbox#checked) 属性代替 `aria-selected="true"`，其余工作由浏览器完成。

## 规范

{{Specifications}}

## 参见

- HTML {{HTMLElement('select')}} 元素
- HTML {{HTMLElement('option')}} 元素
- HTML {{HTMLElement('input')}} 元素
- [multiple](/zh-CN/docs/Web/HTML/Reference/Attributes/multiple) 属性
- [`aria-selected`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected)
