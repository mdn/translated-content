---
title: "Задание: исправление стилей страницы блога"
short-title: "Задание: исправление стилей блога"
slug: Learn_web_development/Core/Styling_basics/Fixing_blog_styles
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Cascade", "Learn_web_development/Core/Styling_basics/Values_and_units", "Learn_web_development/Core/Styling_basics")}}

В этом задании предлагается базовый пример страницы блога, который оформлен лишь частично. Нужно исправить некоторые проблемы в существующем CSS и добавить стили, чтобы довести оформление до конца. Попутно проверяются знания селекторов, блочной модели, а также конфликтов и каскада.

## Отправная точка

Для начала нажмите кнопку **«Play»** в одной из панелей кода ниже, чтобы открыть предложенный пример в MDN Playground. Затем следуйте инструкциям из раздела [«Описание проекта»](#описание_проекта), чтобы правильно стилизовать страницу.

```html live-sample___blog-start live-sample___blog-finish
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Sizing a blog page challenge</title>
    <link href="style.css" rel="stylesheet" />
  </head>
  <body>
    <header>
      <h1>A most excellent blog</h1>
      <nav>
        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
    </header>
    <main>
      <section id="introduction" class="highlight">
        <h2>Our newest post</h2>
        <p>
          Laoreet lorem curae lectus blandit conubia vel semper laoreet congue
          at taciti.
          <a href="#">Phasellus hac consectetur iaculis dui</a> sapien iaculis
          hac ultricies per luctus. Suscipit mattis lacus semper in porta
          phasellus sollicitudin ipsum fermentum phasellus sapien. Inceptos
          etiam placerat porttitor finibus auctor at platea hendrerit aenean
          laoreet elit lorem odio.
        </p>
      </section>
      <section>
        <h2>Exciting content</h2>
        <p>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Proin
          tortor purus <a href="#">platea sit eu id</a> nisi litora libero.
          Neque vulputate consequat ac amet augue blandit maximus aliquet
          congue. Pharetra vestibulum posuere ornare
          <a href="#">faucibus fusce dictumst</a> orci aenean eu facilisis ut
          volutpat commodo senectus purus himenaeos fames primis convallis nisi.
        </p>
        <ul>
          <li>Lorem ipsum dolor</li>
          <li>Neque vulputate consequat</li>
          <li>Phasellus fermentum malesuada</li>
          <li>Curabitur semper venenatis</li>
          <li>Duis lectus porta mattis</li>
        </ul>
        <p>
          Phasellus fermentum malesuada phasellus netus dictum aenean placerat
          egestas amet.
          <a href="#">Ornare taciti semper dolor tristique</a> morbi. Sem leo
          tincidunt aliquet semper eu lectus scelerisque quis. Sagittis vivamus
          mollis nisi mollis enim fermentum laoreet.
        </p>
        <h2>More exciting content</h2>
        <p>
          Curabitur semper venenatis lectus viverra ex dictumst nulla maximus.
          Primis iaculis elementum conubia feugiat venenatis dolor augue ac
          blandit nullam ac <a href="#">phasellus turpis</a> feugiat mollis.
          Duis lectus porta mattis imperdiet vivamus augue litora lectus arcu.
          Justo torquent pharetra volutpat ad blandit bibendum
          <a href="#">accumsan nec elit cras</a> luctus primis ipsum gravida
          class congue.
        </p>
        <p>
          Vehicula etiam elementum finibus enim duis feugiat commodo adipiscing
          tortor <a href="#">tempor elit</a>. Et mollis consectetur habitant
          turpis tortor consectetur adipiscing vulputate dolor lectus iaculis
          convallis adipiscing. Nam hendrerit
          <a href="#">dignissim condimentum ullamcorper diam</a> morbi eget
          consectetur odio in sagittis.
        </p>
      </section>
      <section id="summary" class="highlight">
        <h2>Summary</h2>
        <p>
          Et arcu tortor lorem ac primis ac suspendisse lectus nulla. Habitant
          fermentum <a href="#">leo facilisis lobortis</a> risus lobortis
          maximus gravida. Euismod fames maecenas imperdiet senectus
          <a href="#">nec nisi amet pellentesque felis</a> vitae vestibulum
          integer nec tellus. Eros posuere lacinia et tellus quis fames mattis
          quisque mauris placerat rhoncus pretium sed consectetur
          <a href="#">convallis</a>.
        </p>
      </section>
    </main>
    <footer class="highlight">
      <p>©️ 2025 Nobody</p>
    </footer>
  </body>
</html>
```

```css live-sample___blog-start
/* Базовые стили шрифта и текста */

body {
  font: 1.2em / 1.5 system-ui;
  width: clamp(480px, 70%, 1000px);
  margin: 0 auto;
}

h1 {
  font-size: 2em;
}

h2 {
  font-size: 1.5em;
}

a {
  color: red;
}

a:hover {
  text-decoration: none;
}

/* Меню навигации */

ul {
  display: flex;
  padding: 0;
  list-style-type: none;
  justify-content: space-between;
  gap: 10px;
}

li {
  flex: 1;
}

a {
  text-decoration: none;
  color: black;
  background-color: yellowgreen;
  text-align: center;
  padding: 10px;
}

a:hover {
  background-color: goldenrod;
}

/* Введение и резюме */

.highlight {
  margin-top: 0;
  background-color: darkslategray;
  color: cornsilk;
}

.highlight a {
  color: purple;
}

/* Нижний колонтитул */

footer {
  margin-top: 20px;
  background-color: goldenrod;
  text-shadow: 1px 1px 1px black;
}
```

{{embedlivesample("blog-start", "100%", 500)}}

## Описание проекта

Базовый пример блога, который вам дан, не завершён, и в существующем коде есть некоторые проблемы. Выполните шаги ниже, чтобы закончить проект.

1. Нужно, чтобы все элементы на этой странице использовали альтернативную блочную модель. Добавьте в таблицу стилей правило, которое это делает.

2. В правилах для меню навигации есть проблема: сами стили в основном в порядке, но они затрагивают другой неупорядоченный список и ссылки в содержимом, из-за чего те выглядят плохо! Можно ли изменить селекторы этих правил так, чтобы они выбирали только меню навигации?

3. С меню навигации есть и другая проблема: элементы `<a>` не растягиваются на всю ширину родительских элементов `<li>`, как задумано. Можно ли изменить способ их отображения так, чтобы они занимали всю ширину?

4. Как для ссылок меню навигации, так и для обычных ссылок в содержимом при наведении указателя задаётся другой стиль, чтобы пользователи мыши видели, над какой ссылкой находится указатель. Это создаёт проблему доступности для пользователей клавиатуры, которые не смогут увидеть эти стили. Можно ли изменить селекторы в соответствующих правилах так, чтобы эти стили применялись и тогда, когда пользователь клавиатуры переходит к ссылкам клавишей Tab?

5. Нужно, чтобы у введения, резюме и нижнего колонтитула был внутренний отступ `20px` со всех сторон. Добейтесь этого, добавив одно объявление где-нибудь в таблице стилей.

6. Добавьте правило, которое выбирает первую строку каждого абзаца, расположенного сразу после заголовка второго уровня, и делает её полужирной.

7. В продолжение предыдущего пункта: можно ли придумать способ сделать полужирной первую строку в каждом абзаце, следующем за заголовком второго уровня, но только если родительский элемент не является введением, резюме или нижним колонтитулом? Это можно сделать несколькими способами, некоторые из которых лаконичнее других.

8. Ниже видно, что селектор `.highlight a` используется для выбора элементов `<a>` внутри введения и резюме, а в соответствующем правиле им задаётся цвет `purple`. Но так не годится: контрастность цветов ужасная. Если считать, что изменять или удалять это правило нельзя, можно ли добавить выше него в порядке следования другое правило, которое задаёт элементам `<a>` цвет `yellow`? Поскольку оно будет расположено выше в порядке следования, его специфичность должна быть выше.

9. Видно, что в нижней части таблицы стилей есть попытка выбрать `<footer>` и задать ему тень текста, внешний отступ, чтобы отодвинуть его от резюме, и другой цвет фона, чтобы выделить его. Однако нужные стили внешнего отступа и цвета фона к нему не применяются, потому что у правила `.highlight` более высокая специфичность, и поэтому побеждают его объявления. Можно ли изменить селектор так, чтобы эти стили точно применились?

## Советы и подсказки

- Используйте [валидатор CSS от W3C](https://jigsaw.w3.org/css-validator/), чтобы выявить непреднамеренные ошибки в CSS — ошибки, которые иначе можно было бы пропустить, — и исправить их.
- HTML никак изменять не нужно.

## Пример

Готовый проект должен выглядеть так:

{{embedlivesample("blog-finish", "100%", 500)}}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Готовый CSS выглядит так:

```css live-sample___blog-finish
/* Базовые стили шрифта и текста */

/* Решение: задать альтернативную блочную модель для всех элементов */
* {
  box-sizing: border-box;
}

body {
  font: 1.2em / 1.5 system-ui;
  width: clamp(480px, 70%, 1000px);
  margin: 0 auto;
}

h1 {
  font-size: 2em;
}

h2 {
  font-size: 1.5em;
}

a {
  color: red;
}

/* Решение: обновить стили :hover, чтобы они применялись и при :focus
и пользователи клавиатуры видели изменённые стили,
когда переходят к ссылкам клавишей Tab */
a:hover,
a:focus {
  text-decoration: none;
}

/* Решение: сделать полужирной ::first-line каждого абзаца, который идёт
сразу после заголовка второго уровня, но только если родительский
элемент не является введением, резюме или нижним колонтитулом
(второе условие задаётся с помощью :not(.highlight)) */
section:not(.highlight) h2 + p::first-line {
  font-weight: bold;
}

/*

Альтернатива приведённому выше решению: сначала сделать полужирными все такие строки,
а затем убрать полужирное начертание у тех, что находятся внутри элемента
с классом highlight

section h2 + p::first-line {
  font-weight: bold;
}

.highlight h2 + p::first-line {
  font-weight: normal;
}

*/

/* Меню навигации */

/* Решение: изменить селекторы правил навигации так, чтобы они
выбирали только меню <nav> */

nav ul {
  display: flex;
  padding: 0;
  list-style-type: none;
  justify-content: space-between;
  gap: 10px;
}

nav li {
  flex: 1;
}

nav a {
  text-decoration: none;
  color: black;
  background-color: yellowgreen;
  /* Решение: задать элементам <a> в навигации display: block, чтобы они
  занимали всю ширину родительских элементов <li> */
  display: block;
  text-align: center;
  padding: 10px;
}

/* Решение: обновить стили :hover, чтобы они применялись и при :focus
и пользователи клавиатуры видели изменённые стили,
когда переходят к ссылкам клавишей Tab */
nav a:hover,
nav a:focus {
  background-color: goldenrod;
}

/* Введение и резюме */

.highlight {
  margin-top: 0;
  background-color: darkslategray;
  color: cornsilk;
  /* Решение: задать внутренний отступ 20px со всех сторон
  введения, резюме и нижнего колонтитула. У всех них
  задан класс highlight */
  padding: 20px;
}

/* Решение: добавить над правилом ".highlight a" правило с более высокой
специфичностью, чтобы переопределить цвет (селекторы по идентификатору
имеют более высокую специфичность, чем селекторы классов) */
#introduction a,
#summary a {
  color: yellow;
}

.highlight a {
  color: purple;
}

/* Нижний колонтитул */

/* Решение: повысить специфичность правила для нижнего колонтитула, добавив ".highlight",
чтобы применились его стили margin-top и background-color */
footer.highlight {
  margin-top: 20px;
  background-color: goldenrod;
  text-shadow: 1px 1px 1px black;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Cascade", "Learn_web_development/Core/Styling_basics/Values_and_units", "Learn_web_development/Core/Styling_basics")}}
