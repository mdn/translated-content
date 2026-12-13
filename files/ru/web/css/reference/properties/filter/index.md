---
title: CSS-свойство `filter`
short-title: filter
slug: Web/CSS/Reference/Properties/filter
l10n:
  sourceCommit: d19dec85109590176f946fcceef48c787d578b1e
---

[CSS](/ru/docs/Web/CSS)-свойство **`filter`** применяет к элементу графические эффекты, например размытие или изменение цветового тона. Чаще всего фильтры используют, чтобы изменить внешний вид изображений, фона и рамок.

Для стандартных эффектов в CSS есть готовые [функции](#функции), например `blur()` и `contrast()`.

{{InteractiveExample("CSS-свойство filter")}}

```css interactive-example-choice
filter: url("/shared-assets/images/examples/shadow.svg#element-id");
```

```css interactive-example-choice
filter: blur(5px);
```

```css interactive-example-choice
filter: contrast(200%);
```

```css interactive-example-choice
filter: grayscale(80%);
```

```css interactive-example-choice
filter: hue-rotate(90deg);
```

```css interactive-example-choice
filter: drop-shadow(16px 16px 20px red) invert(75%);
```

```html interactive-example
<section id="default-example">
  <div class="example-container">
    <img
      id="example-element"
      src="/shared-assets/images/examples/firefox-logo.svg"
      width="200" />
  </div>
</section>
```

```css interactive-example
.example-container {
  background-color: white;
  width: 260px;
  height: 260px;
  display: flex;
  align-items: center;
  justify-content: center;
}

#example-element {
  flex: 1;
  padding: 30px;
}
```

## Синтаксис

```css
/* Значения типа <filter-function> */
filter: blur(5px);
filter: brightness(0.4);
filter: contrast(200%);
filter: drop-shadow(16px 16px 20px blue);
filter: grayscale(50%);
filter: hue-rotate(90deg);
filter: invert(75%);
filter: opacity(25%);
filter: saturate(30%);
filter: sepia(60%);

/* URL */
filter: url("filters.svg#filter-id");

/* Несколько фильтров */
filter: contrast(175%) brightness(3%);
filter: drop-shadow(3px 3px red) sepia(100%) drop-shadow(-3px -3px blue);

/* Без фильтров */
filter: none;

/* Глобальные значения */
filter: inherit;
filter: initial;
filter: revert;
filter: revert-layer;
filter: unset;
```

### Ссылка на SVG-фильтр

Функция `url()` позволяет сослаться на [SVG-элемент `<filter>`](/ru/docs/Web/SVG/Reference/Element/filter). Для этого после имени файла указывают знак `#` и идентификатор элемента.

```css
filter: url("file.svg#filter-element-id");
```

### Функции

Значение свойства `filter` — это ключевое слово `none` или список из одной или нескольких функций, описанных ниже. Если хотя бы одной функции передан недопустимый аргумент, браузер игнорирует всё объявление `filter`. Если не указано иное, вместо значения в процентах (например, `34%`) можно использовать десятичную дробь (`0.34`).

Если указано несколько функций, фильтры применяются в порядке записи.

- {{cssxref("filter-function/blur", "blur()")}}
  - : Применяет к изображению размытие по Гауссу.

    ```css
    filter: blur(5px);
    ```

- {{cssxref("filter-function/brightness", "brightness()")}}
  - : Изменяет яркость изображения, умножая значения цветовых каналов на заданный коэффициент. При `0%` изображение становится полностью чёрным, при `100%` остаётся без изменений, а при значениях больше `100%` становится светлее.

    ```css
    filter: brightness(2);
    ```

- {{cssxref("filter-function/contrast", "contrast()")}}
  - : Регулирует контрастность изображения. При `0%` изображение становится однотонным серым, при `100%` остаётся без изменений, а при значениях больше `100%` контрастность увеличивается.

    ```css
    filter: contrast(200%);
    ```

- {{cssxref("filter-function/drop-shadow", "drop-shadow()")}}
  - : Добавляет тень, которая повторяет контуры изображения. Параметр `<shadow>` задаётся почти так же, как тень в свойстве {{cssxref("box-shadow")}} из [модуля CSS «Фоны и рамки»](/ru/docs/Web/CSS/Guides/Backgrounds_and_borders). В `drop-shadow()` нельзя использовать ключевое слово `inset` и задавать радиус распространения тени (`spread`). Все фильтры, указанные после `drop-shadow()`, применяются и к тени.

    ```css
    filter: drop-shadow(16px 16px 10px black);
    ```

- {{cssxref("filter-function/grayscale", "grayscale()")}}
  - : Преобразует цвета изображения в оттенки серого. При `100%` остаются только оттенки серого. Начальное значение `0%` оставляет изображение без изменений. В диапазоне от `0%` до `100%` сила эффекта растёт линейно.

    ```css
    filter: grayscale(100%);
    ```

- {{cssxref("filter-function/hue-rotate", "hue-rotate()")}}
  - : Изменяет цветовой тон. Значение `<angle>` задаёт угол, на который смещаются оттенки цветов изображения по цветовому кругу. При `0deg` изображение остаётся без изменений.

    ```css
    filter: hue-rotate(90deg);
    ```

- {{cssxref("filter-function/invert", "invert()")}}
  - : Инвертирует цвета изображения. При `100%` цвета полностью инвертируются, а при `0%` остаются без изменений. В диапазоне от `0%` до `100%` сила эффекта растёт линейно.

    ```css
    filter: invert(100%);
    ```

- {{cssxref("filter-function/opacity", "opacity()")}}
  - : Задаёт непрозрачность изображения. При `0%` изображение становится полностью прозрачным, а при `100%` остаётся без изменений.

    ```css
    filter: opacity(50%);
    ```

- {{cssxref("filter-function/saturate", "saturate()")}}
  - : Регулирует насыщенность цветов. При `0%` изображение полностью обесцвечивается, при `100%` остаётся без изменений, а при значениях больше `100%` цвета становятся насыщеннее.

    ```css
    filter: saturate(200%);
    ```

- {{cssxref("filter-function/sepia", "sepia()")}}
  - : Придаёт изображению оттенки сепии. При `100%` эффект проявляется в полной мере, а при `0%` изображение остаётся без изменений.

    ```css
    filter: sepia(100%);
    ```

### Сочетание функций

Можно сочетать любое количество функций. Фильтры применяются в порядке записи. В следующем примере сначала увеличивается контрастность изображения, а затем его яркость.

```css
filter: contrast(175%) brightness(103%);
```

### Интерполяция

При анимации свойства `filter` браузер сравнивает начальный и конечный списки фильтров. Если оба списка содержат одинаковые функции в одном и том же порядке и в них нет значений {{cssxref("url_value", "&lt;url&gt;")}}, браузер {{Glossary("interpolation", "интерполирует")}} значения каждой пары одноимённых функций по правилам, определённым для этой функции.

Если списки разной длины, браузер копирует недостающие функции из конца длинного списка в конец короткого. Для каждой добавленной функции используется начальное значение, при котором изображение не меняется. Затем браузер интерполирует соответствующие пары функций. Если функции не совпадают по типу или порядку либо в списке есть `url()`, используется дискретная интерполяция.

## Формальное определение

{{cssinfo}}

## Формальный синтаксис

{{csssyntax}}

## Примеры

### Применение функций фильтрации

В этом примере свойство `filter` применяется ко второму изображению. Фильтры частично обесцвечивают и размывают как само изображение, так и его рамку.

```css
img {
  border: 5px solid yellow;
}
/* Обесцвечиваем второе изображение на 40% и размываем его на 5 пикселей */
img:nth-of-type(2) {
  filter: grayscale(0.4) blur(5px);
}
```

```html
<img src="pencil.jpg" alt="Карандаш с ластиком на бланке ответов" />
<img src="pencil.jpg" alt="Тот же карандаш и бланк с приглушёнными цветами. Изображение и рамка размыты" />
```

{{EmbedLiveSample("Применение функций фильтрации", "100%", "229px")}}

### Повторное применение функции

Функции фильтрации применяются в порядке записи. Одну и ту же функцию можно использовать несколько раз.

```css
#MDN-logo {
  border: 1px solid blue;
  filter: drop-shadow(5px 5px 0 red) hue-rotate(180deg)
    drop-shadow(5px 5px 0 red);
}
```

```html hidden
<svg
  id="MDN-logo"
  xmlns="http://www.w3.org/2000/svg"
  viewBox="0 0 361 104.2"
  xml:space="preserve"
  role="img">
  <title>MDN Web Docs</title>
  <path
    d="M197.6 73.2h-17.1v-5.5h3.8V51.9c0-3.7-.7-6.3-2.1-7.9-1.4-1.6-3.3-2.3-5.7-2.3-3.2 0-5.6 1.1-7.2 3.4s-2.4 4.6-2.5 6.9v15.6h6v5.5h-17.1v-5.5h3.8V51.9c0-3.8-.7-6.4-2.1-7.9-1.4-1.5-3.3-2.3-5.6-2.3-3.2 0-5.5 1.1-7.2 3.3-1.6 2.2-2.4 4.5-2.5 6.9v15.8h6.9v5.5h-20.2v-5.5h6V42.4h-6.1v-5.6h13.4v6.4c1.2-2.1 2.7-3.8 4.7-5.2 2-1.3 4.4-2 7.3-2s5.3.7 7.5 2.1c2.2 1.4 3.7 3.5 4.5 6.4 1.1-2.5 2.7-4.5 4.9-6.1s4.8-2.4 7.9-2.4c3.5 0 6.5 1.1 8.9 3.3s3.7 5.6 3.7 10.2v18.2h6.1v5.5zm42.5 0h-13.2V66c-1.2 2.2-2.8 4.1-4.9 5.6-2.1 1.6-4.8 2.4-8.3 2.4-4.8 0-8.7-1.6-11.6-4.9-2.9-3.2-4.3-7.7-4.3-13.3 0-5 1.3-9.6 4-13.7 2.6-4.1 6.9-6.2 12.8-6.2s9.8 2.2 12.3 6.5V22.7h-8.6v-5.6h15.8v50.6h6v5.5zm-13.3-16.8V52c-.1-3-1.2-5.5-3.2-7.3s-4.4-2.8-7.2-2.8c-3.6 0-6.3 1.3-8.2 3.9-1.9 2.6-2.8 5.8-2.8 9.6 0 4.1 1 7.3 3 9.5s4.5 3.3 7.4 3.3c3.2 0 5.8-1.3 7.8-3.8 2.1-2.6 3.1-5.3 3.2-8zm61.5 16.8H269v-5.5h6V51.9c0-3.7-.7-6.3-2.2-7.9-1.4-1.6-3.4-2.3-5.7-2.3-3.1 0-5.6 1-7.4 3s-2.8 4.4-2.9 7v15.9h6v5.5h-19.3v-5.5h6V42.4h-6.2v-5.6h13.6V43c2.6-4.6 6.8-6.9 12.7-6.9 3.6 0 6.7 1.1 9.2 3.3s3.7 5.6 3.7 10.2v18.2h6v5.4h-.2z"></path>
  <g fill="blue">
    <path
      d="M42 .2 13.4 92.3H1.7L30.2.2H42zM52.4.2v92.1H42V.2h10.4zm40.3 0L64.2 92.3H52.5L81 .2h11.7zM103.1.2v92.1H92.7V.2h10.4zM294 95h67v8.8h-67V95z"></path>
  </g>
</svg>
```

{{EmbedLiveSample("Повторное применение функции", "100%", "229px")}}

Хотя в обоих вызовах `drop-shadow()` указан красный цвет, тени получаются разного цвета. Функция `hue-rotate()` меняет оттенок первой тени. Вторая тень появляется после вызова `hue-rotate()` и остаётся красной.

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- {{cssxref("backdrop-filter")}}
- {{cssxref("mask")}}
- SVG-атрибут {{SVGAttr("filter")}}
- [Модуль CSS «Композиция и смешивание»](/ru/docs/Web/CSS/Guides/Compositing_and_blending), в том числе свойства {{cssxref("background-blend-mode")}} и {{cssxref("mix-blend-mode")}}
- [SVG](/ru/docs/Web/SVG), в том числе элемент {{SVGElement("filter")}} и атрибут {{SVGAttr("filter")}}
- [Применение эффектов SVG к содержимому HTML](/ru/docs/Web/SVG/Guides/Applying_SVG_effects_to_HTML_content)
