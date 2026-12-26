---
title: CSS-свойство `list-style`
short-title: list-style
slug: Web/CSS/Reference/Properties/list-style
l10n:
  sourceCommit: c2375c58cf5a6f0fd7053f3cee7cba8bd88a2bbe
---

[Сокращённое](/ru/docs/Web/CSS/Guides/Cascade/Shorthand_properties) [CSS](/ru/docs/Web/CSS)-свойство **`list-style`** позволяет задать все свойства стиля списка сразу.

{{InteractiveExample("CSS Demo: list-style")}}

```css interactive-example-choice
list-style: square;
```

```css interactive-example-choice
list-style: inside;
```

```css interactive-example-choice
list-style: url("/shared-assets/images/examples/rocket.svg");
```

```css interactive-example-choice
list-style: none;
```

```css interactive-example-choice
list-style: georgian inside url("/shared-assets/images/examples/rocket.svg");
```

```css interactive-example-choice
list-style: georgian outside url("/non-existent.svg");
```

```html interactive-example
<section class="default-example" id="default-example">
  <div>
    <p>Известные миссии NASA</p>
    <ul class="transition-all" id="example-element">
      <li>Аполлон</li>
      <li>Хаббл</li>
      <li>Чандра</li>
      <li>Кассини — Гюйгенс</li>
      <li>Спитцер</li>
    </ul>
  </div>
</section>
```

```css interactive-example
.default-example {
  font-size: 1.2rem;
}

#example-element {
  width: 100%;
  background: #be094b;
  color: white;
}

section {
  text-align: left;
  flex-direction: column;
}

hr {
  width: 50%;
  color: lightgray;
  margin: 0.5em;
}

.note {
  font-size: 0.8rem;
}

.note a {
  color: #009e5f;
}

@counter-style space-counter {
  symbols: "\1F680" "\1F6F8" "\1F6F0" "\1F52D";
  suffix: " ";
}
```

## Составные свойства

Это свойство является сокращением для следующих CSS-свойств:

- {{cssxref("list-style-image")}}
- {{cssxref("list-style-position")}}
- {{cssxref("list-style-type")}}

## Синтаксис

```css
/* Тип */
list-style: square;

/* Изображение */
list-style: url("../img/shape.png");

/* Положение */
list-style: inside;

/* Два значения */
list-style: georgian outside;
list-style: url("img/pip.svg") inside;

/* Три значения */
list-style: lower-roman url("img/shape.png") outside;

/* Ключевое слово */
list-style: none;

/* Глобальные значения */
list-style: inherit;
list-style: initial;
list-style: revert;
list-style: revert-layer;
list-style: unset;
```

Свойство `list-style` задаётся одним, двумя или тремя значениями в любом порядке. Если заданы и {{cssxref("list-style-type")}}, и {{cssxref("list-style-image")}}, то `list-style-type` используется как запасной вариант, когда изображение недоступно.

### Значения

- {{cssxref("list-style-type")}}
  - : Значение `<counter-style>`, {{cssxref("string")}} или `none`. Если в сокращённой записи оно не указано, используется `disc`. Подробнее — в {{cssxref("list-style-type")}}.
- {{cssxref("list-style-image")}}
  - : Значение {{cssxref("image")}} или `none`. Если оно не указано, используется `none`. Подробнее — в {{cssxref("list-style-image")}}.
- {{cssxref("list-style-position")}}
  - : `inside` или `outside`. Если значение не указано, используется `outside`. Подробнее — в {{cssxref("list-style-position")}}.
- `none`
  - : Стиль списка не применяется.

## Описание

Свойство `list-style` позволяет настроить внешний вид элементов списка. Его значения применяются к элементам списка, в том числе к элементам {{HTMLElement("li")}} и к элементам с `{{cssxref("display")}}: list-item;`.

### Наследование стиля списка

Поскольку полное свойство {{cssxref("list-style-type")}} наследуется, `list-style` можно задать родительскому элементу (обычно {{HTMLElement("ol")}} или {{HTMLElement("ul")}}), чтобы такой же стиль применился к его элементам списка. Однако стандартные стили браузера задают `list-style-type` для элементов `<ul>`, `<ol>` и {{HTMLElement("menu")}}, поэтому вложенные списки используют эти значения по умолчанию, а не наследуют `list-style` родительского списка. Значения {{cssxref("list-style-position")}} и {{cssxref("list-style-image")}} во вложенных списках обычно наследуются. Чтобы вложенные списки наследовали и тип маркера, задайте вложенным спискам `list-style` или `list-style-type` со значением `inherit`.

