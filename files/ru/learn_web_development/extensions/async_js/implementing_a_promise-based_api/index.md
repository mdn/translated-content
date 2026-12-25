---
title: Как реализовать API на основе промисов
short-title: Реализация API на основе промисов
slug: Learn_web_development/Extensions/Async_JS/Implementing_a_promise-based_API
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Extensions/Async_JS/Promises", "Learn_web_development/Extensions/Async_JS/Introducing_workers", "Learn_web_development/Extensions/Async_JS")}}

В прошлой статье мы обсуждали, как использовать API, которые возвращают промисы. В этой статье мы рассмотрим другую сторону — как _реализовывать_ API, возвращающие промисы. Такая задача встречается гораздо реже, чем использование API на основе промисов, но знать о ней всё же полезно.

<table>
  <tbody>
    <tr>
      <th scope="row">Предварительные требования:</th>
      <td>
         Уверенное понимание <a href="/ru/docs/Learn_web_development/Core/Scripting">основ JavaScript</a> и асинхронных концепций, рассмотренных в предыдущих уроках этого модуля.
      </td>
    </tr>
    <tr>
      <th scope="row">Результаты обучения:</th>
      <td>Понимание того, как реализовывать API на основе промисов.</td>
    </tr>
  </tbody>
</table>

Как правило, реализуя API на основе промисов, вы оборачиваете асинхронную операцию, которая может использовать события, обычные колбэки или модель передачи сообщений. Вы организуете всё так, чтобы объект `Promise` правильно обрабатывал успех или неудачу этой операции.

## Реализация API alarm()

В этом примере мы реализуем API будильника на основе промисов, который называется `alarm()`. Он принимает в качестве аргументов имя человека, которого нужно разбудить, и задержку в миллисекундах, которую нужно выждать перед тем, как разбудить этого человека. По истечении задержки функция отправит сообщение «Просыпайся!», включающее имя человека, которого нужно разбудить.

### Оборачивание setTimeout()

Для реализации нашей функции `alarm()` мы будем использовать API {{domxref("Window.setTimeout", "setTimeout()")}}. API `setTimeout()` принимает в качестве аргументов функцию обратного вызова и задержку, указанную в миллисекундах. При вызове `setTimeout()` запускается таймер, установленный на заданную задержку, а когда время истекает, вызывается заданная функция.

В примере ниже мы вызываем `setTimeout()` с функцией обратного вызова и задержкой в 1000 миллисекунд:

```html live-sample___wrapping_settimeout
<button id="set-alarm">Поставить будильник</button>
<div id="output"></div>
```

```css hidden live-sample___wrapping_settimeout
div {
  margin: 0.5rem 0;
}
```

```js live-sample___wrapping_settimeout
const output = document.querySelector("#output");
const button = document.querySelector("#set-alarm");

function setAlarm() {
  setTimeout(() => {
    output.textContent = "Просыпайся!";
  }, 1000);
}

button.addEventListener("click", setAlarm);
```

{{EmbedLiveSample("Wrapping setTimeout()", 600, 100)}}

### Конструктор Promise()

Наша функция `alarm()` будет возвращать `Promise`, который выполняется, когда истекает таймер. Она передаст сообщение «Просыпайся!» в обработчик `then()` и отклонит промис, если вызывающая сторона передаст отрицательное значение задержки.

Ключевой компонент здесь — конструктор {{jsxref("Promise/Promise", "Promise()")}}. Конструктор `Promise()` принимает в качестве аргумента одну функцию. Мы будем называть эту функцию _исполнителем_ (`executor`). Создавая новый промис, вы предоставляете реализацию исполнителя.

Сама эта функция-исполнитель принимает два аргумента, которые тоже являются функциями и которые принято называть `resolve` и `reject`. В реализации исполнителя вы вызываете лежащую в основе асинхронную функцию. Если асинхронная функция завершается успешно, вы вызываете `resolve`, а если она завершается неудачей, вы вызываете `reject`. Если функция-исполнитель выбрасывает ошибку, `reject` вызывается автоматически. В `resolve` и `reject` можно передать один параметр любого типа.

Итак, мы можем реализовать `alarm()` следующим образом:

```js
function alarm(person, delay) {
  return new Promise((resolve, reject) => {
    if (delay < 0) {
      reject(new Error("Задержка будильника не должна быть отрицательной"));
      return;
    }
    setTimeout(() => {
      resolve(`Просыпайся, ${person}!`);
    }, delay);
  });
}
```

