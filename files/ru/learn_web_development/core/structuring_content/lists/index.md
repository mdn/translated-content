---
title: Списки
slug: Learn_web_development/Core/Structuring_content/Lists
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Emphasis_and_importance", "Learn_web_development/Core/Structuring_content/Test_your_skills/HTML_text_basics", "Learn_web_development/Core/Structuring_content")}}

Теперь обратим внимание на списки. Списки встречаются повсюду — от списка покупок до списка указаний, которым вы неосознанно следуете, добираясь каждый день до дома, и до списков инструкций в этих уроках! Неудивительно, что в HTML есть удобный набор элементов, который позволяет задавать разные типы списков. В вебе есть три типа списков: ненумерованные, нумерованные и описательные. Этот урок показывает, как использовать каждый из них.

<table>
  <tbody>
    <tr>
      <th scope="row">Предварительные требования:</th>
      <td>
        Базовое знакомство с HTML, описанное в статье
        <a href="/ru/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >«Начало работы с HTML»</a
        >.
      </td>
    </tr>
    <tr>
      <th scope="row">Результаты обучения:</th>
      <td>
        <ul>
          <li>HTML-структура трёх типов списков — ненумерованного, нумерованного и описательного.</li>
          <li>Правильное использование каждого типа списка.</li>
          <li>Более широкие случаи применения списков, например меню навигации.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Ненумерованные списки

Ненумерованные списки используют для разметки списков элементов, порядок которых не имеет значения. Возьмём для примера список продуктов:

```plain
milk
eggs
bread
hummus
```

В этом примере элементы могут идти в любом порядке. Чтобы создать такой список в HTML, сначала обернём весь список в элемент {{htmlelement("ul")}} (unordered list, ненумерованный список).
Затем обернём каждый пункт в элемент {{htmlelement("li")}} (list item, пункт списка):

```html
<ul>
  <li>milk</li>
  <li>eggs</li>
  <li>bread</li>
  <li>hummus</li>
</ul>
```

### Разметка ненумерованного списка

Чтобы немного попрактиковаться, разметьте предыдущий список самостоятельно:

1. Нажмите **«Play»** в выводе кода ниже, чтобы изменить пример в MDN Playground.
2. Превратите отдельные текстовые пункты в ненумерованный список.

Если вы ошибётесь, можно очистить работу кнопкой _Reset_ в MDN Playground. Если застрянете, вернитесь к предыдущему фрагменту кода.

```html hidden live-sample___lists_1
milk eggs bread hummus
```

{{ EmbedLiveSample('lists_1', "100%", 60) }}

## Нумерованные списки

Нумерованные списки — это списки, в которых порядок элементов _имеет_ значение. Возьмём для примера набор указаний:

```plain
Drive to the end of the road
Turn right
Go straight across the first two roundabouts
Turn left at the third roundabout
The school is on your right, 300 meters up the road
```

Структура разметки такая же, как у ненумерованных списков, только пункты списка нужно обернуть в элемент {{htmlelement("ol")}}, а не в `<ul>`:

```html
<ol>
  <li>Drive to the end of the road</li>
  <li>Turn right</li>
  <li>Go straight across the first two roundabouts</li>
  <li>Turn left at the third roundabout</li>
  <li>The school is on your right, 300 meters up the road</li>
</ol>
```

### Разметка нумерованного списка

Снова время практики! Так же, как в предыдущем задании, разметьте предыдущий нумерованный список самостоятельно.

1. Нажмите **«Play»** в выводе кода ниже, чтобы изменить пример в MDN Playground.
2. Превратите отдельные текстовые пункты в нумерованный список.

Если вы ошибётесь, можно очистить работу кнопкой _Reset_ в MDN Playground. Если застрянете, вернитесь к предыдущему фрагменту кода.

```html hidden live-sample___lists_2
Drive to the end of the road Turn right Go straight across the first two
roundabouts Turn left at the third roundabout The school is on your right, 300
meters up the road
```