Например, в таком случае:

```html live-sample___list-style-inherit
<ul>
  <li>Один</li>
  <li>Два</li>
  <li>
    Три
    <ul>
      <li>Четыре</li>
      <li>Пять</li>
      <li>Шесть</li>
    </ul>
  </li>
</ul>
```

Для внешнего списка задан свой стиль:

```css live-sample___list-style-inherit
body > ul {
  list-style: square;
}
```

Внутренний список не унаследует этот стиль, пока для него не задано наследование:

```css live-sample___list-style-inherit
ul ul {
  list-style: inherit;
}
```

{{embedlivesample("list-style-inherit", "100%", "200")}}

## Доступность

Safari не распознаёт нумерованные и маркированные списки как списки в дереве доступности, если у них задано `list-style: none`, кроме случаев, когда список вложен в элемент навигации {{HTMLElement("nav")}}. Такое [поведение сделано намеренно](https://webkit.org/b/170179#c1) и не считается ошибкой.

Чтобы списки объявлялись как списки, добавьте элементам {{HTMLElement("ol")}} и {{HTMLElement("ul")}} атрибут [`role="list"`](/ru/docs/Web/Accessibility/ARIA/Reference/Roles/list_role), особенно если список не вложен в `<nav>`. Это восстанавливает семантику списка, не влияя на оформление:

```html
<ul role="list">
  <li>Элемент</li>
  <li>Ещё один элемент</li>
</ul>
```

Если ARIA-атрибут `role` использовать нельзя, можно обойтись CSS. Непустое [псевдосодержимое](/ru/docs/Web/CSS/Reference/Properties/content), например текст или изображение перед каждым элементом списка, восстанавливает семантику списка, но меняет внешний вид. Safari сам решает, достаточно ли добавленного псевдосодержимого для доступности, и если да — восстанавливает семантику списка. Обычно Safari считает достаточными текст и изображения, поэтому приведённое ниже `content: "+ ";` работает (но потребует дополнительной стилизации, чтобы не нарушить оформление).

```css
ul {
  list-style: none;
}

ul li::before {
  content: "+ ";
}
```

Объявление `content: "";` (пустая строка) игнорируется, как и значения `content`, состоящие только из пробелов, например `content: " ";`.

Эти обходные пути на CSS стоит применять, только если решения на HTML нет, и только после проверки, что они не приводят к неожиданному поведению, которое может ухудшить пользовательский опыт.

- ['Fixing' Lists](https://www.scottohara.me/blog/2019/01/12/lists-and-safari.html) (2023)
- [VoiceOver and list-style-type: none](https://gerardkcohen.me/writing/2017/voiceover-list-style-type.html) (2017)
- [Понимание WCAG: создание контента, который можно представить по-разному](/ru/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.3_—_create_content_that_can_be_presented_in_different_ways)
- [Understanding success criterion 1.3.1: Info and relationships | WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html)

## Формальное определение

{{cssinfo}}

## Формальный синтаксис

{{csssyntax}}

## Примеры

### Задание типа и положения маркера

#### HTML

```html
Список 1
<ul class="one">
  <li>Элемент 1</li>
  <li>Элемент 2</li>
  <li>Элемент 3</li>
</ul>
Список 2
<ul class="two">
  <li>Элемент A</li>
  <li>Элемент B</li>
  <li>Элемент C</li>
</ul>
```

#### CSS

```css
.one {
  list-style: circle;
}

.two {
  list-style: square inside;
}
```

#### Результат

{{EmbedLiveSample('Задание_типа_и_положения_маркера', 'auto', 240)}}

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- Составные свойства: {{Cssxref("list-style-type")}}, {{Cssxref("list-style-image")}} и {{Cssxref("list-style-position")}}
- Псевдоэлемент {{Cssxref("::marker")}}
- Модуль [Списки и счётчики CSS](/ru/docs/Web/CSS/Guides/Lists)
- Модуль [Стили счётчиков CSS](/ru/docs/Web/CSS/Guides/Counter_styles)
