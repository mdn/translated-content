---
title: Основы WAI-ARIA
short-title: WAI-ARIA
slug: Learn_web_development/Core/Accessibility/WAI-ARIA_basics
l10n:
  sourceCommit: 306f0d17c10c4bfa8179b81fe676102ea0b0b6fa
---

{{PreviousMenuNext("Learn_web_development/Core/Accessibility/Test_your_skills/CSS_and_JavaScript","Learn_web_development/Core/Accessibility/Test_your_skills/WAI-ARIA", "Learn_web_development/Core/Accessibility")}}

В продолжение предыдущей статьи стоит отметить, что создание сложных элементов пользовательского интерфейса с несемантичным HTML и динамически обновляемым с помощью JavaScript содержимым бывает непростой задачей. WAI-ARIA — это технология, которая помогает решать такие проблемы, добавляя дополнительную семантику, распознаваемую браузерами и вспомогательными технологиями, чтобы сообщать пользователям о происходящем на странице. В этой статье показано, как использовать WAI-ARIA на базовом уровне для повышения доступности.

<table>
  <tbody>
    <tr>
      <th scope="row">Необходимые знания:</th>
      <td>Знакомство с <a href="/ru/docs/Learn_web_development/Core/Structuring_content">HTML</a>, <a href="/ru/docs/Learn_web_development/Core/Styling_basics">CSS</a> и лучшими практиками обеспечения доступности, рассмотренными в предыдущих уроках модуля.</td>
    </tr>
    <tr>
      <th scope="row">Результаты обучения:</th>
      <td>
        <ul>
          <li>Назначение WAI-ARIA — добавление семантики в несемантичный HTML, чтобы пользователи вспомогательных технологий могли ориентироваться в интерфейсе.</li>
          <li>Базовый синтаксис — роли, свойства и состояния.</li>
          <li>Ориентиры (landmarks) и указатели разделов страницы.</li>
          <li>Улучшение доступности с клавиатуры.</li>
          <li>Оповещение о динамических обновлениях содержимого с помощью активных областей (live regions).</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Что такое WAI-ARIA?

Начнём с того, что такое WAI-ARIA и какие задачи эта технология позволяет решать.

### Новый круг проблем

По мере того как веб-приложения становились всё более сложными и динамичными, появился целый ряд новых возможностей и проблем в области доступности.

Например, в HTML появился набор семантических элементов для обозначения типовых частей страницы ({{htmlelement("nav")}}, {{htmlelement("footer")}} и т. д.). До их появления разработчики использовали элементы {{htmlelement("div")}} с идентификаторами или классами, например `<div class="nav">`, однако это создавало проблемы: не существовало простого программного способа найти нужный раздел страницы, например основную навигацию.

Первоначальным решением стало добавление одной или нескольких скрытых ссылок в самом начале страницы для перехода к навигации (или другому разделу), например:

```html
<a href="#hidden" class="hidden">Skip to navigation</a>
```

Однако такой подход остаётся недостаточно точным и работает только тогда, когда программа чтения с экрана читает страницу с самого начала.

Другой пример: в приложениях стали появляться сложные элементы управления — календари для выбора даты, ползунки для выбора значений и т. д. В HTML предусмотрены специальные типы полей ввода для таких элементов:

```html
<input type="date" /> <input type="range" />
```

Изначально эти элементы плохо поддерживались, а стилизовать их было (и в меньшей степени остаётся до сих пор) довольно трудно, поэтому дизайнеры и разработчики часто выбирали собственные решения. Вместо встроенных возможностей некоторые разработчики используют JavaScript-библиотеки, которые создают такие элементы управления в виде набора вложенных элементов {{htmlelement("div")}}, оформленных с помощью CSS и управляемых через JavaScript.

Проблема заключается в том, что визуально такие элементы работают, но программы чтения с экрана вообще не понимают, что это за элементы, и пользователи слышат лишь набор разрозненных блоков без какой-либо семантики, объясняющей их назначение.

### Появление WAI-ARIA

