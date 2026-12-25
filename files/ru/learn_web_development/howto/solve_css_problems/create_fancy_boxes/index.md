---
title: Создание эффектных блоков
slug: Learn_web_development/Howto/Solve_CSS_problems/Create_fancy_boxes
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

CSS-блоки — это строительные элементы любой веб-страницы, оформленной с помощью CSS. Делать их красивыми — занятие одновременно увлекательное и сложное. Увлекательное, потому что всё сводится к воплощению дизайнерской идеи в работающем коде; сложное — из-за ограничений CSS. Давайте создадим несколько эффектных блоков.

Прежде чем переходить к практике, убедитесь, что вы знакомы с [блочной моделью CSS](/ru/docs/Learn_web_development/Core/Styling_basics/Box_model). Также полезно, хотя и не обязательно, знать некоторые [основы CSS-вёрстки](/ru/docs/Learn_web_development/Core/CSS_layout/Introduction).

С технической стороны создание эффектных блоков сводится к освоению свойств границ и фона CSS и того, как применять их к конкретному блоку. Но помимо технических приёмов, речь идёт и о том, чтобы дать волю своему творчеству. За один день этому не научиться, а некоторые веб-разработчики всю жизнь с удовольствием этим занимаются.

Нам предстоит увидеть много примеров, но мы всегда будем работать с самым простым HTML, какой только возможен, — с простым элементом:

```html
<div class="fancy">Привет! Я хочу быть эффектным.</div>
```

Что ж, это совсем небольшой фрагмент HTML. Что можно изменить в этом элементе? Всё следующее:

- Свойства его блочной модели: {{cssxref("width")}}, {{cssxref("height")}}, {{cssxref("padding")}}, {{cssxref("border")}} и т. д.
- Свойства его фона: {{cssxref("background")}}, {{cssxref("background-color")}}, {{cssxref("background-image")}}, {{cssxref("background-position")}}, {{cssxref("background-size")}} и т. д.
- Его псевдоэлементы: {{cssxref("::before")}} и {{cssxref("::after")}}
- и некоторые дополнительные свойства, такие как {{cssxref("box-shadow")}}, {{cssxref("rotate")}}, {{cssxref("outline")}} и т. д.

Итак, у нас очень большая площадка для экспериментов. Пусть веселье начнётся.

## Изменения блочной модели

Сама по себе блочная модель позволяет делать простые вещи, например добавлять простые границы, создавать квадраты и т. д. Интереснее становится, когда вы доводите свойства до предела, используя отрицательные значения `padding` и/или `margin` или задавая `border-radius` больше фактического размера блока.

### Создание кругов

```html hidden live-sample___making_circles
<div class="fancy">Привет! Я хочу быть эффектным.</div>
```

Это одновременно очень просто и очень увлекательно. Свойство {{cssxref("border-radius")}} предназначено для создания скруглённых углов у блоков, но что произойдёт, если размер радиуса равен фактической ширине блока или больше неё?

```css live-sample___making_circles
.fancy {
  /* Внутри круга центрированный текст выглядит красивее. */
  text-align: center;

  /* Не дадим тексту касаться границы. Поскольку
     текст всё равно располагается в квадрате, так
     он выглядит лучше и создаёт ощущение «настоящего»
     круга. */
  padding: 1em;

  /* Граница сделает круг видимым.
     Можно также использовать фон, поскольку
     фон обрезается по радиусу границы */
  border: 0.5em solid black;

  /* Убедимся, что у нас квадрат.
     Если это не квадрат, получится
     эллипс, а не круг */
  width: 4em;
  height: 4em;

  /* и превратим квадрат в круг */
  border-radius: 100%;
}
```

Да, мы получаем круг:

{{ EmbedLiveSample('Making_circles', '100%', '120') }}

## Фоны

Когда речь идёт об эффектном блоке, основные свойства для этого — [свойства background-*](/ru/docs/Web/CSS/Guides/Backgrounds_and_borders). Когда вы начинаете экспериментировать с фонами, ваш CSS-блок словно превращается в чистый холст, который вы будете заполнять.

