---
title: 在代码中做决定——条件语句
short-title: 条件语句
slug: Learn_web_development/Core/Scripting/Conditionals
page-type: learn-module-chapter
sidebar: learnsidebar
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Silly_story_generator", "Learn_web_development/Core/Scripting/Test_your_skills/Conditionals", "Learn_web_development/Core/Scripting")}}

在任何编程语言中，代码都需要根据不同的输入做出决定并采取相应行动。例如，在游戏中，如果玩家的生命值变为 0，游戏就结束了。在天气应用中，如果用户在早晨打开，就显示日出的图片；如果在夜晚打开，就显示星星和月亮。在本文中，我们将探索 JavaScript 中所谓的条件语句是如何工作的。

<table>
  <tbody>
    <tr>
      <th scope="row">前提：</th>
      <td>
        了解 <a href="/zh-CN/docs/Learn_web_development/Core/Structuring_content">HTML</a>
        和 <a href="/zh-CN/docs/Learn_web_development/Core/Styling_basics">CSS 基础</a>，熟悉前面课程中涵盖的
        JavaScript 基础知识。
      </td>
    </tr>
    <tr>
      <th scope="row">学习成果：</th>
      <td>
        <ul>
          <li>了解什么是条件语句——一种根据测试结果运行不同代码路径的代码结构。</li>
          <li>使用 <code>if</code>/<code>else</code>/<code>else if</code> 实现条件判断。</li>
          <li>使用比较运算符来创建测试。</li>
          <li>在测试中实现与、或、非逻辑。</li>
          <li>switch 语句。</li>
          <li>三元运算符。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## 只需一个条件你就可以拥有……！

人类（以及其他动物）无时无刻不在做决定，这些决定影响着他们的生活，从小事（“我应该吃一片还是两片饼干？”）到大事（“我应该留在祖国，在自家的农场工作，还是应该去美国学习天体物理学？”）。

条件语句让我们能够在 JavaScript 中描述这样的决策过程，从必须做出的选择（例如“一片还是两片”），到这些选择带来的结果（也许“吃一片饼干”的结果是“仍然觉得饿”，而“吃两片饼干”的结果是“感觉饱了，但妈妈会因为我吃光了所有饼干而骂我”）。

![一个类似于人的卡通人物拿着一个标有“Cookies”的饼干罐。该人物的头上有一个问号。有两个说话气泡。左边的气泡里有一块饼干，右边的气泡里有两块饼干。这意味着该人物正试图决定是要一块饼干还是两块饼干。](cookie-choice-small.png)

## if...else 语句

让我们看看目前你在 JavaScript 中最常遇到的条件语句类型——[`if...else` 语句](/zh-CN/docs/Web/JavaScript/Reference/Statements/if...else)。

### 基本的 if...else 语法

基本的 `if...else` 语法如下：

```js
if (condition) {
  /* 条件为真时运行的代码 */
} else {
  /* 否则运行其他代码 */
}
```

在这里我们有：

