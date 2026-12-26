---
title: CSS 入门
short-title: CSS 入门
slug: Learn_web_development/Core/Styling_basics/Getting_started
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/What_is_CSS", "Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics")}}

在本文中，我们将从一个简单的 HTML 文档入手，为它应用 CSS，并在此过程中学习这门语言的一些实用细节。我们还会介绍一些你尚未接触过的其他 CSS 语法特性。

<table>
  <tbody>
    <tr>
      <th scope="row">前置条件：</th>
      <td>
        <a href="/zh-CN/docs/Learn_web_development/Getting_started/Environment_setup/Installing_software">安装基础软件</a>、<a href="/zh-CN/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files">文件操作基础</a>，以及 HTML 基础知识（学习
        <a href="/zh-CN/docs/Learn_web_development/Core/Structuring_content">HTML 简介</a>）。
      </td>
    </tr>
    <tr>
      <th scope="row">学习成果：</th>
      <td>
        <ul>
          <li>将 CSS 应用于 HTML 文档。</li>
          <li>编写基本 CSS 的实践经验。</li>
          <li>掌握基本选择器类型和组合器的用法。</li>
          <li>理解适用于 CSS 的状态概念。</li>
          <li>熟悉其他 CSS 语法特性，例如 @ 规则、函数、简写属性和空白。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## 从一些 HTML 开始

我们的起点是一个 HTML 文档。如果你想在自己的电脑上动手实践，可以复制下面的代码，并将其保存为电脑上某个文件夹中的 `index.html`。

```html live-sample___unstyled
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8" />
    <title>CSS 入门</title>
  </head>

  <body>
    <h1>我是一个一级标题</h1>

    <p>
      这是一段文本。文本中包含一个
      <span>span 元素</span>，还有一个 <a href="https://example.com">链接</a>。
    </p>

    <p>这是第二段。它包含一个<em>强调</em>元素。</p>

    <ul>
      <li>项目 <span>一</span></li>
      <li>项目二</li>
      <li>项目 <em>三</em></li>
    </ul>
  </body>
</html>
```

它的渲染结果如下：

{{EmbedLiveSample("unstyled", "", "240px")}}

> [!NOTE]
> 如果你在无法轻松创建文件的设备或环境中阅读本文，不必担心——点击上方实时示例中的“Play”按钮，即可在 MDN Playground 中打开它。在那里，你可以按照下文的说明编辑 CSS 和 HTML 代码，并实时查看组合后的结果。

## 向文档添加 CSS

我们需要做的第一件事，是让 HTML 文档知道我们有一些想要应用的 CSS 规则。将 CSS 应用于 HTML 文档通常有三种方式——外部样式表、内部样式表和内联样式。下面逐一介绍。

如果你使用 MDN Playground 学习本文，就无法像在本地电脑上编写代码那样按照本节的详细步骤操作，因为 MDN Playground 会在后台隐式地把 CSS 添加到 HTML 中。不过，你仍应阅读本节内容以了解相关知识点。

### 外部样式表

外部样式表把 CSS 放在一个扩展名为 `.css` 的独立文件中。这是最常见、最有用的文档 CSS 引入方式。你可以将同一个 CSS 文件链接到多个网页，用同一份样式表为它们设置样式。

在 HTML 文档所在的文件夹中新建一个文件，并将其保存为 `styles.css`。

要将 `styles.css` 链接到 `index.html`，请在 HTML 文档的 {{htmlelement("head")}} 中的某个位置添加以下行：

```html
<link rel="stylesheet" href="styles.css" />
```

这个 {{htmlelement("link")}} 元素通过 `rel` 属性告诉浏览器我们有一个样式表，并通过 `href` 属性的值指定该样式表的位置。你可以向 `styles.css` 添加一条规则来测试 CSS 是否生效。使用代码编辑器，将以下内容添加到你的 CSS 文件中：

