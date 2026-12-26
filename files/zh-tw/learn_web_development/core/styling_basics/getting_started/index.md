---
title: 開始使用 CSS
short-title: CSS 入門
slug: Learn_web_development/Core/Styling_basics/Getting_started
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/What_is_CSS", "Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics")}}

在本文中，我們會從一個簡單的 HTML 文件開始，為它套用 CSS，並在過程中學習這門語言的一些實用細節。我們也會檢視一些你尚未接觸過的 CSS 語法特性。

<table>
  <tbody>
    <tr>
      <th scope="row">先備知識：</th>
      <td>
        <a href="/zh-TW/docs/Learn_web_development/Getting_started/Environment_setup/Installing_software">安裝基本軟體</a>、<a href="/zh-TW/docs/Learn_web_development/Getting_started/Environment_setup/Dealing_with_files">檔案操作基礎</a>，以及 HTML 基礎知識（學習
        <a href="/zh-TW/docs/Learn_web_development/Core/Structuring_content">HTML 簡介</a>）。
      </td>
    </tr>
    <tr>
      <th scope="row">學習目標：</th>
      <td>
        <ul>
          <li>將 CSS 套用到 HTML 文件。</li>
          <li>撰寫基本 CSS 的實務經驗。</li>
          <li>掌握基本選擇器類型與組合器的用法。</li>
          <li>理解適用於 CSS 的狀態概念。</li>
          <li>熟悉其他 CSS 語法特性，例如 @ 規則、函式、簡寫屬性與空白。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## 從一些 HTML 開始

我們的起點是一個 HTML 文件。如果你想在自己的電腦上動手實作，可以複製下面的程式碼，並將它儲存為電腦上某個資料夾中的 `index.html`。

```html live-sample___unstyled
<!doctype html>
<html lang="zh-TW">
  <head>
    <meta charset="utf-8" />
    <title>開始使用 CSS</title>
  </head>

  <body>
    <h1>我是一個一級標題</h1>

    <p>
      這是一段文字。文字中包含一個
      <span>span 元素</span>，還有一個 <a href="https://example.com">連結</a>。
    </p>

    <p>這是第二段。它包含一個<em>強調</em>元素。</p>

    <ul>
      <li>項目 <span>一</span></li>
      <li>項目二</li>
      <li>項目 <em>三</em></li>
    </ul>
  </body>
</html>
```

它的呈現結果如下：

{{EmbedLiveSample("unstyled", "", "240px")}}

> [!NOTE]
> 如果你在無法輕鬆建立檔案的裝置或環境中閱讀本文，不必擔心——點擊上方即時範例中的「Play」按鈕，即可在 MDN Playground 中開啟它。在那裡，你可以按照下文的說明編輯 CSS 與 HTML 程式碼，並即時查看組合後的結果。

## 為文件加入 CSS

我們需要做的第一件事，是讓 HTML 文件知道我們有一些想要套用的 CSS 規則。將 CSS 套用到 HTML 文件通常有三種方式——外部樣式表、內部樣式表與行內樣式。下面逐一介紹。

如果你使用 MDN Playground 學習本文，就無法像在本機電腦上撰寫程式碼那樣按照本節的詳細步驟操作，因為 MDN Playground 會在背景隱式地將 CSS 加入 HTML 中。不過，你仍應閱讀本節內容以了解相關知識。

### 外部樣式表

外部樣式表將 CSS 放在一個副檔名為 `.css` 的獨立檔案中。這是將 CSS 套用到文件最常見也最實用的方式。你可以將同一個 CSS 檔案連結到多個網頁，用同一份樣式表為它們設定樣式。

在 HTML 文件所在的資料夾中建立一個檔案，並將它儲存為 `styles.css`。

若要將 `styles.css` 連結到 `index.html`，請在 HTML 文件的 {{htmlelement("head")}} 中的某個位置加入以下這行：

```html
<link rel="stylesheet" href="styles.css" />
```

這個 {{htmlelement("link")}} 元素透過 `rel` 屬性告訴瀏覽器我們有一個樣式表，並透過 `href` 屬性的值指定該樣式表的位置。你可以向 `styles.css` 加入一條規則來測試 CSS 是否生效。使用程式碼編輯器，將以下內容加入你的 CSS 檔案中：

```css
h1 {
  color: red;
}
```

儲存 HTML 與 CSS 檔案，然後在瀏覽器中重新整理頁面。文件頂端的一級標題現在應該會變成紅色。如果確實如此，恭喜你——你已經成功地將一些 CSS 套用到 HTML 文件中了。如果沒有，請仔細檢查是否所有內容都輸入正確。

