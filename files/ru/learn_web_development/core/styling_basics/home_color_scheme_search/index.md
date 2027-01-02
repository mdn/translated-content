---
title: "Задание: стилизация приложения для поиска цветовых схем дома"
short-title: "Задание: стилизация поиска цветовых схем"
slug: Learn_web_development/Core/Styling_basics/Home_color_scheme_search
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Tables", "Learn_web_development/Core/Styling_basics/Debugging_CSS", "Learn_web_development/Core/Styling_basics")}}

В последнем задании модуля [«Основы стилизации»](/ru/docs/Learn_web_development/Core/Styling_basics) представлен макет интерфейса «приложения для поиска цветов для дома»: пользователь вводит цвет и получает набор его вариаций вместе с примерами цветовых схем. Задача — стилизовать предложенные форму, таблицу и кнопки управления, а также добиться правильного отображения изображений.

> [!NOTE]
> Тонированные изображения, используемые в этом задании, адаптированы из оригинала, доступного на Flickr: [Chic Living Room](https://flickr.com/photos/145464578@N08/28362250492/), опубликованного [Houseology Interiors](https://flickr.com/photos/145464578@N08/) по лицензии [CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/deed.en).

## Отправная точка

Для начала нажмите кнопку **«Play»** в одной из панелей кода ниже, чтобы открыть предложенный пример в MDN Playground. Затем следуйте инструкциям из раздела [«Описание проекта»](#описание_проекта), чтобы правильно стилизовать страницу.

```html live-sample___app-start live-sample___app-finish
<section>
  <h1>Поиск цветов для дома</h1>
  <form>
    <div>
      <label for="color">Цвет для поиска:</label>
      <input type="text" id="color" name="color" value="розовый" />
    </div>
    <div>
      <label for="results-per-page">Результатов на странице:</label>
      <input
        type="text"
        id="results-per-page"
        name="results-per-page"
        value="4" />
    </div>
    <div>
      <button type="button">Отправить</button>
    </div>
  </form>
</section>
<hr />
<section>
  <h2>Результаты поиска</h2>
  <table>
    <caption>
      Образцы цветов и цветовых схем
    </caption>
    <thead>
      <tr>
        <th scope="col">Цвет</th>
        <th scope="col">Исходный цвет</th>
        <th scope="col">Теги</th>
        <th scope="col">Пример цветовой схемы</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Розовый</td>
        <td><code>rgb(255 192 203)</code></td>
        <td>розовый, бледный, светлый</td>
        <td>
          <img
            src="https://mdn.github.io/shared-assets/images/examples/learn/home-color-schemes/living-room-pink.png"
            alt="Изображение гостиной в розовой цветовой схеме" />
        </td>
      </tr>
      <tr>
        <td>Розовый Бейкера-Миллера</td>
        <td><code>rgb(255 145 175)</code></td>
        <td>розовый, бледный, яркий</td>
        <td>
          <img
            src="https://mdn.github.io/shared-assets/images/examples/learn/home-color-schemes/living-room-baker-miller-pink.png"
            alt="Изображение гостиной в цветовой схеме розового Бейкера-Миллера" />
        </td>
      </tr>
      <tr>
        <td>Ярко-розовый</td>
        <td><code>rgb(255 105 180)</code></td>
        <td>розовый, яркий, насыщенный</td>
        <td>
          <img
            src="https://mdn.github.io/shared-assets/images/examples/learn/home-color-schemes/living-room-hotpink.png"
            alt="Изображение гостиной в ярко-розовой цветовой схеме" />
        </td>
      </tr>
      <tr>
        <td>Фуксия</td>
        <td><code>rgb(255 0 255)</code></td>
        <td>розовый, средний, яркий</td>
        <td>
          <img
            src="https://mdn.github.io/shared-assets/images/examples/learn/home-color-schemes/living-room-fuchsia.png"
            alt="Изображение гостиной в цветовой схеме фуксии" />
        </td>
      </tr>
    </tbody>
  </table>
  <div class="controls">
    <button disabled>Назад</button>
    <p>Показана страница 1 из 20</p>
    <button>Далее</button>
  </div>
</section>
```

```css live-sample___app-start
* {
  box-sizing: border-box;
}

html {
  font-family: "Helvetica", "Arial", sans-serif;
}

body {
  margin: 0 10px;
}

hr {
  margin: 3em 0;
}

h2 {
  margin-top: 0;
}

/* Раскладка элементов управления «назад/далее» */

.controls {
  display: flex;
  padding: 10px 0;
  justify-content: space-between;
  align-items: center;
}

/* Стилизация формы и кнопок */

form div {
  display: flex;
  align-items: center;
  gap: 2em;
  margin-bottom: 1em;
}

label {
  text-align: right;
  flex: 1;
}

input {
  flex: 3;
}

/* Стилизация таблицы */

table img {
  width: 100%;
  height: 150px;
}
```

{{embedlivesample("app-start", "100%", 650)}}

## Описание проекта

Выполните шаги ниже, чтобы завершить проект: правильно задать размеры панели содержимого и добавить требуемое оформление.

### Добавление сброса стилей формы

Прежде всего добавьте стили «сброса» для элементов `<button>` и `<input>`, чтобы у них было одинаковое исходное состояние во всех браузерах.

А именно:

1. Сделайте так, чтобы они наследовали семейство шрифтов, заданное для остальной части страницы.
2. Задайте им размер шрифта `100%`.
3. Уберите все их внутренние и внешние отступы.

### Стилизация полей ввода формы

Задайте элементам `<input>`:

1. Сплошную границу толщиной `2px` цвета `#999999`.
2. Внутренний отступ `10px`.
3. Скруглённые углы радиусом `5px`.

### Стилизация кнопок

Задайте элементам `<button>`:

1. Отсутствие границы.
2. Цвет фона `black` и цвет текста `white`.
3. Скруглённые углы радиусом `5px`.
4. Вертикальный внутренний отступ `10px` и горизонтальный внутренний отступ `2em`.
5. Цвет фона `#666666` при наведении или фокусе.
6. Цвет фона `#aaaaaa` в отключённом состоянии.

### Стилизация таблицы

Теперь нужно добавить таблице стилизацию по лучшим практикам, изученным ранее в модуле, а также несколько дополнительных штрихов.

А именно:

1. Задайте таблице фиксированную раскладку, ширину `100%` и схлопнутые границы.
2. Сделайте верхнюю и нижнюю границы таблицы толщиной `1px`, сплошными и цвета `#999999`.
3. Задайте ячейкам заголовка таблицы и обычным ячейкам внутренний отступ `0.6em` и выровняйте их содержимое по вертикали по верхнему краю ячеек.
4. Задайте ячейкам заголовка таблицы нижнюю границу толщиной `1px`, сплошную и цвета `#999999`.
5. Задайте всем столбцам таблицы ширину `20%`, кроме четвёртого столбца, ширина которого должна быть `40%`.
6. В теле таблицы четыре строки. Вторая ячейка каждой из этих строк содержит текст цвета в формате `rgb()`. Задайте каждой из этих ячеек цвет фона, соответствующий её тексту.
7. Создайте полосы зебры: задайте каждой нечётной строке цвет фона `#eeeeee`, только внутри тела таблицы.
8. Задайте подписи таблицы внутренний отступ `1em`, курсивное начертание шрифта и межбуквенный интервал `1px`.

### Исправление отображения изображений

На этом этапе с изображениями в таблице есть проблема: каждому изображению задана ширина `100%` от ширины ячейки таблицы, в которой оно находится, и фиксированная высота `150px`, потому что строки таблицы не должны становиться слишком высокими. Однако из-за этого исказилось соотношение сторон изображений, и они выглядят немного сплющенными.

Нужно стилизовать изображения так, чтобы:

1. Они отображались со своим исходным соотношением сторон, но часть изображения обрезалась, чтобы оно по-прежнему помещалось в размеры элементов `<img>`.
2. Была видна нижняя часть изображения, а верхняя часть обрезалась.

## Советы и подсказки

- HTML никак изменять не нужно.

## Пример

Готовый проект должен выглядеть так:

{{EmbedLiveSample("app-finish", "100%", 700)}}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Возможное решение может выглядеть так:

```css live-sample___app-finish
* {
  box-sizing: border-box;
}

html {
  font-family: "Helvetica", "Arial", sans-serif;
}

body {
  margin: 0 10px;
}

hr {
  margin: 3em 0;
}

h2 {
  margin-top: 0;
}

/* Раскладка элементов управления «назад/далее» */

.controls {
  display: flex;
  padding: 10px 0;
  justify-content: space-between;
  align-items: center;
}

/* Стилизация формы и кнопок */

form div {
  display: flex;
  align-items: center;
  gap: 2em;
  margin-bottom: 1em;
}

label {
  text-align: right;
  flex: 1;
}

/* Решение: добавить сброс стилей формы */

button,
input {
  font-family: inherit;
  font-size: 100%;
  padding: 0;
  margin: 0;
}

input {
  flex: 3;
  /* Решение: стилизация полей ввода формы */
  border: 2px solid #999999;
  padding: 10px;
  border-radius: 5px;
}

/* Решение: стилизация кнопок */

button {
  background-color: black;
  border: none;
  color: white;
  border-radius: 5px;
  padding: 10px 2em;
}

button:hover,
button:focus {
  background-color: #666666;
}

button:disabled {
  background-color: #aaaaaa;
}

/* Стилизация таблицы */

table img {
  width: 100%;
  height: 150px;
  /* Решение: исправление отображения изображений */
  object-fit: cover;
  object-position: bottom;
}

/* Решение: стилизация таблицы */

table {
  table-layout: fixed;
  width: 100%;
  border-collapse: collapse;
  border-top: 1px solid #999999;
  border-bottom: 1px solid #999999;
}

th,
td {
  vertical-align: top;
  padding: 0.6em;
}

th {
  border-bottom: 1px solid #999999;
}

/* Ширину остальных столбцов не нужно указывать
   явно: у 4-го столбца задана ширина 40%, а
   оставшиеся 60% будут поровну распределены
   между остальными столбцами (по 20% каждому) */
tr :nth-of-type(4) {
  width: 40%;
}

/* Решение: задать цвета фона для ячеек «Исходный цвет» */

tr:nth-of-type(1) td:nth-of-type(2) {
  background-color: pink;
}

tr:nth-of-type(2) td:nth-of-type(2) {
  background-color: rgb(255 145 175);
}

tr:nth-of-type(3) td:nth-of-type(2) {
  background-color: hotpink;
}

tr:nth-of-type(4) td:nth-of-type(2) {
  background-color: magenta;
}

tbody tr:nth-child(odd) {
  background-color: #eeeeee;
}

caption {
  padding: 1em;
  font-style: italic;
  letter-spacing: 1px;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Tables", "Learn_web_development/Core/Styling_basics/Debugging_CSS", "Learn_web_development/Core/Styling_basics")}}
