---
title: Array.prototype.reduce()
short-title: reduce()
slug: Web/JavaScript/Reference/Global_Objects/Array/reduce
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{JSRef}}

Метод **`reduce()`** экземпляров {{jsxref("Array")}} последовательно выполняет переданную функцию-редьюсер для каждого элемента массива, передавая на каждый следующий шаг результат вычисления с предыдущего шага. Итогом работы редьюсера для всех элементов массива становится одно результирующее значение.

При первом запуске редьюсера ещё нет результата предыдущего вычисления. Если необходимо, можно передать начальное значение — оно будет использовано на первом шаге. В противном случае в качестве начального значения берётся элемент массива с индексом `0`, а перебор начинается со следующего элемента (с индекса `1` вместо `0`).

{{InteractiveExample("JavaScript Demo: Array.prototype.reduce()")}}

```js interactive-example
const array = [1, 2, 3, 4];

// 0 + 1 + 2 + 3 + 4
const initialValue = 0;
const sumWithInitial = array.reduce(
  (accumulator, currentValue) => accumulator + currentValue,
  initialValue,
);

console.log(sumWithInitial);
// Ожидаемый вывод: 10
```

## Синтаксис

```js-nolint
reduce(callbackFn)
reduce(callbackFn, initialValue)
```

### Параметры

- `callbackFn`
  - : Функция-редьюсер, выполняемая для каждого элемента массива. Её возвращаемое значение передаётся в качестве параметра `accumulator` при следующем вызове `callbackFn`. Результат последнего вызова становится возвращаемым значением всего метода `reduce()`. Функция вызывается со следующими аргументами:
    - `accumulator`
      - : Значение, полученное в результате предыдущего вызова `callbackFn`. При первом вызове оно равно `initialValue`, если этот параметр задан; в противном случае оно равно `array[0]`.
    - `currentValue`
      - : Значение текущего элемента массива. При первом вызове оно равно `array[0]`, если задан параметр `initialValue`; иначе оно равно `array[1]`.
    - `currentIndex`
      - : Индекс текущего элемента `currentValue` в массиве. При первом вызове он равен `0`, если параметр `initialValue` задан, и `1` — если не задан.
    - `array`
      - : Массив, для которого был вызван метод `reduce()`.
- `initialValue` {{optional_inline}}
  - : Начальное значение, которым инициализируется `accumulator` при первом вызове редьюсера.
    Если параметр `initialValue` задан, выполнение `callbackFn` начинается с первого элемента массива в качестве `currentValue`.
    Если параметр `initialValue` _не_ задан, `accumulator` получает значение первого элемента массива, а выполнение `callbackFn` начинается со второго элемента в качестве `currentValue`. В этом случае, если массив пуст (и нет первого элемента для инициализации `accumulator`), выбрасывается исключение.

### Возвращаемое значение

Единственное значение, полученное в результате выполнения функции-редьюсера для всего массива.

### Исключения

- {{jsxref("TypeError")}}
  - : Выбрасывается, если массив не содержит элементов и при этом не задан параметр `initialValue`.

## Описание

Метод `reduce()` относится к [итеративным методам](/ru/docs/Web/JavaScript/Reference/Global_Objects/Array). Он последовательно применяет функцию-редьюсер ко всем элементам массива в порядке возрастания индексов и сводит их к одному значению. На каждой итерации значение, возвращённое функцией `callbackFn`, передаётся в её следующий вызов в качестве аргумента `accumulator`. Итоговое значение `accumulator` (возвращённое `callbackFn` на последней итерации) становится результатом работы `reduce()`. Подробнее о том, как устроены методы перебора массивов, можно прочитать в справочнике по [Array](/ru/docs/Web/JavaScript/Reference/Global_Objects/Array).

Функция `callbackFn` вызывается только для тех индексов массива, которым присвоены значения. Для пустых слотов в [разрежённых массивах](/ru/docs/Web/JavaScript/Guide/Indexed_collections) она не вызывается.

