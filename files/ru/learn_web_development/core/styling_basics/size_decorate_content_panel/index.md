---
title: "Задание: изменение размеров и оформление панели содержимого"
short-title: "Задание: размеры и оформление"
slug: Learn_web_development/Core/Styling_basics/Size_decorate_content_panel
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Overflow", "Learn_web_development/Core/Styling_basics/Images_media_forms", "Learn_web_development/Core/Styling_basics")}}

В этом задании предлагается слегка стилизованная структура страницы, которая отображает панель содержимого с текстом и изображениями, заголовком вверху и панелью кнопок внизу. Нужно следовать инструкциям, чтобы задать ей размеры и оформить её, получив в результате интересную раскладку. Попутно проверяются знания значений и единиц CSS, изменения размеров, переполнения, а также фонов и границ.

## Отправная точка

Это задание предлагается выполнить в локальной среде разработки; лучше всего просматривать пример в полноразмерном окне браузера, чтобы убедиться, что всё идёт в правильном направлении.

1. Создайте на своём компьютере новую папку с именем `size-decorate-content-panel`.
2. Внутри папки создайте файл `index.html` и вставьте в него следующее содержимое:

   ```html-nolint live-sample___content-pane-start live-sample___content-pane-finish
   <!doctype html>
   <html lang="en">
     <head>
       <meta charset="utf-8" />
       <title>Задание: панель содержимого с панелью кнопок</title>
       <link href="style.css" rel="stylesheet" />
     </head>
     <body>
       <section class="pane">
         <h1>Панель содержимого</h1>
         <div class="content">
           <h2>Интересное содержимое</h2>

           <p>
             Lorem ipsum dolor sit amet, consectetur adipiscing elit,
             sed do eiusmod tempor incididunt ut labore et dolore magna
             aliqua. Proin tortor purus <a href="#">platea sit eu id</a>
             nisi litora libero. Neque vulputate consequat ac amet augue
             blandit maximus aliquet congue. Pharetra vestibulum posuere
             ornare <a href="#">faucibus fusce dictumst</a> orci aenean eu
             facilisis ut volutpat commodo senectus purus himenaeos fames
             primis convallis nisi.
           </p>
           <img
             src="https://mdn.github.io/shared-assets/images/examples/leopard.jpg"
             alt="Крупный план глаз и носа большой дикой кошки" />
           <p>
             Phasellus fermentum malesuada phasellus netus dictum aenean
             placerat egestas amet. <a href="#">Ornare taciti semper dolor
             tristique</a> morbi. Sem leo tincidunt aliquet semper eu lectus
             scelerisque quis. Sagittis vivamus mollis nisi mollis enim
             fermentum laoreet.
           </p>

           <h2>Ещё интересное содержимое</h2>

           <p>
             Curabitur semper venenatis lectus viverra ex dictumst nulla
             maximus. Primis iaculis elementum conubia feugiat venenatis
             dolor augue ac blandit nullam ac <a href="#">phasellus turpis</a>
             feugiat mollis. Duis lectus porta mattis imperdiet vivamus augue
             litora lectus arcu. Justo torquent pharetra volutpat ad blandit
             bibendum <a href="#">accumsan nec elit cras</a> luctus primis
             ipsum gravida class congue.
           </p>
           <img
             src="https://mdn.github.io/shared-assets/images/examples/balloons-landscape.jpg"
             alt="Три разноцветных воздушных шара, летящих по голубому, почти безоблачному небу" />
           <p>
             Vehicula etiam elementum finibus enim duis feugiat commodo
             adipiscing tortor <a href="#">tempor elit</a>. Et mollis
             consectetur habitant turpis tortor consectetur adipiscing
             vulputate dolor lectus iaculis convallis adipiscing. Nam
             hendrerit <a href="#">dignissim condimentum ullamcorper diam</a>
             morbi eget consectetur odio in sagittis.
           </p>
         </div>
         <div class="controls">
           <button>Один</button>
           <button>Два</button>
           <button>Три</button>
           <button>Четыре</button>
         </div>
       </section>
     </body>
   </html>
   ```

