---
title: Стилизация веб-форм
slug: Learn_web_development/Extensions/Forms/Styling_web_forms
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Extensions/Forms/Other_form_controls","Learn_web_development/Extensions/Forms/Advanced_form_styling","Learn_web_development/Extensions/Forms")}}

В предыдущих статьях мы показали, как создавать веб-формы на HTML. Теперь покажем, как стилизовать их с помощью [CSS](/ru/docs/Web/CSS).

<table>
  <tbody>
    <tr>
      <th scope="row">Предварительные требования:</th>
      <td>
        Базовое понимание
        <a href="/ru/docs/Learn_web_development/Core/Structuring_content">HTML</a> и
        <a href="/ru/docs/Learn_web_development/Core/Styling_basics">основ стилизации CSS</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Цель:</th>
      <td>
        Понять, в чём состоят трудности стилизации форм, и изучить некоторые
        базовые приёмы стилизации, которые вам пригодятся.
      </td>
    </tr>
  </tbody>
</table>

## Трудности стилизации виджетов форм

### История

В 1995 году [спецификация HTML 2](https://datatracker.ietf.org/doc/html/rfc1866) ввела элементы управления формы (их также называют «виджетами форм» или «элементами форм»). Но CSS появился только в конце 1996 года, и большинство браузеров стали поддерживать его лишь спустя несколько лет; поэтому в этот промежуток браузеры полагались на операционную систему при отрисовке виджетов форм.

Даже когда CSS стал доступен, производители браузеров сначала неохотно делали элементы форм стилизуемыми, потому что пользователи привыкли к внешнему виду своих браузеров. Но ситуация изменилась, и виджеты форм теперь в основном можно стилизовать, за несколькими исключениями.

### Типы виджетов

#### Легко стилизуемые

1. {{HTMLElement("form")}}
2. {{HTMLElement("fieldset")}} и {{HTMLElement("legend")}}
3. Однострочные текстовые элементы {{HTMLElement("input")}} (например, type text, url, email), кроме [`<input type="search">`](/en-US/docs/Web/HTML/Reference/Elements/input/search) (англ.).
4. Многострочный {{HTMLElement("textarea")}}
5. Кнопки (и {{HTMLElement("input")}}, и {{HTMLElement("button")}})
6. {{HTMLElement("label")}}
7. {{HTMLElement("output")}}

#### Сложнее стилизуемые

- Флажки и переключатели
- [`<input type="search">`](/en-US/docs/Web/HTML/Reference/Elements/input/search) (англ.)

Статья [Advanced form styling](/en-US/docs/Learn_web_development/Extensions/Forms/Advanced_form_styling) (англ.) показывает, как стилизовать эти элементы.

#### С внутренними частями, которые нельзя стилизовать одним только CSS

- [`<input type="color">`](/ru/docs/Web/HTML/Reference/Elements/input/color)
- Элементы, связанные с датой, например [`<input type="datetime-local">`](/ru/docs/Web/HTML/Reference/Elements/input/datetime-local)
- [`<input type="range">`](/ru/docs/Web/HTML/Reference/Elements/input/range)
- [`<input type="file">`](/ru/docs/Web/HTML/Reference/Elements/input/file)
  > [!NOTE]
  > Кнопку, которая открывает окно выбора файла, можно стилизовать с помощью {{cssxref("::file-selector-button")}}. Текст рядом с ней, который называет выбранный файл, стилизовать нельзя.
- Элементы, участвующие в создании выпадающих виджетов, включая {{HTMLElement("select")}}, {{HTMLElement("option")}}, {{HTMLElement("optgroup")}} и {{HTMLElement("datalist")}}.
  > [!NOTE]
  > Некоторые браузеры теперь поддерживают [настраиваемые элементы select](/en-US/docs/Learn_web_development/Extensions/Forms/Customizable_select) (англ.) — набор возможностей HTML и CSS, которые вместе позволяют полностью настраивать элементы `<select>` и их содержимое так же, как любые обычные элементы DOM.
- {{HTMLElement("progress")}} и {{HTMLElement("meter")}}

Например, календарь выбора даты и кнопку элемента <select>, которая по щелчку показывает список вариантов, нельзя стилизовать одним только CSS.

Статьи [Advanced form styling](/en-US/docs/Learn_web_development/Extensions/Forms/Advanced_form_styling) (англ.) и [«Как создавать собственные элементы управления формы»](/ru/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls) описывают, как стилизовать эти элементы.

> [!NOTE]
> Некоторые проприетарные псевдоэлементы CSS, например {{cssxref('::-moz-range-track')}}, позволяют стилизовать такие внутренние компоненты, но они неодинаковы в разных браузерах и потому не очень надёжны. Мы упомянем их позже.

## Стилизация простых виджетов форм

«Легко стилизуемые» виджеты из предыдущего раздела можно оформить приёмами из статей [Your first form](/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form) (англ.) и [основ стилизации CSS](/ru/docs/Learn_web_development/Core/Styling_basics). Есть и специальные селекторы — [UI-псевдоклассы](/en-US/docs/Learn_web_development/Extensions/Forms/UI_pseudo-classes) (англ.), — которые позволяют стилизовать элемент в зависимости от текущего состояния интерфейса.

В конце статьи мы разберём пример, но сначала рассмотрим несколько особенностей стилизации форм, о которых полезно знать.

### Шрифты и текст

Возможности CSS для шрифтов и текста легко применять к любому виджету (и да, с виджетами форм можно использовать {{cssxref("@font-face")}}). Однако поведение браузеров часто неодинаково. По умолчанию некоторые виджеты не наследуют {{cssxref("font-family")}} и {{cssxref("font-size")}} от родительских элементов. Многие браузеры вместо этого используют оформление системы по умолчанию. Чтобы внешний вид форм соответствовал остальному содержимому, можно добавить в таблицу стилей такие правила:

```css
button,
input,
select,
textarea {
  font-family: inherit;
  font-size: 100%;
}
```

Значение {{cssxref('inherit')}} заставляет свойство принять вычисленное значение того же свойства у родительского элемента, то есть унаследовать значение родителя.

Снимки экрана ниже показывают разницу. Слева — отрисовка по умолчанию элементов `<input type="text">`, `<input type="date">`, {{htmlelement('select')}}, {{htmlelement('textarea')}}, `<input type="submit">` и `<button>` в Chrome на macOS, с системным стилем шрифта платформы. Справа — те же элементы после применения приведённого выше правила.

![Элементы управления формы со шрифтами по умолчанию и с унаследованными шрифтами. По умолчанию одни типы используют шрифт с засечками, а другие — без засечек. Наследование должно изменить шрифты всех элементов на семейство шрифта родителя — в данном случае абзаца. Как ни странно, input типа submit не наследует шрифт родительского абзаца.](forms_fontfamily.png)

Значения по умолчанию различались по нескольким признакам. Наследование должно изменить их шрифты на семейство шрифта родителя — в данном случае на шрифт с засечками, заданный для родительского контейнера по умолчанию. Так и происходит, со странным исключением: `<input type="submit">` в Chrome не наследует шрифт родительского абзаца. Вместо этого он использует {{cssxref('font-family#Values', 'font-family: system-ui')}}. Это ещё одна причина использовать элементы `<button>`, а не соответствующие им типы input!

Много спорят о том, выглядят ли формы лучше с системными стилями по умолчанию или с собственными стилями, подобранными под содержимое. Это решение принимаете вы как дизайнер сайта или веб-приложения.

### Размеры блоков

Все текстовые поля полностью поддерживают свойства, связанные с блочной моделью CSS, такие как {{cssxref("width")}}, {{cssxref("height")}}, {{cssxref("padding")}}, {{cssxref("margin")}} и {{cssxref("border")}}. Однако, как и раньше, при отображении этих виджетов браузеры опираются на системные стили по умолчанию. Вам решать, как вписать их в содержимое. Если вы хотите сохранить естественный вид виджетов, будет немного сложнее задать им одинаковый размер.

**Так происходит потому, что у каждого виджета свои правила для границы, внутренних и внешних отступов.** Чтобы задать одинаковый размер нескольким разным виджетам, можно использовать свойство {{cssxref("box-sizing")}} вместе с согласованными значениями других свойств:

```css
input,
textarea,
select,
button {
  width: 150px;
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}
```

На снимке экрана ниже левый столбец показывает отрисовку по умолчанию элементов `<input type="radio">`, `<input type="checkbox">`, `<input type="range">`, `<input type="text">`, `<input type="date">`, {{htmlelement('select')}}, {{htmlelement('textarea')}}, `<input type="submit">` и {{htmlelement('button')}}. Правый столбец показывает те же элементы после применения приведённого выше правила. Обратите внимание: так можно добиться того, чтобы все элементы занимали одинаковое пространство, несмотря на правила платформы по умолчанию для каждого вида виджета.

![Влияние свойств блочной модели на большинство типов input.](boxmodel_formcontrols1.png)

На снимке может быть незаметно, что переключатели и флажки по-прежнему выглядят так же, но они центрированы в горизонтальном пространстве шириной 150px, которое задаёт свойство {{cssxref('width')}}. Другие браузеры могут не центрировать эти виджеты, но они соблюдают отведённое пространство.

### Размещение legend

Элемент {{HTMLElement("legend")}} можно стилизовать, но управлять его положением бывает непросто. По умолчанию он всегда располагается поверх верхней границы родительского элемента {{HTMLElement("fieldset")}}, ближе к левому верхнему углу. Чтобы поместить его в другое место, например внутрь fieldset или ближе к левому нижнему углу, нужно использовать позиционирование.

Рассмотрим следующий пример:

```html hidden live-sample___positioned-legend
<form>
  <fieldset>
    <legend>Choose all the vegetables you like to eat</legend>
    <ul>
      <li>
        <label for="carrots">Carrots</label>
        <input
          type="checkbox"
          checked
          id="carrots"
          name="carrots"
          value="carrots" />
      </li>
      <li>
        <label for="peas">Peas</label>
        <input type="checkbox" id="peas" name="peas" value="peas" />
      </li>
      <li>
        <label for="cabbage">Cabbage</label>
        <input type="checkbox" id="cabbage" name="cabbage" value="cabbage" />
      </li>
      <li>
        <label for="cauliflower">Cauliflower</label>
        <input
          type="checkbox"
          id="cauliflower"
          name="cauliflower"
          value="cauliflower" />
      </li>
      <li>
        <label for="broccoli">Broccoli</label>
        <input type="checkbox" id="broccoli" name="broccoli" value="broccoli" />
      </li>
    </ul>
  </fieldset>
  <fieldset>
    <legend>What is your favorite meal?</legend>
    <ul>
      <li>
        <label for="soup">Soup</label>
        <input type="radio" checked id="soup" name="meal" value="soup" />
      </li>
      <li>
        <label for="curry">Curry</label>
        <input type="radio" id="curry" name="meal" value="curry" />
      </li>
      <li>
        <label for="pizza">Pizza</label>
        <input type="radio" id="pizza" name="meal" value="pizza" />
      </li>
      <li>
        <label for="tacos">Tacos</label>
        <input type="radio" id="tacos" name="meal" value="tacos" />
      </li>
      <li>
        <label for="bolognese">Bolognese</label>
        <input type="radio" id="bolognese" name="meal" value="bolognese" />
      </li>
    </ul>
  </fieldset>
</form>
```

```css hidden live-sample___positioned-legend
form {
  width: 500px;
  margin: 0 auto;
}

fieldset {
  position: relative;
  margin-bottom: 20px;
}

legend {
  position: absolute;
  color: white;
  background-color: black;
  padding: 3px;
  bottom: 0;
  right: 0;
}
```

{{EmbedLiveSample("positioned-legend", '100%', 400)}}

Чтобы разместить legend таким образом, мы использовали следующий CSS (остальные объявления для краткости опущены):

```css
fieldset {
  position: relative;
}

legend {
  position: absolute;
  bottom: 0;
  right: 0;
}
```

Элемент `<fieldset>` тоже нужно позиционировать, чтобы `<legend>` располагался относительно него (иначе `<legend>` будет позиционироваться относительно `<body>`).

Элемент {{HTMLElement("legend")}} очень важен для доступности: вспомогательные технологии произносят его как часть подписи каждого элемента формы внутри fieldset, — но использовать приём, подобный приведённому выше, допустимо. Содержимое legend по-прежнему будет произноситься так же; изменилось только его визуальное положение.

> [!NOTE]
> Для позиционирования `<legend>` можно также использовать свойство {{cssxref("transform")}}. Однако если переместить его, например, с помощью `transform: translateY();`, он сдвинется, но оставит некрасивый разрыв в границе `<fieldset>`, от которого непросто избавиться.

## Конкретный пример стилизации

Рассмотрим конкретный пример стилизации HTML-формы. Мы создадим нарядно оформленную контактную форму в виде «открытки»; [готовую версию можно посмотреть здесь](https://mdn.github.io/learning-area/html/forms/postcard-example/).

Если вы хотите повторить этот пример, сделайте локальную копию файла [postcard-start.html](https://github.com/mdn/learning-area/blob/main/html/forms/postcard-example/postcard-start.html) и следуйте инструкциям ниже.

### HTML

HTML лишь немного сложнее примера из статьи [Your first form](/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form) (англ.): в нём просто есть несколько дополнительных идентификаторов и заголовок.

```html
<form>
  <h1>to: Mozilla</h1>

  <div id="from">
    <label for="name">from:</label>
    <input type="text" id="name" name="user_name" />
  </div>

  <div id="reply">
    <label for="mail">reply:</label>
    <input type="email" id="mail" name="user_email" />
  </div>

  <div id="message">
    <label for="msg">Your message:</label>
    <textarea id="msg" name="user_message"></textarea>
  </div>

  <div class="button">
    <button type="submit">Send your message</button>
  </div>
</form>
```

Добавьте приведённый выше код в тело HTML-документа.

### Организация ресурсов

Здесь начинается самое интересное! Прежде чем писать код, нам нужны три дополнительных ресурса:

1. [Фон открытки](https://github.com/mdn/learning-area/blob/main/html/forms/postcard-example/background.jpg) — скачайте это изображение и сохраните его в том же каталоге, что и рабочий HTML-файл.
2. Шрифт пишущей машинки: [шрифт «Veteran Typewriter» с сайта dafont.com](https://www.dafont.com/veteran-typewriter.font) — скачайте ZIP-файл, распакуйте его и скопируйте файл TTF в тот же каталог.
3. Рукописный шрифт: [шрифт «Journal» с сайта dafont.com](https://www.dafont.com/journal.font) — скачайте ZIP-файл, распакуйте его и скопируйте файл TTF в тот же каталог.

Перед началом шрифты нужно ещё обработать:

1. Перейдите в [генератор веб-шрифтов Transfonter](https://transfonter.org/).
2. Нажмите кнопку «Add fonts» и загрузите оба файла TTF.
3. После загрузки нажмите кнопку «Convert», чтобы создать набор веб-шрифтов.
4. Скачайте набор на компьютер по ссылке «Download».
5. Распакуйте полученный zip-файл.
6. В распакованном содержимом вы найдёте файлы шрифтов (на момент написания — два файла `.woff` и два файла `.woff2`; в будущем это может измениться). Скопируйте эти файлы в каталог `fonts` внутри того же каталога, что и раньше. Мы используем два разных файла для каждого шрифта, чтобы обеспечить максимальную совместимость с браузерами; подробнее об этом — в статье [о веб-шрифтах](/ru/docs/Learn_web_development/Core/Text_styling/Web_fonts).

### CSS

Теперь можно перейти к CSS этого примера. Добавьте все показанные ниже блоки кода внутрь элемента {{htmlelement("style")}}, один за другим.

#### Общая компоновка

Сначала подготовимся: зададим правила {{cssxref("@font-face")}} и все базовые стили для элементов {{HTMLElement("body")}} и {{HTMLElement("form")}}.

Найдите блоки `@font-face` в скачанном наборе веб-шрифтов, в файле `stylesheet.css`, и замените ими приведённые ниже блоки `@font-face`. Обновите пути к файлам шрифтов и убедитесь, что имена `font-family` для Journal и Veteran Typewriter заданы как `handwriting` и `typewriter` соответственно. Результат Transfonter может немного отличаться от нашего, но это нормально, если вы внесёте указанные изменения.

```css
@font-face {
  font-family: "handwriting";
  src:
    url("fonts/Journal.woff2") format("woff2"),
    url("fonts/Journal.woff") format("woff");
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "typewriter";
  src:
    url("fonts/VeteranTypewriter.woff2") format("woff2"),
    url("fonts/VeteranTypewriter.woff") format("woff");
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

body {
  font: 1.3rem sans-serif;
  padding: 0.5em;
  margin: 0;
  background: #222222;
}

form {
  position: relative;
  width: 740px;
  height: 498px;
  margin: 0 auto;
  padding: 1em;
  box-sizing: border-box;
  background: white url("background.jpg");

  /* we create our grid */
  display: grid;
  gap: 20px;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: 10em 1em 1em 1em;
}
```

Обратите внимание: для компоновки формы мы использовали [CSS grid](/ru/docs/Web/CSS/Guides/Grid_layout) и [Flexbox](/ru/docs/Web/CSS/Guides/Flexible_box_layout). Так можно легко расположить элементы, включая заголовок и все элементы формы:

```css
h1 {
  font:
    1em "typewriter",
    monospace;
  align-self: end;
}

#message {
  grid-row: 1 / 5;
}

#from,
#reply {
  display: flex;
}
```

#### Подписи и элементы управления

Теперь можно заняться самими элементами формы. Сначала зададим элементам {{HTMLElement("label")}} нужный шрифт:

```css
label {
  font:
    0.8em "typewriter",
    sans-serif;
}
```

Текстовым полям нужны общие правила. Иными словами, мы убираем их {{cssxref("border","borders")}} и {{cssxref("background","backgrounds")}} и заново задаём {{cssxref("padding")}} и {{cssxref("margin")}}:

```css
input,
textarea {
  font:
    1.4em/1.5em "handwriting",
    cursive,
    sans-serif;
  border: none;
  padding: 0 10px;
  margin: 0;
  width: 80%;
  background: none;
}
```

Когда одно из этих полей получает фокус, мы выделяем его светло-серым прозрачным фоном (стиль фокуса всегда важен для удобства использования и доступности с клавиатуры):

```css
input:focus,
textarea:focus {
  background: rgb(0 0 0 / 10%);
  border-radius: 5px;
}
```

Теперь, когда текстовые поля готовы, нужно согласовать отображение однострочных и многострочных текстовых полей, потому что по умолчанию они обычно выглядят по-разному.

#### Настройка текстовых областей

Элементы {{HTMLElement("textarea")}} по умолчанию отображаются как строчно-блочные. Здесь важны два свойства: {{cssxref("resize")}} и {{cssxref("overflow")}}. Хотя наш дизайн имеет фиксированный размер и мы могли бы использовать свойство `resize`, чтобы запретить пользователям изменять размер многострочного текстового поля, лучше не запрещать пользователям изменять размер textarea, если они этого хотят. Свойство {{cssxref("overflow")}} используется, чтобы поле отображалось более единообразно в разных браузерах. Одни браузеры по умолчанию используют значение `auto`, другие — `scroll`. В нашем случае лучше быть уверенными, что все будут использовать `auto`:

```css
textarea {
  display: block;

  padding: 10px;
  margin: 10px 0 0 -10px;
  width: 100%;
  height: 90%;

  border-right: 1px solid;

  /* resize  : none; */
  overflow: auto;
}
```

#### Стилизация кнопки отправки

Элемент {{HTMLElement("button")}} очень удобно стилизовать с помощью CSS: можно сделать всё, что угодно, даже использовать [псевдоэлементы](/ru/docs/Web/CSS/Reference/Selectors/Pseudo-elements):

```css
button {
  padding: 5px;
  font: bold 0.6em sans-serif;
  border: 2px solid #333333;
  border-radius: 5px;
  background: none;
  cursor: pointer;
  transform: rotate(-1.5deg);
}

button::after {
  content: " >>>";
}

button:hover,
button:focus {
  background: black;
  color: white;
}
```

### Итоговый результат

И готово! Ваша форма должна выглядеть примерно так:

![Итоговый вид и компоновка формы после применения всей стилизации и правок, описанных выше](updated-form-screenshot.jpg)

> [!NOTE]
> Если пример работает не совсем так, как вы ожидали, и вы хотите сравнить его с нашей версией, её можно найти на GitHub — посмотрите [работающий пример](https://mdn.github.io/learning-area/html/forms/postcard-example/) (см. также [исходный код](https://github.com/mdn/learning-area/tree/main/html/forms/postcard-example)).

## Заключение

Как видите, если форма состоит только из текстовых полей и кнопок, стилизовать её с помощью CSS легко. [В следующей статье](/en-US/docs/Learn_web_development/Extensions/Forms/Advanced_form_styling) (англ.) мы увидим, как работать с виджетами форм, которые относятся к категориям «сложных» и «почти нестилизуемых».

{{PreviousMenuNext("Learn_web_development/Extensions/Forms/Other_form_controls","Learn_web_development/Extensions/Forms/Advanced_form_styling","Learn_web_development/Extensions/Forms")}}