1. 关键字 `if`，后面跟着一对括号。
2. 要测试的条件，放在括号里（通常是“这个值是否大于另一个值？”或“这个值是否存在？”）。条件会使用我们之前模块中讨论过的[比较运算符](/zh-CN/docs/Learn_web_development/Core/Scripting/Math#比较运算符)并返回 `true` 或 `false`。
3. 一组花括号，里面包含一些代码——可以是任何我们喜欢的代码，并且只在条件返回 `true` 时运行。
4. 关键字 `else`。
5. 另一组花括号，里面包含更多代码——可以是任何我们喜欢的代码，并且只在条件不为 `true`（换句话说，条件为 `false`）时运行。

这段代码非常易读——它表示“**如果**（if）**条件**（condition）返回 `true`，运行代码 A，**否则**（else）运行代码 B”。

请注意，你不一定需要包含 `else` 和第二个花括号块——下面的代码也完全合法：

```js
if (condition) {
  /* 条件为真时运行的代码 */
}

/* 运行其他代码 */
```

不过，这里需要小心——在这种情况下，第二段代码不受条件语句控制，因此无论条件返回 `true` 还是 `false`，它**总会**运行。这不一定是一件坏事，但这可能不是你想要的——通常你只想运行一段代码*或者*另一段，而不是两段都运行。

最后，虽然不推荐，但你有时可能会看到不加花括号的 `if...else` 语句：

```js example-bad
if (condition) doSomething();
else doSomethingElse();
```

这种语法完全有效，但如果使用花括号来划分代码块，并使用多行和缩进，代码会更容易理解。

### 一个真实的示例

为了更好地理解这种语法，让我们考虑一个真实的例子。想象一个孩子被母亲或父亲要求帮忙做家务。父母可能会说：“嘿，宝贝！如果你帮我去购物，我就给你一些额外的零花钱，这样你就能买得起你想要的那个玩具了。”在 JavaScript 中，我们可以这样表示：

```js
let shoppingDone = false;
let childAllowance;

if (shoppingDone === true) {
  childAllowance = 10;
} else {
  childAllowance = 5;
}
```

如上所示，这段代码中 `shoppingDone` 变量总是返回 `false`，意味着我们可怜的孩子会很失望。如果孩子去购物，就需要由我们提供一种机制，让父母把 `shoppingDone` 变量设置为 `true`。

例如：

```html hidden live-sample___allowance-updater
<label for="shopping-check">购物完成了吗？</label>
<input type="checkbox" id="shopping-check" />

<p></p>
```

```js hidden live-sample___allowance-updater
const checkBox = document.querySelector("input");
const para = document.querySelector("p");
let shoppingDone = false;

checkBox.addEventListener("change", () => {
  if (shoppingDone === false) {
    shoppingDone = true;
  } else {
    shoppingDone = false;
  }
  updateAllowance();
});

function updateAllowance() {
  let childAllowance;
  if (shoppingDone === true) {
    childAllowance = 10;
  } else {
    childAllowance = 5;
  }

  para.textContent = `孩子这周获得了 $${childAllowance}。`;
}

updateAllowance();
```

{{embedlivesample("allowance-updater", "100%", "100")}}

要查看上例的完整源代码，点击 Play 按钮在 MDN Playground 中打开它。

### else if

上一个示例给了我们两个选择或结果——但如果我们想要两个以上呢？

有一种方法可以给你的 `if...else` 串联额外的选择/结果——使用 `else if`。每一个额外的选择都需要在 `if () { }` 和 `else { }` 之间添加一个额外的块——看看下面这个更复杂的示例，它可能是一个简单天气预报应用的一部分：

```html
<label for="weather">选择今天的天气：</label>
<select id="weather">
  <option value="">--作出选择--</option>
  <option value="sunny">晴天</option>
  <option value="rainy">雨天</option>
  <option value="snowing">雪天</option>
  <option value="overcast">阴天</option>
</select>

<p></p>
```

```js
const select = document.querySelector("select");
const para = document.querySelector("p");

select.addEventListener("change", setWeather);

function setWeather() {
  const choice = select.value;

  if (choice === "sunny") {
    para.textContent =
      "今天外面阳光明媚。穿上短裤吧！去海滩或公园，吃个冰淇淋。";
  } else if (choice === "rainy") {
    para.textContent =
      "外面正在下雨；带上雨衣和雨伞，不要在外面待太久。";
  } else if (choice === "snowing") {
    para.textContent =
      "大雪纷飞——天寒地冻！最好待在家里喝杯热巧克力，或者去堆个雪人。";
  } else if (choice === "overcast") {
    para.textContent =
      "虽然没有下雨，但天空灰蒙蒙的、阴阴沉沉的；随时可能变天，所以还是带件雨衣以防万一。";
  } else {
    para.textContent = "";
  }
}
```

{{ EmbedLiveSample('else_if', '100%', 100, "", "") }}

1. 这里我们有一个 HTML {{htmlelement("select")}} 元素，让我们可以选择不同的天气，还有一个简单的段落。
2. 在 JavaScript 中，我们保存了对 {{htmlelement("select")}} 和 {{htmlelement("p")}} 元素的引用，并为 `<select>` 元素添加了事件监听器，这样当它的值改变时，就会运行 `setWeather()` 函数。
3. 当这个函数运行时，我们首先把 `<select>` 中当前选中的值存入名为 `choice` 的变量。然后使用条件语句根据 `choice` 的值在段落中显示不同的文本。注意所有条件都在 `else if () { }` 块中测试，除了第一个是在 `if () { }` 块中测试的。
4. 最后一个选择位于 `else { }` 块中，基本上是一个“最后手段”选项——如果所有条件都不为 `true`，其中的代码就会运行。在这个例子中，它的作用是在没有选择任何内容时清空段落文本，例如用户决定重新选择开头显示的“--作出选择--”占位选项时。

### 关于比较运算符的说明

比较运算符用于测试条件语句中的条件。我们在之前的 [JavaScript 中的基本数学——数字与运算符](/zh-CN/docs/Learn_web_development/Core/Scripting/Math#比较运算符)文章中已经看过比较运算符。我们的选择有：

- `===` 和 `!==`——测试一个值是否与另一个值完全相同，或完全不同。
- `<` 和 `>`——测试一个值是否小于或大于另一个值。
- `<=` 和 `>=`——测试一个值是否小于等于或大于等于另一个值。

我们想特别提一下测试布尔值（`true`/`false`），以及一个你会反复遇到的常见模式。任何不是 `false`、`undefined`、`null`、`0`、`NaN` 或空字符串（`''`）的值，在作为条件语句测试时实际上都会返回 `true`，因此你可以单独使用变量名来测试它是否为真，甚至测试它是否存在（即它不是 undefined）。例如：

```js
let cheese = "Cheddar";

if (cheese) {
  console.log("耶！有奶酪可以做奶酪吐司了。");
} else {
  console.log("今天你的吐司上没有奶酪了。");
}
```

而且，回到前面关于孩子帮父母做家务的例子，你可以这样写：

```js
let shoppingDone = false;
let childAllowance;

// 我们不需要明确指定 'shoppingDone === true'
if (shoppingDone) {
  childAllowance = 10;
} else {
  childAllowance = 5;
}
```

### 嵌套 if...else

把一个 `if...else` 语句放在另一个里面完全没问题——也就是嵌套它们。例如，我们可以更新天气预报应用，根据温度显示更多选择：

```js
if (choice === "sunny") {
  if (temperature < 86) {
    para.textContent = `外面现在是 ${temperature} 华氏度——天气很好，阳光明媚。我们去海滩或公园，吃个冰淇淋吧。`;
  } else if (temperature >= 86) {
    para.textContent = `外面现在是 ${temperature} 华氏度——真的很热！如果你想出去，一定要涂些防晒霜。`;
  }
}
```

尽管这些代码协同工作，但每个 `if...else` 语句都完全独立于另一个。

### 逻辑运算符：与、或、非

如果你想测试多个条件而不编写嵌套的 `if...else` 语句，[逻辑运算符](/zh-CN/docs/Web/JavaScript/Reference/Operators)可以帮助你。在条件中使用时，前两个运算符的作用如下：

- `&&`——与；允许你把两个或多个表达式连接在一起，这样所有表达式都必须单独求值为 `true`，整个表达式才会返回 `true`。
- `||`——或；允许你把两个或多个表达式连接在一起，这样其中一个或多个表达式单独求值为 `true`，整个表达式就会返回 `true`。

举一个“与”的例子，前面的代码片段可以改写为：

```js
if (choice === "sunny" && temperature < 86) {
  para.textContent = `外面现在是 ${temperature} 华氏度——天气很好，阳光明媚。我们去海滩或公园，吃个冰淇淋吧。`;
} else if (choice === "sunny" && temperature >= 86) {
  para.textContent = `外面现在是 ${temperature} 华氏度——真的很热！如果你想出去，一定要涂些防晒霜。`;
}
```

所以，只有当 `choice === 'sunny'` *并且* `temperature < 86` 都返回 `true` 时，第一个代码块才会运行。

让我们快速看一个“或”的例子：

```js
if (iceCreamVanOutside || houseStatus === "on fire") {
  console.log("你应该赶紧离开这间房子。");
} else {
  console.log("那还是待在这里比较好。");
}
```

最后一种逻辑运算符——“非”，用 `!` 运算符表示，可以用来对一个表达式取反。让我们把它与上面的“或”示例结合起来：

```js
if (!(iceCreamVanOutside || houseStatus === "on fire")) {
  console.log("那还是待在这里比较好。");
} else {
  console.log("你应该赶紧离开这间房子。");
}
```

在这段代码中，如果“或”语句返回 `true`，“非”运算符会将其取反，因此整个表达式返回 `false`。

你可以按任何结构组合任意多个逻辑语句。下面的示例只在两个“或”语句都返回 true 时才执行其中的代码，这意味着整个“与”语句会返回 true：

```js
if ((x === 5 || y > 3 || z <= 10) && (loggedIn || userName === "Steve")) {
  // 运行代码
}
```

在条件语句中使用逻辑或运算符时，一个常见错误是只写一次要检查的变量，然后列出多个可能使其返回 true 的值，并用 `||`（或）运算符分隔。例如：

```js example-bad
if (x === 5 || 7 || 10 || 20) {
  // 运行我的代码
}
```

在这种情况下，`if ()` 里的条件将始终求值为 true，因为 7（或任何其他非零值）总是求值为 `true`。这个条件实际上是在说“如果 x 等于 5，或者 7 为真——而 7 永远为真”。这在逻辑上不是我们想要的！要让它正常工作，你必须在每个“或”运算符的两侧都指定完整的测试：

```js
if (x === 5 || x === 7 || x === 10 || x === 20) {
  // 运行我的代码
}
```

## switch 语句

`if...else` 语句能够很好地实现条件代码，但它们并非没有缺点。它们主要适用于你只有几个选择，并且每个选择都需要运行相当数量的代码，和/或条件很复杂（例如多个逻辑运算符）的情况。对于只想根据条件把变量设置为某个特定值或打印特定语句的情况，语法可能会有些繁琐，尤其是当你有大量选择时。

在这种情况下，[`switch` 语句](/zh-CN/docs/Web/JavaScript/Reference/Statements/switch)就是你的好帮手——它们以一个表达式/值作为输入，然后查看多个选项，直到找到与该值匹配的选项，并执行相应的代码。下面是一些伪代码，让你有个概念：

```js
switch (expression) {
  case choice1:
    // 运行这段代码
    break;

  case choice2:
    // 改为运行这段代码
    break;

  // 包含任意多个 case

  default:
    // 实际上，只运行这段代码
    break;
}
```

在这里我们有：

1. 关键字 `switch`，后面跟着一对括号。
2. 括号内是一个表达式或值。
3. 关键字 `case`，后面跟着该表达式/值可能的一个选择，再后面是一个冒号。
4. 如果选择与表达式匹配，则运行一些代码。
5. 一个 `break` 语句，后面跟着分号。如果前一个选择与表达式/值匹配，浏览器会在这里停止执行代码块，并继续执行 switch 语句之后的代码。
6. 可以添加任意多个其他 case（第 3–5 点）。
7. 关键字 `default`，后面跟着与某个 case 完全相同的代码模式（第 3–5 点），只是 `default` 后面没有选择，并且你不需要 `break` 语句，因为块中后面本来就没有要运行的代码。如果没有任何选择匹配，就会运行这个默认选项。

> [!NOTE]
> 你不一定非要包含 `default` 部分——如果表达式不可能等于未知值，你可以安全地省略它。但如果有这种可能，就需要包含它来处理未知情况。

### switch 示例

让我们看一个真实的例子——我们将把天气预报应用改写为使用 switch 语句：

```html
<label for="weather">选择今天的天气：</label>
<select id="weather">
  <option value="">--作出选择--</option>
  <option value="sunny">晴天</option>
  <option value="rainy">雨天</option>
  <option value="snowing">雪天</option>
  <option value="overcast">阴天</option>
</select>

<p></p>
```

```js
const select = document.querySelector("select");
const para = document.querySelector("p");

select.addEventListener("change", setWeather);

function setWeather() {
  const choice = select.value;

  switch (choice) {
    case "sunny":
      para.textContent =
        "今天外面阳光明媚。穿上短裤吧！去海滩或公园，吃个冰淇淋。";
      break;
    case "rainy":
      para.textContent =
        "外面正在下雨；带上雨衣和雨伞，不要在外面待太久。";
      break;
    case "snowing":
      para.textContent =
        "大雪纷飞——天寒地冻！最好待在家里喝杯热巧克力，或者去堆个雪人。";
      break;
    case "overcast":
      para.textContent =
        "虽然没有下雨，但天空灰蒙蒙的、阴阴沉沉的；随时可能变天，所以还是带件雨衣以防万一。";
      break;
    default:
      para.textContent = "";
  }
}
```

{{ EmbedLiveSample('A_switch_example', '100%', 100, "", "") }}

## 三元运算符

在我们让你动手尝试一些示例之前，最后要介绍的一点语法是[三元或条件运算符](/zh-CN/docs/Web/JavaScript/Reference/Operators/Conditional_operator)。它是一种简短的语法，用于测试一个条件，如果条件为 `true` 则返回一个值/表达式，如果为 `false` 则返回另一个——这在某些情况下很有用，并且如果你有两个通过 `true`/`false` 条件选择的结果，它比 `if...else` 块占用的代码要少得多。伪代码如下：

```js-nolint
condition ? 运行这段代码 : 改为运行这段代码
```

让我们看一个例子：

```js
const greeting = isBirthday
  ? "史密斯夫人，生日快乐——希望你度过美好的一天！"
  : "早上好，史密斯夫人。";
```

这里有一个名为 `isBirthday` 的变量——如果为 `true`，我们给客人一个生日祝福；如果不是，就给她标准的日常问候。

### 三元运算符示例

三元运算符不仅用于设置变量值；你也可以运行函数或代码行——任何你喜欢的东西。下面的实时示例展示了一个简单的主题选择器，网站的样式是通过三元运算符应用的。

```html
<label for="theme">选择主题：</label>
<select id="theme">
  <option value="white">白色</option>
  <option value="black">黑色</option>
</select>

<h1>这是我的网站</h1>
```

```js
const select = document.querySelector("select");
const html = document.querySelector("html");
document.body.style.padding = "10px";

function update(bgColor, textColor) {
  html.style.backgroundColor = bgColor;
  html.style.color = textColor;
}

select.addEventListener("change", () =>
  select.value === "black"
    ? update("black", "white")
    : update("white", "black"),
);
```

{{ EmbedLiveSample('Ternary_operator_example', '100%', 300, "", "") }}

这里我们有一个用于选择主题（黑色或白色）的 {{htmlelement('select')}} 元素，加上一个简单的 {{htmlelement("Heading_Elements", "h1")}} 来显示网站标题。我们还有一个名为 `update()` 的函数，它接受两个颜色作为参数（输入）。网站的背景颜色被设置为第一个提供的颜色，文本颜色被设置为第二个提供的颜色。

最后，我们还有一个 [onchange](/zh-CN/docs/Web/API/HTMLElement/change_event) 事件监听器，用于运行包含三元运算符的函数。它首先测试条件——`select.value === 'black'`。如果返回 `true`，我们运行带有黑色和白色参数的 `update()` 函数，这意味着最终背景为黑色、文字为白色。如果返回 `false`，我们运行带有白色和黑色参数的 `update()` 函数，这意味着网站颜色被反转。

## 实现一个基本日历

在这个示例中，你将帮助我们完成一个基本的日历应用程序。代码中已经有：

- 一个 {{htmlelement("select")}} 元素，允许用户在不同月份之间选择。
- 一个 `change` 事件处理器，用于检测 `<select>` 菜单中选中的值何时改变。
- 一个名为 `createCalendar()` 的函数，用于绘制日历并在 {{htmlelement("Heading_Elements", "h1")}} 元素中显示正确的月份。

要完成示例：

1. 点击下方代码块中的 **“Play”**，在 MDN Playground 中编辑示例。
2. 在 `createCalendar()` 函数中，紧挨着 `// ADD CONDITIONAL HERE` 注释下面写一个条件语句。它应该：
   1. 查看选中的月份（存储在 `choice` 变量中。这将是值改变后 `<select>` 元素的值，例如 "January"）。
   2. 把 `days` 变量赋值为所选月份的天数。要做到这一点，你需要查询一年中每个月的天数。在本例中，你可以忽略闰年。

提示：

- 建议使用逻辑或把多个月份组合到一个条件中；它们中有很多共享相同的天数。
- 想想哪个月份的天数最常见，并将其用作默认值。

如果你犯了错误，可以使用 MDN Playground 中的 _Reset_ 按钮清除工作。如果真的卡住了，可以在实时输出下方查看解答。

```html hidden live-sample___conditionals-1
<label for="month">选择月份：</label>
<select id="month">
  <option value="January">一月</option>
  <option value="February">二月</option>
  <option value="March">三月</option>
  <option value="April">四月</option>
  <option value="May">五月</option>
  <option value="June">六月</option>
  <option value="July">七月</option>
  <option value="August">八月</option>
  <option value="September">九月</option>
  <option value="October">十月</option>
  <option value="November">十一月</option>
  <option value="December">十二月</option>
</select>

<h1></h1>

<ul></ul>
```

```css hidden live-sample___conditionals-1
html {
  font-family: sans-serif;
}

h2 {
  font-size: 16px;
}

.a11y-label {
  margin: 0;
  text-align: right;
  font-size: 0.7rem;
  width: 98%;
}

body {
  margin: 10px;
  background: #f5f9fa;
}

* {
  box-sizing: border-box;
}

ul {
  padding-left: 0;
}

li {
  display: block;
  float: left;
  width: 25%;
  border: 2px solid white;
  padding: 5px;
  height: 40px;
  background-color: #4a2db6;
  color: white;
}
```

```js live-sample___conditionals-1
const select = document.querySelector("select");
const list = document.querySelector("ul");
const h1 = document.querySelector("h1");

select.addEventListener("change", () => {
  const choice = select.value;
  createCalendar(choice);
});

function createCalendar(month) {
  let days = 31;

  // 在这里添加条件语句

  list.textContent = "";
  h1.textContent = month;
  for (let i = 1; i <= days; i++) {
    const listItem = document.createElement("li");
    listItem.textContent = i;
    list.appendChild(listItem);
  }
}

select.value = "January";
createCalendar("January");
```

{{ EmbedLiveSample("conditionals-1", "100%", 550) }}

<details>
<summary>点击此处显示解答</summary>

完成后的 JavaScript 应该像这样：

```js
const select = document.querySelector("select");
const list = document.querySelector("ul");
const h1 = document.querySelector("h1");

select.addEventListener("change", () => {
  const choice = select.value;
  createCalendar(choice);
});

function createCalendar(month) {
  let days = 31;

  if (month === "February") {
    days = 28;
  } else if (
    month === "April" ||
    month === "June" ||
    month === "September" ||
    month === "November"
  ) {
    days = 30;
  }

  list.textContent = "";
  h1.textContent = month;
  for (let i = 1; i <= days; i++) {
    const listItem = document.createElement("li");
    listItem.textContent = i;
    list.appendChild(listItem);
  }
}

select.value = "January";
createCalendar("January");
```

</details>

## 添加更多颜色选择

在这个示例中，你将把前面看过的三元运算符示例转换为 switch 语句，以便为网站应用更多选择。看看 {{htmlelement("select")}}——这次它不是两个主题选项，而是五个。

要完成示例：

1. 点击下方代码块中的 **“Play”**，在 MDN Playground 中编辑示例。
2. 在 `// ADD SWITCH STATEMENT` 注释正下方添加一个 switch 语句：
   1. 它应该接受 `choice` 变量作为输入表达式。
   2. 对于每种情况，choice 应该等于可选择的 `<option>` 值之一，即 `white`、`black`、`purple`、`yellow` 或 `psychedelic`。注意 option 的*值*是小写的，而实时输出中显示的 option *标签*是大写的。你的代码中应使用小写值。
   3. 对于每种情况，应运行 `update()` 函数，并传入两个颜色值，第一个用于背景颜色，第二个用于文本颜色。记住颜色值是字符串，需要用引号括起来。

如果你犯了错误，可以使用 MDN Playground 中的 _Reset_ 按钮清除工作。如果真的卡住了，可以在实时输出下方查看解答。

```html hidden live-sample___conditionals-2
<label for="theme">选择主题：</label>
<select id="theme">
  <option value="white">白色</option>
  <option value="black">黑色</option>
  <option value="purple">紫色</option>
  <option value="yellow">黄色</option>
  <option value="psychedelic">迷幻</option>
</select>

<h1>这是我的网站</h1>
```

```css hidden live-sample___conditionals-2
html {
  font-family: sans-serif;
  height: 95%;
}

h2 {
  font-size: 16px;
}

.a11y-label {
  margin: 0;
  text-align: right;
  font-size: 0.7rem;
  width: 98%;
}

body {
  margin: 10px;
  height: inherit;
}
```

```js live-sample___conditionals-2
const select = document.querySelector("select");
const html = document.querySelector("html");

select.addEventListener("change", () => {
  const choice = select.value;

  // 添加 switch 语句
});

function update(bgColor, textColor) {
  html.style.backgroundColor = bgColor;
  html.style.color = textColor;
}
```

{{ EmbedLiveSample("conditionals-2", "100%", 200) }}

<details>
<summary>点击此处显示解答</summary>

完成后的 JavaScript 应该像这样：

```js
const select = document.querySelector("select");
const html = document.querySelector("html");

select.addEventListener("change", () => {
  const choice = select.value;

  switch (choice) {
    case "black":
      update("black", "white");
      break;
    case "white":
      update("white", "black");
      break;
    case "purple":
      update("purple", "white");
      break;
    case "yellow":
      update("yellow", "purple");
      break;
    case "psychedelic":
      update("lime", "purple");
      break;
  }
});

function update(bgColor, textColor) {
  html.style.backgroundColor = bgColor;
  html.style.color = textColor;
}
```

</details>

## 总结

这就是你现在真正需要了解的关于 JavaScript 条件结构的全部内容！在下一篇文章中，我们将提供一些测试，帮助你检查自己对这部分信息的理解和记忆程度。

## 参见

- [比较运算符](/zh-CN/docs/Learn_web_development/Core/Scripting/Math#比较运算符)
- [条件语句详解](/zh-CN/docs/Web/JavaScript/Guide/Control_flow_and_error_handling#条件语句)
- [if...else 参考](/zh-CN/docs/Web/JavaScript/Reference/Statements/if...else)
- [条件（三元）运算符参考](/zh-CN/docs/Web/JavaScript/Reference/Operators/Conditional_operator)

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Silly_story_generator", "Learn_web_development/Core/Scripting/Test_your_skills/Conditionals", "Learn_web_development/Core/Scripting")}}