---
title: CSS-функция `color-mix()`
short-title: color-mix()
slug: Web/CSS/Reference/Values/color_value/color-mix
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

Функциональная нотация **`color-mix()`** принимает одно или несколько значений {{cssxref("&lt;color&gt;")}} и возвращает результат их смешивания в заданном цветовом пространстве в заданных пропорциях.

## Синтаксис

```css
/* Полярное цветовое пространство */
color-mix(in hsl, hsl(200 50 80), coral)
color-mix(in hsl, hsl(200 50 80) 20%, coral 80%)

/* Прямоугольное цветовое пространство */
color-mix(in srgb, plum, #123456)
color-mix(in lab, plum 60%, #123456 50%)

/* С методом интерполяции оттенка */
color-mix(in lch increasing hue, hsl(200deg 50% 80%), coral)
color-mix(in lch longer hue, hsl(200deg 50% 80%) 44%, coral 16%)

/* Со списком цветов */
color-mix(in oklab, teal)
color-mix(in oklab, teal 20%, olive 30%, blue 50%)
color-mix(in oklab, teal, olive, blue, purple)
```

### Параметры

Функция `color-mix( <color-interpolation-method>? , [ <color> && <percentage [0,100]>? ]#)` принимает следующие параметры:

- {{CSSXref("&lt;color-interpolation-method&gt;")}} {{optional_inline}}
  - : Задаёт метод интерполяции, по которому смешиваются цвета. Состоит из ключевого слова `in`, за которым следует {{glossary("color space", "цветовое пространство")}} (одно из перечисленных в [формальном синтаксисе](#формальный_синтаксис), по умолчанию `oklab`), и необязательного {{CSSXref("&lt;hue-interpolation-method&gt;")}}, который по умолчанию равен `shorter hue`.

- {{CSSXref("&lt;color&gt;")}}
  - : Смешиваемый цвет; может быть любым допустимым значением `<color>`.

- {{CSSXref("&lt;percentage&gt;")}} {{optional_inline}}
  - : Процентное значение, задающее долю соответствующего цвета в смеси; может быть любым значением `<percentage>` от `0%` до `100%` включительно.

### Возвращаемое значение

Значение `<color>` — результат смешивания цветов в заданном `<color-space>`, в указанных пропорциях и с указанным направлением изменения оттенка.

## Описание

Функция `color-mix()` позволяет смешивать одно или несколько значений {{cssxref("&lt;color&gt;")}} любого типа в определённой пропорции и в заданном цветовом пространстве, используя более короткий или более длинный путь интерполяции оттенка. Браузеры поддерживают множество цветовых пространств, поэтому с помощью `color-mix()` можно смешивать самые разные цвета, не ограничиваясь пространством sRGB.

{{EmbedGHLiveSample("css-examples/tools/color-mixer/", '100%', 400)}}

В этой демонстрации можно выбрать два цвета, `color-one` и `color-two`, и смешать их, при желании задав процентную долю каждого цвета, цветовое пространство, в котором они смешиваются, и метод интерполяции. Исходные цвета показаны по краям, а результат смешивания — посередине. Чтобы изменить цвет, нажмите на него и выберите новый в появившейся палитре. Процентные доли цветов меняются ползунками, а цветовое пространство — в выпадающем списке.

### Выбор цветового пространства

Чтобы получить нужный результат, важно правильно выбрать цветовое пространство. При смешивании одних и тех же цветов разные пространства могут подходить лучше или хуже в зависимости от задачи интерполяции.

- Если нужен результат, как при физическом смешивании цветного света, подойдёт пространство CIE XYZ или srgb-linear, поскольку они линейны по интенсивности света.
- Если цвета должны располагаться перцептивно равномерно (например, в градиенте), подойдут пространства Oklab (и более старое Lab), поскольку они спроектированы как перцептивно равномерные.
- Если нужно избежать «посерения» при смешивании, то есть сохранить максимальную насыщенность на всём переходе, хорошо работают пространства Oklch (и более старое LCH).
- Используйте sRGB, только если нужно воспроизвести поведение конкретного устройства или программы, работающих в sRGB. Пространство sRGB не является ни линейным по свету, ни перцептивно равномерным, и даёт худшие результаты, например слишком тёмные или сероватые смеси.

### Метод интерполяции цвета

{{CSSXref("&lt;color-interpolation-method&gt;")}} задаёт метод интерполяции, по которому смешиваются цвета. Он состоит из ключевого слова `in` и цветового пространства, в котором нужно смешивать цвета.
Цветовое пространство должно быть одним из перечисленных в [формальном синтаксисе](#формальный_синтаксис). В зависимости от выбранного пространства можно дополнительно указать, по какому пути — более длинному или более короткому — должен смешиваться оттенок.

К категории [`<rectangular-color-space>`](/ru/docs/Web/CSS/Reference/Values/color-interpolation-method#rectangular-color-space) относятся [`srgb`](/ru/docs/Glossary/Color_space#srgb), [`srgb-linear`](/ru/docs/Glossary/Color_space#srgb-linear), [`display-p3`](/ru/docs/Glossary/Color_space#display-p3), [`a98-rgb`](/ru/docs/Glossary/Color_space#a98-rgb), [`prophoto-rgb`](/ru/docs/Glossary/Color_space#prophoto-rgb), [`rec2020`](/ru/docs/Glossary/Color_space#rec2020), [`lab`](/ru/docs/Glossary/Color_space#cielab_color_spaces), [`oklab`](/ru/docs/Glossary/Color_space#oklab), [`xyz`](/ru/docs/Glossary/Color_space#xyz_color_spaces), [`xyz-d50`](/ru/docs/Glossary/Color_space#xyz) и [`xyz-d65`](/ru/docs/Glossary/Color_space#xyz-d50).

К категории `<polar-color-space>` относятся [`hsl`](/ru/docs/Web/CSS/Reference/Values/color_value/hsl), [`hwb`](/ru/docs/Web/CSS/Reference/Values/color_value/hwb), [`lch`](/ru/docs/Web/CSS/Reference/Values/color_value/lch) и [`oklch`](/ru/docs/Web/CSS/Reference/Values/color_value/oklch). После названия такого пространства можно указать {{CSSXref("&lt;hue-interpolation-method&gt;")}}. По умолчанию это `shorter hue`, но можно задать и `longer hue`, `increasing hue` или `decreasing hue`.

### Цветовое пространство и метод интерполяции по умолчанию

Если цветовое пространство не указано, цвета смешиваются в пространстве `oklab`.

Следующие два объявления эквивалентны:

```css
background-color: color-mix(red, blue);
background-color: color-mix(in oklab, red, blue);
```

В полярных цветовых пространствах, например `oklch`, метод интерполяции оттенка по умолчанию — `shorter hue`. Следующие два объявления эквивалентны:

```css
background-color: color-mix(in oklch, red, blue);
background-color: color-mix(in oklch shorter hue, red, blue);
```

### Процентные доли цветов

Для каждого цвета можно указать значение `<percentage>` от `0%` до `100%`, задающее долю этого цвета в смеси. Если сумма указанных процентов не равна `100%`, значения нормализуются.

При смешивании двух цветов их процентные доли (обозначим их `p1` и `p2`) нормализуются так:

- Если `p1` и `p2` оба не указаны, то `p1 = p2 = 50%`.
- Если не указано `p1`, то `p1 = 100% - p2`.
- Если не указано `p2`, то `p2 = 100% - p1`.
- Если `p1 = p2 = 0%`, функция недействительна.
- Если `p1 + p2 ≠ 100%`, то `p1' = p1 / (p1 + p2)` и `p2' = p2 / (p1 + p2)`, где `p1'` и `p2'` — результаты нормализации.
  - Если `p1 + p2 < 100%`, к итоговому цвету применяется множитель альфа-канала, равный `p1 + p2`. Это похоже на смешивание с [`transparent`](/ru/docs/Web/CSS/Reference/Values/named-color#transparent) в доле `pt = 100% - p1 - p2`.

## Формальный синтаксис

{{CSSSyntax}}

## Примеры

### Смешивание двух цветов

В этом примере красный цвет `#a71e14`, взятый в разных пропорциях, смешивается с белым, для которого процент не указан. Чем больше доля `#a71e14` в смеси, тем краснее и менее белым получается итоговый цвет.

#### HTML

```html
<ul>
  <li>0%</li>
  <li>25%</li>
  <li>50%</li>
  <li>75%</li>
  <li>100%</li>
  <li></li>
</ul>
```

#### CSS

Функция `color-mix()` добавляет красный в возрастающих долях, вплоть до 100%. В шестом элементе {{htmlelement("li")}} процент не указан ни для одного из цветов.

```css hidden
ul {
  display: flex;
  list-style-type: none;
  font-size: 150%;
  gap: 10px;
  border: 2px solid;
  padding: 10px;
}

li {
  padding: 10px;
  flex: 1;
  box-sizing: border-box;
  font-family: monospace;
  outline: 3px solid #a71e14;
  text-align: center;
}
```

```css
li:nth-child(1) {
  background-color: color-mix(in oklab, #a71e14 0%, white);
}

li:nth-child(2) {
  background-color: color-mix(in oklab, #a71e14 25%, white);
}

li:nth-child(3) {
  background-color: color-mix(in oklab, #a71e14 50%, white);
}

li:nth-child(4) {
  background-color: color-mix(in oklab, #a71e14 75%, white);
}

li:nth-child(5) {
  background-color: color-mix(in oklab, #a71e14 100%, white);
}

li:nth-child(6) {
  background-color: color-mix(in oklab, #a71e14, white);
}
```

#### Результат

{{EmbedLiveSample("смешивание_двух_цветов", "100%", 120)}}

Суммарная доля обоих цветов в функции `color-mix()` равна 100%, даже если указанные разработчиком значения в сумме дают другое число. В этом примере процент задан только для одного цвета, поэтому второму неявно присваивается такая доля, чтобы в сумме получилось 100%. В последнем элементе {{htmlelement("li")}}, где проценты не заданы ни для одного цвета, оба получают по 50%.

### Смешивание списка цветов

В этом примере в `color-mix()` передаётся список цветов. Функция принимает любое количество цветов, а не только два, и для каждого из них можно указать процентную долю.

#### HTML

```html
<ul>
  <li>1 цвет</li>
  <li>3 цвета с процентами</li>
  <li>4 цвета без процентов</li>
</ul>
```

#### CSS

Первый элемент {{htmlelement("li")}} смешивает один цвет — результатом будет сам этот цвет. Второй смешивает три цвета, доли которых в сумме дают 100%. Третий смешивает четыре цвета без процентов, поэтому каждый из них получает равную долю.

```css hidden
ul {
  display: flex;
  list-style-type: none;
  font-size: 150%;
  gap: 10px;
  border: 2px solid;
  padding: 10px;
}

li {
  padding: 10px;
  flex: 1;
  box-sizing: border-box;
  font-family: monospace;
  text-align: center;
}
```

```css
li:nth-child(1) {
  background-color: color-mix(in oklab, teal);
}

li:nth-child(2) {
  background-color: color-mix(in oklab, teal 20%, olive 30%, blue 50%);
}

li:nth-child(3) {
  background-color: color-mix(in oklab, teal, olive, blue, purple);
}
```

```css hidden
@supports not (color: color-mix(in oklab, red, white, blue)) {
  body::before {
    content: "Ваш браузер не поддерживает списки цветов в функции color-mix().";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### Результат

{{EmbedLiveSample("смешивание_списка_цветов", "100%", 180)}}

### Добавление прозрачности

В этом примере функция `color-mix()` используется, чтобы сделать цвет прозрачнее: любой цвет смешивается с [`transparent`](/ru/docs/Web/CSS/Reference/Values/named-color#transparent).

#### HTML

```html
<ul>
  <li>0%</li>
  <li>25%</li>
  <li>50%</li>
  <li>75%</li>
  <li>100%</li>
  <li></li>
</ul>
```

#### CSS

Функция `color-mix()` добавляет в возрастающих долях красный цвет (`red`), объявленный в [пользовательском свойстве](/ru/docs/Web/CSS/Reference/Properties/--*) `--base` на {{cssxref(":root")}}. В шестом элементе {{htmlelement("li")}} процент не указан, поэтому итоговый цвет вдвое прозрачнее цвета `--base`. Чтобы прозрачность была заметна, у {{htmlelement("ul")}} задан полосатый фон.

```css hidden
ul {
  display: flex;
  list-style-type: none;
  font-size: 150%;
  gap: 10px;
  border: 2px solid;
  padding: 10px;
}

li {
  padding: 10px;
  flex: 1;
  box-sizing: border-box;
  font-family: monospace;
  outline: 1px solid var(--base);
  text-align: center;
}
```

```css
:root {
  --base: red;
}

ul {
  background: repeating-linear-gradient(
    45deg,
    chocolate 0px 2px,
    white 2px 12px
  );
}

li:nth-child(1) {
  background-color: color-mix(in srgb, var(--base) 0%, transparent);
}

li:nth-child(2) {
  background-color: color-mix(in srgb, var(--base) 25%, transparent);
}

li:nth-child(3) {
  background-color: color-mix(in srgb, var(--base) 50%, transparent);
}

li:nth-child(4) {
  background-color: color-mix(in srgb, var(--base) 75%, transparent);
}

li:nth-child(5) {
  background-color: color-mix(in srgb, var(--base) 100%, transparent);
}

li:nth-child(6) {
  background-color: color-mix(in srgb, var(--base), transparent);
}
```

#### Результат

{{EmbedLiveSample("добавление_прозрачности", "100%", 120)}}

Так с помощью `color-mix()` можно добавить прозрачность любому цвету, даже если он уже непрозрачен не полностью (значение альфа-канала < 1). Однако сделать полупрозрачный цвет полностью непрозрачным с помощью `color-mix()` нельзя. Для этого используйте [относительный цвет](/ru/docs/Web/CSS/Guides/Colors/Using_relative_colors) с одной из [цветовых функций](/ru/docs/Web/CSS/Guides/Colors) CSS. Относительные цвета позволяют изменить значение любого цветового канала, в том числе увеличить значение альфа-канала, чтобы цвет стал полностью непрозрачным.

### Интерполяция оттенка в color-mix()

В этом примере показаны методы интерполяции оттенка, доступные в функции `color-mix()`. При [интерполяции](/ru/docs/Web/CSS/Reference/Values/color_value#интерполяция) оттенка итоговый оттенок лежит между оттенками смешиваемых цветов. Его значение зависит от того, по какому пути вокруг цветового круга идёт интерполяция.

Подробнее см. {{cssxref("&lt;hue-interpolation-method&gt;")}}.

```html hidden
<p>longer</p>
<ul>
  <li>100%</li>
  <li>80%</li>
  <li>60%</li>
  <li>40%</li>
  <li>20%</li>
  <li>0%</li>
</ul>
<p>shorter</p>
<ul>
  <li>100%</li>
  <li>80%</li>
  <li>60%</li>
  <li>40%</li>
  <li>20%</li>
  <li>0%</li>
</ul>
<p>increasing</p>
<ul>
  <li>100%</li>
  <li>80%</li>
  <li>60%</li>
  <li>40%</li>
  <li>20%</li>
  <li>0%</li>
</ul>
<p>decreasing</p>
<ul>
  <li>100%</li>
  <li>80%</li>
  <li>60%</li>
  <li>40%</li>
  <li>20%</li>
  <li>0%</li>
</ul>
```

#### CSS

Метод интерполяции `shorter hue` идёт по более короткому пути вокруг цветового круга, а `longer hue` — по более длинному. При `increasing hue` значение оттенка возрастает, а при `decreasing hue` — убывает. Мы смешиваем два значения {{cssxref("named-color")}}, получая ряд промежуточных цветов `lch()`, которые различаются в зависимости от выбранного пути вокруг цветового круга. Смешиваются цвета `red`, `blue` и `yellow`, оттенки которых в LCH равны примерно 41deg, 301deg и 100deg соответственно.

Чтобы не повторять код, мы используем [пользовательские свойства CSS](/ru/docs/Web/CSS/Reference/Properties/--*) для обоих цветов и для метода интерполяции, задавая им разные значения на каждом {{htmlelement("ul")}}.

```css hidden
body {
  font-family: monospace;
}
ul {
  display: flex;
  list-style-type: none;
  font-size: 150%;
  gap: 10px;
  padding: 10px;
  margin: 0;
}

li {
  padding: 10px;
  flex: 1;
  outline: 1px solid var(--base);
  text-align: center;
}
```

```css
ul:nth-of-type(1) {
  --distance: longer; /* шаг оттенка — 52 градуса вверх */
  --base: red;
  --mixin: blue;
}
ul:nth-of-type(2) {
  /* шаг оттенка — 20 градусов вниз */
  --distance: shorter;
  --base: red;
  --mixin: blue;
}
ul:nth-of-type(3) {
  /* шаг оттенка — 40 градусов вверх */
  --distance: increasing;
  --base: yellow;
  --mixin: blue;
}
ul:nth-of-type(4) {
  /* шаг оттенка — 32 градуса вниз */
  --distance: decreasing;
  --base: yellow;
  --mixin: blue;
}

li:nth-child(1) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 100%,
    var(--mixin)
  );
}

li:nth-child(2) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 80%,
    var(--mixin)
  );
}

li:nth-child(3) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 60%,
    var(--mixin)
  );
}

li:nth-child(4) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 40%,
    var(--mixin)
  );
}

li:nth-child(5) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 20%,
    var(--mixin)
  );
}

li:nth-child(6) {
  background-color: color-mix(
    in lch var(--distance) hue,
    var(--base) 0%,
    var(--mixin)
  );
}
```

#### Результат

{{EmbedLiveSample("интерполяция_оттенка_в_color-mix", "100%", 440)}}

При `longer hue` шаг между цветами всегда такой же или больше, чем при `shorter hue`. Используйте `increasing hue` или `decreasing hue`, когда направление изменения оттенка важнее, чем расстояние между значениями.

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- {{CSSXref("&lt;color&gt;")}}
- {{CSSXref("&lt;color-interpolation-method&gt;")}}
- {{cssxref("hue")}}
- [Относительные цвета в CSS](/ru/docs/Web/CSS/Guides/Colors/Using_relative_colors)
