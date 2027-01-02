---
title: "Задание: структурирование формы обратной связи"
short-title: "Задание: форма обратной связи"
slug: Learn_web_development/Core/Structuring_content/Forms_challenge
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Test_your_skills/Forms_and_buttons", "Learn_web_development/Core/Structuring_content/Debugging_HTML", "Learn_web_development/Core/Structuring_content")}}

В этом задании проверяется умение создавать и структурировать форму, а также добавлять в неё некоторые другие возможности HTML.

## Отправная точка

Для выполнения этого задания нужно создать базовый проект сайта: либо в папке на жёстком диске компьютера, либо в онлайн-редакторе, например [CodePen](https://codepen.io/) или [JSFiddle](https://jsfiddle.net/). Большая часть необходимого кода уже приведена на этой странице.

1. Создайте в подходящем месте на компьютере новую папку с именем `forms-challenge` (или откройте онлайн-редактор и выполните необходимые действия, чтобы создать новый проект).
2. Сохраните приведённый ниже HTML-код в файле `index.html` внутри этой папки (или вставьте его в HTML-панель онлайн-редактора).

   ```html-nolint
   <!doctype html>
   <html lang="en">
     <head>
       <meta charset="utf-8" />
       <title>Forms challenge</title>
       <link href="style.css" rel="stylesheet" />
       <script defer src="index.js"></script>
     </head>
     <body>
       We want your feedback!

       We're very excited that you visited the little house in the woods,
       and we want to hear what you thought of it! Please fill in the below
       sections. You don't need to provide your name or contact details, but
       if you do, we'll enter you into a prize draw where you'll have a chance
       to win prizes.

       --

       Facilities

       Was the porridge
       Too hot?
       Too cold?
       Just right?

       Were the beds
       Too hard?
       Too soft?
       Just right?

       Describe the chairs (select all you agree with)
       Comfy
       Luxurious
       Hi-tech
       Pretty
       Majestic

       --

       About your hosts

       Who's your favorite bear?
       Papa bear
       Mama bear
       Junior
       Dozer

       Which greeting did you prefer?
       Wave
       Friendly greeting
       Growl
       Claw marks in the door

       --

       Any other feedback?

       Give us your comments

       --

       Your details

       Name
       Email
       Phone

       --

       Submit

       --
     </body>
   </html>
   ```

3. Сохраните приведённый ниже CSS-код в файле `style.css` внутри этой папки (или вставьте его в CSS-панель онлайн-редактора).

   ```css live-sample___form-finished
   /* Базовые стили шрифта */

   body {
     background-color: white;
     color: #333333;
     font: 1em / 1.4 system-ui;
     padding: 1em;
     max-width: 800px;
     margin: 0 auto;
   }

   h1 {
     font-size: 2rem;
   }

   h2 {
     font-size: 1.6rem;
   }

   h1,
   h2 {
     margin: 0 0 20px;
     color: purple;
   }

   * {
     box-sizing: border-box;
   }

   p {
     color: gray;
     margin: 0.5em 0;
   }

   /* Структура формы */

   fieldset {
     border: 0;
     padding: 0;
   }

   legend {
     padding-bottom: 10px;
     font-weight: bold;
   }

   fieldset,
   .separator {
     margin-bottom: 20px;
   }

   .form-section {
     margin-bottom: 20px;
     padding: 20px;
   }

   img {
     max-width: 100%;
     height: 50px;
     margin: 20px 0;
   }

   /* Отдельные элементы формы */

   fieldset input {
     margin: 0 10px 0 0;
   }

   label {
     margin-right: 40px;
   }

   textarea {
     margin-top: 10px;
     padding: 5px;
     width: 100%;
     height: 200px;
   }

   .separator {
     display: flex;
   }

   .separator label {
     flex: 2;
   }

   .separator input,
   .separator select {
     flex: 3;
     padding: 5px;
   }

   button {
     padding: 10px 20px;
     border-radius: 10px;
     border: 1px solid grey;
     background-color: #dddddd;
     width: 50%;
     margin: 0 auto;
     display: block;
   }

   button:hover,
   button:focus {
     background-color: #eeeeee;
     cursor: pointer;
   }
   ```

## Описание проекта

Представьте, что вы только что остановились в отеле под названием «little house in the woods» (по крайней мере, вам казалось, что это отель). Помогите создать вымышленную форму обратной связи для этого отеля. Помимо разметки необходимых элементов и структурирования формы, нужно реализовать ещё несколько возможностей HTML.

### Реализация элементов управления формы

1. В разделе «Facilities» превратите первые два набора строк в наборы переключателей, добавив к каждому переключателю подпись, а для всей группы — легенду с её описанием. Добавьте атрибут, чтобы в каждом случае первый переключатель был выбран по умолчанию.
2. В разделе «Facilities» превратите третий набор строк в набор флажков с подписью для каждого флажка и легендой, описывающей всю группу.
3. В разделе «About your hosts» превратите оба набора строк в раскрывающиеся списки вариантов с подписью для каждого из них.
4. В разделе «Any other feedback?» добавьте многострочное поле для ввода текста и превратите существующую строку в его описательную подпись.
5. В разделе «Your details» добавьте текстовое поле подходящего типа для каждого из трёх перечисленных значений. Превратите существующие строки в их подписи.
6. Превратите «Submit» в кнопку отправки формы.

### Структурирование формы

1. Оберните форму подходящим элементом-обёрткой, чтобы обозначить всё содержимое как форму.
2. Добавьте внутрь формы повторяющиеся структурные элементы, чтобы обернуть каждый раздел формы. Задайте каждому элементу раздела формы `class` со значением `form-section`. Для удобства каждый раздел формы окружён двумя наборами двойных дефисов (`--`). После добавления структурных элементов двойные дефисы можно удалить.
3. Некоторые пары «элемент управления — подпись» нужно обернуть дополнительными структурными элементами, чтобы они располагались на отдельных строках. Добавьте их сейчас и задайте каждому `class` со значением `separator`.
4. Добавьте элемент перевода строки между многострочным полем для ввода текста и его подписью, чтобы они располагались на отдельных строках.

### Дополнительные возможности HTML

1. В тексте есть несколько заголовков, которые нужно разметить подходящими элементами:
   1. Заголовок верхнего уровня: «We want your feedback!».
   2. Заголовки второго уровня: «Facilities», «About your hosts», «Any other feedback?» и «Your details».
2. Вступительный абзац под заголовком верхнего уровня нужно разметить соответствующим образом.
3. Кроме того, во вступительном абзаце превратите текст «little house in the woods» и «prize draw» в ссылки. Страниц, на которые можно было бы сослаться, пока нет, поэтому в качестве заполнителя просто укажите целевой URL-адрес `#`.
4. Под вступительным абзацем нужно разместить широкое плоское изображение в качестве украшения. Путь к изображению — `https://mdn.github.io/shared-assets/images/examples/learn/woodland-strip.jpg`; альтернативный текст должен быть пустым, поскольку изображение носит исключительно декоративный характер.
5. В продолжение предыдущего пункта: в качестве дополнительного задания повышенной сложности найдите более удачный способ добавить декоративное изображение на страницу и попробуйте его применить (для этого понадобится другая технология, а не HTML, которая в этом модуле ещё не рассматривалась).

## Советы и подсказки

- Используйте [валидатор HTML от W3C](https://validator.w3.org/), чтобы выявить непреднамеренные ошибки в HTML и исправить их.
- Если вы застряли и не можете представить, какие элементы куда поместить, нарисуйте простую блок-схему макета страницы и подпишите на ней элементы, которые, по вашему мнению, должны обрамлять каждый блок. Это очень помогает.

## Пример

Следующий живой пример показывает, как может выглядеть форма после разметки. Если не получается понять, как добиться чего-либо из показанного, посмотрите решение ниже.

{{embedlivesample("form-finished", "100%", 500)}}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Готовый HTML должен выглядеть так:

```html-nolint live-sample___form-finished
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Forms challenge</title>
    <link href="style.css" rel="stylesheet" />
    <script defer src="index.js"></script>
  </head>
  <body>
    <h1>We want your feedback!</h1>

    <p>
      We're very excited that you visited the
      <a href="#">little house in the woods</a>, and we want to hear what you
      thought of it! Please fill in the below sections. You don't need to
      provide your name or contact details, but if you do, we'll enter you into
      a <a href="#">prize draw</a> where you'll have a chance to win prizes.
    </p>

    <img
      src="https://mdn.github.io/shared-assets/images/examples/learn/woodland-strip.jpg"
      alt="" />

    <form>
      <div class="form-section">
        <h2>Facilities</h2>

        <fieldset>
          <legend>Was the porridge</legend>

          <input type="radio" id="porridge-1" name="porridge" value="hot"
                 checked />
          <label for="porridge-1">Too hot?</label>

          <input type="radio" id="porridge-2" name="porridge" value="cold" />
          <label for="porridge-2">Too cold?</label>

          <input type="radio" id="porridge-3" name="porridge" value="right" />
          <label for="porridge-3">Just right?</label>
        </fieldset>

        <fieldset>
          <legend>Were the beds</legend>

          <input type="radio" id="beds-1" name="beds" value="hard" checked />
          <label for="beds-1">Too hard?</label>

          <input type="radio" id="beds-2" name="beds" value="soft" />
          <label for="beds-2">Too soft?</label>

          <input type="radio" id="beds-3" name="beds" value="right" />
          <label for="beds-3">Just right?</label>
        </fieldset>

        <fieldset>
          <legend>Describe the chairs (select all you agree with)</legend>

          <input type="checkbox" id="comfy" name="comfy" />
          <label for="comfy">Comfy</label>

          <input type="checkbox" id="luxurious" name="luxurious" />
          <label for="luxurious">Luxurious</label>

          <input type="checkbox" id="hi-tech" name="hi-tech" />
          <label for="hi-tech">Hi-tech</label>

          <input type="checkbox" id="pretty" name="pretty" />
          <label for="pretty">Pretty</label>

          <input type="checkbox" id="majestic" name="majestic" />
          <label for="majestic">Majestic</label>
        </fieldset>
      </div>

      <div class="form-section">
        <h2>About your hosts</h2>

        <div class="separator">
          <label for="favorite">Who's your favorite bear?</label>
          <select name="favorite" id="favorite">
            <option value="papa">Papa bear</option>
            <option value="mama">Mama bear</option>
            <option value="junior">Junior</option>
            <option value="dozer">Dozer</option>
          </select>
        </div>

        <div class="separator">
          <label for="greeting">Which greeting did you prefer?</label>
          <select name="greeting" id="greeting">
            <option value="wave">Wave</option>
            <option value="friendly">Friendly greeting</option>
            <option value="growl">Growl</option>
            <option value="claw">Claw marks in the door</option>
          </select>
        </div>
      </div>

      <div class="form-section">
        <h2>Any other feedback?</h2>

        <label for="comments">Give us your comments</label>
        <br />
        <textarea id="comments" name="comments"></textarea>
      </div>

      <div class="form-section">
        <h2>Your details</h2>

        <div class="separator">
          <label for="name">Name</label>
          <input type="text" id="name" name="name" />
        </div>

        <div class="separator">
          <label for="email">Email</label>
          <input type="email" id="email" name="email" />
        </div>

        <div class="separator">
          <label for="phone">Phone</label>
          <input type="tel" id="phone" name="phone" />
        </div>
      </div>

      <div class="form-section">
        <button>Submit</button>
      </div>
    </form>
  </body>
</html>
```

```js hidden live-sample___form-finished
document.querySelectorAll("form").forEach((form) => {
  form.addEventListener("submit", (event) => {
    event.preventDefault();
  });
});
```

Что касается дополнительного задания повышенной сложности, то, пожалуй, более удачный способ добавить декоративные изображения на веб-страницу — использовать [фоновые изображения CSS](/ru/docs/Learn_web_development/Core/Styling_basics/Backgrounds_and_borders#фоновое_изображение). Удалите элемент `<img>` и вместо него разместите изображение на странице с помощью CSS-свойства {{cssxref("background")}}. Хорошо подойдёт для размещения фонового изображения элемент `<form>`, при этом нужно указать браузеру не повторять изображение. Также нужно задать {{cssxref("margin")}} и {{cssxref("padding")}}, чтобы отделить фоновое изображение и оно не перекрывало текст.

```css
form {
  background: url("https://mdn.github.io/shared-assets/images/examples/learn/woodland-strip.jpg")
    no-repeat;
  margin-top: 20px;
  padding-top: 50px;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Test_your_skills/Forms_and_buttons", "Learn_web_development/Core/Structuring_content/Debugging_HTML", "Learn_web_development/Core/Structuring_content")}}