```css
h1 {
  color: red;
}
```

保存 HTML 和 CSS 文件，然后在浏览器中重新加载页面。文档顶部的一级标题现在应该变成红色。如果确实如此，恭喜你——你已经成功地将一些 CSS 应用到了 HTML 文档中。如果没有，请仔细检查是否所有内容都输入正确。

#### 将样式表放在不同位置

在上面的示例中，CSS 文件与 HTML 文档位于同一文件夹，但你也可以把它放在其他位置并调整路径（方式与 [HTML 图像](/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_images)相同）。下面是三个示例：

```html
<!-- 位于当前目录下名为 styles 的子目录中 -->
<link rel="stylesheet" href="styles/style.css" />

<!-- 位于当前目录下 styles 子目录中的 general 子目录中 -->
<link rel="stylesheet" href="styles/general/style.css" />

<!-- 返回上一级目录，然后进入名为 styles 的子目录 -->
<link rel="stylesheet" href="../styles/style.css" />
```

### 内部样式表

内部样式表包含在 {{htmlelement("style")}} 元素中，而这些元素位于 HTML 的 {{htmlelement("head")}} 内。现在我们来创建一个。

在你的 HTML 文档中，将以下代码片段添加到 `<head>` 和 `</head>` 标签之间的某个位置：

```html
<style>
  p {
    color: purple;
  }
</style>
```

保存并刷新，你应该会看到所有段落都变成紫色。

在某些情况下，内部样式表可能很有用。例如，你可能正在使用某个内容管理系统，而该系统不允许你修改外部 CSS 文件。

不过，对于包含多个页面的站点来说，内部样式表的效率不如外部样式表。若要使用内部样式表为多个页面应用统一的 CSS 样式，你必须在每个网页中重复这段内部样式表。这种效率损失也会延续到站点维护工作中。使用内部样式表时，即使只是一处简单的样式更改，也可能需要编辑多个网页。

继续之前，请从示例 HTML 中删除 `<style>` 元素及其内容。

### 内联样式

内联样式是包含在 `style` 属性中、只影响单个 HTML 元素的 CSS 声明。现在我们来尝试实现一个。

在 HTML 中为 {{htmlelement("span")}} 元素添加一个 `style` 属性，使其如下所示：

```html
<span style="color: purple; font-weight: bold">span 元素</span>
```

保存并刷新，你应该会看到只有 `<span>` 中的文本变成紫色并加粗。尝试在 `style` 属性中添加更多声明（用分号分隔），或者为其他元素添加更多 `style` 属性。

试验完成后，请删除所有 `style` 属性。

**如果可能，请避免以这种方式使用 CSS。** 这是一种不好的做法。首先，它的维护效率最低。一处样式更改可能需要在同一个网页中进行多次编辑。其次，内联 CSS 还会将（CSS）表现代码与 HTML 和内容混在一起，使所有内容都更难阅读和理解。将代码与内容分离，可以让所有参与网站工作的人更容易维护。

如果你的工作环境限制非常严格，可能不得不使用内联样式。例如，你的内容管理系统可能只允许你编辑 HTML 正文。在 HTML 电子邮件中，为了实现与尽可能多的电子邮件客户端兼容，你也可能会看到大量内联样式。在使用 JavaScript 动态应用样式时，设置内联样式也相当常见。

## 使用常见选择器

本节将简要介绍你会遇到的一些常见选择器类型。

### 选择 HTML 元素

通过将标题设为红色，我们已经演示了可以选中并为 HTML 元素设置样式。我们通过**元素选择器**（也称为**类型选择器**）来实现这一点——这种选择器直接匹配 HTML 元素名称。要选中文档中的所有段落，可以使用选择器 `p`。要将所有段落变成绿色，可以使用：

```css
p {
  color: green;
}
```

你可以用逗号分隔多个选择器，从而同时选中它们所匹配的元素。如果你希望所有段落和所有列表项都变成绿色，规则如下所示：