#### 將樣式表放在不同位置

在上面的範例中，CSS 檔案與 HTML 文件位於同一個資料夾，但你也可以將它放在其他位置並調整路徑（方式與 [HTML 圖片](/zh-TW/docs/Learn_web_development/Core/Structuring_content/HTML_images)相同）。下面是三個範例：

```html
<!-- 位於目前目錄下名為 styles 的子目錄中 -->
<link rel="stylesheet" href="styles/style.css" />

<!-- 位於目前目錄下 styles 子目錄中的 general 子目錄中 -->
<link rel="stylesheet" href="styles/general/style.css" />

<!-- 返回上一層目錄，然後進入名為 styles 的子目錄 -->
<link rel="stylesheet" href="../styles/style.css" />
```

### 內部樣式表

內部樣式表包含在 {{htmlelement("style")}} 元素中，而這些元素位於 HTML 的 {{htmlelement("head")}} 內。現在我們來建立一個。

在你的 HTML 文件中，將以下程式碼片段加入 `<head>` 與 `</head>` 標籤之間的某個位置：

```html
<style>
  p {
    color: purple;
  }
</style>
```

儲存並重新整理，你應該會看到所有段落都變成紫色。

在某些情況下，內部樣式表可能很有用。例如，你可能正在使用某個內容管理系統，而該系統不允許你修改外部 CSS 檔案。

不過，對於包含多個頁面的網站來說，內部樣式表的效率不如外部樣式表。若要使用內部樣式表為多個頁面套用統一的 CSS 樣式，你必須在每個網頁中重複這段內部樣式表。這種效率損失也會延續到網站維護工作中。使用內部樣式表時，即使只是一處簡單的樣式變更，也可能需要編輯多個網頁。

繼續之前，請從範例 HTML 中刪除 `<style>` 元素及其內容。

### 行內樣式

行內樣式是包含在 `style` 屬性中、只影響單一 HTML 元素的 CSS 宣告。現在我們來嘗試實作一個。

在 HTML 中為 {{htmlelement("span")}} 元素加入一個 `style` 屬性，使其如下所示：

```html
<span style="color: purple; font-weight: bold">span 元素</span>
```

儲存並重新整理，你應該會看到只有 `<span>` 內的文字變成紫色並以粗體顯示。嘗試在 `style` 屬性中加入更多宣告（以分號分隔），或者為其他元素加入更多 `style` 屬性。

實驗完成後，請刪除所有 `style` 屬性。

**如果可能，請避免以這種方式使用 CSS。** 這是一種不好的做法。首先，它的維護效率最低。一處樣式變更可能需要在同一個網頁中進行多次編輯。其次，行內 CSS 也會將（CSS）呈現程式碼與 HTML 和內容混在一起，使所有內容都更難閱讀與理解。將程式碼與內容分離，可以讓所有參與網站工作的人更容易維護。

如果你的工作環境限制非常嚴格，可能不得不使用行內樣式。例如，你的內容管理系統可能只允許你編輯 HTML 主體。在 HTML 電子郵件中，為了與盡可能多的電子郵件用戶端相容，你也可能會看到大量行內樣式。在使用 JavaScript 動態套用樣式時，設定行內樣式也相當常見。

## 使用常見選擇器

本節將簡要介紹你會遇到的一些常見選擇器類型。

### 選擇 HTML 元素

透過將標題設為紅色，我們已經示範了可以選取並為 HTML 元素設定樣式。我們透過**元素選擇器**（也稱為**類型選擇器**）來達成這一點——這種選擇器直接符合 HTML 元素名稱。若要選取文件中的所有段落，可以使用選擇器 `p`。若要將所有段落變成綠色，可以使用：

```css
p {
  color: green;
}
```

你可以用逗號分隔多個選擇器，藉此同時選取多組元素。如果你希望所有段落與所有清單項目都變成綠色，規則如下所示：

```css
p,
li {
  color: green;
}
```

在下面的範例中（點擊「Play」）或在你本機的副本中試試看：

