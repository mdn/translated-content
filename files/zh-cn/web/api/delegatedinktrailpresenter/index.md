---
title: DelegatedInkTrailPresenter
slug: Web/API/DelegatedInkTrailPresenter
l10n:
  sourceCommit: 582aff2ccdae0b5b3a2256d394cae821f4e840b2
---

{{APIRef("Ink API")}}{{SeeCompatTable}}

[Ink API](/zh-CN/docs/Web/API/Ink_API) 的 **`DelegatedInkTrailPresenter`** 接口能够指示操作系统级合成器在指针事件分发之间渲染墨迹笔画。

{{InheritanceDiagram}}

## 实例属性

- {{domxref("DelegatedInkTrailPresenter.presentationArea", "presentationArea")}} {{Experimental_Inline}} {{ReadOnlyInline}}
  - : 返回墨迹笔画的渲染范围所在的 {{domxref("Element")}}。

## 实例方法

- {{domxref("DelegatedInkTrailPresenter.updateInkTrailStartPoint", "updateInkTrailStartPoint()")}} {{Experimental_Inline}}
  - : 传递作为当前帧最后渲染点使用的 {{domxref("PointerEvent")}}，从而允许操作系统级合成器在下一个指针事件被分发之前渲染一条委托的墨迹轨迹。

## 示例

在此示例中，我们将在 2D 画布上绘制一条轨迹。在代码开头附近，我们调用 {{domxref("Ink.requestPresenter()")}}，将其作为呈现区域传递给该函数，并将其返回的 Promise 存储在 `presenter` 变量中。

随后，在 `pointermove` 事件监听器中，每次事件触发时，都会将轨迹起点的新的位置绘制到画布上。此外，当 `presenter`  Promise 兑现时返回的 `DelegatedInkTrailPresenter` 对象会调用其 {{domxref("DelegatedInkTrailPresenter.updateInkTrailStartPoint", "updateInkTrailStartPoint()")}} 方法；该方法接收以下参数：

- 代表当前帧渲染点的最后一个可信指针事件。
- 一个包含颜色和直径设置的 `style` 对象。

其结果是，系统会代表应用程序，以指定的样式在默认浏览器渲染之前绘制一条委托墨迹轨迹，直到下次接收到 `pointermove` 事件为止。

```js
const ctx = canvas.getContext("2d");
let presenter = navigator.ink.requestPresenter({ presentationArea: canvas });
let moveCnt = 0;
let style = { color: "rgb(0 0 255 / 100%)", diameter: 10 };

function getRandomInt(min, max) {
  min = Math.ceil(min);
  max = Math.floor(max);
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

canvas.addEventListener("pointermove", (evt) => {
  const pointSize = 10;
  ctx.fillStyle = "black";
  ctx.fillRect(evt.pageX, evt.pageY, pointSize, pointSize);
  if (moveCnt === 50) {
    let r = getRandomInt(0, 255);
    let g = getRandomInt(0, 255);
    let b = getRandomInt(0, 255);
    style = {
      color: `rgb(${r} ${g} ${b} / 100%)`,
      diameter: 10,
    };
    moveCnt = 0;
    document.getElementById("div").style.backgroundColor =
      `rgb(${r} ${g} ${b} / 100%)`;
  }
  moveCnt += 1;
  presenter.then((v) => {
    v.updateInkTrailStartPoint(evt, style);
  });
});

window.addEventListener("pointerdown", (evt) => {
  evt.pointerId;
  ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);
});

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
```

> [!NOTE]
> 查看此示例的实时运行效果——[委托墨迹轨迹](https://mabian-ms.github.io/delegated-ink-trail.html)。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}