Прежде чем перейти к практическим примерам, немного отступим назад: есть две вещи, которые следует знать о фонах.

- На одном блоке можно задать [несколько фонов](/ru/docs/Web/CSS/Guides/Backgrounds_and_borders/Using_multiple_backgrounds). Они накладываются друг на друга, как слои.
- Фоны могут быть либо сплошными цветами, либо изображениями: сплошной цвет всегда заполняет всю поверхность, а изображения можно масштабировать и позиционировать.

```html hidden live-sample___backgrounds
<div class="fancy">Привет! Я хочу быть эффектным.</div>
```

Хорошо, давайте повеселимся с фонами:

```css live-sample___backgrounds
.fancy {
  padding: 1em;
  width: 100%;
  height: 200px;
  box-sizing: border-box;

  /* В самом низу стопки фонов
     разместим сплошной туманно-серый цвет */
  background-color: #e4e4d9;

  /* Мы накладываем линейные градиенты друг на
     друга, чтобы создать эффект цветных полос.
     Как вы заметите, цветовые градиенты
     считаются изображениями, и с ними можно
     работать соответствующим образом */
  background-image:
    linear-gradient(175deg, transparent 95%, #8da389 95%),
    linear-gradient(85deg, transparent 95%, #8da389 95%),
    linear-gradient(175deg, transparent 90%, #b4b07f 90%),
    linear-gradient(85deg, transparent 92%, #b4b07f 92%),
    linear-gradient(175deg, transparent 85%, #c5a68e 85%),
    linear-gradient(85deg, transparent 89%, #c5a68e 89%),
    linear-gradient(175deg, transparent 80%, #ba9499 80%),
    linear-gradient(85deg, transparent 86%, #ba9499 86%),
    linear-gradient(175deg, transparent 75%, #9f8fa4 75%),
    linear-gradient(85deg, transparent 83%, #9f8fa4 83%),
    linear-gradient(175deg, transparent 70%, #74a6ae 70%),
    linear-gradient(85deg, transparent 80%, #74a6ae 80%);
}
```

{{ EmbedLiveSample('Backgrounds', '100%', '200') }}