{{ EmbedLiveSample('lists_2', "100%", 60) }}

## Разметка страницы с рецептом

А теперь настоящее испытание! К этому месту статьи у вас есть вся информация, нужная для разметки чуть более сложного фрагмента содержимого. Разметьте инструкции к нашему любимому рецепту хумуса.

Можно выбрать один из двух способов:

- Сохранить локальную копию исходного файла [text-start.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/html-text-formatting/text-start.html) и выполнить работу в редакторе кода.
- Нажать **«Play»** в выводе кода ниже, чтобы изменить пример в MDN Playground.

Нужно выполнить следующие инструкции:

1. Разметьте главный заголовок страницы элементом `<h1>`, а три подзаголовка — элементами `<h2>`.
2. Есть пять строк текста, которые имеет смысл разметить элементами `<p>`. Сделайте это сейчас.
3. Разметьте список ингредиентов как ненумерованный список.
4. Разметьте список инструкций как нумерованный список.

Если вы ошибётесь, можно очистить работу кнопкой _Reset_ в MDN Playground. Если совсем застрянете, решение можно посмотреть под выводом кода.

```html-nolint live-sample___lists_3
Quick hummus recipe

This recipe makes quick, tasty hummus, with no messing. It has been adapted from a number of different recipes that I have read over the years.

Hummus is a delicious thick paste used heavily in Greek and Middle Eastern dishes. It is very tasty with salad, grilled meats and pitta breads.

Ingredients

1 can (400g) of chick peas (garbanzo beans)
175g of tahini
6 sundried tomatoes
Half a red pepper
A pinch of cayenne pepper
1 clove of garlic
A dash of olive oil

Instructions

Remove the skin from the garlic, and chop coarsely
Remove all the seeds and stalk from the pepper, and chop coarsely
Add all the ingredients into a food processor
Process all the ingredients into a paste
If you want a coarse "chunky" hummus, process it for a short time
If you want a smooth hummus, process it for a longer time

For a different flavor, you could try blending in a small measure of lemon and coriander, chili pepper, lime and chipotle, harissa and mint, or spinach and feta cheese. Experiment and see what works for you.

Storage

Refrigerate the finished hummus in a sealed container. You should be able to use it for about a week after you've made it. If it starts to become fizzy, you should definitely discard it.

Hummus is suitable for freezing; you should thaw it and use it within a couple of months.
```

{{ EmbedLiveSample('lists_3', "100%", 260) }}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Пример правильного HTML для этого задания есть в файле [text-complete.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/html-text-formatting/text-complete.html) в нашем репозитории на GitHub.

</details>

## Вложенные списки

Один список вполне можно вложить в другой. Иногда нужны вложенные пункты под пунктом верхнего уровня. Возьмём второй список из примера с рецептом:

```html
<ol>
  <li>Remove the skin from the garlic, and chop coarsely.</li>
  <li>Remove all the seeds and stalk from the pepper, and chop coarsely.</li>
  <li>Add all the ingredients into a food processor.</li>
  <li>Process all the ingredients into a paste.</li>
  <li>If you want a coarse "chunky" hummus, process it for a short time.</li>
  <li>If you want a smooth hummus, process it for a longer time.</li>
</ol>
```

Поскольку последние два пункта очень тесно связаны с предыдущим (они читаются как подинструкции или варианты, которые относятся к этому пункту), имеет смысл вложить их в собственный ненумерованный список и поместить этот список внутрь текущего четвёртого пункта. Это будет выглядеть так:

```html
<ol>
  <li>Remove the skin from the garlic, and chop coarsely.</li>
  <li>Remove all the seeds and stalk from the pepper, and chop coarsely.</li>
  <li>Add all the ingredients into a food processor.</li>
  <li>
    Process all the ingredients into a paste.
    <ul>
      <li>
        If you want a coarse "chunky" hummus, process it for a short time.
      </li>
      <li>If you want a smooth hummus, process it for a longer time.</li>
    </ul>
  </li>
</ol>
```

