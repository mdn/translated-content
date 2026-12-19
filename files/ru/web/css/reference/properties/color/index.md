---
title: CSS-свойство `color`
short-title: color
slug: Web/CSS/Reference/Properties/color
l10n:
  sourceCommit: 880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6
---

[CSS](/ru/docs/Web/CSS)-свойство **`color`** задаёт основной [цвет](/ru/docs/Web/CSS/Reference/Values/color_value) текста элемента и его [текстовых декораций](/ru/docs/Web/CSS/Reference/Properties/text-decoration), а также определяет значение [`currentColor`](/ru/docs/Web/CSS/Reference/Values/color_value#currentcolor_ключевое_слово). `currentColor` можно использовать как косвенное значение в _других_ свойствах; кроме того, оно является значением по умолчанию для других свойств, связанных с цветом, например {{cssxref("border-color")}}.

Обзор использования цвета в HTML приведён в статье [Применение цвета к HTML-элементам с помощью CSS](/ru/docs/Web/CSS/Guides/Colors/Applying_color).

{{InteractiveExample("CSS Demo: color")}}

```css interactive-example-choice
color: rebeccapurple;
```

```css interactive-example-choice
color: #00a400;
```

```css interactive-example-choice
color: rgb(214 122 127);
```

```css interactive-example-choice
color: hsl(30deg 82% 43%);
```

```css interactive-example-choice
color: hsl(237deg 74% 33% / 61%);
```

```css interactive-example-choice
color: hwb(152deg 0% 58% / 70%);
```

```html interactive-example
<section id="default-example">
  <div class="example-container">
    <p id="example-element">
      London. Michaelmas term lately over, and the Lord Chancellor sitting in
      Lincoln's Inn Hall. Implacable November weather.
    </p>
  </div>
</section>
```

```css interactive-example
#example-element {
  font-size: 1.5em;
}

.example-container {
  background-color: white;
  padding: 10px;
}
```

## Синтаксис

```css
/* Ключевое слово */
color: currentColor;

/* Значения <named-color> */
color: red;
color: orange;
color: tan;
color: rebeccapurple;

/* Значения <hex-color> */
color: #090;
color: #009900;
color: #090a;
color: #009900aa;

/* Значения <rgb()> и устаревшие значения <rgba()> */
color: rgb(34, 12, 64);
color: rgb(34, 12, 64, 0.6);
color: rgba(34, 12, 64, 0.6);
color: rgb(34 12 64 / 0.6);
color: rgba(34 12 64 / 0.6);
color: rgb(34.6 12 64 / 60%);
color: rgba(34.6 12 64 / 60%);

/* Значения <hsl()> и устаревшие значения <hsla()> */
color: hsl(30, 100%, 50%);
color: hsl(30, 100%, 50%, 0.6);
color: hsla(30, 100%, 50%, 0.6);
color: hsl(30 100% 50% / 0.6);
color: hsla(30 100% 50% / 0.6);
color: hsl(30.2 100% 50% / 60%);
color: hsla(30.2 100% 50% / 60%);

/* Значения <hwb()> */
color: hwb(90 10% 10%);
color: hwb(90 10% 10% / 0.5);
color: hwb(90deg 10% 10%);
color: hwb(1.5708rad 60% 0%);
color: hwb(0.25turn 0% 40% / 50%);

/* Глобальные значения */
color: inherit;
color: initial;
color: revert;
color: revert-layer;
color: unset;
```

### Значения

Свойство задаётся одним значением из следующего списка:

- {{cssxref("&lt;color&gt;")}}
  - : Задаёт цвет текстовых и декоративных частей элемента.
- [`currentColor`](/ru/docs/Web/CSS/Reference/Values/color_value#currentcolor_ключевое_слово)
  - : Задаёт цвет, равный значению свойства `color` элемента. Однако если `currentColor` указано в качестве значения самого свойства `color`, оно обрабатывается как `inherit`.

## Доступность

Важно, чтобы коэффициент контрастности между цветом текста и цветом фона, на котором он расположен, был достаточно высоким: тогда люди со слабым зрением смогут прочитать содержимое страницы.

Коэффициент цветовой контрастности определяется сравнением яркости цвета текста и цвета фона. Чтобы соответствовать действующему [Руководству по доступности веб-контента (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/), для основного текста требуется соотношение 4.5:1, а для крупного текста, например заголовков, — 3:1. Крупным считается текст размером от 18.66px с [полужирным](/ru/docs/Web/CSS/Reference/Properties/font-weight) или более жирным начертанием либо текст размером от 24px.

- [WebAIM: Color Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [MDN: пояснения к WCAG, руководство 1.4](/ru/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.4_make_it_easier_for_users_to_see_and_hear_content_including_separating_foreground_from_background)
- [Understanding Success Criterion 1.4.3 | W3C Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html)

## Формальное определение

{{cssinfo}}

## Формальный синтаксис

{{csssyntax}}

## Примеры

### Красный текст

Все следующие способы делают текст абзаца красным:

```css
p {
  color: red;
}
p {
  color: #f00;
}
p {
  color: #ff0000;
}
p {
  color: rgb(255 0 0);
}
p {
  color: rgb(100% 0% 0%);
}
p {
  color: hsl(0 100% 50%);
}

/* Полупрозрачный на 50% */
p {
  color: #ff000080;
}
p {
  color: rgb(255 0 0 / 50%);
}
p {
  color: hsl(0 100% 50% / 50%);
}
```

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- Тип данных {{cssxref("&lt;color&gt;")}}
- Другие свойства, связанные с цветом: {{cssxref("background-color")}}, {{cssxref("border-color")}}, {{cssxref("outline-color")}}, {{cssxref("text-decoration-color")}}, {{cssxref("text-emphasis-color")}}, {{cssxref("text-shadow")}}, {{cssxref("caret-color")}}, {{cssxref("column-rule-color")}} и {{cssxref("print-color-adjust")}}
- SVG-атрибут {{SVGAttr("color")}}
- Функция {{CSSXref("color_value/color")}}
- [Применение цвета к HTML-элементам с помощью CSS](/ru/docs/Web/CSS/Guides/Colors/Applying_color)
- [WCAG: цветовой контраст](/ru/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast)
