---
title: "Задание: макет mobile-first"
short-title: "Задание: mobile-first"
slug: Learn_web_development/Core/CSS_layout/Mobile-first_challenge
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Responsive_design", "Learn_web_development/Core/Scripting", "Learn_web_development/Core/CSS_layout")}}
Это задание завершает модуль [CSS layout](/ru/docs/Learn_web_development/Core/CSS_layout): нужно обновить существующий мобильный макет так, чтобы он хорошо работал и в браузерах настольных компьютеров. Попутно проверяются знания возможностей адаптивного макета, таких как медиавыражения, CSS grid, flexbox и адаптивные изображения.

После выполнения этого задания можно перейти к изучению реализации динамического поведения с помощью [JavaScript](/ru/docs/Learn_web_development/Core/Scripting).

## Отправная точка

Это задание предлагается решить в локальной среде разработки; лучше всего просматривать пример в полноразмерном окне браузера, чтобы убедиться, что возможности макета работают как ожидается.

1. Создайте на компьютере новую папку с именем `mobile-first-challenge`.
2. Внутри папки создайте файл `index.html` и вставьте в него следующее содержимое:

   ```html
   <!doctype html>
   <html lang="en-US">
     <head>
       <meta charset="utf-8" />
       <title>RWD Task</title>
       <link href="style.css" rel="stylesheet" type="text/css" />
       <script defer src="script.js"></script>
     </head>

     <body>
       <header>
         <div class="logo">My exciting website!</div>
         <button aria-label="Open menu">☰</button>
       </header>

       <main class="grid">
         <nav>
           <ul>
             <li><a href="#">Home</a></li>
             <li><a href="#">Blog</a></li>
             <li><a href="#">About us</a></li>
             <li><a href="#">Our history</a></li>
             <li><a href="#">Contacts</a></li>
           </ul>
         </nav>
         <article>
           <h1>An Exciting Blog Post</h1>
           <img src="images/square6.jpg" alt="placeholder" class="feature" />
           <p>
             Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi
             welsh onion daikon amaranth tatsoi tomatillo melon azuki bean
             garlic.
           </p>

           <p>
             Turnip greens yarrow ricebean rutabaga endive cauliflower sea
             lettuce kohlrabi amaranth water spinach avocado daikon napa
             asparagus winter purslane kale. Celery potato scallion desert
             raisin horseradish spinach carrot soko. Lotus root water spinach
             fennel kombu maize bamboo shoot green bean swiss chard seakale
             pumpkin onion chickpea gram corn pea. Brussels sprout coriander
             water chestnut gourd swiss chard wakame kohlrabi beetroot carrot
             watercress. Corn amaranth salsify bunya nuts nori azuki bean
             chickweed potato bell pepper artichoke.
           </p>

           <p>
             Gumbo beet greens corn soko endive gumbo gourd. Parsley shallot
             courgette tatsoi pea sprouts fava bean collard greens dandelion
             okra wakame tomato. Dandelion cucumber earthnut pea peanut soko
             zucchini.
           </p>

           <p>
             Nori grape silver beet broccoli kombu beet greens fava bean potato
             quandong celery. Bunya nuts black-eyed pea prairie turnip leek
             lentil turnip greens parsnip. Sea lettuce lettuce water chestnut
             eggplant winter purslane fennel azuki bean earthnut pea sierra
             leone bologi leek soko chicory celtuce parsley jícama salsify.
           </p>

           <p>
             Celery quandong swiss chard chicory earthnut pea potato. Salsify
             taro garlic gram celery wattle seed collard greens nori. Grape
             wattle seed kombu beetroot horseradish carrot squash brussels
             sprout chard.
           </p>

           <p>
             Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi
             welsh onion daikon amaranth tatsoi tomatillo melon azuki bean
             garlic.
           </p>

           <p>
             Turnip greens yarrow ricebean rutabaga endive cauliflower sea
             lettuce kohlrabi amaranth water spinach avocado daikon napa
             asparagus winter purslane kale. Celery potato scallion desert
             raisin horseradish spinach carrot soko. Lotus root water spinach
             fennel kombu maize bamboo shoot green bean swiss chard seakale
             pumpkin onion chickpea gram corn pea. Brussels sprout coriander
             water chestnut gourd swiss chard wakame kohlrabi beetroot carrot
             watercress. Corn amaranth salsify bunya nuts nori azuki bean
             chickweed potato bell pepper artichoke.
           </p>
         </article>

         <aside>
           <h2>Photography</h2>
           <ul class="photos">
             <li><img src="images/square1.jpg" alt="placeholder" /></li>
             <li><img src="images/square2.jpg" alt="placeholder" /></li>
             <li><img src="images/square3.jpg" alt="placeholder" /></li>
             <li><img src="images/square4.jpg" alt="placeholder" /></li>
             <li><img src="images/square5.jpg" alt="placeholder" /></li>
           </ul>
         </aside>
       </main>
     </body>
   </html>
   ```