[WAI-ARIA](https://w3c.github.io/aria/) (англ.) (Web Accessibility Initiative — Accessible Rich Internet Applications) — это спецификация W3C, определяющая набор дополнительных HTML-атрибутов, которые можно применять к элементам для добавления недостающей семантики и повышения доступности. В спецификации определены три основные сущности:

- [Роли](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.)
  - : Определяют, чем является элемент и что он делает. Многие из них — так называемые роли-ориентиры (landmark roles), которые во многом дублируют семантическое значение структурных HTML-элементов, например `role="navigation"` ({{htmlelement("nav")}}), `role="banner"` ({{htmlelement("header")}} документа), `role="complementary"` ({{htmlelement("aside")}}) или `role="search"` ({{htmlelement("search")}}). Другие роли описывают структуры интерфейса, для которых в HTML нет соответствующих элементов, например `role="tablist"` и `role="tabpanel"`, часто встречающиеся в пользовательских интерфейсах.
- Свойства (properties)
  - : Определяют свойства элементов, придавая им дополнительный смысл или семантику. Например, `aria-required="true"` указывает, что поле формы обязательно для заполнения, а `aria-labelledby="label"` позволяет задать элементу идентификатор и сослаться на него как на подпись для любого другого элемента на странице — в том числе сразу для нескольких элементов, что невозможно с помощью `<label for="input">`. Например, с помощью `aria-labelledby` можно указать, что описание в элементе {{htmlelement("div")}} служит подписью для нескольких ячеек таблицы, или использовать его вместо текста `alt` у изображения — сослаться на уже имеющийся на странице текст, не дублируя его в атрибуте `alt`. Пример такого подхода приведён в разделе [Альтернативный текст](/ru/docs/Learn_web_development/Core/Accessibility/HTML#альтернативный_текст).
- Состояния (states)
  - : Особые свойства, описывающие текущее состояние элемента, например `aria-disabled="true"`, сообщающее программе чтения с экрана, что поле формы в данный момент отключено. Состояния отличаются от свойств тем, что свойства обычно не меняются в течение жизненного цикла приложения, тогда как состояния могут динамически изменяться — как правило, программно с помощью JavaScript.

Важная особенность атрибутов WAI-ARIA состоит в том, что они никак не влияют на веб-страницу, кроме данных, передаваемых через API доступности браузера (откуда программы чтения с экрана получают информацию). WAI-ARIA не меняет структуру страницы, DOM и т. п., хотя эти атрибуты можно удобно использовать в качестве селекторов в CSS.

> [!NOTE]
> Полезный список всех ролей ARIA и способов их применения со ссылками на подробные описания можно найти в спецификации WAI-ARIA — см. [Definition of Roles](https://w3c.github.io/aria/#role_definitions) (англ.) — а также на MDN в разделе [Роли ARIA](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.).
>
> В спецификации также есть список всех свойств и состояний со ссылками на подробные сведения — см. [Definitions of States and Properties (all `aria-*` attributes)](https://w3c.github.io/aria/#state_prop_def) (англ.).

## Где поддерживается WAI-ARIA?

На этот вопрос непросто дать однозначный ответ. Трудно найти исчерпывающий источник, в котором точно указано, какие возможности WAI-ARIA и где поддерживаются, по двум причинам:

1. В спецификации WAI-ARIA очень много возможностей.
2. Необходимо учитывать множество комбинаций операционных систем, браузеров и программ чтения с экрана.

Последний пункт особенно важен: чтобы вообще пользоваться программой чтения с экрана, в операционной системе должны быть браузеры с необходимыми API доступности, передающими программе чтения нужную информацию. В большинстве популярных ОС есть один-два браузера, с которыми хорошо работают программы чтения с экрана.

Далее нужно учитывать не только то, поддерживают ли сами браузеры возможности ARIA и передают ли их через API доступности, но и то, распознают ли эту информацию программы чтения с экрана и представляют ли её пользователям понятным образом.

1. Поддержка со стороны браузеров практически повсеместна.
2. Поддержка возможностей ARIA программами чтения с экрана пока не достигла такого же уровня, но наиболее популярные из них уже близки к этому. Представление об уровне поддержки можно получить из статьи Powermapper [WAI-ARIA Screen reader compatibility](https://www.powermapper.com/tests/screen-readers/aria/) (англ.).

В этой статье не ставится цель рассмотреть каждую возможность WAI-ARIA и все тонкости её поддержки. Вместо этого разбираются наиболее важные возможности WAI-ARIA, которые необходимо знать; если детали поддержки отдельно не оговариваются, можно считать, что возможность поддерживается хорошо. Все исключения будут прямо указаны.

> [!NOTE]
> Некоторые JavaScript-библиотеки поддерживают WAI-ARIA: при генерации элементов интерфейса вроде сложных полей форм они автоматически добавляют атрибуты ARIA для улучшения доступности. Выбирая стороннюю JavaScript-библиотеку для быстрой разработки интерфейсов, обязательно учитывайте доступность её виджетов как важный критерий. Хорошие примеры — jQuery UI (см. [About jQuery UI: Deep accessibility support](https://jqueryui.com/about/#deep-accessibility-support) (англ.)), [ExtJS](https://www.sencha.com/products/extjs/) (англ.) и [Dojo/Dijit](https://dojotoolkit.org/reference-guide/1.10/dijit/a11y/statement.html) (англ.).

## Когда следует использовать WAI-ARIA?

Выше уже упоминались некоторые проблемы, ради которых создавался стандарт WAI-ARIA; по сути, существует четыре основные области применения WAI-ARIA:

- Ориентиры и указатели разделов
  - : Значения атрибута [`role`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.) в ARIA могут выступать ориентирами, которые либо дублируют семантику HTML-элементов (например, {{htmlelement("nav")}}), либо выходят за рамки HTML-семантики, обозначая различные функциональные области — например, `search`, `tablist`, `tab`, `listbox` и т. д.
- Динамические обновления содержимого
  - : Программы чтения с экрана обычно с трудом отслеживают постоянно меняющееся содержимое; с помощью ARIA можно применить атрибут `aria-live`, чтобы сообщать пользователям программ чтения с экрана о динамическом обновлении области страницы — например, когда JavaScript [загружает новые данные с сервера и обновляет DOM](/ru/docs/Learn_web_development/Core/Scripting/Network_requests).
- Улучшение доступности с клавиатуры
  - : У встроенных HTML-элементов доступность с клавиатуры работает изначально; когда же для имитации подобного взаимодействия используются другие элементы вместе с JavaScript, страдают как навигация с клавиатуры, так и озвучивание программами чтения с экрана. Если этого невозможно избежать, WAI-ARIA позволяет сделать другие элементы доступными для фокуса (с помощью `tabindex`).
- Доступность несемантических элементов управления
  - : Когда сложный элемент интерфейса создаётся из набора вложенных `<div>` с CSS и JavaScript либо когда встроенный элемент сильно перерабатывается через JavaScript, доступность может пострадать — пользователям программ чтения с экрана будет трудно понять назначение такого элемента без семантики и подсказок. В подобных случаях ARIA помогает восполнить недостающее с помощью ролей вроде `button`, `listbox` или `tablist` и свойств вроде `aria-required` или `aria-posinset`, поясняющих функциональность.

В следующих разделах эти четыре направления рассмотрены подробнее и с примерами. Прежде чем продолжить, стоит настроить среду для тестирования в программе чтения с экрана, чтобы проверять примеры по ходу изучения. Подробнее см. в разделе [Тестирование с помощью программ чтения с экрана](/en-US/docs/Learn_web_development/Core/Accessibility/Tooling#screen_readers) (англ.).

> [!CALLOUT]
>
> **Используйте WAI-ARIA только тогда, когда это действительно необходимо!**
>
> Применение подходящих HTML-элементов неявно задаёт нужные роли, поэтому _всегда_ следует в первую очередь использовать [встроенные возможности HTML](/ru/docs/Learn_web_development/Core/Accessibility/HTML), чтобы обеспечить семантику, необходимую программам чтения с экрана. Иногда это невозможно — например, из-за ограниченного контроля над кодом или при создании сложного виджета, для которого нет готового HTML-элемента. В таких ситуациях WAI-ARIA становится ценным инструментом повышения доступности.
>
> Но повторим ещё раз: применяйте его только при необходимости!
>
> Кроме того, старайтесь тестировать сайт с участием _реальных_ пользователей — людей без ограничений, пользователей программ чтения с экрана, пользователей клавиатурной навигации и т. д. Они дадут куда более ценную обратную связь о том, насколько хорошо всё работает.

## Ориентиры

WAI-ARIA добавляет в браузеры [атрибут `role`](https://w3c.github.io/aria/#role_definitions) (англ.), позволяющий придавать элементам сайта дополнительное семантическое значение там, где это нужно. Первая важная область его применения — предоставление программам чтения с экрана информации, помогающей пользователям быстро находить типовые разделы страницы. Рассмотрим пример со следующей структурой:

```html live-sample___aria-website-no-roles
<header>
  <h1>Header</h1>

  <!-- Even is it's not mandatory, it's common practice to put the main navigation menu within the main header -->

  <nav>
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">Team</a></li>
      <li><a href="#">Projects</a></li>
      <li><a href="#">Contact</a></li>
    </ul>

    <!-- A search box is another common non-linear way to navigate through a website. -->

    <div class="search-controls">
      <input type="search" name="q" placeholder="Search query" />
      <input type="button" value="Go!" />
    </div>
  </nav>
</header>

<!-- Here is our page's main content -->
<main>
  <!-- It contains an article -->
  <article>
    <h2>Article heading</h2>

    <p>
      Lorem ipsum dolor sit amet, consectetur adipisicing elit. Donec a diam
      lectus. Set sit amet ipsum mauris. Maecenas congue ligula as quam viverra
      nec consectetur ant hendrerit. Donec et mollis dolor. Praesent et diam
      eget libero egestas mattis sit amet vitae augue. Nam tincidunt congue
      enim, ut porta lorem lacinia consectetur.
    </p>

    <h3>subsection</h3>

    <p>
      Donec ut librero sed accu vehicula ultricies a non tortor. Lorem ipsum
      dolor sit amet, consectetur adipisicing elit. Aenean ut gravida lorem. Ut
      turpis felis, pulvinar a semper sed, adipiscing id dolor.
    </p>
  </article>

  <!-- the aside content can also be nested within the main content -->
  <aside>
    <h2>Related</h2>

    <ul>
      <li><a href="#">Oh I do like to be beside the seaside</a></li>
      <li><a href="#">Oh I do like to be beside the sea</a></li>
      <li><a href="#">Although in the North of England</a></li>
      <li><a href="#">It never stops raining</a></li>
      <li><a href="#">Oh well...</a></li>
    </ul>
  </aside>
</main>

<!-- And here is our main footer that is used across all the pages of our website -->

<footer>
  <p>©Copyright 2050 by nobody. All rights reversed.</p>
</footer>
```

```css hidden live-sample___aria-website-no-roles
/* || General setup */

html,
body {
  margin: 0;
  padding: 0;
}

html {
  font-size: 10px;
  background-color: darkgrey;
}

body {
  width: max(70vw, 90%);
  margin: 0 auto;
  padding: 0 10px;
  display: flex;
  flex-direction: column;
}

/* || typography */

h1,
h2,
h3 {
  font-family: "Sonsie One", cursive;
  color: #2a2a2a;
}

p,
input,
li {
  font-family: "Open Sans Condensed", sans-serif;
  color: #2a2a2a;
}

h1 {
  font-size: 4rem;
  text-align: center;
  color: white;
  text-shadow: 2px 2px 10px black;
}

h2 {
  font-size: 3rem;
  text-align: center;
}

h3 {
  font-size: 2.2rem;
}

p,
li {
  font-size: 1.6rem;
  line-height: 1.5;
}

/* || header layout */

header {
  margin-bottom: 10px;
}

nav,
article,
aside,
footer {
  background-color: white;
  padding: 1%;
}

nav {
  background-color: #ff80ff;
  display: flex;
  gap: 2vw;
  @media (width <= 650px) {
    flex-direction: column;
  }
}

nav ul {
  padding: 0;
  list-style-type: none;
  flex: 2;
  display: flex;
  gap: 2vw;
}

nav li {
  display: inline;
  text-align: center;
}

nav a {
  display: inline-block;
  font-size: 2rem;
  text-transform: uppercase;
  text-decoration: none;
  color: black;
}

nav .search-controls,
nav search {
  flex: 1;
  display: flex;
  align-items: center;
  height: 100%;
}

input {
  font-size: 1.6rem;
  height: 32px;
}

input[type="search"] {
  flex: 3;
}

input[type="button"] {
  flex: 1;
  margin-left: 1rem;
  background: #333333;
  border: 0;
  color: white;
}

/* || main layout */

main {
  display: flex;
  gap: 2vw;
  @media (width <= 650px) {
    flex-direction: column;
  }
}

article {
  flex: 4;
}

aside {
  flex: 1;
  background-color: #ff80ff;
}

aside li {
  padding-bottom: 10px;
}

footer {
  margin-top: 10px;
}
```

{{EmbedLiveSample("aria-website-no-roles", "100", "850")}}

Если протестировать этот пример с программой чтения с экрана в современном браузере, вы уже получите довольно полезную информацию. Например, VoiceOver озвучит следующее:

- На элементе `<header>` — «баннер, 2 объекта» (внутри находятся заголовок и `<nav>`).
- На элементе `<nav>` — «навигация, 2 объекта» (содержит список и элементы поиска).
- На элементе `<main>` — «основное содержимое, 2 объекта» (содержит статью и боковую панель).
- На элементе `<aside>` — «дополнительное содержимое, 2 объекта» (содержит заголовок и список).
- На поле поиска — «Search query, вставка в начале текста».
- На элементе `<footer>` — «нижний колонтитул, 1 объект».

Если открыть меню ориентиров VoiceOver (клавиша VoiceOver + U, а затем стрелки для переключения между списками меню), можно увидеть, что большинство элементов аккуратно перечислены для быстрого перехода.

![Меню быстрого доступа VoiceOver в macOS. Заголовок «Ориентиры» и список ориентиров, включающий баннер, навигацию, основное и дополнительное содержимое.](landmarks-list.png)

Однако этот пример можно улучшить. Область поиска — очень важный ориентир, который пользователи часто ищут на странице, но она не отображается в меню ориентиров и не выделяется как отдельный ориентир, помимо того что само поле объявляется как поле поиска (`<input type="search">`).

Чтобы обозначить область поиска как ориентир, можно либо обернуть её в элемент {{htmlelement("search")}}, либо задать ей ARIA-атрибут `role="search"`. Как правило, следует использовать семантику HTML везде, где это возможно, и обращаться к ARIA только тогда, когда в HTML нет эквивалента.

```html live-sample___aria-website-roles
<header>
  <h1>Header</h1>

  <!-- Even is it's not mandatory, it's common practice to put the main navigation menu within the main header -->

  <nav>
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">Our team</a></li>
      <li><a href="#">Projects</a></li>
      <li><a href="#">Contact</a></li>
    </ul>

    <!-- A search box is another common non-linear way to navigate through a website. -->

    <search>
      <input
        type="search"
        name="q"
        placeholder="Search query"
        aria-label="Search through site content" />
      <input type="button" value="Go!" />
    </search>
  </nav>
</header>

<!-- Here is our page's main content -->
<main>
  <!-- It contains an article -->
  <article>
    <h2>Article heading</h2>

    <p>
      Lorem ipsum dolor sit amet, consectetur adipisicing elit. Donec a diam
      lectus. Set sit amet ipsum mauris. Maecenas congue ligula as quam viverra
      nec consectetur ant hendrerit. Donec et mollis dolor. Praesent et diam
      eget libero egestas mattis sit amet vitae augue. Nam tincidunt congue
      enim, ut porta lorem lacinia consectetur.
    </p>

    <h3>subsection</h3>

    <p>
      Donec ut librero sed accu vehicula ultricies a non tortor. Lorem ipsum
      dolor sit amet, consectetur adipisicing elit. Aenean ut gravida lorem. Ut
      turpis felis, pulvinar a semper sed, adipiscing id dolor.
    </p>

    <p>
      Pelientesque auctor nisi id magna consequat sagittis. Curabitur dapibus,
      enim sit amet elit pharetra tincidunt feugiat nist imperdiet. Ut convallis
      libero in urna ultrices accumsan. Donec sed odio eros.
    </p>
  </article>

  <!-- the aside content can also be nested within the main content -->
  <aside>
    <h2>Related</h2>
    <ul>
      <li><a href="#">Oh I do like to be beside the seaside</a></li>
      <li><a href="#">Oh I do like to be beside the sea</a></li>
      <li><a href="#">Although in the North of England</a></li>
      <li><a href="#">It never stops raining</a></li>
      <li><a href="#">Oh well...</a></li>
    </ul>
  </aside>
</main>

<!-- And here is our main footer that is used across all the pages of our website -->

<footer>
  <p>©Copyright 2050 by nobody. All rights reversed.</p>
</footer>
```

```css hidden live-sample___aria-website-roles
/* || General setup */

html,
body {
  margin: 0;
  padding: 0;
}

html {
  font-size: 10px;
  background-color: darkgrey;
}

body {
  width: max(70vw, 90%);
  margin: 0 auto;
  padding: 0 10px;
  display: flex;
  flex-direction: column;
}

/* || typography */

h1,
h2,
h3 {
  font-family: "Sonsie One", cursive;
  color: #2a2a2a;
}

p,
input,
li {
  font-family: "Open Sans Condensed", sans-serif;
  color: #2a2a2a;
}

h1 {
  font-size: 4rem;
  text-align: center;
  color: white;
  text-shadow: 2px 2px 10px black;
}

h2 {
  font-size: 3rem;
  text-align: center;
}

h3 {
  font-size: 2.2rem;
}

p,
li {
  font-size: 1.6rem;
  line-height: 1.5;
}

/* || header layout */

header {
  margin-bottom: 10px;
}

nav,
article,
aside,
footer {
  background-color: white;
  padding: 1%;
}

nav {
  background-color: #ff80ff;
  display: flex;
  gap: 2vw;
  @media (width <= 650px) {
    flex-direction: column;
  }
}

nav ul {
  padding: 0;
  list-style-type: none;
  flex: 2;
  display: flex;
  gap: 2vw;
}

nav li {
  display: inline;
  text-align: center;
}

nav a {
  display: inline-block;
  font-size: 2rem;
  text-transform: uppercase;
  text-decoration: none;
  color: black;
}

nav .search-controls,
nav search {
  flex: 1;
  display: flex;
  align-items: center;
  height: 100%;
}

input {
  font-size: 1.6rem;
  height: 32px;
}

input[type="search"] {
  flex: 3;
}

input[type="button"] {
  flex: 1;
  margin-left: 1rem;
  background: #333333;
  border: 0;
  color: white;
}

/* || main layout */

main {
  display: flex;
  gap: 2vw;
  @media (width <= 650px) {
    flex-direction: column;
  }
}

article {
  flex: 4;
}

aside {
  flex: 1;
  background-color: #ff80ff;
}

aside li {
  padding-bottom: 10px;
}

footer {
  margin-top: 10px;
}
```

{{EmbedLiveSample("aria-website-roles", "100", "850")}}

Самое важное — здесь использован семантический HTML, который задаёт смысл и роли структуре страницы без добавления лишних атрибутов [`role`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.); структура разметки выглядит так:

```html
<header>
  <h1>…</h1>
  <nav>
    <ul>
      …
    </ul>
    <search>
      <!-- search controls -->
    </search>
  </nav>
</header>

<main>
  <article>…</article>
  <aside>…</aside>
</main>

<footer>…</footer>
```

В этом примере добавлена и ещё одна полезная деталь — элементу {{htmlelement("input")}} задан атрибут [`aria-label`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) (англ.), который обеспечивает описательную подпись для программы чтения с экрана, даже несмотря на отсутствие элемента {{htmlelement("label")}}. В подобных случаях это очень удобно: форма поиска — привычный и легко узнаваемый элемент, а видимая текстовая подпись могла бы нарушить дизайн страницы.

```html
<input
  type="search"
  name="q"
  placeholder="Search query"
  aria-label="Search through site content" />
```

Теперь при проверке этого примера в VoiceOver видны заметные улучшения:

- Область поиска выделяется как отдельный элемент — как при последовательном обходе страницы, так и в меню ориентиров.
- Текст подписи из атрибута `aria-label` озвучивается при фокусировке на поле ввода.

Если вам нужно поддерживать устаревшие браузеры вроде IE8, имеет смысл дополнительно указать роли ARIA. А если по какой-то причине сайт сверстан исключительно на `<div>`, обязательно добавьте роли ARIA, чтобы обеспечить необходимую семантику!

Подробнее об этой семантике и возможностях свойств и атрибутов ARIA рассказано ниже, особенно в разделе [Доступность несемантических элементов управления](#доступность_несемантических_элементов_управления). А пока рассмотрим, как ARIA помогает при динамическом обновлении содержимого.

## Динамические обновления содержимого

Содержимое, изначально загруженное в DOM, легко читается программой чтения с экрана — от обычного текста до альтернативного текста изображений. Поэтому традиционные статические сайты, состоящие в основном из текста, несложно сделать доступными для пользователей с нарушениями зрения.

Проблема в том, что современные веб-приложения редко ограничиваются статическим текстом: они часто обновляют отдельные части страницы, загружая новые данные с сервера (в примере ниже используется статический массив цитат) и изменяя DOM. Такие участки страницы называют **активными областями** (live regions).

Рассмотрим пример — генератор случайных цитат:

```html live-sample___aria-no-live
<section>
  <h1>Random quote generator</h1>
  <button>Start giving me quotes</button>
  <blockquote>
    <p></p>
  </blockquote>
</section>
```

```css hidden live-sample___aria-no-live live-sample___aria-live
* {
  box-sizing: border-box;
}

html {
  font-family: sans-serif;
}

html,
body {
  height: 100%;
}

h1 {
  letter-spacing: 2px;
}

p {
  line-height: 1.6;
}

section {
  height: 100%;
  padding: 10px;
  background: #666666;
  text-shadow: 1px 1px 1px black;
  color: white;
}
```

```js live-sample___aria-no-live live-sample___aria-live
let quotes = [
  {
    quote:
      "Every child is an artist. The problem is how to remain an artist once he grows up.",
    author: "Pablo Picasso",
  },
  {
    quote:
      "You can never cross the ocean until you have the courage to lose sight of the shore.",
    author: "Christopher Columbus",
  },
  {
    quote:
      "I love deadlines. I love the whooshing noise they make as they go by.",
    author: "Douglas Adams",
  },
];
```

```js live-sample___aria-no-live live-sample___aria-live
const quotePara = document.querySelector("section p");
const btn = document.querySelector("button");

btn.addEventListener("click", () => {
  function showQuote() {
    let random = Math.floor(Math.random() * quotes.length);
    quotePara.textContent = `${quotes[random].quote} -- ${quotes[random].author}`;
  }

  showQuote();
  btn.disabled = true;
  window.setInterval(showQuote, 5000);
});
```

{{EmbedLiveSample("aria-no-live", "100", "220")}}

Этот пример работает, но плохо подходит с точки зрения доступности — программы чтения с экрана не замечают обновления содержимого, поэтому их пользователи не узнают, что что-то изменилось. Здесь пример совсем простой, но представьте сложный интерфейс с множеством постоянно обновляемых данных — чат, интерфейс стратегической игры или корзину покупок с динамическим пересчётом: без механизма оповещения об изменениях пользоваться таким приложением эффективно было бы невозможно.

К счастью, WAI-ARIA предоставляет удобный механизм для таких оповещений — свойство [`aria-live`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live) (англ.). Его добавление к элементу заставляет программы чтения с экрана озвучивать обновлённое содержимое. Срочность озвучивания зависит от значения атрибута:

- `off`
  - : Значение по умолчанию. Обновления не озвучиваются.
- `polite`
  - : Обновления озвучиваются только тогда, когда пользователь не занят (после завершения текущей фразы).
- `assertive`
  - : Обновления озвучиваются пользователю как можно скорее.

Обновим открывающий тег `<blockquote>` следующим образом:

```html
<blockquote aria-live="assertive">…</blockquote>
```

Теперь программа чтения с экрана будет озвучивать содержимое по мере его обновления — попробуйте протестировать обновлённую интерактивную версию:

```html hidden live-sample___aria-live
<section>
  <h1>Random quote generator</h1>
  <button>Start giving me quotes</button>
  <blockquote aria-live="assertive">
    <p></p>
  </blockquote>
</section>
```

{{EmbedLiveSample("aria-live", "100", "220")}}

> [!NOTE]
> Стоит знать и о других свойствах ARIA, связанных с `aria-live`:
>
> - Свойство [`aria-atomic`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-atomic) (англ.) со значением `true` указывает программам чтения с экрана озвучивать всё содержимое элемента целиком как единое целое, а не только изменённую часть. Это полезно, когда обновляется содержимое раздела, но вы хотите, чтобы при каждом изменении зачитывался и его заголовок — напоминая пользователю контекст.
> - Свойство [`aria-relevant`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-relevant) (англ.) позволяет управлять тем, какие именно изменения озвучиваются при обновлении активной области — например, только добавление или удаление содержимого.

## Улучшение доступности с клавиатуры

Как уже отмечалось в других статьях модуля, одна из сильных сторон HTML в плане доступности — встроенная поддержка клавиатуры для таких элементов, как кнопки, элементы форм и ссылки. Обычно клавиша Tab позволяет перемещаться между элементами управления, Enter/Return — выбирать или активировать их, а в отдельных случаях работают и дополнительные клавиши (например, стрелки вверх и вниз для переключения вариантов в списке `<select>`).

Однако иногда приходится работать с кодом, в котором несемантические элементы используются в роли кнопок (или других элементов управления) либо фокусируемые элементы применяются не совсем по назначению. Возможно, вам достался старый неудачный код, который нужно исправить, либо вы создаёте сложный виджет, требующий нестандартного подхода.

Чтобы сделать нефокусируемые элементы доступными для фокуса, WAI-ARIA расширяет атрибут `tabindex` двумя важными значениями:

- `tabindex="0"` — позволяет элементам, которые обычно не попадают в порядок обхода по Tab, получать фокус с клавиатуры. Это наиболее полезное значение `tabindex`.
- `tabindex="-1"` — позволяет элементам, обычно не доступным по Tab, получать фокус программно (например, через JavaScript) или при переходе по якорной ссылке.

Этот приём подробно разобран с типовой реализацией в статье о доступности HTML — см. раздел [Элементы интерфейса](/ru/docs/Learn_web_development/Core/Accessibility/HTML#элементы_интерфейса).

## Доступность несемантических элементов управления

Этот раздел продолжает предыдущий: когда сложный элемент интерфейса построен из вложенных `<div>` с помощью CSS и JavaScript либо встроенный элемент управления существенно переработан через JavaScript, страдает не только доступность с клавиатуры — пользователям программ чтения с экрана становится трудно понять назначение такого элемента без семантики и подсказок. В таких ситуациях ARIA помогает восполнить недостающую семантику.

### Валидация форм и оповещения об ошибках

Прежде всего вернёмся к примеру формы из статьи о доступности CSS и JavaScript (для полного контекста см. раздел [Ненавязчивый JavaScript](/ru/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript#ненавязчивый_javascript)). В конце того раздела на блок сообщений об ошибках валидации при отправке формы были добавлены атрибуты ARIA:

```html
<div class="errors" role="alert" aria-relevant="all">
  <ul></ul>
</div>
```

- [`role="alert"`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/alert_role) (англ.) автоматически превращает элемент в активную область, благодаря чему его изменения озвучиваются; кроме того, он семантически обозначает элемент как важное контекстное предупреждение и представляет собой более доступный способ уведомления пользователя (модальные диалоги вроде вызовов [`alert()`](/ru/docs/Web/API/Window/alert) создают ряд проблем с доступностью; см. статью WebAIM [Popup Windows](https://webaim.org/techniques/javascript/other#popups) (англ.)).
- Значение `all` у атрибута [`aria-relevant`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-relevant) (англ.) предписывает программе чтения с экрана озвучивать содержимое списка ошибок при любых его изменениях — то есть как при добавлении, так и при удалении ошибок. Это удобно, поскольку пользователю важно знать, какие ошибки остались, а не только какие были добавлены или устранены.

Использование ARIA можно развить дальше, добавив дополнительные подсказки по валидации. Например, как заранее указать, что поля обязательны для заполнения, и в каком диапазоне должен находиться возраст?

1. Скопируйте файлы [`form-validation.html`](https://github.com/mdn/learning-area/blob/main/accessibility/css/form-validation.html) и [`validation.js`](https://github.com/mdn/learning-area/blob/main/accessibility/css/validation.js) в локальный каталог.
2. Откройте оба файла в текстовом редакторе и изучите, как устроен код.
3. Прежде всего добавьте перед открывающим тегом `<form>` абзац, приведённый ниже, и отметьте звёздочкой обе подписи `<label>`. Обычно именно так обязательные поля обозначаются для зрячих пользователей.

   ```html
   <p>Fields marked with an asterisk (*) are required.</p>
   ```

4. Визуально это понятно, но пользователям программ чтения с экрана разобраться сложнее. К счастью, в WAI-ARIA есть атрибут [`aria-required`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-required) (англ.), который подсказывает программам чтения с экрана, что поля формы обязательны для заполнения. Обновите элементы `<input>` следующим образом:

   ```html
   <input type="text" name="name" id="name" aria-required="true" />

   <input type="number" name="age" id="age" aria-required="true" />
   ```

5. Если сейчас сохранить пример и проверить его в программе чтения с экрана, вы услышите примерно следующее: «Enter your name star, required, edit text».
6. Полезно также подсказать и пользователям программ чтения с экрана, и зрячим пользователям, каким должно быть значение возраста. Часто для этого используют всплывающую подсказку или заполнитель (placeholder) внутри поля. В WAI-ARIA есть свойства [`aria-valuemin`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuemin) (англ.) и [`aria-valuemax`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuemax) (англ.) для задания минимального и максимального значений, а программы чтения с экрана поддерживают и встроенные HTML-атрибуты `min` и `max`. Ещё одна хорошо поддерживаемая возможность — HTML-атрибут `placeholder`, который отображает подсказку в пустом поле и озвучивается некоторыми программами чтения с экрана. Обновите числовое поле так:

   ```html
   <label for="age">Your age:</label>
   <input
     type="number"
     name="age"
     id="age"
     placeholder="Enter 1 to 150"
     required
     aria-required="true" />
   ```

Всегда добавляйте {{HTMLelement('label')}} для каждого поля ввода. Хотя отдельные программы чтения с экрана озвучивают текст `placeholder`, большинство этого не делает. Допустимыми альтернативами для задания доступного имени элемента формы служат [`aria-label`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) (англ.) и [`aria-labelledby`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) (англ.), однако элемент `<label>` с атрибутом `for` остаётся предпочтительным вариантом, так как повышает удобство для всех пользователей, включая пользователей мыши.

> [!NOTE]
> Готовый интерактивный пример можно посмотреть на странице [`form-validation-updated.html`](https://mdn.github.io/learning-area/accessibility/aria/form-validation-updated.html).

WAI-ARIA также открывает расширенные возможности для связывания подписей с полями формы сверх классического элемента {{htmlelement("label")}}. Выше уже рассматривалось свойство [`aria-label`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) (англ.), когда подпись не должна быть видна зрячим пользователям (см. раздел [Ориентиры](#ориентиры)). Среди других приёмов — [`aria-labelledby`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) (англ.), позволяющее назначить подписью элемент, не являющийся `<label>`, или связать одну подпись сразу с несколькими полями, а также [`aria-describedby`](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) (англ.), если нужно связать с полем дополнительное пояснение, которое также будет озвучиваться. Подробнее см. в статье WebAIM [Advanced Form Labeling](https://webaim.org/techniques/forms/advanced) (англ.).

Существует и множество других полезных свойств и состояний для обозначения статуса элементов формы. Например, `aria-disabled="true"` указывает, что поле формы отключено. Многие браузеры пропускают отключённые поля, из-за чего программы чтения с экрана их не озвучивают. В ряде случаев отключённый элемент всё же попадает в поле внимания, поэтому стоит указывать этот атрибут, чтобы программа чтения с экрана точно знала, что элемент отключён.

Если состояние отключения поля может меняться, полезно сообщать пользователю, когда это происходит и к чему приводит. Например, в демо [`form-validation-checkbox-disabled.html`](https://mdn.github.io/learning-area/accessibility/aria/form-validation-checkbox-disabled.html) есть флажок, при установке которого становится доступным дополнительное поле ввода. Там же настроена скрытая активная область, убранная с экрана с помощью абсолютного позиционирования:

```html
<p class="hidden-alert" aria-live="assertive"></p>
```

При установке или снятии флажка обновляется текст внутри скрытой активной области, чтобы сообщить пользователям программ чтения с экрана о результате действия, а также обновляется состояние `aria-disabled` и визуальные индикаторы:

```js
function toggleMusician(bool) {
  const instrument = formItems[formItems.length - 1];
  if (bool) {
    instrument.input.disabled = false;
    instrument.label.style.color = "black";
    instrument.input.setAttribute("aria-disabled", "false");
    hiddenAlert.textContent =
      "Instruments played field now enabled; use it to tell us what you play.";
  } else {
    instrument.input.disabled = true;
    instrument.label.style.color = "#999999";
    instrument.input.setAttribute("aria-disabled", "true");
    instrument.input.removeAttribute("aria-label");
    hiddenAlert.textContent = "Instruments played field now disabled.";
  }
}
```

### Обозначение несемантических кнопок как кнопок

В этом курсе уже не раз говорилось о встроенной доступности кнопок, ссылок и элементов форм — и о проблемах, возникающих при их имитации другими элементами (см. раздел [Элементы интерфейса](/ru/docs/Learn_web_development/Core/Accessibility/HTML#элементы_интерфейса) в статье о доступности HTML и раздел [Улучшение доступности с клавиатуры](#улучшение_доступности_с_клавиатуры) выше). В большинстве случаев вернуть доступность с клавиатуры несложно с помощью `tabindex` и небольшого фрагмента JavaScript.

Но как быть с программами чтения с экрана? Они по-прежнему не будут распознавать такие элементы как кнопки. Если проверить пример [`fake-div-buttons.html`](https://mdn.github.io/learning-area/tools-testing/cross-browser-testing/accessibility/fake-div-buttons.html) в программе чтения с экрана, псевдокнопки будут объявляться фразами вроде «Click me!, group», что очевидно сбивает с толку.

Исправить это можно с помощью роли WAI-ARIA. Создайте локальную копию файла [`fake-div-buttons.html`](https://github.com/mdn/learning-area/blob/main/tools-testing/cross-browser-testing/accessibility/fake-div-buttons.html) и добавьте атрибут [`role="button"`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/button_role) (англ.) к каждому `<div>`, выполняющему роль кнопки, например:

```html
<div data-message="This is from the first button" tabindex="0" role="button">
  Click me!
</div>
```

Теперь программа чтения с экрана будет объявлять эти элементы фразами вроде «Click me!, button». Это намного лучше, но вам всё равно придётся самостоятельно реализовать всё поведение настоящей кнопки, которого ожидают пользователи — например, обработку нажатия <kbd>Enter</kbd> и кликов, как описано в документации [роли `button`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/button_role) (англ.).

> [!NOTE]
> Однако не забывайте, что при любой возможности лучше использовать правильный семантический элемент. Если вам нужна кнопка и можно применить элемент {{htmlelement("button")}} — используйте {{htmlelement("button")}}!

### Навигация пользователей по сложным виджетам

Существует множество других [ролей](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.), позволяющих обозначить несемантические структуры элементов как привычные компоненты интерфейса, выходящие за рамки стандартного HTML, например [`combobox`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role) (англ.), [`slider`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/slider_role) (англ.), [`tabpanel`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/tabpanel_role) (англ.) и [`tree`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/tree_role) (англ.). Множество полезных и практичных примеров доступной реализации таких элементов можно найти в [библиотеке примеров Deque University](https://dequeuniversity.com/library/) (англ.).

Несколько живых примеров также приведено в документации [ролей WAI-ARIA](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.). См., например, [пример роли ARIA `tab`](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role#example) (англ.), где показано, как реализовать доступный интерфейс с вкладками.

## Заключение

Эта статья далеко не исчерпывает всех возможностей WAI-ARIA, но даёт достаточную основу, чтобы понимать, как применять эту технологию, и знать наиболее распространённые сценарии, в которых она необходима.

В следующей статье вас ждут проверочные задания, которые помогут оценить, насколько хорошо вы усвоили материал.

## Смотрите также

- [Состояния и свойства ARIA](/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes) (англ.): все атрибуты `aria-*`
- [Роли WAI-ARIA](/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) (англ.): категории ролей ARIA и роли, описанные на MDN
- [ARIA in HTML](https://w3c.github.io/html-aria/) (англ.) на сайте W3C: спецификация, определяющая для каждого HTML-элемента неявно применяемую браузером семантику ARIA и допустимые атрибуты WAI-ARIA
- [Библиотека кода Deque University](https://dequeuniversity.com/library/) (англ.): подборка полезных практических примеров сложных элементов интерфейса, сделанных доступными с помощью WAI-ARIA
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) (англ.) на сайте W3C: подробное руководство W3C по шаблонам проектирования доступных сложных элементов пользовательского интерфейса

{{PreviousMenuNext("Learn_web_development/Core/Accessibility/Test_your_skills/CSS_and_JavaScript","Learn_web_development/Core/Accessibility/Test_your_skills/WAI-ARIA", "Learn_web_development/Core/Accessibility")}}