В отличие от других [итеративных методов](/ru/docs/Web/JavaScript/Reference/Global_Objects/Array), метод `reduce()` не принимает аргумент `thisArg`. Функция `callbackFn` всегда вызывается со значением `undefined` в качестве `this`, которое в нестрогом режиме заменяется на `globalThis`.

Свёртка (`reduce()`) — одна из центральных концепций в [функциональном программировании](https://ru.wikipedia.org/wiki/Функциональное_программирование), где значения нельзя изменять (мутировать), поэтому для накопления результата на каждой итерации необходимо возвращать новое значение аккумулятора. Этот подход перенесён и в JavaScript: по возможности рекомендуется использовать [синтаксис расширения (spread)](/ru/docs/Web/JavaScript/Reference/Operators/Spread_syntax) или другие способы копирования для создания новых массивов и объектов в качестве аккумулятора, а не изменять существующий объект. Если же аккумулятор всё-таки изменяется на месте, не забывайте возвращать изменённый объект из редьюсера, иначе на следующей итерации в `accumulator` попадёт `undefined`. В то же время копирование аккумулятора на каждом шаге может привести к повышенному расходу памяти и снижению производительности — подробнее об этом рассказано в разделе [Когда не стоит использовать reduce()](#когда_не_стоит_использовать_reduce). В подобных ситуациях для сохранения производительности и читаемости лучше воспользоваться обычным циклом `for`.

Метод `reduce()` является [обобщённым](/ru/docs/Web/JavaScript/Reference/Global_Objects/Array). От значения `this` ему требуется только наличие свойства `length` и свойств с целочисленными ключами.

### Крайние случаи

Если в массиве всего один элемент (независимо от его позиции) и параметр `initialValue` не задан, либо если `initialValue` задан, но массив пуст, то это единственное значение возвращается _без_ вызова `callbackFn`.

Если `initialValue` задан и массив не пуст, метод `reduce()` всегда начинает вызывать редьюсер с индекса `0`.

Если `initialValue` не задан, поведение метода зависит от длины массива (больше `1`, равна `1` или равна `0`), как показано в примере ниже:

```js
const getMax = (a, b) => Math.max(a, b);

// Редьюсер вызывается для каждого элемента массива, начиная с индекса 0
[1, 100].reduce(getMax, 50); // 100
[50].reduce(getMax, 10); // 50

// Редьюсер вызывается один раз — для элемента с индексом 1
[1, 100].reduce(getMax); // 100

// Редьюсер не вызывается
[50].reduce(getMax); // 50
[].reduce(getMax, 1); // 1

[].reduce(getMax); // TypeError
```

## Примеры

### Как работает reduce() без начального значения

Код ниже показывает, что происходит при вызове `reduce()` для массива без указания начального значения.

```js
const array = [15, 16, 17, 18, 19];

function reducer(accumulator, currentValue, index) {
  const returns = accumulator + currentValue;
  console.log(
    `accumulator: ${accumulator}, currentValue: ${currentValue}, index: ${index}, returns: ${returns}`,
  );
  return returns;
}

array.reduce(reducer);
```

Редьюсер будет вызван четыре раза; аргументы и возвращаемые значения на каждом шаге приведены в таблице:

|                 | `accumulator` | `currentValue` | `index` | Возвращаемое значение |
| --------------- | ------------- | -------------- | ------- | --------------------- |
| Первый вызов    | `15`          | `16`           | `1`     | `31`                  |
| Второй вызов    | `31`          | `17`           | `2`     | `48`                  |
| Третий вызов    | `48`          | `18`           | `3`     | `66`                  |
| Четвёртый вызов | `66`          | `19`           | `4`     | `85`                  |

Параметр `array` в процессе работы не меняется — он всегда равен `[15, 16, 17, 18, 19]`. Метод `reduce()` вернёт результат последнего вызова редьюсера (`85`).

### Как работает reduce() с начальным значением

Теперь выполним свёртку того же массива по тому же алгоритму, но передадим `initialValue`, равное `10`, вторым аргументом в `reduce()`:

```js
[15, 16, 17, 18, 19].reduce(
  (accumulator, currentValue) => accumulator + currentValue,
  10,
);
```

В этом случае редьюсер будет вызван пять раз; аргументы и возвращаемые значения на каждом шаге будут такими:

|                 | `accumulator` | `currentValue` | `index` | Возвращаемое значение |
| --------------- | ------------- | -------------- | ------- | --------------------- |
| Первый вызов    | `10`          | `15`           | `0`     | `25`                  |
| Второй вызов    | `25`          | `16`           | `1`     | `41`                  |
| Третий вызов    | `41`          | `17`           | `2`     | `58`                  |
| Четвёртый вызов | `58`          | `18`           | `3`     | `76`                  |
| Пятый вызов     | `76`          | `19`           | `4`     | `95`                  |

В данном случае метод `reduce()` вернёт `95`.

### Суммирование значений в массиве объектов

Чтобы сложить значения, хранящиеся в массиве объектов, **необходимо** указать `initialValue` — тогда каждый элемент пройдёт через функцию-редьюсер.

```js
const objects = [{ x: 1 }, { x: 2 }, { x: 3 }];
const sum = objects.reduce(
  (accumulator, currentValue) => accumulator + currentValue.x,
  0,
);

console.log(sum); // 6
```

### Последовательный конвейер функций

Функция `pipe` принимает последовательность функций и возвращает новую функцию. Когда эту новую функцию вызывают с аргументом, переданные функции выполняются по очереди, и каждая следующая получает результат работы предыдущей.

```js
const pipe =
  (...functions) =>
  (initialValue) =>
    functions.reduce((acc, fn) => fn(acc), initialValue);

// Базовые функции для композиции
const double = (x) => 2 * x;
const triple = (x) => 3 * x;
const quadruple = (x) => 4 * x;

// Составные функции для умножения на конкретные числа
const multiply6 = pipe(double, triple);
const multiply9 = pipe(triple, triple);
const multiply16 = pipe(quadruple, quadruple);
const multiply24 = pipe(double, triple, quadruple);

// Использование
multiply6(6); // 36
multiply9(9); // 81
multiply16(16); // 256
multiply24(10); // 240
```

### Последовательный запуск промисов

[Последовательное выполнение промисов](/ru/docs/Web/JavaScript/Guide/Using_promises#композиция) по сути представляет собой тот же конвейер функций из предыдущего раздела, но выполняемый асинхронно.

```js
// Сравните с pipe: вместо fn(acc) используется acc.then(fn),
// а initialValue гарантированно оборачивается в промис
const asyncPipe =
  (...functions) =>
  (initialValue) =>
    functions.reduce((acc, fn) => acc.then(fn), Promise.resolve(initialValue));

// Базовые функции для композиции
const p1 = async (a) => a * 5;
const p2 = async (a) => a * 2;
// В композиции могут участвовать и обычные функции, не возвращающие промис,
// поскольку все значения в итоге оборачиваются в промисы
const f3 = (a) => a * 3;
const p4 = async (a) => a * 4;

asyncPipe(p1, p2, f3, p4)(10).then(console.log); // 1200
```

Функцию `asyncPipe` можно также реализовать с помощью `async`/`await` — так её сходство с `pipe` становится ещё нагляднее:

```js
const asyncPipe =
  (...functions) =>
  (initialValue) =>
    functions.reduce(async (acc, fn) => fn(await acc), initialValue);
```

### Использование reduce() с разрежёнными массивами

Метод `reduce()` пропускает отсутствующие элементы в разрежённых массивах, но не пропускает значения `undefined`.

```js
console.log([1, 2, , 4].reduce((a, b) => a + b)); // 7
console.log([1, 2, undefined, 4].reduce((a, b) => a + b)); // NaN
```

### Вызов reduce() для массивоподобных объектов

Метод `reduce()` считывает свойство `length` объекта `this`, а затем обращается к каждому свойству, ключ которого является неотрицательным целым числом меньше `length`.

```js
const arrayLike = {
  length: 3,
  0: 2,
  1: 3,
  2: 4,
  3: 99, // игнорируется методом reduce(), так как length равен 3
};
console.log(Array.prototype.reduce.call(arrayLike, (x, y) => x + y));
// 9
```

### Когда не стоит использовать reduce()

Универсальные функции высшего порядка вроде `reduce()` обладают большими возможностями, но порой их бывает непросто понять — особенно менее опытным разработчикам на JavaScript. Если код становится яснее при использовании других методов массивов, стоит взвесить компромисс между читаемостью и остальными преимуществами `reduce()`.

Стоит помнить, что `reduce()` всегда эквивалентен циклу `for...of`, за тем исключением, что вместо изменения переменной во внешней области видимости на каждой итерации возвращается новое значение:

```js
const val = array.reduce((acc, cur) => update(acc, cur), initialValue);

// Эквивалентно следующему коду:
let val = initialValue;
for (const cur of array) {
  val = update(val, cur);
}
```

Как отмечалось ранее, `reduce()` часто выбирают ради следования практикам функционального программирования с неизменяемыми данными. Поэтому разработчики, стремясь сохранить неизменяемость аккумулятора, нередко копируют его целиком на каждой итерации:

```js example-bad
const names = ["Alice", "Bob", "Tiff", "Bruce", "Alice"];
const countedNames = names.reduce((allNames, name) => {
  const currCount = Object.hasOwn(allNames, name) ? allNames[name] : 0;
  return {
    ...allNames,
    [name]: currCount + 1,
  };
}, {});
```

Такой код работает неэффективно, потому что на каждой итерации приходится копировать весь объект `allNames`, который может оказаться весьма большим в зависимости от количества уникальных имён. В худшем случае этот код имеет сложность `O(N^2)`, где `N` — длина массива `names`.

Более удачной альтернативой будет _изменять_ объект `allNames` на каждой итерации. Но раз `allNames` всё равно мутируется, имеет смысл заменить `reduce()` на обычный цикл `for`, который читается гораздо проще:

```js example-bad
const names = ["Alice", "Bob", "Tiff", "Bruce", "Alice"];
const countedNames = names.reduce((allNames, name) => {
  const currCount = allNames[name] ?? 0;
  allNames[name] = currCount + 1;
  // возвращаем allNames, иначе следующая итерация получит undefined
  return allNames;
}, Object.create(null));
```

```js example-good
const names = ["Alice", "Bob", "Tiff", "Bruce", "Alice"];
const countedNames = Object.create(null);
for (const name of names) {
  const currCount = countedNames[name] ?? 0;
  countedNames[name] = currCount + 1;
}
```

Таким образом, если аккумулятор представляет собой массив или объект и копируется на каждой итерации, в код можно случайно внести квадратичную сложность, из-за чего производительность резко упадёт на больших объёмах данных. Такое случалось и в реальных проектах — смотрите, например, статью [Making Tanstack Table 1000x faster with a 1 line change](https://jpcamara.com/2023/03/07/making-tanstack-table.html) (англ.).

Несколько уместных сценариев применения `reduce()` приведены выше (прежде всего суммирование массива, последовательный запуск промисов и конвейер функций). В других задачах часто существуют более подходящие альтернативы:

- Разворачивание массива массивов. Вместо `reduce()` используйте {{jsxref("Array/flat", "flat()")}}.

  ```js example-bad
  const flattened = array.reduce((acc, cur) => acc.concat(cur), []);
  ```

  ```js example-good
  const flattened = array.flat();
  ```

- Группировка объектов по свойству. Вместо `reduce()` используйте {{jsxref("Object.groupBy()")}}.

  ```js example-bad
  const groups = array.reduce((acc, obj) => {
    const key = obj.name;
    const curGroup = acc[key] ?? [];
    return { ...acc, [key]: [...curGroup, obj] };
  }, {});
  ```

  ```js example-good
  const groups = Object.groupBy(array, (obj) => obj.name);
  ```

- Объединение массивов, содержащихся в массиве объектов. Вместо `reduce()` используйте {{jsxref("Array/flatMap", "flatMap()")}}.

  ```js example-bad
  const friends = [
    { name: "Anna", books: ["Bible", "Harry Potter"] },
    { name: "Bob", books: ["War and peace", "Romeo and Juliet"] },
    { name: "Alice", books: ["The Lord of the Rings", "The Shining"] },
  ];
  const allBooks = friends.reduce((acc, cur) => [...acc, ...cur.books], []);
  ```

  ```js example-good
  const allBooks = friends.flatMap((person) => person.books);
  ```

- Удаление дубликатов из массива. Вместо `reduce()` используйте {{jsxref("Set")}} и {{jsxref("Array.from()")}}.

  ```js example-bad
  const uniqArray = array.reduce(
    (acc, cur) => (acc.includes(cur) ? acc : [...acc, cur]),
    [],
  );
  ```

  ```js example-good
  const uniqArray = Array.from(new Set(array));
  ```

- Удаление или добавление элементов в массиве. Вместо `reduce()` используйте {{jsxref("Array/flatMap", "flatMap()")}}.

  ```js example-bad
  // Берёт массив чисел и заменяет полные квадраты парой их квадратных корней
  const roots = array.reduce((acc, cur) => {
    if (cur < 0) return acc;
    const root = Math.sqrt(cur);
    if (Number.isInteger(root)) return [...acc, root, root];
    return [...acc, cur];
  }, []);
  ```

  ```js example-good
  const roots = array.flatMap((val) => {
    if (val < 0) return [];
    const root = Math.sqrt(val);
    if (Number.isInteger(root)) return [root, root];
    return [val];
  });
  ```

  Если требуется только удалить лишние элементы из массива, можно также воспользоваться {{jsxref("Array/filter", "filter()")}}.

- Поиск элементов или проверка выполнения условия для элементов. Вместо `reduce()` используйте {{jsxref("Array/find", "find()")}} и {{jsxref("Array/findIndex", "findIndex()")}}, либо {{jsxref("Array/some", "some()")}} и {{jsxref("Array/every", "every()")}}. Дополнительное преимущество этих методов в том, что они завершают работу сразу, как только результат становится известен, не перебирая весь массив.

  ```js example-bad
  const allEven = array.reduce((acc, cur) => acc && cur % 2 === 0, true);
  ```

  ```js example-good
  const allEven = array.every((val) => val % 2 === 0);
  ```

В тех случаях, когда `reduce()` действительно является лучшим выбором, подробные комментарии и осмысленные имена переменных помогут компенсировать снижение читаемости.

## Спецификации

{{Specifications}}

## Совместимость с браузерами

{{Compat}}

## Смотрите также

- [Полифил для `Array.prototype.reduce` в `core-js`](https://core-js.io/docs/features/ecmascript/array) (англ.)
- [Полифил `es-shims` для `Array.prototype.reduce`](https://www.npmjs.com/package/array.prototype.reduce) (англ.)
- Руководство [Индексированные коллекции](/ru/docs/Web/JavaScript/Guide/Indexed_collections)
- {{jsxref("Array")}}
- {{jsxref("Array.prototype.map()")}}
- {{jsxref("Array.prototype.flat()")}}
- {{jsxref("Array.prototype.flatMap()")}}
- {{jsxref("Array.prototype.reduceRight()")}}
- {{jsxref("TypedArray.prototype.reduce()")}}
- {{jsxref("Object.groupBy()")}}
- {{jsxref("Map.groupBy()")}}