3. Внутри папки создайте файл `style.css` и вставьте в него следующее содержимое:

   ```css live-sample___content-pane-start
   /* Шрифт и текст */

   * {
     box-sizing: border-box;
   }

   html {
     height: 100%;
   }

   body {
     height: inherit;
     font: 1.2em / 1.5 system-ui;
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

   a:hover,
   a:focus {
     text-decoration: none;
   }

   /* Стилизация панели */

   .pane {
     height: 100%;
   }

   h1,
   .controls {
     margin: 0;
     display: flex;
     justify-content: center;
     align-items: center;
   }

   .content {
   }

   .controls {
     justify-content: space-around;
     gap: 20px;
     padding: 20px;
   }

   button {
     flex: 1;
   }
   ```

4. Сохраните файлы и загрузите `index.html` в браузере, чтобы можно было проверять результат.

## Описание проекта

Выполните шаги ниже, чтобы завершить проект: правильно задать размеры панели содержимого и добавить требуемое оформление.

### Заголовки

1. Используйте генерируемое содержимое, чтобы в начале заголовка верхнего уровня появлялся эмодзи книги (📖). Добавьте между эмодзи и текстом заголовка отступ `20px`.
2. Сейчас размеры заголовков заданы в `em`. Нужно изменить размеры так, чтобы они были отзывчивыми, то есть менялись в зависимости от ширины вьюпорта, но при этом оставались масштабируемыми при увеличении страницы. Для этого сделайте размер каждого уровня заголовков равным подходящему проценту от ширины вьюпорта плюс меньшее значение в `em`.

### Размеры контейнера

1. Сделайте ширину элемента-обёртки `<section>` с классом `pane` равной `60%`, но задайте ей максимальную ширину `1000px` и минимальную ширину `480px`. Попробуйте найти функцию CSS, которая позволяет задать всё это одним объявлением.
2. Расположите `<section>` с классом `pane` по центру страницы по горизонтали с помощью внешних отступов `auto`.
3. Задайте `<h1>` и `<div>` с классом `controls` высоту `100px`. Задайте `<div>` с классом `content` высоту, равную `100%` высоты `<body>` за вычетом высоты `<h1>` и `<div class="controls">`. В результате должен получиться интерфейс, который всегда растягивается на высоту вьюпорта, с гибким контейнером содержимого и заголовком и панелью кнопок фиксированной высоты.
4. Кнопки выглядят немного тонкими, и текст на них трудно читать. Задайте им высоту `100%` от их контейнера и размер шрифта `1.2em`.
5. Задайте `<section>` с классом `pane` и `<div>` с классом `content` верхний и нижний внутренние отступы `0` с обеих сторон и левый и правый внутренние отступы `20px` с обеих сторон.

### Размещение изображений

1. Сейчас изображения выходят за пределы контейнера содержимого. Задайте им максимальную ширину `90%`, чтобы этого не происходило.
2. Расположите изображения по центру по горизонтали с помощью внешних отступов `auto`.

### Оформление

1. Примените к `<section>` с классом `pane` линейный градиент, который плавно переходит от `#9fb4c7` вверху к `#7f7caf` внизу.
2. Задайте изображениям границу `1px solid`, а `<div>` с классом `content` — границу `2px solid`. Задайте границам цвет `#28587b`.
3. Задайте `<div>` с классом `content` цвет фона `#eeeeff` и фоновое изображение `https://mdn.github.io/shared-assets/images/examples/big-star.png`. Фоновое изображение не должно повторяться, должно иметь размер `40px` на `40px` и располагаться на расстоянии `5px` от верха контейнера и `15px` от правого края.
4. Задайте кнопкам цвет текста `white` и цвет фона `rgb(40 88 123 / 0.8)`. При наведении или фокусе кнопки должны получать полностью непрозрачную версию того же цвета фона.
5. Задайте `<div>` с классом `content` и кнопкам радиус границы `10px`.

### Переполнение

На этом этапе в интерфейсе всё ещё должна быть заметна проблема: содержимое `<div>` с классом `content` выходит за пределы своего контейнера, и прокручивается вся страница, чтобы можно было увидеть его целиком. Нужно, чтобы вместо этого прокручивался сам `<div>` с классом `content`. Как этого добиться?

## Советы и подсказки

