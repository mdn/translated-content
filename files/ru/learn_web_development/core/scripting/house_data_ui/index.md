---
title: "Задание: создание интерфейса данных о домах"
short-title: "Задание: интерфейс данных о домах"
slug: Learn_web_development/Core/Scripting/House_data_UI
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/JSON", "Learn_web_development/Core/Scripting/Debugging_JavaScript", "Learn_web_development/Core/Scripting")}}

В этом задании нужно написать JavaScript для страницы поиска и фильтрации домов на сайте недвижимости. Для этого потребуется получить данные JSON, отфильтровать их по значениям, введённым в предоставленных элементах формы, и вывести эти данные в интерфейс. Попутно проверяются знания условных конструкций, циклов, массивов и методов массивов, а также многого другого.

## Отправная точка

Для начала нажмите кнопку **«Play»** в одной из панелей кода ниже, чтобы открыть предложенный пример в MDN Playground. Затем следуйте инструкциям из раздела [«Описание проекта»](#описание_проекта), чтобы реализовать функциональность на JavaScript.

```html live-sample___house-ui-start live-sample___house-ui-finish
<h1>House search</h1>
<p>
  Search for houses for sale. You can filter your search by street, number of
  bedrooms, and number of bathrooms, or just submit the search with no filters
  to display all available properties.
</p>
<form>
  <div>
    <label for="choose-street">Street:</label>
    <select id="choose-street" name="choose-street">
      <option value="">No street selected</option>
    </select>
  </div>
  <div>
    <label for="choose-bedrooms">Number of bedrooms:</label>
    <select id="choose-bedrooms" name="choose-bedrooms">
      <option value="">Any number of bedrooms</option>
    </select>
  </div>
  <div>
    <label for="choose-bathrooms">Number of bathrooms:</label>
    <select id="choose-bathrooms" name="choose-bathrooms">
      <option value="">Any number of bathrooms</option>
    </select>
  </div>
  <div>
    <button>Search for houses</button>
  </div>
</form>
<p id="result-count">Results returned: 0</p>
<section id="output"></section>
```

```css hidden live-sample___house-ui-start live-sample___house-ui-finish
body {
  font: 1.1em / 1.5 system-ui;
  width: clamp(480px, 90%, 1200px);
  margin: 0 auto;
}

h1 {
  font-size: 1.5em;
}

h2 {
  font-size: 1.3em;
}

form div {
  display: flex;
  width: 100%;
  max-width: 500px;
  align-items: center;
  margin-bottom: 20px;
}

label[for],
select {
  flex: 1;
}

#output {
  display: flex;
  flex-flow: row wrap;
  justify-content: center;
  gap: 50px;
}

#output article {
  padding: 0 20px;
  background-color: #efefef;
  border: 2px solid #cccccc;
  border-radius: 10px;
}

#output ul {
  list-style-type: none;
  padding-left: 0;
}
```

```js-nolint live-sample___house-ui-start
const streetSelect = document.getElementById("choose-street");
const bedroomSelect = document.getElementById("choose-bedrooms");
const bathroomSelect = document.getElementById("choose-bathrooms");
const form = document.querySelector("form");

const resultCount = document.getElementById("result-count");
const output = document.getElementById("output");

let houses;

function initializeForm() {

}

function renderHouses(e) {
  // Остановить отправку формы
  e.preventDefault();

  // Добавить остальной код здесь
}

// Добавить обработчик отправки к элементу <form>
form.addEventListener("submit", renderHouses);

// Вызвать fetchHouseData() для инициализации приложения
fetchHouseData();
```

{{EmbedLiveSample("house-ui-start", "100%", 400)}}

## Описание проекта

Дана HTML-страница index с формой, которая позволяет пользователю искать дома по улице, количеству спален и количеству ванных комнат, а также пара элементов для размещения результатов поиска. Кроме того, дан файл JavaScript с определениями некоторых констант и переменных и парой заготовок функций. Задача — дописать недостающий JavaScript, чтобы интерфейс поиска домов заработал.

Предоставленные определения констант и переменных хранят следующие ссылки:

- `streetSelect`: элемент `<select>` «choose-street».
- `bedroomSelect`: элемент `<select>` «choose-bedrooms».
- `bathroomSelect`: элемент `<select>` «choose-bathrooms».
- `form`: общий элемент `<form>`, содержащий элементы `<select>`.
- `resultCount`: элемент `<p>` «result-count», который обновляется и показывает количество результатов, возвращённых после каждого поиска.
- `output`: элемент `<section>` «output», который отображает результаты поиска.
- `houses`: изначально пустая переменная; в ней будут храниться данные о домах, полученные при разборе загруженных данных JSON.

Заготовки функций:

- `initializeForm()`: обращается к данным и заполняет элементы `<select>` возможными значениями, по которым можно выполнять поиск.
- `renderHouses()`: фильтрует данные по значениям элементов `<select>` и выводит результаты.

### Получение данных

Первое, что нужно сделать, — создать новую функцию, которая получает данные о домах и сохраняет их в переменной `houses`.

Для этого:

1. Создайте новую функцию сразу под определениями переменных и констант и назовите её `fetchHouseData()`.
2. Внутри тела функции используйте метод `fetch()`, чтобы получить JSON, находящийся по адресу [https://mdn.github.io/shared-assets/misc/houses.json](https://mdn.github.io/shared-assets/misc/houses.json). Стоит изучить структуру этих данных, чтобы подготовиться к некоторым последующим шагам.
3. Когда полученный промис выполнится, проверьте свойство `ok` ответа. Если оно равно `false`, выбросьте собственную ошибку, которая сообщает `status` ответа.
4. Если ответ успешен, верните ответ в виде JSON с помощью метода `json()`.
5. Когда полученный промис выполнится, присвойте переменной `houses` результат метода `json()` (это должен быть массив объектов с данными о домах) и вызовите функцию `initializeForm()`.

### Завершение функции `initializeForm()`

Теперь нужно написать содержимое функции `initializeForm()`. Она обращается к данным, хранящимся в `houses`, и использует их, чтобы заполнить элементы `<select>` элементами `<option>`, представляющими все различные значения, по которым можно фильтровать. Сейчас элементы `<select>` содержат только один элемент `<option>` со значением `""` (пустая строка), который представляет все значения. Пользователь может выбрать этот вариант, если не хочет фильтровать результаты по этому полю.

Внутри тела функции напишите код, который делает следующее:

1. Создайте элементы `<option>` для всех различных названий улиц внутри `<select>` «choose-street». Это можно сделать несколькими способами, но рекомендуется создать временный массив, а затем перебрать все объекты внутри `houses`. Внутри цикла проверьте, содержит ли временный массив свойство `street` текущего дома. Если нет, добавьте его во временный массив и добавьте в `<select>` «choose-street» элемент `<option>`, который включает свойство `street` в качестве своего значения.
2. Создайте варианты для всех возможных значений количества спален внутри `<select>` «choose-bedrooms». Для этого можно перебрать массив `houses` и определить наибольшее значение `bedrooms`, а затем написать второй цикл, который добавляет в `<select>` «choose-bedrooms» элемент `<option>` для каждого числа от `1` до этого наибольшего значения.
3. Создайте варианты для всех возможных значений количества ванных комнат внутри `<select>` «choose-bathrooms». Это можно решить тем же способом, что и на предыдущем шаге.

> [!NOTE]
> Элементы `<option>` _можно_ просто жёстко прописать в HTML, но это сработало бы только для этого конкретного набора данных. Нужно написать JavaScript, который правильно заполнит форму независимо от предоставленных значений данных (каждый объект дома должен иметь одинаковую структуру).

> [!NOTE]
> Для добавления дочернего содержимого внутрь HTML-элементов можно использовать свойство `innerHTML`, но делать этого не рекомендуется. Не всегда можно доверять данным, которые добавляются на страницу: если они не очищены должным образом на сервере, злоумышленники могут использовать `innerHTML` как путь для проведения атак [межсайтового скриптинга (XSS)](/ru/docs/Web/Security/Attacks/XSS) на страницу. Более безопасный путь — использовать возможности работы с DOM, такие как `createElement()`, `appendChild()` и `textContent`. Использование `innerHTML` для удаления дочернего содержимого не представляет такой проблемы.

### Завершение функции `renderHouses()`

Далее нужно завершить тело функции `renderHouses()`. Она фильтрует данные по значениям элементов `<select>` и выводит результаты в интерфейс.

1. Сначала нужно отфильтровать данные. Лучше всего это, вероятно, сделать с помощью метода массива `filter()`, который возвращает новый массив, содержащий только те элементы массива, которые соответствуют критериям фильтрации.
   1. Эту функцию `filter()` довольно сложно написать. Нужно проверить, равно ли свойство `street` дома выбранному значению `<select>` «choose-street», равно ли свойство `bedrooms` дома выбранному значению `<select>` «choose-bedrooms» и равно ли свойство `bathrooms` дома выбранному значению `<select>` «choose-bathrooms».
   2. Каждая часть проверки всегда должна возвращать `true`, если значение соответствующего `<select>` равно `""` (пустой строке, которая представляет все значения). Этого можно добиться, используя «сокращённую оценку» каждой проверки.
   3. Также нужно убедиться, что типы данных совпадают в каждой проверке. Значение элемента формы всегда является строкой. Для значений свойств объекта это не обязательно так. Как можно привести типы данных в соответствие для целей проверки?
2. Выведите количество отфильтрованных результатов поиска в элемент `<p>` «result-count», используя структуру строки «Results returned: number».
3. Очистите элемент `<section>` «output», чтобы в нём не было дочерних HTML-элементов. Если этого не сделать, при каждом поиске результаты будут добавляться в конец предыдущих результатов, а не заменять их.
4. Создайте внутри `renderHouses()` новую функцию `renderHouse()`. Эта функция должна принимать объект дома в качестве аргумента и делать две вещи:
   1. Вычислить общую площадь комнат, содержащихся в объекте `room_sizes` дома. Это не так просто, как перебрать массив чисел и сложить их, но и не слишком сложно.
   2. Добавить элемент `<article>` внутрь элемента `<section>` «output», содержащий номер дома, название улицы, количество спален и ванных комнат, общую площадь комнат и цену. Структуру можно изменить по желанию, но желательно, чтобы она была похожа на этот фрагмент HTML:
   ```html
   <article>
     <h2>number street name</h2>
     <ul>
       <li>🛏️ Bedrooms: number</li>
       <li>🛀 Bathrooms: number</li>
       <li>Room area: number m²</li>
       <li>Price: £price</li>
     </ul>
   </article>
   ```
5. Переберите все дома внутри отфильтрованного массива и передайте каждый из них в вызов `renderHouse()`.

## Советы и подсказки

- HTML или CSS никак изменять не нужно.
- Для таких задач, как поиск наибольшего значения в массиве значений, очень удобна функция массива `reduce()`. В этом курсе она не рассматривалась, потому что довольно сложна, но она очень мощная, когда в ней разобраться. В качестве дополнительного задания попробуйте изучить её и использовать в своём ответе.

## Пример

Готовое приложение должно работать так же, как следующий живой пример:

{{EmbedLiveSample("house-ui-finish", "100%", 700)}}

<details>
<summary>Нажмите здесь, чтобы показать решение</summary>

Готовый JavaScript должен выглядеть примерно так:

```js live-sample___house-ui-finish
const streetSelect = document.getElementById("choose-street");
const bedroomSelect = document.getElementById("choose-bedrooms");
const bathroomSelect = document.getElementById("choose-bathrooms");
const form = document.querySelector("form");
const resultCount = document.getElementById("result-count");
const output = document.getElementById("output");

let houses;

// Решение: получение данных

function fetchHouseData() {
  fetch("https://mdn.github.io/shared-assets/misc/houses.json")
    .then((response) => {
      if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
      }

      return response.json();
    })
    .then((json) => {
      houses = json;
      initializeForm();
    });
}

// Решение: завершение функции initializeForm()

function initializeForm() {
  // Создать варианты для всех различных названий улиц
  const streetArray = [];
  for (let house of houses) {
    if (!streetArray.includes(house.street)) {
      streetArray.push(house.street);
      streetSelect.appendChild(document.createElement("option")).textContent =
        house.street;
    }
  }

  // Создать варианты для всех возможных значений количества спален
  const largestBedrooms = houses.reduce(
    (largest, house) => (house.bedrooms > largest ? house.bedrooms : largest),
    houses[0].bedrooms,
  );
  let i = 1;
  while (i <= largestBedrooms) {
    bedroomSelect.appendChild(document.createElement("option")).textContent = i;
    i++;
  }

  // Создать варианты для всех возможных значений количества ванных комнат
  const largestBathrooms = houses.reduce(
    (largest, house) => (house.bathrooms > largest ? house.bathrooms : largest),
    houses[0].bathrooms,
  );
  let j = 1;
  while (j <= largestBathrooms) {
    bathroomSelect.appendChild(document.createElement("option")).textContent =
      j;
    j++;
  }
}

// Решение: завершение функции renderHouses()

function renderHouses(e) {
  // Остановить отправку формы
  e.preventDefault();

  // Отфильтровать данные
  const filteredHouses = houses.filter((house) => {
    // prettier-ignore
    const test = (streetSelect.value === "" ||
                  house.street === streetSelect.value) &&
                 (bedroomSelect.value === "" ||
                  String(house.bedrooms) === bedroomSelect.value) &&
                 (bathroomSelect.value === "" ||
                  String(house.bathrooms) === bathroomSelect.value);
    return test;
  });

  // Вывести количество результатов в абзац "result-count"
  resultCount.textContent = `Results returned: ${filteredHouses.length}`;

  // Очистить элемент вывода
  output.innerHTML = "";

  // Создать функцию renderHouse()
  function renderHouse(house) {
    // Вычислить общий размер комнат
    let totalArea = 0;
    const keys = Object.keys(house.room_sizes);
    for (let key of keys) {
      totalArea += house.room_sizes[key];
    }

    // Вывести дом в интерфейс
    const articleElem = document.createElement("article");
    articleElem.appendChild(document.createElement("h2")).textContent =
      `${house.house_number} ${house.street}`;
    const listElem = document.createElement("ul");
    listElem.appendChild(document.createElement("li")).textContent =
      `🛏️ Bedrooms: ${house.bedrooms}`;
    listElem.appendChild(document.createElement("li")).textContent =
      `🛀 Bathrooms: ${house.bathrooms}`;
    listElem.appendChild(document.createElement("li")).textContent =
      `Room area: ${totalArea}m²`;
    listElem.appendChild(document.createElement("li")).textContent =
      `Price: £${house.price}`;
    articleElem.appendChild(listElem);
    output.appendChild(articleElem);
  }

  // Передать каждый дом из отфильтрованного массива в renderHouse()
  for (let house of filteredHouses) {
    renderHouse(house);
  }
}

// Добавить обработчик отправки к элементу <form>
form.addEventListener("submit", renderHouses);

// Вызвать fetchHouseData() для инициализации приложения
fetchHouseData();
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/JSON", "Learn_web_development/Core/Scripting/Debugging_JavaScript", "Learn_web_development/Core/Scripting")}}