```html hidden live-sample___started-types
<h1>我是一個一級標題</h1>

<p>
  這是一段文字。文字中包含一個 <span>span 元素</span>，還有一個
  <a href="http://example.com">連結</a>。
</p>

<p>這是第二段。它包含一個<em>強調</em>元素。</p>

<ul>
  <li>項目一</li>
  <li>項目二</li>
  <li>項目 <em>三</em></li>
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

下面的互動式課程會講解基本的 CSS 概念，並提供一些練習。

<mdn-scrim-inline url="https://scrimba.com/frontend-path-c0j/~015" scrimtitle="Write your first lines of CSS!"></mdn-scrim-inline>

### 加入類別

到目前為止，我們都是根據 HTML 元素名稱來設定樣式。只要你希望文件中該類型的所有元素都呈現相同外觀，這種方式就行得通。如果只想選取一部分元素而不改變其他元素，可以為 HTML 元素加入 `class`，然後在 CSS 中選取該類別。

1. 在 HTML 文件中，為第二個清單項目加入一個 [class 屬性](/zh-TW/docs/Web/HTML/Reference/Global_attributes/class)。你的清單現在如下所示：

   ```html
   <ul>
     <li>項目一</li>
     <li class="special">項目二</li>
     <li>項目 <em>三</em></li>
   </ul>
   ```

2. 在 CSS 中，你可以透過建立以句點開頭的選擇器來選取 `special` 類別。將以下內容加入你的 CSS 檔案中：

   ```css
   .special {
     color: orange;
     font-weight: bold;
   }
   ```

3. 儲存並重新整理，查看結果。

現在，你可以將 `special` 類別套用到頁面上其他希望與這個清單項目具有相同外觀的元素。為段落中的 `<span>` 加入 `special` 類別，然後重新載入頁面：它現在也應該會變成橘色並以粗體顯示。

### 根據元素在文件中的位置設定樣式

有時，你會希望某些內容根據其在文件中的位置呈現不同外觀。有很多選擇器可以幫助你達成這一點，但現在我們只看其中幾個。在我們的文件中有兩個 `<em>` 元素——一個位於段落中，另一個位於清單項目中。若只選取巢狀在 `<li>` 元素中的 `<em>`，可以使用一種稱為**後代組合器**的選擇器，它的形式是兩個選擇器之間以一個空格分隔。

將以下規則加入你的樣式表：

```css
li em {
  color: rebeccapurple;
}
```

這個選擇器會選取任何作為 `<li>` 後代的 `<em>` 元素。因此，在範例文件中，你應該會發現第三個清單項目中的 `<em>` 變成紫色，而段落中的 `<em>` 保持不變。

你可能還想嘗試：當段落緊接在 HTML 中與其同層級的標題之後時，為該段落設定樣式。為此，請在兩個選擇器之間放置一個 `+`（**相鄰兄弟組合器**）。

也嘗試將這條規則加入你的樣式表：

```css
h1 + p {
  font-size: 200%;
}
```

下面的即時範例包含上面兩條規則。嘗試加入一條規則，使段落中的 span 變成紅色。如果你做對了，第一個段落中的 span 會變成紅色，而第一個清單項目中的 span 不會變色。

```html hidden live-sample___started-combinators
<h1>我是一個一級標題</h1>

<p>
  這是一段文字。文字中包含一個 <span>span 元素</span>，還有一個
  <a href="http://example.com">連結</a>。
</p>

<p>這是第二段。它包含一個<em>強調</em>元素。</p>

<ul>
  <li>項目 <span>一</span></li>
  <li>項目二</li>
  <li>項目 <em>三</em></li>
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
> 如你所見，CSS 為我們提供了多種選取元素的方法，而目前我們只是觸及了表面！我們將在課程後面詳細介紹所有這些選擇器以及更多內容。

### 根據狀態設定樣式

本教學要介紹的最後一種樣式設定方式，是根據元素的狀態來設定樣式。一個簡單的例子是為連結設定樣式。當我們為連結設定樣式時，需要選取 [`<a>`](/zh-TW/docs/Web/HTML/Reference/Elements/a)（錨點）元素。根據連結是未造訪、已造訪、處於懸停狀態、透過鍵盤取得焦點，還是正在被點擊（啟動），它具有不同的狀態。你可以使用 CSS 選取這些不同的狀態——下面的 CSS 會將未造訪的連結設為粉紅色，將已造訪的連結設為綠色。

```css
a:link {
  color: pink;
}

a:visited {
  color: green;
}
```

你可以改變使用者懸停在連結上時的外觀，例如移除底線，這可以透過下一條規則達成：

```css
a:hover {
  text-decoration: none;
}
```

在下面的範例中，你可以為連結的各種狀態嘗試不同的值。我們已經將上面的規則加入其中，現在意識到粉紅色太淺、難以閱讀——為什麼不換一個更好的顏色？你能讓連結變成粗體嗎？