```css
p,
li {
  color: green;
}
```

在下面的示例中（点击“Play”）或在你本地的副本中试一试：

```html hidden live-sample___started-types
<h1>我是一个一级标题</h1>

<p>
  这是一段文本。文本中包含一个 <span>span 元素</span>，还有一个
  <a href="http://example.com">链接</a>。
</p>

<p>这是第二段。它包含一个<em>强调</em>元素。</p>

<ul>
  <li>项目一</li>
  <li>项目二</li>
  <li>项目 <em>三</em></li>
</ul>
```

```css live-sample___started-types
h1 {
  color: red;
}

p,
li {
}
```

{{EmbedLiveSample("started-types", "", "240px")}}

下面的交互式课程会讲解基本的 CSS 概念，并提供一些练习。

<mdn-scrim-inline url="https://scrimba.com/frontend-path-c0j/~015" scrimtitle="Write your first lines of CSS!"></mdn-scrim-inline>

### 添加类

到目前为止，我们都是根据 HTML 元素名称来设置样式。只要你希望文档中该类型的所有元素都呈现相同外观，这种方式就行得通。如果只想选中一部分元素而不改变其他元素，可以为 HTML 元素添加 `class`，然后在 CSS 中选中该类。

1. 在 HTML 文档中，为第二个列表项添加一个 [class 属性](/zh-CN/docs/Web/HTML/Reference/Global_attributes/class)。你的列表现在如下所示：

   ```html
   <ul>
     <li>项目一</li>
     <li class="special">项目二</li>
     <li>项目 <em>三</em></li>
   </ul>
   ```

2. 在 CSS 中，你可以通过创建以句点开头的选择器来选中 `special` 类。将以下内容添加到 CSS 文件中：

   ```css
   .special {
     color: orange;
     font-weight: bold;
   }
   ```

3. 保存并刷新，查看结果。

现在，你可以将 `special` 类应用到页面上其他希望与这个列表项具有相同外观的元素。为段落中的 `<span>` 添加 `special` 类，然后重新加载页面：它现在也应该变成橙色并且加粗。

### 根据元素在文档中的位置设置样式

有时，你会希望某些内容根据其在文档中的位置呈现不同外观。有很多选择器可以帮助你实现这一点，但现在我们只看其中几个。在我们的文档中有两个 `<em>` 元素——一个位于段落中，另一个位于列表项中。要只选中嵌套在 `<li>` 元素中的 `<em>`，可以使用一种称为**后代组合器**的选择器，它的形式是两个选择器之间用一个空格分隔。

将以下规则添加到样式表中：

```css
li em {
  color: rebeccapurple;
}
```

这个选择器会选中任何作为 `<li>` 后代的 `<em>` 元素。因此，在示例文档中，你应该会发现第三个列表项中的 `<em>` 变成紫色，而段落中的 `<em>` 保持不变。

你可能还想尝试：当段落紧接在 HTML 中与其同层级的标题之后时，为该段落设置样式。为此，请在两个选择器之间放置一个 `+`（**接续兄弟组合器**）。

也尝试将这条规则添加到样式表中：

```css
h1 + p {
  font-size: 200%;
}
```

下面的实时示例包含上面两条规则。尝试添加一条规则，使段落中的 span 变成红色。如果你做对了，第一个段落中的 span 会变成红色，而第一个列表项中的 span 不会变色。

```html hidden live-sample___started-combinators
<h1>我是一个一级标题</h1>

<p>
  这是一段文本。文本中包含一个 <span>span 元素</span>，还有一个
  <a href="http://example.com">链接</a>。
</p>

<p>这是第二段。它包含一个<em>强调</em>元素。</p>

<ul>
  <li>项目 <span>一</span></li>
  <li>项目二</li>
  <li>项目 <em>三</em></li>
</ul>
```