- Используйте [валидатор CSS от W3C](https://jigsaw.w3.org/css-validator/), чтобы выявить непреднамеренные ошибки в CSS — ошибки, которые иначе можно было бы пропустить, — и исправить их.
- HTML никак изменять не нужно.

## Пример

Начальное состояние проекта будет выглядеть так:

{{EmbedLiveSample("content-pane-start", "100%", 500)}}

Готовый проект должен выглядеть так (здесь он отображён с шириной `90%`, а не `60%`, чтобы лучше смотреться в узкой панели вывода):

{{EmbedLiveSample("content-pane-finish", "100%", 500)}}

<details>
<summary>Нажмите здесь, чтобы показать возможное решение</summary>

Готовый CSS выглядит так:

```css live-sample___content-pane-finish
/* Шрифт и текст */

* {
  box-sizing: border-box;
}

html {
  height: 100%;
}

body {
  height: inherit;
  font: 1.2em / 1.5 system-ui;
  margin: 0 auto;
}

h1 {
  /* Решение: отзывчивый размер заголовка, равный значению vw плюс значение em */
  font-size: calc(2vw + 1em);
}

/* Решение: добавить эмодзи книги как генерируемое содержимое
с отступом 20px между ним и содержимым заголовка */
h1::before {
  content: "📖";
  margin-right: 20px;
}

h2 {
  /* Решение: отзывчивый размер заголовка, равный значению vw плюс значение em */
  font-size: calc(1.5vw + 0.75em);
}

a {
  color: red;
}

a:hover,
a:focus {
  text-decoration: none;
}

.pane {
  height: 100%;
  /* Решение: задать ширину контейнера в процентах, а также минимальную
  и максимальную ширину одним объявлением с помощью
  функции clamp() */
  width: clamp(480px, 60%, 1000px);
  /* Решение: расположить контейнер по центру с помощью внешних отступов auto */
  margin: 0 auto;
  /* Решение: задать контейнеру верхний и нижний внутренние отступы 0 с обеих сторон
  и левый и правый внутренние отступы 20px с обеих сторон */
  padding: 0 20px;
  /* Решение: применить линейный градиент сверху вниз */
  background: linear-gradient(to bottom, #9fb4c7, #7f7caf);
}

h1,
.controls {
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  /* Решение: задать h1 и div controls высоту 100px каждому */
  height: 100px;
}

.content {
  /* Решение: задать цвет фона и фоновое изображение для div content
  и указать размер изображения */
  background: url("https://mdn.github.io/shared-assets/images/examples/big-star.png")
    no-repeat top 5px right 15px / 40px #eeeeff;
  /* Решение: задать содержимому верхний и нижний внутренние отступы 0 с обеих сторон
  и левый и правый внутренние отступы 20px с обеих сторон */
  padding: 0 20px;
  /* Решение: задать div content высоту 100% за вычетом суммарной высоты
  h1 и div controls (200px) */
  height: calc(100% - 200px);
  /* Решение: задать границу для div content */
  border: 2px solid #28587b;
  /* Решение: не дать содержимому выходить за пределы контейнера;
  вместо этого сделать его прокручиваемым */
  overflow: auto;
}

img {
  /* Решение: задать изображениям максимальную ширину 90% */
  max-width: 90%;
  /* Решение: расположить по центру с помощью внешних отступов auto */
  margin: 0 auto;
  display: block;
  /* Решение: задать границу для изображений */
  border: 1px solid #28587b;
}

.controls {
  justify-content: space-around;
  gap: 20px;
  padding: 20px;
}

button {
  flex: 1;
  /* Решение: задать кнопкам высоту 100% и размер шрифта 1.2em */
  height: 100%;
  font-size: 1.2em;
  /* Решение: задать кнопкам белый цвет текста */
  color: white;
  /* Решение: задать кнопкам цвет фона */
  background-color: rgb(40 88 123 / 0.8);
}

/* Решение: задать кнопкам полностью непрозрачный цвет фона
при наведении и фокусе */
button:hover,
button:focus {
  background-color: rgb(40 88 123 / 1);
}

/* Решение: задать радиус границы для div content и кнопок */
.content,
button {
  border-radius: 10px;
}
```

```css hidden live-sample___content-pane-finish
.pane {
  width: clamp(480px, 90%, 1000px);
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Test_your_skills/Overflow", "Learn_web_development/Core/Styling_basics/Images_media_forms", "Learn_web_development/Core/Styling_basics")}}