3. Внутри папки создайте файл `style.css` и вставьте в него следующее содержимое:

   ```css
   /* Общие стили */

   * {
     box-sizing: border-box;
   }

   body {
     background-color: white;
     color: #333333;
     margin: 0;
     font: 1.2em / 1.6 sans-serif;
     padding: 0 20px 20px 20px;
   }

   img {
     display: block;
     border: 1px solid black;
   }

   /* Мобильный макет */

   header {
     padding: 50px 0;
     display: flex;
     gap: 20px;
     justify-content: space-between;
     align-items: center;
   }

   .logo {
     font-size: 200%;
   }

   button {
     font-size: 250%;
     border: 0;
     background: none;
     cursor: pointer;
   }

   button:hover,
   button:focus {
     text-shadow: 0 0 2px black;
   }

   nav {
     position: fixed;
     inset: 10%;
     background-color: white;
     display: none;
   }

   nav ul {
     margin: 0;
     padding: 0;
     list-style: none;
     text-align: center;
     height: 100%;
     display: flex;
     gap: 10px;
     flex-direction: column;
   }

   nav li {
     flex: 1;
   }

   nav a {
     display: flex;
     justify-content: center;
     align-items: center;
     font-size: 150%;
     width: 100%;
     height: 100%;
     background-color: black;
     color: white;
     text-decoration: none;
   }

   nav a:hover,
   nav a:focus {
     font-weight: bold;
   }

   .photos {
     list-style: none;
     margin: 0;
     padding: 0;
     display: grid;
     gap: 5px;
     grid-template-columns: 1fr 1fr;
   }

   .feature {
     width: 200px;
     float: left;
     margin: 8px 30px 20px 0;
   }
   ```

4. Внутри папки создайте файл `script.js` и вставьте в него следующее содержимое:

   ```js
   const btn = document.querySelector("button");
   const nav = document.querySelector("nav");

   function showNav() {
     nav.style.display = "block";
   }

   function hideNav() {
     nav.style.display = "none";
   }

   function hideNavEsc(e) {
     if (e.key === "Escape") {
       nav.style.display = "none";
     }
   }

   function handleEventListeners() {
     if (matchMedia("(width > 800px)").matches) {
       btn.removeEventListener("click", showNav);
       nav.removeEventListener("click", hideNav);
       document.body.removeEventListener("keydown", hideNavEsc);
       if (nav.style.display === "none") {
         nav.style.display = "block";
       }
     } else {
       btn.addEventListener("click", showNav);
       nav.addEventListener("click", hideNav);
       document.body.addEventListener("keydown", hideNavEsc);
       if (nav.style.display === "block") {
         nav.style.display = "none";
       }
     }
   }

   handleEventListeners();

   window.addEventListener("resize", handleEventListeners);
   ```

5. Внутри папки создайте подпапку `images` и сохраните в ней следующие файлы изображений:
   - [`square1.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square1.jpg)
   - [`square2.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square2.jpg)
   - [`square3.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square3.jpg)
   - [`square4.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square4.jpg)
   - [`square5.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square5.jpg)
   - [`square6.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square6.jpg)
6. Сохраните файлы и загрузите `index.html` в браузере, чтобы можно было начать проверку. При просмотре в узком вьюпорте отправная точка страницы должна выглядеть примерно так:

   ![Отправная точка задания mobile-first. Одноколоночный макет с логотипом вверху и значком гамбургер-меню, за которым следует заголовок верхнего уровня, а затем текстовое содержимое с обтекаемым изображением.](rwd-task-start.png)

## Описание проекта

Содержимое этого примера совпадает с содержимым предыдущего задания, [«Фундаментальное понимание раскладки»](/ru/docs/Learn_web_development/Core/CSS_layout/Fundamental_Layout_Comprehension), с небольшими структурными отличиями. Кроме того, макет с самого начала почти готов, хотя, как можно было заметить при просмотре, в широком вьюпорте он выглядит ужасно!

