---
title: Element：startViewTransition() 方法
short-title: startViewTransition()
slug: Web/API/Element/startViewTransition
l10n:
  sourceCommit: afcdfa050626bb7eb05ee693df8997020db9ff2e
---

{{APIRef("View Transition API")}}{{SeeCompatTable}}

{{domxref("Element")}} 接口的 **`startViewTransition()`** 方法会开始一个新的同一文档（{{glossary("SPA")}}）[元素作用域](/zh-CN/docs/Web/API/View_Transition_API/Using_element-scoped)[视图过渡](/zh-CN/docs/Web/API/View_Transition_API)，并返回一个表示该过渡的 {{domxref("ViewTransition")}} 对象。

调用 `startViewTransition()` 时遵循的步骤序列在[视图过渡过程](/zh-CN/docs/Web/API/View_Transition_API/Using#视图过渡过程)一节中说明。

## 语法

```js-nolint
startViewTransition()
startViewTransition(updateCallback)
startViewTransition(options)
```

### 参数

- `updateCallback` {{optional_inline}}
  - : 在 SPA 视图过渡过程中用于更新元素 DOM 树的回调函数。它返回一个 {{jsxref("Promise")}}。当 API 对当前页面完成快照后，该回调函数会被调用。当回调函数返回的 Promise 兑现时，视图过渡将在下一帧开始。如果回调函数返回的 Promise 拒绝，过渡将被放弃。
- `options` {{optional_inline}}
  - : 一个包含用于配置视图过渡的选项的对象。它可以包含以下属性：
    - `update` {{optional_inline}}
      - : 上述 `updateCallback` 函数。默认为 `null`。
    - `types` {{optional_inline}}
      - : 一个字符串数组，表示应用于视图过渡的类型。[视图过渡类型](/zh-CN/docs/Web/API/View_Transition_API/Using_types)支持根据发生的过渡类型选择性地应用 CSS 样式或 JavaScript 逻辑。默认为空数组。

### 返回值

一个 {{domxref("ViewTransition")}} 对象实例。

## 描述

在某个元素上调用 `Element.startViewTransition()` 会创建一个作用域限定在该元素 DOM 子树内的视图过渡。在 `startViewTransition()` 回调中执行的任何 DOM 更改，只有在这些更新发生在调用该方法的元素的 DOM 子树内时才会产生过渡效果。该元素被称为视图过渡的**根**，其 DOM 子树被称为视图过渡的**作用域**。

元素作用域视图过渡的[伪元素树](/zh-CN/docs/Web/API/View_Transition_API/Using#不同元素的不同动画)会被放置在过渡根元素内部，如下例所示，其中一个链接上正在运行视图过渡：

```plain
<a href="#">
  ├─ ::view-transition
  │  └─ ::view-transition-group(root)
  │     └─ ::view-transition-image-pair(root)
  │        ├─ ::view-transition-old(root)
  │        └─ ::view-transition-new(root)
  |
  |
  "链接文字"
</a>
```

元素作用域视图过渡相较于文档作用域视图过渡有许多优势：

- 你可以同时运行多个视图过渡。
- 运行期间，只有视图过渡的作用域会在过渡完成之前变为不可交互；页面的其余部分仍然可交互。文档作用域视图过渡会在过渡完成前使整个页面不可交互。
- 过渡伪元素树只覆盖元素作用域的顶部，而不是整个页面，这意味着当文档作用域过渡动画开始时，你不会遇到堆叠元素消失在页面更新部分下方所带来的同类问题。
- 如果作用域的内容使用 {{cssxref("overflow")}} 进行了裁剪，那么在进行视图过渡时它们将保持裁剪状态。文档作用域视图过渡会溢出裁剪容器，因为它们的伪元素树绘制在整个页面的顶部。

## 示例

更多示例请参见[使用元素作用域视图过渡](/zh-CN/docs/Web/API/View_Transition_API/Using_element-scoped)。

### 为幻灯片添加动画

这是一个使用元素作用域视图过渡的基础示例，在点击按钮时平滑地为幻灯片的 DOM 更改添加动画。

#### HTML

HTML 包含一个表示幻灯片的 {{htmlelement("section")}} 元素、一个用于更改幻灯片内容的 {{htmlelement("button")}}，以及周围的一些 {{htmlelement("p")}} 内容。

```html live-sample___basic_usage
<p>
  Lorem ipsum dolor sit amet, consectetur adipisicing elit. Donec a diam lectus.
  Set sit amet ipsum mauris.
</p>
<section>幻灯片 1</section>
<button>更新幻灯片</button>
<p>
  Maecenas congue ligula as quam viverra nec consectetur ant hendrerit. Donec et
  mollis dolor.
</p>
```

#### CSS

CSS 使用 [flexbox](/zh-CN/docs/Learn_web_development/Core/CSS_layout/Flexbox) 将幻灯片的内容居中，并通过 {{CSSXRef("::view-transition-group")}} 伪元素将视图过渡的 {{cssxref("animation-duration")}} 设置为 `1s`。

```css hidden live-sample___basic_usage
html {
  font-family: sans-serif;
}
section {
  height: 200px;
  font-size: 2rem;
  background-color: green;
}
button {
  position: absolute;
  top: 5px;
  right: 5px;
}
```

```css live-sample___basic_usage
section {
  display: flex;
  justify-content: center;
  align-items: center;
}
::view-transition-group(root) {
  animation-duration: 1s;
}
```

#### JavaScript

脚本首先获取对 `<section>` 和 `<button>` 元素的引用，并为按钮添加一个 `click` 事件监听器。

```js live-sample___basic_usage
const slide = document.querySelector("section");
const btn = document.querySelector("button");
btn.addEventListener("click", handleClick);
```

接下来，我们定义一个名为 `updateSlide()` 的函数，它在两组值之间切换幻灯片的内容和背景颜色。

```js live-sample___basic_usage
function updateSlide() {
  if (slide.textContent === "幻灯片 1") {
    slide.textContent = "幻灯片 2";
    slide.style.backgroundColor = "orange";
  } else {
    slide.textContent = "幻灯片 1";
    slide.style.backgroundColor = "green";
  }
}
```

最后，我们定义事件处理函数 `handleClick()`。当按钮被点击时，我们首先检查 `Element.startViewTransition()` 是否存在，如果不存在，则直接运行 `updateSlide()` 函数并 `return`。这确保了在不支持的浏览器中更新仍然有效，只是没有动画。如果支持 `Element.startViewTransition()`，我们就在 `<section>` 元素上调用它，并在其回调中调用 `updateSlide()`。

```js live-sample___basic_usage
function handleClick() {
  if (!slide.startViewTransition) {
    updateSlide();
    return;
  }

  const transition = slide.startViewTransition(() => {
    updateSlide();
  });
}
```

#### 结果

{{EmbedLiveSample("basic_usage", "100%", "340")}}

点击“更新幻灯片”按钮以更新幻灯片元素的 DOM，并查看视图过渡效果。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("Element.activeViewTransition")}}
- {{domxref("Document.startViewTransition()")}}
- {{CSSXRef(":active-view-transition")}} 伪类
- {{cssxref(":active-view-transition-type", ":active-view-transition-type()")}} 伪类
- [视图过渡 API](/zh-CN/docs/Web/API/View_Transition_API)
- [使用视图过渡 API](/zh-CN/docs/Web/API/View_Transition_API/Using)
- [使用视图过渡类型](/zh-CN/docs/Web/API/View_Transition_API/Using_types)
- [使用元素作用域视图过渡](/zh-CN/docs/Web/API/View_Transition_API/Using_element-scoped)
