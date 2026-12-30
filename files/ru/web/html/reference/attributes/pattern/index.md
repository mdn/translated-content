---
title: "Атрибут HTML `pattern`"
short-title: pattern
slug: Web/HTML/Reference/Attributes/pattern
page-type: html-attribute
browser-compat: html.elements.input.pattern
sidebar: htmlsidebar
l10n:
  sourceCommit: 46afd57950146568819d0bf98175a2ffdbe079d7
---

{{HTMLSidebar}}

Атрибут **`pattern`** задаёт [регулярное выражение](/ru/docs/Web/JavaScript/Guide/Regular_expressions), которому должно соответствовать значение элемента формы. Если значение, отличное от `null`, не соответствует ограничениям, заданным `pattern`, доступное только для чтения свойство {{domxref('ValidityState.patternMismatch','patternMismatch')}} объекта {{domxref('ValidityState')}} будет истинным.

{{InteractiveExample("HTML Demo: pattern", "tabbed-shorter")}}

```html interactive-example
<label for="username">Username: (3-16 characters)</label>
<input
  id="username"
  name="username"
  type="text"
  value="Sasha"
  pattern="\w{3,16}"
  required />

<label for="pin">PIN: (4 digits)</label>
<input id="pin" name="pin" type="password" pattern="\d{4,4}" required />
```

```css interactive-example
label {
  display: block;
  margin-top: 1em;
}

input:valid {
  background-color: palegreen;
}

input:invalid {
  background-color: lightpink;
}
```

## Обзор

Атрибут `pattern` является атрибутом полей ввода с типами {{HTMLElement("input/text", "text")}}, {{HTMLElement("input/tel", "tel")}}, {{HTMLElement("input/email", "email")}}, {{HTMLElement("input/url", "url")}}, {{HTMLElement("input/password", "password")}} и {{HTMLElement("input/search", "search")}}.