```html hidden live-sample___started-states
<h1>我是一個一級標題</h1>

<p>
  這是一段文字。文字中包含一個 <span>span 元素</span>，還有一個
  <a href="http://example.com">連結</a>。
</p>

<p>這是第二段。它包含一個<em>強調</em>元素。</p>

<ul>
  <li>項目一</li>
  <li>項目二</li>
  <li>項目 <em>三</em></li>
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

我們移除了連結懸停時的底線。你也可以移除連結在所有狀態下的底線。但請記住，在真實網站中，你需要確保訪客知道連結是連結。保留底線可以成為一個重要線索，讓人們意識到段落中的某些文字是可以點擊的——這是他們習慣的行為。與 CSS 中的所有內容一樣，你的變更可能會降低文件的無障礙性——我們會在適當的地方指出潛在的陷阱。

> [!NOTE]
> 在這些課程以及整個 MDN 中，你會經常看到對[無障礙](/zh-TW/docs/Learn_web_development/Core/Accessibility)的提及。當我們談論無障礙時，指的是我們的網頁需要讓每個人都能理解與使用，無論他們使用的是配備滑鼠或觸控板的電腦、配備觸控螢幕的手機，還是只靠鍵盤導覽，或透過會朗讀文件內容的螢幕閱讀器。

### 組合使用選擇器與組合器

值得注意的是，你可以將多個選擇器與組合器搭配使用。例如：

```css
/* 選取 <article> 內 <p> 內的任意 <span> */
article p span {
}

/* 選取緊接在 <ul> 之後的任意 <p>，而該 <ul> 緊接在 <h1> 之後 */
h1 + ul + p {
}
```

你也可以組合多種類型。嘗試將以下內容加入你的程式碼中：

```css
h1 + p .special {
  color: yellow;
  background-color: black;
  padding: 5px;
}
```

這將為任何帶有 `special` 類別且位於 `<p>` 內的元素設定樣式，而該 `<p>` 緊接在 `<h1>` 之後。呼！它應該會選取你程式碼中的 `<span class="special">span 元素</span>` 元素。

如果現在覺得很複雜，別擔心——隨著你撰寫更多 CSS，你很快就會掌握它。

## 其他 CSS 語法特性

現在我們已經體驗了一些 CSS 特性，接下來將大致介紹你在課程中會遇到的其他一些 CSS 語法特性。如果你想了解其中任何一項的更多細節，可以嘗試在頁面頂端的搜尋框中輸入該特性名稱，或瀏覽 MDN 的 [CSS 參考](/zh-TW/docs/Web/CSS/Reference)。

若要實驗每種情況下的程式碼片段，你可以將提供的 HTML 與 CSS 加入本機範例或你之前使用的 MDN Playground 實例中。

### 函式

大多數值都是相對簡單的關鍵字或數值，但有些值採用函式的形式。

#### calc() 函式

例如 `calc()` 函式，它可以在 CSS 中執行簡單的數學運算：

```html live-sample___the_calc_function
<div class="outer"><div class="box">內部盒子是 90% - 30px。</div></div>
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

呈現結果如下：

{{EmbedLiveSample("the_calc_function", "100%", 200)}}

函式由函式名稱與括住函式值的圓括號組成。在上面的 `calc()` 範例中，這些值將盒子的寬度定義為包含區塊寬度的 90% 減去 30 像素。

#### 變換函式

另一個例子是 {{cssxref("transform")}} 屬性的各種值，例如 `rotate()`。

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

上述程式碼的輸出如下所示：

{{EmbedLiveSample("transform_functions", "100%", 200)}}

查閱下列屬性的各種值。嘗試使用以下函式撰寫 CSS 規則，為不同的 HTML 元素套用樣式：

- {{cssxref("transform")}}
- {{cssxref("background-image")}}，特別是漸層值
- {{cssxref("color")}}，特別是 rgb 與 hsl 值

### @ 規則

CSS [@ 規則](/zh-TW/docs/Web/CSS/Guides/Syntax/At-rules)（讀作「at-rules」）提供 CSS 應如何運作的指示。你可能會遇到的一個常見 @ 規則是 `@media`，它用於建立[媒體查詢](/zh-TW/docs/Web/CSS/Guides/Media_queries)。媒體查詢使用條件邏輯來套用 CSS 樣式。

在下面的範例中，樣式表為 `<body>` 元素定義了預設的粉紅色背景。然而，後面的媒體查詢會在瀏覽器視區寬度大於 `30em` 時，將 `<body>` 元素的背景設為藍色。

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

### 簡寫屬性