> [!NOTE]
> Градиенты можно использовать очень творчески. Если вы хотите увидеть несколько креативных примеров, взгляните на [CSS-узоры Ли Веру](https://projects.verou.me/css3patterns/). Если вы хотите узнать больше о градиентах, прочитайте [нашу специальную статью](/ru/docs/Web/CSS/Guides/Images/Using_gradients).

## Псевдоэлементы

При оформлении одного блока вы можете столкнуться с ограничениями и захотеть получить больше блоков, чтобы создавать ещё более впечатляющие стили. Чаще всего это приводит к засорению DOM дополнительными HTML-элементами, добавленными исключительно ради оформления. Даже если это необходимо, такое в некоторой степени считается плохой практикой. Один из способов избежать подобных ловушек — использовать [псевдоэлементы CSS](/ru/docs/Web/CSS/Reference/Selectors/Pseudo-elements).

### Облако

```html hidden live-sample___a_cloud
<div class="fancy">Привет! Я хочу быть эффектным.</div>
```

Рассмотрим пример, превратив наш блок в облако:

```css live-sample___a_cloud
.fancy {
  text-align: center;

  /* Тот же приём, что ранее использовался для создания кругов */
  box-sizing: border-box;
  width: 150px;
  height: 150px;
  padding: 80px 1em 0 1em;

  /* Освобождаем место для «ушек» нашего облака */
  margin: 0 100px;

  position: relative;

  background-color: #a4c9cf;

  /* Вообще-то мы не делаем полный круг,
     так как хотим, чтобы низ облака был плоским.
     Можете изменить этот пример, чтобы сделать облако
     с неплоским низом ;) */
  border-radius: 100% 100% 0 0;
}

/* Это общие стили, которые применяются и к псевдоэлементу ::before,
   и к псевдоэлементу ::after. */
.fancy::before,
.fancy::after {
  /* Это необходимо, чтобы псевдоэлементы могли
     отображаться, даже если значение — пустая
     строка */
  content: "";

  /* Размещаем псевдоэлементы слева и
     справа от блока, но всегда внизу */
  position: absolute;
  bottom: 0;

  /* Это гарантирует, что псевдоэлементы при любых
     обстоятельствах будут находиться под содержимым блока. */
  z-index: -1;

  background-color: #a4c9cf;
  border-radius: 100%;
}

.fancy::before {
  /* Это размер левого ушка облака */
  width: 125px;
  height: 125px;

  /* Немного сдвигаем его влево */
  left: -80px;

  /* Чтобы низ облака оставался плоским,
     нужно сделать нижний правый угол
     левого ушка прямым. */
  border-bottom-right-radius: 0;
}

.fancy::after {
  /* Это размер правого ушка облака */
  width: 100px;
  height: 100px;

  /* Немного сдвигаем его вправо */
  right: -60px;

  /* Чтобы низ облака оставался плоским,
     нужно сделать нижний левый угол
     правого ушка прямым. */
  border-bottom-left-radius: 0;
}
```

{{ EmbedLiveSample('A_cloud', '100%', '160') }}

### Цитата

Более практичный пример использования псевдоэлементов — создать красивое оформление для HTML-элементов {{HTMLElement('blockquote')}}. Итак, рассмотрим пример с немного другим фрагментом HTML (который даёт нам возможность увидеть, как учитывать при оформлении язык содержимого):

```html live-sample___blockquote
<blockquote>
  People who think they know everything are a great annoyance to those of us who
  do. <i>Isaac Asimov</i>
</blockquote>
<blockquote lang="fr">
  L'intelligence, c'est comme les parachutes, quand on n'en a pas, on s'écrase.
  <i>Pierre Desproges</i>
</blockquote>
```

А вот и наши стили:

```css live-sample___blockquote
blockquote {
  min-height: 5em;
  padding: 1em 4em;
  font: 1em/150% sans-serif;
  position: relative;
  background-color: lightgoldenrodyellow;
}

blockquote::before,
blockquote::after {
  position: absolute;
  height: 3rem;
  font:
    6rem/100% "Georgia",
    serif;
}

blockquote::before {
  content: "“";
  top: 0.3rem;
  left: 0.9rem;
}

blockquote::after {
  content: "”";
  bottom: 0.3rem;
  right: 0.8rem;
}

blockquote:lang(fr)::before {
  content: "«";
  top: -1.5rem;
  left: 0.5rem;
}

blockquote:lang(fr)::after {
  content: "»";
  bottom: 2.6rem;
  right: 0.5rem;
}

blockquote i {
  display: block;
  font-size: 0.8em;
  margin-top: 1rem;
  text-align: right;
}
```

{{ EmbedLiveSample('Blockquote', '100%', '300') }}

## Всё вместе и даже больше

Итак, если объединить всё это, можно создать замечательный эффект. В какой-то момент такое украшение блока становится вопросом творчества — как в дизайне, так и в техническом использовании свойств CSS. Таким образом можно создавать оптические иллюзии, способные оживить ваши блоки, как в этом примере:

```html hidden live-sample___all_together_and_more
<div class="fancy">Привет! Я хочу быть эффектным.</div>
```

Давайте создадим эффект частичной падающей тени. Свойство {{cssxref("box-shadow")}} позволяет создать внутреннюю подсветку и плоскую падающую тень, но при небольшой дополнительной работе можно получить более естественную геометрию, используя псевдоэлемент и свойство {{cssxref("rotate")}} — одно из трёх отдельных свойств {{cssxref("transform")}}.

```css live-sample___all_together_and_more
.fancy {
  position: relative;
  background-color: #ffffcc;
  padding: 2rem;
  text-align: center;
  max-width: 200px;
}

.fancy::before {
  content: "";

  position: absolute;
  z-index: -1;
  bottom: 15px;
  right: 5px;
  width: 50%;
  top: 80%;
  max-width: 200px;

  box-shadow: 0px 13px 10px black;
  rotate: 4deg;
}
```

{{ EmbedLiveSample('All_together_and_more', '100%', '120') }}