Попробуйте вернуться к предыдущему заданию и обновить второй список таким образом.

## Описательные списки

Описательные списки нужны, чтобы разметить набор элементов и связанных с ними описаний, например термины и определения или вопросы и ответы. Рассмотрим пример набора терминов и определений:

```plain
soliloquy
In drama, where a character speaks to themselves, representing their inner thoughts or feelings and in the process relaying them to the audience (but not to other characters.)
monologue
In drama, where a character speaks their thoughts out loud to share them with the audience and any other characters present.
aside
In drama, where a character shares a comment only with the audience for humorous or dramatic effect. This is usually a feeling, thought or piece of additional background information
```

Описательные списки используют другую обёртку, чем остальные типы списков, — {{htmlelement("dl")}}; кроме того, каждый термин оборачивается в элемент {{htmlelement("dt")}} (description term, описываемый термин), а каждое описание — в элемент {{htmlelement("dd")}} (description definition, описание).

### Пример описательного списка

Завершим разметку нашего примера:

```html
<dl>
  <dt>soliloquy</dt>
  <dd>
    In drama, where a character speaks to themselves, representing their inner
    thoughts or feelings and in the process relaying them to the audience (but
    not to other characters.)
  </dd>
  <dt>monologue</dt>
  <dd>
    In drama, where a character speaks their thoughts out loud to share them
    with the audience and any other characters present.
  </dd>
  <dt>aside</dt>
  <dd>
    In drama, where a character shares a comment only with the audience for
    humorous or dramatic effect. This is usually a feeling, thought, or piece of
    additional background information.
  </dd>
</dl>
```

Стили браузера по умолчанию показывают описательные списки так, что описания немного сдвинуты вправо относительно терминов.

{{EmbedLiveSample('Пример_описательного_списка', '100%', '285px')}}

### Несколько описаний для одного термина

Обратите внимание: одному термину можно дать несколько описаний, например:

```html
<dl>
  <dt>aside</dt>
  <dd>
    In drama, where a character shares a comment only with the audience for
    humorous or dramatic effect. This is usually a feeling, thought, or piece of
    additional background information.
  </dd>
  <dd>
    In writing, a section of content that is related to the current topic, but
    doesn't fit directly into the main flow of content so is presented nearby
    (often in a box off to the side.)
  </dd>
</dl>
```

{{EmbedLiveSample('Несколько_описаний_для_одного_термина', '100%', '193px')}}

### Разметка набора определений

Пора попробовать разметить описательный список:

1. Нажмите **«Play»** в блоке кода ниже, чтобы изменить пример в MDN Playground.
2. Используйте подходящие элементы, чтобы разметить три термина и четыре описания в содержимом. Учтите, что у третьего термина два описания.

Если вы ошибётесь, можно очистить работу кнопкой _Reset_ в MDN Playground. Если совсем застрянете, решение можно посмотреть под блоком кода.

```html-nolint live-sample___lists_4
Love
The glue that binds the world together.
Eggs
The glue that binds the cake together.
Coffee
The drink that gets the world running in the morning.
A light brown color.
```

{{ EmbedLiveSample('lists_4', "100%", 60) }}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Готовый HTML должен выглядеть так:

```html
<dl>
  <dt>Love</dt>
  <dd>The glue that binds the world together.</dd>
  <dt>Eggs</dt>
  <dd>The glue that binds the cake together.</dd>
  <dt>Coffee</dt>
  <dd>The drink that gets the world running in the morning.</dd>
  <dd>A light brown color.</dd>
</dl>
```

</details>

## Заключение

На этом со списками всё. Далее вас ждут тесты, с помощью которых можно проверить, насколько хорошо вы поняли и запомнили сведения об основах работы с текстом в HTML.

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Emphasis_and_importance", "Learn_web_development/Core/Structuring_content/Test_your_skills/HTML_text_basics", "Learn_web_development/Core/Structuring_content")}}