Так происходит потому, что изначально предложен мобильный макет. Обратите внимание, что меню навигации открывается нажатием на значок «гамбургер-меню» и закрывается щелчком по пункту меню или нажатием клавиши <kbd>Esc</kbd>. Эта функциональность реализована с помощью JavaScript и работает только тогда, когда ширина вьюпорта меньше `800px`, чтобы не мешать макетам для более широких экранов, которые предстоит реализовать.

В частности, нужно реализовать два макета: первый включается, когда ширина больше `800px`, а второй — при ширине больше `1300px`. Также нужно исправить пару проблем в существующем коде и реализовать несколько дополнительных возможностей.

### Исправление пары проблем с отображением

Прежде всего нужно решить пару проблем, оставленных в исходном шаблоне.

1. Сейчас макеты не будут правильно отображаться в мобильных браузерах. Добавьте в `<head>` HTML-документа тег, который это исправит.
2. Установите узкую ширину окна браузера и посмотрите на нижнюю часть страницы — фотогалерея отображается неправильно, потому что фотографии выходят за пределы своих контейнеров. Добавьте в CSS-файл объявление, которое это исправит.

### Создание среднего макета

Средний макет нужно применять к странице при ширине вьюпорта больше `800px`. Чтобы завершить макет, выполните следующие шаги:

1. Скройте кнопку `<button>` меню и покажите `<nav>`. Меню, которое скрывается и показывается, нужно использовать только в мобильном макете.
2. Измените позиционирование `<nav>` так, чтобы вместо размещения поверх большей части содержимого оно располагалось вверху сайта, сразу под логотипом «My exciting website!». Также нужно, чтобы оно закреплялось у верхнего края вьюпорта, когда содержимое прокручено до этого места.
3. Элементы списка навигации сейчас отображаются в столбец. В этом макете они должны отображаться в ряд по всей ширине экрана.
4. Измените элементы `<a>` внутри элементов списка так, чтобы у них был внутренний отступ `10px` сверху и снизу и меньший размер шрифта (например, `100%`).
5. Элементы `<nav>`, `<article>` и `<aside>` являются дочерними элементами `<main>`. Разместите их в виде сетки, используя именованные области шаблона сетки, со следующей структурой:
   ```plain
   ┌----------------------------------------┐
   |                  <nav>                 |
   ├------------------------------┬---------┤
   |           <article>          | <aside> |
   |                              |         |
   ```
   Элемент `<article>` должен быть в три раза шире элемента `<aside>`; оба элемента должны находиться в одной строке. Элемент `<nav>` должен располагаться в отдельной строке над двумя другими элементами и занимать всю доступную ширину. Также нужно добавить промежуток `20px` между элементами сетки.

### Создание широкоэкранного макета

Широкоэкранный макет нужно применять к странице при ширине вьюпорта больше `1300px`. Чтобы завершить макет, выполните следующие шаги:

1. Измените сетку, реализованную для среднего макета, на другую, снова используя именованные области шаблона сетки. На этот раз структура должна быть такой:
   ```plain
   ┌--------┬------------------------------┬---------┐
   | <nav>  |           <article>          | <aside> |
   |        |                              |         |
   ```
   На этот раз все три элемента находятся в одной строке. Элементы `<nav>` и `<aside>` должны занимать одинаковую ширину; элемент `<article>` должен быть в три раза шире каждого из двух других.
2. В результате среднего макета элементы списка навигации отображаются в ряд; чтобы широкоэкранный макет работал, нужно изменить стили списка так, чтобы элементы снова отображались в столбец, как в мобильном макете.
3. У элементов списка сейчас значение `flex` равно `1`, поэтому они растягиваются на всю высоту столбца. Измените значение этого свойства так, чтобы высота пунктов навигации определялась только их содержимым и заданным `padding`.

### Реализация адаптивной типографики

Нужно изменить стили элементов `<h1>` и `<h2>` так, чтобы они:

1. Не имели верхнего и нижнего `margin`, чтобы плотнее прилегать к содержимому сверху и снизу.
2. Адаптивно меняли размер при расширении или сужении вьюпорта, оставаясь при этом масштабируемыми. Следует выбрать подходящие единицы, чтобы заголовки хорошо заполняли доступное пространство и не переносились на несколько строк.

### Настройка макета для печати

Добавьте блок стилей, который убирает элементы `<button>` и `<nav>` из макета при печати страницы.