```css live-sample___started-combinators
li em {
  color: rebeccapurple;
}

h1 + p {
  font-size: 200%;
}
```

{{EmbedLiveSample("started-combinators", "", "340px")}}

> [!NOTE]
> 如你所见，CSS 为我们提供了多种选中元素的方法，而目前我们只是触及了表面！我们将在课程后面详细介绍所有这些选择器以及更多内容。

### 根据状态设置样式

本教程要介绍的最后一种样式设置方式，是根据元素的状态来设置样式。一个简单的例子是为链接设置样式。当我们为链接设置样式时，需要选中 [`<a>`](/zh-CN/docs/Web/HTML/Reference/Elements/a)（锚点）元素。根据链接是未访问、已访问、处于悬停状态、通过键盘获得焦点，还是正在被点击（激活），它具有不同的状态。你可以使用 CSS 选中这些不同的状态——下面的 CSS 会将未访问的链接设为粉色，将已访问的链接设为绿色。

```css
a:link {
  color: pink;
}

a:visited {
  color: green;
}
```

你可以改变用户悬停在链接上时的外观，例如移除下划线，这可以通过下一条规则实现：

```css
a:hover {
  text-decoration: none;
}
```

在下面的示例中，你可以为链接的各种状态尝试不同的值。我们已经将上面的规则添加进去，现在意识到粉色太浅、难以阅读——为什么不换一个更好的颜色？你能让链接变成粗体吗？

```html hidden live-sample___started-states
<h1>我是一个一级标题</h1>

<p>
  这是一段文本。文本中包含一个 <span>span 元素</span>，还有一个
  <a href="http://example.com">链接</a>。
</p>

<p>这是第二段。它包含一个<em>强调</em>元素。</p>

<ul>
  <li>项目一</li>
  <li>项目二</li>
  <li>项目 <em>三</em></li>
</ul>
```

```css live-sample___started-states
a:link {
  color: pink;
}

a:visited {
  color: green;
}

a:hover {
  text-decoration: none;
}
```

{{EmbedLiveSample("started-states", "", "240px")}}

我们移除了链接悬停时的下划线。你也可以移除链接在所有状态下的下划线。但请记住，在真实站点中，你需要确保访问者知道链接是链接。保留下划线可以成为一个重要线索，让人们意识到段落中的某些文本是可以点击的——这是他们习惯的行为。与 CSS 中的所有内容一样，你的更改可能会降低文档的无障碍性——我们会在适当的地方指出潜在的陷阱。

> [!NOTE]
> 在这些课程以及整个 MDN 中，你会经常看到对[无障碍](/zh-CN/docs/Learn_web_development/Core/Accessibility)的提及。当我们谈论无障碍时，指的是我们的网页需要让每个人都能理解和使用，无论他们使用的是带鼠标或触控板的电脑、带触摸屏的手机，还是仅用键盘导航，或者借助朗读文档内容的屏幕阅读器。

### 组合使用选择器与组合器

值得注意的是，你可以将多个选择器与组合器搭配使用。例如：

```css
/* 选中 <article> 内 <p> 内的任意 <span> */
article p span {
}

/* 选中紧接在 <ul> 之后的任意 <p>，而该 <ul> 紧接在 <h1> 之后 */
h1 + ul + p {
}
```

你也可以组合多种类型。尝试将以下内容添加到你的代码中：

```css
h1 + p .special {
  color: yellow;
  background-color: black;
  padding: 5px;
}
```

这将为任何带有 `special` 类且位于 `<p>` 内的元素设置样式，而这个 `<p>` 紧跟在一个 `<h1>` 之后。呼！它应该会选中你代码中的 `<span class="special">span 元素</span>` 元素。

如果现在觉得很复杂，别担心——随着你编写更多 CSS，你很快就会掌握它。

## 其他 CSS 语法特性