有些屬性（例如 {{cssxref("font")}}、{{cssxref("background")}}、{{cssxref("padding")}}、{{cssxref("border")}} 與 {{cssxref("margin")}}）被稱為**簡寫屬性**。這是因為簡寫屬性可以在單行中設定多個值。

例如，下面這一行程式碼：

```css
/* 在像 padding 與 margin 這樣的四值簡寫中，值按上、右、下、左的順序套用
   （從頂端開始順時針）。還有其他簡寫類型，例如兩值簡寫，它會先設定
   上/下的 padding/margin，再設定左/右 */
padding: 10px 15px 15px 5px;
```

等價於下面四行程式碼：

```css
padding-top: 10px;
padding-right: 15px;
padding-bottom: 15px;
padding-left: 5px;
```

這一行：

```css
background: red url("bg-graphic.png") 10px 10px repeat-x fixed;
```

等價於下面五行：

```css
background-color: red;
background-image: url("bg-graphic.png");
background-position: 10px 10px;
background-repeat: repeat-x;
background-attachment: fixed;
```

在課程後面，你會遇到許多其他簡寫屬性的範例。現在，請嘗試在自己的程式碼中使用上述宣告（或你了解的其他宣告），以便更熟悉它們的運作方式。

### CSS 註解

與任何程式設計工作一樣，在 CSS 中撰寫註解是最佳實務。這有助於你日後回來修正或改進時，仍能記住程式碼的運作方式，也能幫助其他人理解程式碼。

CSS 註解以 `/*` 開頭，以 `*/` 結尾。在下面的範例中，註解標記了不同程式碼段的開始。這有助於在程式碼庫變大時進行導覽。有了這種註解，在程式碼編輯器中搜尋註解就成了有效率地尋找某段程式碼的方法。

```css
/* 處理基本元素樣式 */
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
  /* 在更大的螢幕或視窗上增大全域字型大小
     以獲得更好的可讀性 */
  body {
    font-size: 130%;
  }
}

h1 {
  font-size: 1.5em;
}

/* 處理 DOM 中巢狀的特定元素 */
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

「註解掉」程式碼對於暫時停用某些程式碼段進行測試也很有用。在下面的範例中，`.special` 的規則透過「註解掉」程式碼而被停用。

```css
/* .special {
  color: red;
} */

p {
  color: blue;
}
```

嘗試為你的 CSS 加入註解。

### CSS 中的空白

空白指的是實際的空格、定位字元與換行字元。就像瀏覽器會忽略 HTML 中的多餘空白一樣，瀏覽器也會忽略 CSS 中的多餘空白。空白的好處是讓你更容易閱讀程式碼。

在下面的範例中，每條宣告（以及規則的開頭/結尾）都單獨佔一行。這可以說是一種撰寫 CSS 的好方法，它使 CSS 更容易維護與理解。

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

下一個範例以更精簡的格式展示相同的 CSS，並刪除了所有多餘空白。儘管兩個範例的效果相同，但下面的範例更難以閱讀。

```css-nolint
body{font:1em/150% "Helvetica","Arial",sans-serif;padding:1em;margin:0 auto;max-width:33em;}
@media(width>=70em){body{font-size:130%;}}
h1{font-size:1.5em;}
```

請記住，某些空白的變更可能會導致錯誤。屬性名稱從不包含空白，而需要在多個值之間保留空白的屬性值如果刪除了這些空白，就會變得無效。例如，以下宣告是有效的 CSS：

```css
margin: 0 auto;
padding-left: 10px;
```

但以下宣告無效：

```css example-bad
margin: 0auto;
padding- left: 10px;
```

你看出間距錯誤了嗎？首先，`0auto` 不會被辨識為 `margin` 屬性的有效值。`0auto` 本應是兩個獨立的值：`0` 與 `auto`。其次，瀏覽器不會將 `padding-` 辨識為有效屬性。正確的屬性名稱（`padding-left`）中不含空格。

你應始終確保以至少一個空格分隔不同的值。屬性名稱與各個屬性值都應各自保持為一個不含空白的連續字串。

若要了解間距如何破壞 CSS，請嘗試調整測試 CSS 中的間距。

## 小結

在本文中，我們介紹了一些使用 CSS 為文件設定樣式的方法。我們將在剩下的課程中繼續拓展這些知識。不過，你現在已經掌握了足夠的知識，可以為文字設定樣式，並根據文件中選取元素的不同方式套用 CSS。

接下來，我們將給你一個挑戰，以測試你新學到的知識。

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/What_is_CSS", "Learn_web_development/Core/Styling_basics/Styling_a_bio_page", "Learn_web_development/Core/Styling_basics")}}