## Советы и подсказки

1. Для выполнения этого задания JavaScript изменять не нужно.
2. Некоторые задачи из описания проекта можно решить несколькими способами, и часто нет единственно правильного или неправильного решения. Попробуйте несколько разных подходов и посмотрите, что работает лучше. Делайте заметки по ходу экспериментов.
3. Иногда значение свойства, заданное для предыдущего макета, вызывает проблемы в последующих макетах. Один из навыков адаптивного дизайна — понимать, когда нужно сбросить или переопределить ранее заданные значения свойств.

## Пример

На следующем снимке экрана показано, как должен выглядеть готовый средний макет:

![Готовый средний макет сайта из задания по адаптивному дизайну. Логотип вверху, за ним горизонтальное меню навигации, затем две колонки: текстовое содержимое слева и фотогалерея справа.](rwd-task-middle.png)

На следующем снимке экрана показано, как должен выглядеть готовый широкоэкранный макет:

![Готовый широкоэкранный макет сайта из задания по адаптивному дизайну. Логотип вверху, за ним три колонки: вертикальное меню навигации слева, текстовое содержимое в центре и фотогалерея справа.](rwd-task-widescreen.png)

<details>
<summary>Нажмите здесь, чтобы показать возможное решение</summary>

Чтобы макеты правильно отображались в мобильных браузерах, нужно добавить `<meta>`-тег вьюпорта внутрь `<head>` HTML-документа:

```html
<meta name="viewport" content="width=device-width" />
```

Готовый CSS должен выглядеть примерно так:

```css
/* Общие стили */

* {
  box-sizing: border-box;
}

body {
  background-color: white;
  color: #333333;
  margin: 0;
  font: 1.2em / 1.6 sans-serif;
  padding: 0 20px 20px 20px;
}

img {
  display: block;
  border: 1px solid black;
  /* Решение: не дать фотографиям выходить за пределы
  их контейнеров */
  max-width: 100%;
}

/* Мобильный макет */

header {
  padding: 50px 0;
  display: flex;
  gap: 20px;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 200%;
}

button {
  font-size: 250%;
  border: 0;
  background: none;
  cursor: pointer;
}

button:hover,
button:focus {
  text-shadow: 0 0 2px black;
}

nav {
  position: fixed;
  inset: 10%;
  background-color: white;
  display: none;
}

nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
  text-align: center;
  height: 100%;
  display: flex;
  gap: 10px;
  flex-direction: column;
}

nav li {
  flex: 1;
}

nav a {
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 150%;
  width: 100%;
  height: 100%;
  background-color: black;
  color: white;
  text-decoration: none;
}

nav a:hover,
nav a:focus {
  font-weight: bold;
}

.photos {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 5px;
  grid-template-columns: 1fr 1fr;
}

.feature {
  width: 200px;
  float: left;
  margin: 8px 30px 20px 0;
}

/* Решение: создание среднего макета (точка перелома: 800px) */

@media (width > 800px) {
  /* Настроить стили навигации для средней точки перелома */
  button {
    display: none;
  }

  nav {
    display: block;
    inset: unset;
    position: sticky;
    top: 0;
  }

  nav ul {
    flex-direction: row;
  }

  nav a {
    font-size: 100%;
    padding: 10px 0;
  }

  /* Создать сеточный макет для средней точки перелома */

  nav {
    grid-area: nav;
  }

  article {
    grid-area: main;
  }

  aside {
    grid-area: photos;
  }

  .grid {
    display: grid;
    grid-template-columns: 3fr 1fr;
    grid-template-areas:
      "nav nav"
      "main photos";
    gap: 20px;
  }
}

/* Решение: создание широкоэкранного макета (точка перелома: 1300px) */

@media (width > 1300px) {
  .grid {
    grid-template-columns: 1fr 3fr 1fr;
    grid-template-areas: "nav main photos";
  }

  nav ul {
    flex-direction: column;
  }

  nav li {
    flex: unset;
  }
}

/* 4. Решение: реализация адаптивной типографики */

h1 {
  font-size: calc(1.3rem + 3vw);
  margin: 0;
}

h2 {
  font-size: calc(1rem + 2vw);
  margin: 0;
}

/* 5. Решение: настройка макета для печати */

@media print {
  nav,
  button {
    display: none;
  }
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Responsive_design", "Learn_web_development/Core/Scripting", "Learn_web_development/Core/CSS_layout")}}