现在我们已经体验了一些 CSS 特性，接下来将大致介绍你在课程中会遇到的其他一些 CSS 语法特性。如果你想了解其中任何一项的更多细节，可以尝试在页面顶部的搜索框中输入该特性名称，或浏览 MDN 的 [CSS 参考](/zh-CN/docs/Web/CSS/Reference)。

要试验每种情况下的代码片段，你可以将提供的 HTML 和 CSS 添加到本地示例或你之前使用的 MDN Playground 实例中。

### 函数

大多数值都是相对简单的关键字或数值，但有些值采用函数的形式。

#### calc() 函数

例如 `calc()` 函数，它可以在 CSS 中执行简单的数学运算：

```html live-sample___the_calc_function
<div class="outer"><div class="box">内部盒子是 90% - 30px。</div></div>
```

```css live-sample___the_calc_function
.outer {
  border: 5px solid black;
}

.box {
  padding: 10px;
  width: calc(90% - 30px);
  background-color: rebeccapurple;
  color: white;
}
```

渲染结果如下：

{{EmbedLiveSample("the_calc_function", "100%", 200)}}

函数由函数名和括住函数值的圆括号组成。在上面的 `calc()` 示例中，这些值将盒子的宽度定义为包含块宽度的 90% 减去 30 像素。

#### 变换函数

另一个例子是 {{cssxref("transform")}} 属性的各种值，例如 `rotate()`。

```html live-sample___transform_functions
<div class="box"></div>
```

```css live-sample___transform_functions
.box {
  margin: 30px;
  width: 100px;
  height: 100px;
  background-color: rebeccapurple;
  transform: rotate(0.8turn);
}
```

上述代码的输出如下所示：

{{EmbedLiveSample("transform_functions", "100%", 200)}}

查阅下面列出的属性的不同值。尝试使用以下函数编写 CSS 规则，为不同的 HTML 元素应用样式：

- {{cssxref("transform")}}
- {{cssxref("background-image")}}，特别是渐变值
- {{cssxref("color")}}，特别是 rgb 和 hsl 值

### @ 规则

CSS [@ 规则](/zh-CN/docs/Web/CSS/Guides/Syntax/At-rules)（读作“at-rules”）提供了 CSS 应如何表现的指令。你可能会遇到的一个常见 @ 规则是 `@media`，它用于创建[媒体查询](/zh-CN/docs/Web/CSS/Guides/Media_queries)。媒体查询使用条件逻辑来应用 CSS 样式。

在下面的示例中，样式表为 `<body>` 元素定义了默认的粉色背景。然而，后面的媒体查询会在浏览器视口宽度大于 `30em` 时，将 `<body>` 元素的背景设为蓝色。

```css
body {
  background-color: pink;
}

@media (width >= 30em) {
  body {
    background-color: blue;
  }
}
```

### 简写属性

有些属性（如 {{cssxref("font")}}、{{cssxref("background")}}、{{cssxref("padding")}}、{{cssxref("border")}} 和 {{cssxref("margin")}}）被称为**简写属性**。这是因为简写属性可以在单行中设置多个值。

例如，下面这一行代码：

```css
/* 在像 padding 和 margin 这样的四值简写中，值按上、右、下、左的顺序应用
   （从顶部开始顺时针）。还有其他简写类型，例如两值简写，它会先设置
   上/下的 padding/margin，再设置左/右 */
padding: 10px 15px 15px 5px;
```

等价于下面四行代码：

```css
padding-top: 10px;
padding-right: 15px;
padding-bottom: 15px;
padding-left: 5px;
```

这一行：

```css
background: red url("bg-graphic.png") 10px 10px repeat-x fixed;
```

等价于下面五行：

```css
background-color: red;
background-image: url("bg-graphic.png");
background-position: 10px 10px;
background-repeat: repeat-x;
background-attachment: fixed;
```

在课程后面，你会遇到许多其他简写属性的示例。现在，请尝试在自己的代码中使用上述声明（或你了解的其他声明），以便更熟悉它们的工作方式。

