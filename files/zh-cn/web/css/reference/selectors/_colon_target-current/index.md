---
title: "`:target-current` CSS 伪类"
short-title: :target-current
slug: Web/CSS/Reference/Selectors/:target-current
l10n:
  sourceCommit: bf90d24ddf56e3f60df25fcbc0d4e3e084004794
---

{{SeeCompatTable}}

**`:target-current`** [CSS](/zh-CN/docs/Web/CSS) [伪类](/zh-CN/docs/Web/CSS/Reference/Selectors/Pseudo-classes)会选择**当前激活**的滚动标记——即 {{cssxref("scroll-marker-group")}} 中当前滚动到的位置对应的滚动标记。这个[选择器](/zh-CN/docs/Web/CSS/Guides/Selectors)可用于设置滚动标记组内当前导航位置的样式。

> [!NOTE]
> `:target-current` 伪类仅对 {{cssxref("::scroll-marker")}} 伪元素，以及通过 {{cssxref("scroll-target-group")}} 属性被指定为滚动标记的元素有效。

## 语法

```css-nolint
:target-current {
  /* ... */
}
```

## 示例

有关使用 `:target-current` 伪类的完整示例，请参阅[创建 CSS 轮播](/zh-CN/docs/Web/CSS/Guides/Overflow/Carousels)和 {{cssxref("::scroll-marker")}}。

### 基本用法

```css
::scroll-marker {
  background-color: white;
}

::scroll-marker:target-current {
  background-color: black;
}
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{cssxref("scroll-marker-group")}}
- {{cssxref("scroll-target-group")}}
- {{cssxref(":target-before")}}, {{cssxref(":target-after")}}
- {{cssxref("::scroll-marker")}}
- {{cssxref("::scroll-marker-group")}}
- [创建 CSS 轮播](/zh-CN/docs/Web/CSS/Guides/Overflow/Carousels)
- [CSS overflow](/zh-CN/docs/Web/CSS/Guides/Overflow) 模块
- [CSS Carousel Gallery](https://chrome.dev/carousel/)（来自 chrome.dev，2025）