Если атрибут `pattern` указан, он представляет собой регулярное выражение, которому должно соответствовать [`value`](/ru/docs/Web/HTML/Reference/Elements/input#value) поля ввода, чтобы значение прошло [валидацию ограничений](/ru/docs/Web/HTML/Guides/Constraint_validation). Это должно быть корректное регулярное выражение JavaScript, используемое типом {{jsxref("RegExp")}} и описанное в нашем [руководстве по регулярным выражениям](/ru/docs/Web/JavaScript/Guide/Regular_expressions).

Регулярное выражение `pattern` компилируется с [флагом `'v'`](/ru/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#v-mode_character_class). Это делает регулярное выражение [учитывающим Unicode](/ru/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode) и также меняет интерпретацию классов символов. Это позволяет выполнять операции пересечения и вычитания классов символов; кроме того, помимо `]` и `\`, следующие символы должны экранироваться с помощью обратной косой черты `\`, если они обозначают литеральные символы: `(`, `)`, `[`, `{`, `}`, `/`, `-`, `|`. До середины 2023 года вместо этого указывался флаг `'u'`; если вы обновляете старый код, прочитайте справочник по [`unicodeSets`](/ru/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets).

Регулярное выражение `pattern` должно соответствовать всему значению `value` поля ввода, а не только его подстроке, — как если бы в начале шаблона подразумевалось `^(?:`, а в конце — `)$`.

Вокруг текста шаблона не следует указывать косые черты. Регулярное выражение не применяется, если значение атрибута отсутствует, является пустой строкой или некорректно.

Некоторые типы полей ввода, поддерживающие атрибут `pattern`, в частности {{HTMLElement("input/email", "email")}} и {{HTMLElement("input/url", "url")}}, имеют ожидаемый синтаксис значений, которому необходимо соответствовать. Если атрибут `pattern` отсутствует, а значение не соответствует ожидаемому синтаксису для этого типа значения, доступное только для чтения свойство {{domxref('ValidityState.typeMismatch','typeMismatch')}} объекта {{domxref('ValidityState')}} будет истинным.

### Валидация ограничений

Если значение поля ввода не является пустой строкой и не соответствует всему регулярному выражению, сообщается о нарушении ограничения: свойство {{domxref('ValidityState.patternMismatch','patternMismatch')}} объекта {{domxref('ValidityState')}} имеет значение `true`.

> [!NOTE]
> Если атрибут `pattern` указан без значения, его значением неявно является пустая строка. Таким образом, **любое непустое** значение `value` поля ввода приведёт к нарушению ограничения.

### Вопросы удобства использования и доступности

Если вы включаете `pattern`, предоставьте описание шаблона в видимом тексте рядом с элементом управления. Кроме того, добавьте атрибут [`title`](/ru/docs/Web/HTML/Reference/Elements/input#title), содержащий описание шаблона. Пользовательские агенты могут использовать содержимое `title` при валидации ограничений, чтобы сообщить пользователю, что шаблон не соответствует значению. Некоторые браузеры показывают всплывающую подсказку с содержимым `title`, что повышает удобство использования для зрячих пользователей. Кроме того, вспомогательные технологии могут зачитывать `title` вслух, когда элемент управления получает фокус, но на это не следует полагаться для обеспечения доступности.

Полагаться только на атрибут `title` для визуального отображения текстового содержимого не рекомендуется, поскольку многие пользовательские агенты не предоставляют этот атрибут в доступной форме. Хотя некоторые браузеры показывают всплывающую подсказку при наведении на элемент с `title`, это исключает пользователей, работающих только с клавиатурой или только с сенсорным экраном. Это одна из нескольких причин, по которым необходимо включать информацию, сообщающую пользователям, как заполнить элемент управления в соответствии с требованиями.

Хотя `title` используется некоторыми браузерами для формирования сообщений об ошибках, поскольку браузеры иногда также показывают `title` как текст при наведении, он отображается и в ситуациях, не связанных с ошибкой, поэтому будьте осторожны и не формулируйте `title` так, как будто произошла ошибка.

## Примеры

### Сопоставление номера телефона

Дано следующее:

```html
<p>
  <label>
    Enter your phone number in the format (123) - 456 - 7890 (<input
      name="tel1"
      type="tel"
      pattern="[0-9]{3}"
      placeholder="###"
      aria-label="3-digit area code"
      size="2" />) -
    <input
      name="tel2"
      type="tel"
      pattern="[0-9]{3}"
      placeholder="###"
      aria-label="3-digit prefix"
      size="2" />
    -
    <input
      name="tel3"
      type="tel"
      pattern="[0-9]{4}"
      placeholder="####"
      aria-label="4-digit number"
      size="3" />
  </label>
</p>
```

Здесь у нас три раздела для североамериканского номера телефона с неявной меткой, охватывающей все три компонента номера телефона: ожидается 3 цифры, 3 цифры и 4 цифры соответственно, как определено атрибутом `pattern`, установленным на каждом из них.

Если значения слишком длинные или слишком короткие, либо содержат символы, не являющиеся цифрами, `patternMismatch` будет иметь значение `true`. Когда он равен `true`, элемент соответствует псевдоклассам CSS {{cssxref(":invalid")}}.

```css
input:invalid {
  border: red solid 3px;
}
```

{{EmbedLiveSample("Сопоставление_номера_телефона", 300, 80)}}

Если бы мы использовали атрибуты [`minlength`](/ru/docs/Web/HTML/Reference/Attributes/minlength) и [`maxlength`](/ru/docs/Web/HTML/Reference/Attributes/maxlength) вместо этого, мы могли бы увидеть, что свойства {{domxref('validityState.tooLong')}} или {{domxref('validityState.tooShort')}} имеют значение `true`.

### Указание шаблона

Вы можете использовать атрибут [`pattern`](/ru/docs/Web/HTML/Reference/Elements/input#pattern), чтобы указать регулярное выражение, которому должно соответствовать введённое значение, чтобы считаться допустимым (см. [Валидация с помощью регулярного выражения](/ru/docs/Learn_web_development/Extensions/Forms/Form_validation#validating_against_a_regular_expression) для краткого введения в использование регулярных выражений для валидации ввода).

В примере ниже значение ограничено 4–8 символами и должно содержать только строчные буквы.

```html
<form>
  <div>
    <label for="uname">Choose a username: </label>
    <input
      type="text"
      id="uname"
      name="name"
      required
      size="45"
      pattern="[a-z]{4,8}"
      title="4 to 8 lowercase letters" />
    <span class="validity"></span>
    <p>Usernames must be lowercase and 4-8 characters in length.</p>
  </div>
  <div>
    <button>Submit</button>
  </div>
</form>
```

```js hidden
document.querySelector("form").addEventListener("submit", (event) => {
  event.preventDefault();
});
```

```css hidden
div {
  margin-bottom: 10px;
  position: relative;
}

p {
  font-size: 80%;
  color: #999999;
}

input + span {
  padding-right: 30px;
}

input:invalid + span::after {
  position: absolute;
  content: "✖";
  padding-left: 5px;
}

input:valid + span::after {
  position: absolute;
  content: "✓";
  padding-left: 5px;
}
```

Это отображается так:

{{ EmbedLiveSample('Указание_шаблона', 600, 110) }}

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- [Валидация ограничений](/ru/docs/Web/HTML/Guides/Constraint_validation)
- [Формы: валидация данных формы](/ru/docs/Learn_web_development/Extensions/Forms/Form_validation)
- [Регулярные выражения](/ru/docs/Web/JavaScript/Guide/Regular_expressions)