### CSS 注释

与任何编码工作一样，在 CSS 中编写注释是最佳实践。这有助于你在以后回来修复或改进代码时记住代码的工作方式，也能帮助其他人理解代码。

CSS 注释以 `/*` 开头，以 `*/` 结尾。在下面的示例中，注释标记了不同代码段的开始。这有助于在代码库变大时进行导航。有了这种注释，在代码编辑器中搜索注释就成了高效查找某段代码的方法。

```css
/* 处理基本元素样式 */
/* ---------------------------- */
body {
  font:
    1em/150% "Helvetica",
    "Arial",
    sans-serif;
  padding: 1em;
  margin: 0 auto;
  max-width: 33em;
}

@media (width >= 70em) {
  /* 在更大的屏幕或窗口上增大全局字体大小
     以获得更好的可读性 */
  body {
    font-size: 130%;
  }
}

h1 {
  font-size: 1.5em;
}

/* 处理 DOM 中嵌套的特定元素 */
div p,
#id::first-line {
  background-color: red;
  border-radius: 3px;
}

div p {
  margin: 0;
  padding: 1em;
}

div p + p {
  padding-top: 0;
}
```

“注释掉”代码对于临时禁用某些代码段进行测试也很有用。在下面的示例中，`.special` 的规则通过“注释掉”代码被禁用。

```css
/* .special {
  color: red;
} */

p {
  color: blue;
}
```

尝试为你的 CSS 添加注释。

### CSS 中的空白

空白指的是实际的空格、制表符和换行符。就像浏览器会忽略 HTML 中的多余空白一样，浏览器也会忽略 CSS 中的多余空白。空白的好处是让你更容易阅读代码。

在下面的示例中，每条声明（以及规则的开头/结尾）都单独占一行。这可以说是一种编写 CSS 的好方法，它使 CSS 更容易维护和理解。

```css
body {
  font:
    1em/150% "Helvetica",
    "Arial",
    sans-serif;
  padding: 1em;
  margin: 0 auto;
  max-width: 33em;
}

@media (width >= 70em) {
  body {
    font-size: 130%;
  }
}

h1 {
  font-size: 1.5em;
}
```

下一个示例以更紧凑的格式展示了相同的 CSS，并删除了所有多余空白。尽管两个示例的效果相同，但下面的示例更难以阅读。

```css-nolint
body{font:1em/150% "Helvetica","Arial",sans-serif;padding:1em;margin:0 auto;max-width:33em;}
@media(width>=70em){body{font-size:130%;}}
h1{font-size:1.5em;}
```

请记住，某些空白的更改可能会导致错误。属性名从不包含空白，而需要在多个值之间保留空白的属性值如果删除了这些空白，就会变得无效。例如，以下声明是有效的 CSS：

```css
margin: 0 auto;
padding-left: 10px;
```

但以下声明无效：

```css example-bad
margin: 0auto;
padding- left: 10px;
```

你看出间距错误了吗？首先，`0auto` 不会被识别为 `margin` 属性的有效值。`0auto` 本应是两个独立的值：`0` 和 `auto`。其次，浏览器不会将 `padding-` 识别为有效属性。正确的属性名（`padding-left`）中不含空格。

你应始终确保用至少一个空格分隔不同的值。属性名和各个属性值都应各自保持为一个不含空白的连续字符串。

要了解间距如何破坏 CSS，请尝试调整测试 CSS 中的间距。

## 小结

在本文中，我们介绍了一些使用 CSS 为文档设置样式的方法。我们将在剩下的课程中继续拓展这些知识。不过，你现在已经掌握了足够的知识，可以为文本设置样式，并根据文档中选中元素的不同方式应用 CSS。

接下来，我们将给你一个挑战，以测试你新学到的知识。

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/What_is_CSS", "Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics")}}
