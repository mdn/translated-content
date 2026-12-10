---
title: "Desafío: Generador de historias absurdas"
short-title: "Desafío: Generador de historias"
slug: Learn_web_development/Core/Scripting/Silly_story_generator
l10n:
  sourceCommit: 7ff752fba26e0bb950998bb5476157ff96c7d314
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Arrays", "Learn_web_development/Core/Scripting/Conditionals", "Learn_web_development/Core/Scripting")}}

En este desafío tendrás que tomar parte de lo que has aprendido hasta ahora en este módulo y aplicarlo para crear una aplicación divertida que genere historias absurdas al azar. Por el camino, pondremos a prueba lo que sabes sobre variables, matemáticas, cadenas y arreglos. ¡Que te diviertas!

## Punto de partida

Para empezar, haz clic en el botón **Play** de uno de los paneles de código de abajo para abrir el ejemplo proporcionado en MDN Playground. Luego sigue las instrucciones de la sección [Resumen del proyecto](#resumen_del_proyecto) para completar la funcionalidad de JavaScript.

```html live-sample___silly-story-start live-sample___silly-story-finish
<div>
  <label for="custom-name">Enter custom name:</label>
  <input id="custom-name" type="text" placeholder="" />
</div>
<fieldset>
  <legend>Choose locale:</legend>
  <label for="us">US</label
  ><input id="us" type="radio" name="uk-us" value="us" checked />
  <label for="uk">UK</label
  ><input id="uk" type="radio" name="uk-us" value="uk" />
</fieldset>
<div>
  <button class="generate">Generate random story</button>
</div>
<!-- Thanks a lot to Willy Aguirre for his help with the code for this assessment -->
<p class="story"></p>
```

```css hidden live-sample___silly-story-start live-sample___silly-story-finish
body {
  font: 1.2em / 1.5 system-ui;
  margin: 0 auto;
  width: 500px;
}

fieldset {
  border: 0;
}

fieldset,
legend {
  padding: 0;
  margin: 0;
}

input[type="text"] {
  margin-top: 5px;
  padding: 5px;
  width: 50%;
  display: block;
}

div,
fieldset {
  margin-top: 20px;
}

p {
  margin-top: 10px;
  background: #ffc125;
  padding: 20px;
  visibility: hidden;
}
```

```js live-sample___silly-story-start
// Complete variable definitions and random functions

const customName = document.getElementById("custom-name");
const generateBtn = document.querySelector(".generate");
const story = document.querySelector(".story");

function randomValueFromArray(array) {
  const random = Math.floor(Math.random() * array.length);
  return array[random];
}

// Raw text strings

// Willy the Goblin
// Big Daddy
// Father Christmas

// the soup kitchen
// Disneyland
// the White House

// spontaneously combusted
// melted into a puddle on the sidewalk
// turned into a slug and slithered away

// Partial return random string function

function returnRandomStoryString() {
  // It was 94 Fahrenheit outside, so :insertx: went for a walk. When they got to :inserty:, they stared in horror for a few moments, then :insertz:. Bob saw the whole thing, but was not surprised — :insertx: weighs 300 pounds, and it was a hot day.

  return storyText;
}

// Event listener and partial generate function definition

generateBtn.addEventListener("click", generateStory);

function generateStory() {
  if (customName.value !== "") {
    const name = customName.value;
  }

  if (document.getElementById("uk").checked) {
    const weight = Math.round(300);
    const temperature = Math.round(94);
  }

  // TODO: replace "" with the correct expression
  story.textContent = "";
  story.style.visibility = "visible";
}
```

{{EmbedLiveSample("silly-story-start", "100%", 300)}}

## Resumen del proyecto

Se te han proporcionado algunas cadenas de texto y funciones de JavaScript; tienes que escribir el JavaScript necesario para convertir esto en un programa que funcione y que haga lo siguiente:

- Genere una historia absurda cuando se presione el botón "Generate random story".
- Reemplace el nombre predeterminado "Bob" de la historia por un nombre personalizado, solo si se escribe un nombre en el campo de texto "Enter custom name" antes de presionar el botón de generar.
- Convierta las cantidades y unidades de peso y temperatura predeterminadas de EE. UU. en la historia a sus equivalentes del Reino Unido si el botón de opción UK está seleccionado antes de presionar el botón de generar.
- Genere una nueva historia absurda al azar cada vez que se presione el botón.

### Variables y funciones iniciales

En el JavaScript, debajo del comentario "Complete variable definitions and random function", tienes tres constantes que guardan referencias a:

- El campo de texto "Enter custom name": `customName`.
- El botón "Generate random story": `generateBtn`.
- El elemento {{htmlelement("p")}} al final del cuerpo del HTML, en el que se copiará la historia: `story`.

Además, tienes una función llamada `randomValueFromArray()` que recibe un arreglo como entrada y devuelve al azar uno de los elementos guardados en él.

Debajo del comentario "Raw text strings" tienes algunas cadenas de texto comentadas que servirán como entrada de nuestro programa. Queremos que quites los comentarios de estas cadenas y las guardes en constantes, así:

1. Guarda el primer grupo de tres cadenas en un arreglo llamado `characters`.
2. Guarda el segundo grupo de tres cadenas en un arreglo llamado `places`.
3. Guarda el tercer grupo de tres cadenas en un arreglo llamado `events`.

### Completar la función `returnRandomStoryString()`

Debajo del comentario "Partial return random string function" tienes una función `returnRandomStoryString()` a medio completar, que contiene una cadena de texto larga comentada y una sentencia `return` que devuelve un valor llamado `storyText`.

Para completar esta función:

1. Quita el comentario de la cadena de texto larga y guárdala en una variable llamada `storyText`. Debe ser una plantilla literal.
2. Añade tres constantes llamadas `randomCharacter`, `randomPlace` y `randomEvent` justo encima de la plantilla literal. Su valor debe ser el resultado de tres llamadas a `randomValueFromArray()`, que devolverán una cadena al azar de los arreglos `characters`, `places` y `events`, respectivamente.
3. En la plantilla literal, reemplaza `:insertx:`, `:inserty:` y `:insertz:` por expresiones incrustadas que contengan `randomCharacter`, `randomPlace` y `randomEvent`, respectivamente.

### Completar la función `generateStory()`

Debajo del comentario "Event listener and partial generate function definition" tienes un par de elementos de código:

- Una línea que añade un detector del evento `click` a la variable `generateBtn`, para que, al hacer clic en el botón que representa, se ejecute la función `generateStory()`.
- Una definición a medio completar de la función `generateStory()`. Durante el resto del desafío irás completando líneas dentro de esta función para que funcione correctamente.

Sigue estos pasos para completar la función:

1. Crea una nueva variable llamada `newStory` y asígnale como valor una llamada a `returnRandomStoryString()`. Esta función es necesaria para crear una nueva historia al azar cada vez que se presione el botón. Si asignáramos `storyText` directamente a `newStory`, solo podríamos generar una historia nueva una vez.
2. Dentro del primer bloque `if`, añade una llamada a un método de reemplazo de cadenas para reemplazar el nombre `Bob` de la cadena `newStory` por la variable `name`. En este bloque estamos diciendo: "Si se escribió un valor en el campo de texto `customName`, reemplaza `Bob` en la historia por ese nombre personalizado".
3. Dentro del segundo bloque `if`, comprobamos si el botón de opción `uk` está seleccionado. Si es así, queremos convertir los valores de peso y temperatura de la historia de libras y grados Fahrenheit a stones y grados Celsius. Esto es lo que tienes que hacer:
   1. Busca las fórmulas para convertir libras a stones y grados Fahrenheit a grados Celsius.
   2. En la línea que define la constante `weight`, reemplaza `300` por un cálculo que convierta 300 libras a stones. Concatena `" stone"` al final del resultado de la llamada completa a `Math.round()`.
   3. En la línea que define la variable `temperature`, reemplaza `94` por un cálculo que convierta 94 grados Fahrenheit a grados Celsius. Concatena `" Celsius"` al final del resultado de la llamada completa a `Math.round()`.
   4. Justo debajo de las dos definiciones de variables, añade dos líneas más de reemplazo de cadenas que reemplacen `300 pounds` por el contenido de la variable `weight`, y `94 Fahrenheit` por el contenido de la variable `temperature`.
4. Por último, en la penúltima línea de la función, haz que la propiedad `textContent` de la variable `story` (que hace referencia al párrafo) sea igual a `newStory`.

## Sugerencias y consejos

- No necesitas modificar el HTML ni el CSS de ninguna manera.
- [`Math.round()`](/es/docs/Web/JavaScript/Reference/Global_Objects/Math/round) es un método integrado de JavaScript que redondea el resultado de un cálculo al número entero más cercano.
- Hay tres casos de cadenas que deben reemplazarse. Puedes usar el método `replace()` o alguna otra solución.

## Ejemplo

Tu aplicación terminada debería funcionar como el siguiente ejemplo en vivo:

{{EmbedLiveSample("silly-story-finish", "100%", 500)}}

<details>
<summary>Haz clic aquí para ver la solución</summary>

El JavaScript terminado debería verse más o menos así:

```js live-sample___silly-story-finish
// Complete variable definitions and random function

const customName = document.getElementById("custom-name");
const generateBtn = document.querySelector(".generate");
const story = document.querySelector(".story");

function randomValueFromArray(array) {
  const random = Math.floor(Math.random() * array.length);
  return array[random];
}

// Solution: Raw text strings

const characters = ["Willy the Goblin", "Big Daddy", "Father Christmas"];
const places = ["the soup kitchen", "Disneyland", "the White House"];
const events = [
  "spontaneously combusted",
  "melted into a puddle on the sidewalk",
  "turned into a slug and slithered away",
];

// Solution: Partial return random string function

function returnRandomStoryString() {
  const randomCharacter = randomValueFromArray(characters);
  const randomPlace = randomValueFromArray(places);
  const randomEvent = randomValueFromArray(events);

  let storyText = `It was 94 Fahrenheit outside, so ${randomCharacter} went for a walk. When they got to ${randomPlace}, they stared in horror for a few moments, then ${randomEvent}. Bob saw the whole thing, but was not surprised — ${randomCharacter} weighs 300 pounds, and it was a hot day.`;

  return storyText;
}

// Solution: Event listener and partial generate function definition

generateBtn.addEventListener("click", generateStory);

function generateStory() {
  let newStory = returnRandomStoryString();

  if (customName.value !== "") {
    const name = customName.value;
    newStory = newStory.replace("Bob", name);
  }

  if (document.getElementById("uk").checked) {
    const weight = `${Math.round(300 / 14)} stone`;
    const temperature = `${Math.round((94 - 32) * (5 / 9))} Celsius`;
    newStory = newStory.replace("300 pounds", weight);
    newStory = newStory.replace("94 Fahrenheit", temperature);
  }

  story.textContent = newStory;
  story.style.visibility = "visible";
}
```

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Arrays", "Learn_web_development/Core/Scripting/Conditionals", "Learn_web_development/Core/Scripting")}}