Эта функция создаёт и возвращает новый `Promise`. Внутри исполнителя промиса мы:

- проверяем, что `delay` не отрицательное, и, если это не так, вызываем `reject`, передавая ему собственную ошибку.

- вызываем `setTimeout()`, передавая ему колбэк и `delay`. Колбэк будет вызван, когда истечёт таймер, и в колбэке мы вызываем `resolve`, передавая ему наше сообщение `"Просыпайся!"`.

## Использование API alarm()

Эта часть должна быть вам хорошо знакома по прошлой статье. Мы можем вызвать `alarm()` и у возвращённого промиса вызвать `then()` и `catch()`, чтобы задать обработчики выполнения и отклонения промиса.

```html hidden live-sample___using_the_alarm_api
<div>
  <label for="name">Имя:</label>
  <input type="text" id="name" name="name" size="4" value="Матильда" />
</div>

<div>
  <label for="delay">Задержка:</label>
  <input type="text" id="delay" name="delay" size="4" value="1000" />
</div>

<button id="set-alarm">Поставить будильник</button>
<div id="output"></div>
```

```css hidden live-sample___using_the_alarm_api
button {
  display: block;
}

div,
button {
  margin: 0.5rem 0;
}
```

```js live-sample___using_the_alarm_api
const name = document.querySelector("#name");
const delay = document.querySelector("#delay");
const button = document.querySelector("#set-alarm");
const output = document.querySelector("#output");

function alarm(person, delay) {
  return new Promise((resolve, reject) => {
    if (delay < 0) {
      reject(new Error("Задержка будильника не должна быть отрицательной"));
      return;
    }
    setTimeout(() => {
      resolve(`Просыпайся, ${person}!`);
    }, delay);
  });
}

button.addEventListener("click", () => {
  alarm(name.value, delay.value)
    .then((message) => (output.textContent = message))
    .catch((error) => (output.textContent = `Не удалось поставить будильник: ${error}`));
});
```

{{EmbedLiveSample("Using the alarm() API", 600, 160)}}

Попробуйте задать разные значения для полей «Имя» и «Задержка». Попробуйте задать отрицательное значение для поля «Задержка».

## Использование async и await с API alarm()

Поскольку `alarm()` возвращает `Promise`, мы можем делать с ним всё то же, что и с любым другим промисом: выстраивать цепочки промисов, использовать `Promise.all()` и `async` / `await`:

```html hidden live-sample___using_async_and_await_with_the_alarm_api
<div>
  <label for="name">Имя:</label>
  <input type="text" id="name" name="name" size="4" value="Матильда" />
</div>

<div>
  <label for="delay">Задержка:</label>
  <input type="text" id="delay" name="delay" size="4" value="1000" />
</div>

<button id="set-alarm">Поставить будильник</button>
<div id="output"></div>
```

```css hidden live-sample___using_async_and_await_with_the_alarm_api
button {
  display: block;
}

div,
button {
  margin: 0.5rem 0;
}
```

```js live-sample___using_async_and_await_with_the_alarm_api
const name = document.querySelector("#name");
const delay = document.querySelector("#delay");
const button = document.querySelector("#set-alarm");
const output = document.querySelector("#output");

function alarm(person, delay) {
  return new Promise((resolve, reject) => {
    if (delay < 0) {
      reject(new Error("Задержка будильника не должна быть отрицательной"));
      return;
    }
    setTimeout(() => {
      resolve(`Просыпайся, ${person}!`);
    }, delay);
  });
}

button.addEventListener("click", async () => {
  try {
    const message = await alarm(name.value, delay.value);
    output.textContent = message;
  } catch (error) {
    output.textContent = `Не удалось поставить будильник: ${error}`;
  }
});
```

{{EmbedLiveSample("Using async and await with the alarm() API", 600, 160)}}

## Смотрите также

- [Конструктор `Promise()`](/ru/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
- [Использование промисов](/ru/docs/Web/JavaScript/Guide/Using_promises)

{{PreviousMenuNext("Learn_web_development/Extensions/Async_JS/Promises", "Learn_web_development/Extensions/Async_JS/Introducing_workers", "Learn_web_development/Extensions/Async_JS")}}
