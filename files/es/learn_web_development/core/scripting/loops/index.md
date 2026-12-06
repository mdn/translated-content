---
title: Código de bucle
short-title: Bucles
slug: Learn_web_development/Core/Scripting/Loops
l10n:
  sourceCommit: c529f2672b3541cc28ea687ff9266f98b1734191
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Conditionals","Learn_web_development/Core/Scripting/Test_your_skills/Loops", "Learn_web_development/Core/Scripting")}}

Los lenguajes de programación son muy útiles para completar rápidamente tareas repetitivas, desde múltiples cálculos básicos hasta casi cualquier otra situación en la que tengas muchos elementos de trabajo similares que completar. Aquí veremos las estructuras de bucle disponibles en JavaScript que resuelven esas necesidades.

<table>
  <tbody>
    <tr>
      <th scope="row">Prerrequisitos:</th>
      <td>Comprensión de <a href="/es/docs/Learn_web_development/Core/Structuring_content">HTML</a> y de los <a href="/es/docs/Learn_web_development/Core/Styling_basics">fundamentos de CSS</a>, familiaridad con los conceptos básicos de JavaScript vistos en lecciones anteriores.</td>
    </tr>
    <tr>
      <th scope="row">Resultados de aprendizaje:</th>
      <td>
        <ul>
          <li>Entender el propósito de los bucles — una estructura de código que te permite hacer algo muy parecido muchas veces sin repetir el mismo código en cada iteración.</li>
          <li>Tipos generales de bucles, como <code>for</code> y <code>while</code>.</li>
          <li>Recorrer colecciones con construcciones como <code>for...of</code> y <code>map()</code>.</li>
          <li>Salir de los bucles y continuar con la siguiente iteración.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## ¿Por qué son útiles los bucles?

Los bucles consisten en hacer lo mismo una y otra vez. A menudo, el código será ligeramente diferente en cada vuelta del bucle, o se ejecutará el mismo código pero con diferentes variables.

### Ejemplo de código de bucles

Supongamos que queremos dibujar 100 círculos aleatorios en un elemento {{htmlelement("canvas")}} (pulsa el botón _Actualizar_ para ejecutar el ejemplo una y otra vez y ver diferentes conjuntos aleatorios):

```html hidden
<button>Actualizar</button> <canvas></canvas>
```

```css hidden
html {
  width: 100%;
  height: inherit;
  background: #dddddd;
}

canvas {
  display: block;
}

body {
  margin: 0;
}

button {
  position: absolute;
  top: 5px;
  left: 5px;
}
```

{{ EmbedLiveSample('ejemplo_de_código_de_bucles', '100%', 400) }}

Este es el código JavaScript que implementa este ejemplo:

```js
const btn = document.querySelector("button");
const canvas = document.querySelector("canvas");
const ctx = canvas.getContext("2d");

canvas.width = document.documentElement.clientWidth;
canvas.height = document.documentElement.clientHeight;

function random(number) {
  return Math.floor(Math.random() * number);
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (let i = 0; i < 100; i++) {
    ctx.beginPath();
    ctx.fillStyle = "rgb(255 0 0 / 50%)";
    ctx.arc(
      random(canvas.width),
      random(canvas.height),
      random(50),
      0,
      2 * Math.PI,
    );
    ctx.fill();
  }
}

btn.addEventListener("click", draw);
```

### Con y sin bucles

No tienes que entender todo el código por ahora, pero veamos la parte del código que realmente dibuja los 100 círculos:

```js
for (let i = 0; i < 100; i++) {
  ctx.beginPath();
  ctx.fillStyle = "rgb(255 0 0 / 50%)";
  ctx.arc(
    random(canvas.width),
    random(canvas.height),
    random(50),
    0,
    2 * Math.PI,
  );
  ctx.fill();
}
```

Deberías captar la idea básica: estamos usando un bucle para ejecutar 100 iteraciones de este código, cada una de las cuales dibuja un círculo en una posición aleatoria de la página. `random(x)`, definida antes en el código, devuelve un número entero entre `0` y `x-1`.
La cantidad de código necesaria sería la misma si estuviéramos dibujando 100 círculos, 1000 o 10 000.
Solo tiene que cambiar un número.

Si no estuviéramos usando un bucle aquí, tendríamos que repetir el siguiente código para cada círculo que quisiéramos dibujar:

```js
ctx.beginPath();
ctx.fillStyle = "rgb(255 0 0 / 50%)";
ctx.arc(
  random(canvas.width),
  random(canvas.height),
  random(50),
  0,
  2 * Math.PI,
);
ctx.fill();
```

Esto sería muy aburrido y difícil de mantener.

## Recorriendo una colección

La mayoría de las veces, cuando usas un bucle, tendrás una colección de elementos y querrás hacer algo con cada uno de ellos.

Un tipo de colección es el {{jsxref("Array")}}, que conocimos en el capítulo de [Arreglos](/es/docs/Learn_web_development/Core/Scripting/Arrays) de este curso.
Pero también hay otras colecciones en JavaScript, como {{jsxref("Set")}} y {{jsxref("Map")}}.

### El bucle for...of

La herramienta básica para recorrer una colección es el bucle {{jsxref("Statements/for...of","for...of")}}:

```js
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

for (const cat of cats) {
  console.log(cat);
}
```

En este ejemplo, `for (const cat of cats)` dice:

1. Dada la colección `cats`, obtén el primer elemento de la colección.
2. Asígnalo a la variable `cat` y luego ejecuta el código entre las llaves `{}`.
3. Obtén el siguiente elemento y repite el paso 2 hasta llegar al final de la colección.

### map() y filter()

JavaScript también tiene bucles más especializados para colecciones, y aquí mencionaremos dos de ellos.

Puedes usar `map()` para hacer algo con cada elemento de una colección y crear una nueva colección que contenga los elementos modificados:

```js
function toUpper(string) {
  return string.toUpperCase();
}

const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

const upperCats = cats.map(toUpper);

console.log(upperCats);
// [ "LEOPARDO", "SERVAL", "JAGUAR", "TIGRE", "CARACAL", "LEÓN" ]
```

Aquí pasamos una función a {{jsxref("Array.prototype.map()","cats.map()")}}, y `map()` llama a la función una vez por cada elemento del arreglo, pasándole el elemento. Luego añade el valor devuelto por cada llamada a un nuevo arreglo y, finalmente, devuelve ese nuevo arreglo. En este caso, la función que proporcionamos convierte el elemento a mayúsculas, así que el arreglo resultante contiene todos nuestros gatos en mayúsculas:

```js-nolint
[ "LEOPARDO", "SERVAL", "JAGUAR", "TIGRE", "CARACAL", "LEÓN" ]
```

Puedes usar {{jsxref("Array.prototype.filter()","filter()")}} para probar cada elemento de una colección y crear una nueva colección que contenga solo los elementos que cumplan la prueba:

```js
function lCat(cat) {
  return cat.startsWith("L");
}

const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

const filtered = cats.filter(lCat);

console.log(filtered);
// [ "Leopardo", "León" ]
```

Esto se parece mucho a `map()`, excepto que la función que pasamos devuelve un [booleano](/es/docs/Learn_web_development/Core/Scripting/Variables#booleanos): si devuelve `true`, el elemento se incluye en el nuevo arreglo.
Nuestra función comprueba que el elemento empiece por la letra "L", así que el resultado es un arreglo que contiene solo los gatos cuyos nombres empiezan por "L":

```js-nolint
[ "Leopardo", "León" ]
```

Ten en cuenta que `map()` y `filter()` se usan a menudo con _expresiones de función_, que aprenderás en nuestra lección de [Funciones](/es/docs/Learn_web_development/Core/Scripting/Functions).
Con expresiones de función podríamos reescribir el ejemplo anterior de forma mucho más compacta:

```js
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

const filtered = cats.filter((cat) => cat.startsWith("L"));
console.log(filtered);
// [ "Leopardo", "León" ]
```

## El bucle estándar for

En el ejemplo anterior de "dibujar círculos" no tienes una colección de elementos que recorrer: en realidad solo quieres ejecutar el mismo código 100 veces.
En un caso así, puedes usar el bucle {{jsxref("Statements/for","for")}}.
Tiene la siguiente sintaxis:

```js-nolint
for (inicializador; condición; expresión-final) {
  // código a ejecutar
}
```

Aquí tenemos:

1. La palabra clave `for`, seguida de unos paréntesis.
2. Dentro de los paréntesis tenemos tres elementos, separados por punto y coma:
   1. Un **inicializador**: suele ser una variable con un número, que se incrementa para contar el número de veces que se ha ejecutado el bucle.
      A veces también se le llama **variable contadora**.
   2. Una **condición**: define cuándo el bucle debe dejar de repetirse.
      Suele ser una expresión con un operador de comparación, una prueba para ver si se ha cumplido la condición de salida.
   3. Una **expresión final**: siempre se evalúa (o ejecuta) cada vez que el bucle completa una iteración.
      Normalmente sirve para incrementar (o en algunos casos decrementar) la variable contadora, para acercarla al punto en que la condición deja de ser `true`.

3. Unas llaves que contienen un bloque de código: este código se ejecutará en cada iteración del bucle.

> [!NOTE]
> El tutorial interactivo de Scrimba [Aside: Loops](https://scrimba.com/learn-javascript-c0v/~02a?via=mdn)<sup>[_socio de aprendizaje de MDN_](/es/docs/MDN/Writing_guidelines/Learning_content#enlaces_externos_o_embebidos)</sup> ofrece un desglose interactivo muy útil de la sintaxis del bucle `for`.

### Cálculo de cuadrados

Veamos un ejemplo real para visualizar con más claridad lo que hacen.

```html hidden
<button id="calculate">Calcular</button>
<button id="clear">Borrar</button>
<pre id="results"></pre>
```

```js
const results = document.querySelector("#results");

function calculate() {
  for (let i = 1; i < 10; i++) {
    const newResult = `${i} x ${i} = ${i * i}`;
    results.textContent += `${newResult}\n`;
  }
  results.textContent += "\n¡Terminado!\n\n";
}

const calculateBtn = document.querySelector("#calculate");
const clearBtn = document.querySelector("#clear");

calculateBtn.addEventListener("click", calculate);
clearBtn.addEventListener("click", () => (results.textContent = ""));
```

Esto nos da el siguiente resultado:

{{ EmbedLiveSample('cálculo_de_cuadrados', '100%', 250) }}

Este código calcula los cuadrados de los números del 1 al 9 y escribe el resultado. El núcleo del código es el bucle `for` que realiza el cálculo.

Desglosemos la línea `for (let i = 1; i < 10; i++)` en sus tres partes:

1. `let i = 1`: la variable contadora, `i`, empieza en `1`. Ten en cuenta que tenemos que usar `let` para el contador, porque lo incrementamos con `i++` (que es una reasignación) en cada vuelta del bucle.
2. `i < 10`: sigue dando vueltas al bucle mientras `i` sea menor que `10`.
3. `i++`: suma uno a `i` en cada vuelta del bucle.

Dentro del bucle calculamos el cuadrado del valor actual de `i`, es decir, `i * i`. Creamos una cadena que expresa el cálculo realizado y el resultado, y añadimos esa cadena al texto de salida. También añadimos `\n`, para que la siguiente cadena que añadamos empiece en una nueva línea. Así:

1. Durante la primera ejecución, `i = 1`, así que añadiremos `1 x 1 = 1`.
2. Durante la segunda ejecución, `i = 2`, así que añadiremos `2 x 2 = 4`.
3. Y así sucesivamente…
4. Cuando `i` sea igual a `10`, dejaremos de ejecutar el bucle y pasaremos directamente al código que hay debajo, que imprime el mensaje `¡Terminado!` en una nueva línea.

### Recorriendo colecciones con un bucle for

Puedes usar un bucle `for` para recorrer una colección, en lugar de un bucle `for...of`.

Veamos de nuevo nuestro ejemplo de `for...of` de arriba:

```js
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

for (const cat of cats) {
  console.log(cat);
}
```

Podríamos reescribir ese código así:

```js
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];

for (let i = 0; i < cats.length; i++) {
  console.log(cats[i]);
}
```

En este bucle empezamos `i` en `0` y nos detenemos cuando `i` alcanza la longitud del arreglo.
Luego, dentro del bucle, usamos `i` para acceder a cada elemento del arreglo por turno.

Esto funciona perfectamente, y en las primeras versiones de JavaScript `for...of` no existía, así que esta era la forma estándar de recorrer un arreglo.
Sin embargo, ofrece más oportunidades de introducir errores en tu código. Por ejemplo:

- podrías empezar `i` en `1`, olvidando que el primer índice del arreglo es cero, no 1.
- podrías detenerte en `i <= cats.length`, olvidando que el último índice del arreglo es `length - 1`.

Por razones como estas, normalmente es mejor usar `for...of` si puedes.

A veces todavía necesitas usar un bucle `for` para recorrer un arreglo.
Por ejemplo, en el siguiente código queremos imprimir en un elemento {{htmlelement("p")}} un mensaje que enumere a nuestros gatos:

```html hidden live-sample___for-of-loop-cats live-sample___for-loop-cats live-sample___while-loop-cats live-sample___do-while-loop-cats
<p></p>
```

```js live-sample___for-of-loop-cats
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];
const pElem = document.querySelector("p");

let myFavoriteCats = "Mis grandes felinos favoritos son ";

for (const cat of cats) {
  myFavoriteCats += `${cat}, `;
}

pElem.textContent = myFavoriteCats;
```

La oración final no está muy bien formada:

{{embedlivesample("for-of-loop-cats", "100%", "60")}}

Preferiríamos una oración gramaticalmente correcta, lo que significa tratar al último gato de forma diferente:

```plain
Mis grandes felinos favoritos son Leopardo, Serval, Jaguar, Tigre, Caracal y León.
```

Para hacerlo necesitamos saber cuándo estamos en la última iteración del bucle, y para ello podemos usar un bucle `for` y examinar el valor de `i`:

```js live-sample___for-loop-cats
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];
const pElem = document.querySelector("p");

let myFavoriteCats = "Mis grandes felinos favoritos son ";

for (let i = 0; i < cats.length; i++) {
  if (i === cats.length - 1) {
    // Estamos al final del arreglo
    myFavoriteCats += `y ${cats[i]}.`;
  } else {
    myFavoriteCats += `${cats[i]}, `;
  }
}

pElem.textContent = myFavoriteCats;
```

Esto nos da el resultado que queremos:

{{embedlivesample("for-loop-cats", "100%", "60")}}

## Saliendo de bucles con break

Si quieres salir de un bucle antes de que se hayan completado todas las iteraciones, puedes usar la sentencia [break](/es/docs/Web/JavaScript/Reference/Statements/break).
Ya la vimos en el artículo anterior, cuando analizamos las [sentencias switch](/es/docs/Learn_web_development/Core/Scripting/Conditionals#sentencias_switch): cuando en una sentencia switch se cumple un caso que coincide con la expresión de entrada, la sentencia `break` sale inmediatamente de la sentencia switch y pasa al código que viene después.

Lo mismo ocurre con los bucles: una sentencia `break` saldrá inmediatamente del bucle y hará que el navegador pase al código que lo sigue.

¿Y si quisiéramos buscar en un arreglo de contactos y números de teléfono y devolver solo el número que buscamos?
Primero, un HTML sencillo: un {{htmlelement("input")}} de texto para escribir el nombre que queremos buscar, un elemento {{htmlelement("button")}} para enviar la búsqueda y un elemento {{htmlelement("p")}} para mostrar los resultados:

```html
<label for="search">Buscar por nombre de contacto: </label>
<input id="search" type="text" />
<button>Buscar</button>

<p></p>
```

Ahora pasemos al JavaScript:

```js
const contacts = [
  "Chris:2232322",
  "Sarah:3453456",
  "Bill:7654322",
  "Mary:9998769",
  "Dianne:9384975",
];
const para = document.querySelector("p");
const input = document.querySelector("input");
const btn = document.querySelector("button");

btn.addEventListener("click", () => {
  const searchName = input.value.toLowerCase();
  input.value = "";
  input.focus();
  para.textContent = "";
  for (const contact of contacts) {
    const splitContact = contact.split(":");
    if (splitContact[0].toLowerCase() === searchName) {
      para.textContent = `El número de ${splitContact[0]} es ${splitContact[1]}.`;
      break;
    }
  }
  if (para.textContent === "") {
    para.textContent = "Contacto no encontrado.";
  }
});
```

{{ EmbedLiveSample('saliendo_de_bucles_con_break', '100%', 100) }}

1. En primer lugar, tenemos algunas definiciones de variables: tenemos un arreglo con información de contactos, en el que cada elemento es una cadena que contiene un nombre y un número de teléfono separados por dos puntos.
2. A continuación, añadimos un detector de eventos al botón (`btn`) para que, al pulsarlo, se ejecute código que realiza la búsqueda y devuelve los resultados.
3. Guardamos el valor escrito en el campo de texto en una variable llamada `searchName`, y luego vaciamos el campo y le devolvemos el foco, para dejarlo listo para la siguiente búsqueda.
   Ten en cuenta que también ejecutamos el método [`toLowerCase()`](/es/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase) sobre la cadena, para que las búsquedas no distingan entre mayúsculas y minúsculas.
4. Ahora vamos a la parte interesante, el bucle `for...of`:
   1. Dentro del bucle, primero dividimos el contacto actual en el carácter de dos puntos y guardamos los dos valores resultantes en un arreglo llamado `splitContact`.
   2. Luego usamos una sentencia condicional para comprobar si `splitContact[0]` (el nombre del contacto, de nuevo en minúsculas con [`toLowerCase()`](/es/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase)) es igual al `searchName` introducido.
      Si lo es, escribimos en el párrafo una cadena que indica cuál es el número del contacto y usamos `break` para terminar el bucle.

5. Después del bucle, comprobamos si se encontró un contacto y, si no, ponemos como texto del párrafo "Contacto no encontrado.".

## Omitir iteraciones con continue

La sentencia [continue](/es/docs/Web/JavaScript/Reference/Statements/continue) funciona de forma parecida a `break`, pero en lugar de salir del bucle por completo, salta a la siguiente iteración del bucle.
Veamos otro ejemplo que recibe un número como entrada y devuelve solo los números que son cuadrados de enteros (números enteros).

El HTML es básicamente el mismo que el del último ejemplo: un campo numérico sencillo y un párrafo para la salida.

```html
<label for="number">Introducir número: </label>
<input id="number" type="number" />
<button>Generar cuadrados enteros</button>

<p>Resultado:</p>
```

El JavaScript también es casi el mismo, aunque el bucle en sí es un poco diferente:

```js
const para = document.querySelector("p");
const input = document.querySelector("input");
const btn = document.querySelector("button");

btn.addEventListener("click", () => {
  para.textContent = "Resultado: ";
  const num = input.value;
  input.value = "";
  input.focus();
  for (let i = 1; i <= num; i++) {
    let sqRoot = Math.sqrt(i);
    if (Math.floor(sqRoot) !== sqRoot) {
      continue;
    }
    para.textContent += `${i} `;
  }
});
```

Este es el resultado:

{{ EmbedLiveSample('omitir_iteraciones_con_continue', '100%', 100) }}

1. En este caso, la entrada debe ser un número (`num`). Al bucle `for` se le da un contador que empieza en 1 (porque en este caso no nos interesa el 0), una condición de salida que dice que el bucle se detendrá cuando el contador sea mayor que la entrada `num`, y un iterador que suma 1 al contador cada vez.
2. Dentro del bucle, calculamos la raíz cuadrada de cada número con [`Math.sqrt(i)`](/es/docs/Web/JavaScript/Reference/Global_Objects/Math/sqrt) y luego comprobamos si la raíz cuadrada es un entero viendo si es igual a sí misma después de redondearla hacia abajo al entero más cercano (esto es lo que [`Math.floor()`](/es/docs/Web/JavaScript/Reference/Global_Objects/Math/floor) hace con el número que recibe).
3. Si la raíz cuadrada y la raíz cuadrada redondeada hacia abajo no son iguales (`!==`), significa que la raíz cuadrada no es un número entero, así que no nos interesa. En ese caso, usamos la sentencia `continue` para saltar a la siguiente iteración del bucle sin registrar el número en ninguna parte.
4. Si la raíz cuadrada es un número entero, nos saltamos por completo el bloque `if`, así que la sentencia `continue` no se ejecuta; en su lugar, concatenamos el valor actual de `i` y un espacio al final del contenido del párrafo.

## while y do...while

`for` no es el único tipo de bucle general disponible en JavaScript. En realidad hay muchos otros y, aunque no necesitas entenderlos todos ahora, vale la pena echar un vistazo a la estructura de un par de ellos para que puedas reconocer las mismas características funcionando de una forma ligeramente diferente.

Primero, veamos el bucle [`while`](/es/docs/Web/JavaScript/Reference/Statements/while). La sintaxis de este bucle es la siguiente:

```js-nolint
inicializador
while (condición) {
  // código a ejecutar

  expresión-final
}
```

Funciona de forma muy parecida al bucle `for`, excepto que la variable inicializadora se establece antes del bucle y la expresión final se incluye dentro del bucle, después del código a ejecutar, en lugar de incluir estos dos elementos dentro de los paréntesis.
La condición se incluye dentro de los paréntesis, que van precedidos por la palabra clave `while` en lugar de `for`.

Los mismos tres elementos siguen presentes, y siguen definiéndose en el mismo orden que en el bucle for.
Esto se debe a que necesitas tener un inicializador definido antes de poder comprobar si la condición es verdadera o no.
La expresión final se ejecuta después de que se haya ejecutado el código dentro del bucle (se ha completado una iteración), lo que solo ocurrirá si la condición sigue siendo verdadera.

Veamos de nuevo nuestro ejemplo de la lista de gatos, pero reescrito para usar un bucle while:

```js live-sample___while-loop-cats
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];
const pElem = document.querySelector("p");

let myFavoriteCats = "Mis grandes felinos favoritos son ";

let i = 0;

while (i < cats.length) {
  if (i === cats.length - 1) {
    myFavoriteCats += `y ${cats[i]}.`;
  } else {
    myFavoriteCats += `${cats[i]}, `;
  }

  i++;
}

pElem.textContent = myFavoriteCats;
```

Esto sigue funcionando exactamente como se esperaba:

{{embedlivesample("while-loop-cats", "100%", "60")}}

El bucle [`do...while`](/es/docs/Web/JavaScript/Reference/Statements/do...while) es muy parecido, pero ofrece una variación de la estructura while:

```js-nolint
inicializador
do {
  // código a ejecutar

  expresión-final
} while (condición)
```

En este caso, el inicializador vuelve a ir primero, antes de que empiece el bucle. La palabra clave precede directamente a las llaves que contienen el código a ejecutar y la expresión final.

La principal diferencia entre un bucle `do...while` y un bucle `while` es que _el código dentro de un bucle `do...while` siempre se ejecuta al menos una vez_. Esto se debe a que la condición va después del código dentro del bucle. Así que siempre ejecutamos ese código y luego comprobamos si hace falta ejecutarlo de nuevo. En los bucles `while` y `for`, la comprobación va primero, así que es posible que el código nunca se ejecute.

Volvamos a escribir nuestro ejemplo de la lista de gatos para usar un bucle `do...while`:

```js live-sample___do-while-loop-cats
const cats = ["Leopardo", "Serval", "Jaguar", "Tigre", "Caracal", "León"];
const pElem = document.querySelector("p");

let myFavoriteCats = "Mis grandes felinos favoritos son ";

let i = 0;

do {
  if (i === cats.length - 1) {
    myFavoriteCats += `y ${cats[i]}.`;
  } else {
    myFavoriteCats += `${cats[i]}, `;
  }

  i++;
} while (i < cats.length);

pElem.textContent = myFavoriteCats;
```

De nuevo, esto funciona exactamente como se esperaba:

{{embedlivesample("do-while-loop-cats", "100%", "60")}}

> [!WARNING]
> Con cualquier tipo de bucle, debes asegurarte de que el inicializador se incremente o, según el caso, se decremente, para que la condición termine siendo falsa.
> Si no, el bucle continuará para siempre y, o bien el navegador lo obligará a detenerse, o bien se bloqueará. Esto se llama **bucle infinito**.

## Implementar una cuenta regresiva de lanzamiento

En este ejercicio queremos que imprimas en la caja de salida una cuenta regresiva de lanzamiento sencilla, desde 10 hasta el despegue.

Para completar el ejercicio:

1. Haz clic en **"Play"** en el bloque de código de abajo para editar el ejemplo en MDN Playground.
2. Añade código para hacer un bucle desde 10 hasta 0. Te hemos proporcionado un inicializador: `let i = 10;`.
3. En cada iteración, crea un nuevo párrafo y añádelo al `<div>` de salida, que hemos seleccionado con `const output = document.querySelector('.output');`. Te hemos proporcionado, dentro de comentarios, tres líneas de código que debes usar en algún lugar dentro del bucle:
   1. `const para = document.createElement('p');`: crea un nuevo párrafo.
   2. `output.appendChild(para);`: añade el párrafo al `<div>` de salida.
   3. `para.textContent =`: hace que el texto del párrafo sea igual a lo que pongas en el lado derecho, después del signo igual.
4. Para los distintos números de iteración que se indican abajo, escribe código que inserte el texto correspondiente en el párrafo (necesitarás una sentencia condicional y varias líneas `para.textContent =`):
   1. Si el número es 10, imprime "Cuenta regresiva 10" en el párrafo.
   2. Si el número es 0, imprime "¡Despegue!" en el párrafo.
   3. Para cualquier otro número, imprime solo el número en el párrafo.
5. ¡Recuerda incluir un iterador! Sin embargo, en este ejemplo contamos hacia atrás después de cada iteración, no hacia adelante, así que **no** quieres `i++`: ¿cómo iteras hacia abajo?

> [!NOTE]
> Si empiezas a escribir el bucle (por ejemplo, `(while(i>=0)`), es posible que el navegador se quede atascado en un bucle infinito porque todavía no has escrito la condición final. Así que ten cuidado con esto. Para evitar este problema, puedes empezar a escribir tu código dentro de un comentario y quitar el comentario cuando termines.

Si te equivocas, puedes borrar tu trabajo con el botón _Reset_ de MDN Playground. Si te quedas realmente atascado, puedes ver la solución debajo de la salida en vivo.

```html hidden live-sample___loops-1
<div class="output"></div>
```

```css hidden live-sample___loops-1
html {
  font-family: sans-serif;
}

h2 {
  font-size: 16px;
}

.a11y-label {
  margin: 0;
  text-align: right;
  font-size: 0.7rem;
  width: 98%;
}

body {
  margin: 10px;
  background: #f5f9fa;
}

.output {
  height: 410px;
  overflow: auto;
}
```

```js live-sample___loops-1
const output = document.querySelector(".output");
output.textContent = "";

// let i = 10;

// const para = document.createElement('p');
// para.textContent = ;
// output.appendChild(para);
```

{{ EmbedLiveSample("loops-1", "100%", 200) }}

<details>
<summary>Haz clic aquí para ver la solución</summary>

Tu JavaScript terminado debería verse más o menos así:

```js
const output = document.querySelector(".output");
output.textContent = "";

let i = 10;

while (i >= 0) {
  const para = document.createElement("p");
  if (i === 10) {
    para.textContent = `Cuenta regresiva ${i}`;
  } else if (i === 0) {
    para.textContent = "¡Despegue!";
  } else {
    para.textContent = i;
  }

  output.appendChild(para);

  i--;
}
```

</details>

## Completar una lista de invitados

En este ejercicio queremos que tomes una lista de nombres guardada en un arreglo y los pongas en una lista de invitados. Pero no es tan fácil: ¡no queremos dejar entrar a Phil y Lola porque son glotones y maleducados, y siempre se comen toda la comida! Tenemos dos listas, una para los invitados que se admiten y otra para los que se rechazan.

Para completar el ejercicio:

1. Haz clic en **"Play"** en el bloque de código de abajo para editar el ejemplo en MDN Playground.
2. Escribe un bucle que recorra el arreglo `people`.
3. En cada iteración del bucle, comprueba con una sentencia condicional si el elemento actual del arreglo es igual a "Phil" o a "Lola":
   1. Si lo es, concatena el elemento del arreglo al final del `textContent` del párrafo `refused`, seguido de una coma y un espacio.
   2. Si no lo es, concatena el elemento del arreglo al final del `textContent` del párrafo `admitted`, seguido de una coma y un espacio.

Ya te hemos proporcionado:

- `refused.textContent +=`: el comienzo de una línea que concatenará algo al final de `refused.textContent`.
- `admitted.textContent +=`: el comienzo de una línea que concatenará algo al final de `admitted.textContent`.

Pregunta extra: después de completar con éxito las tareas anteriores, te quedarán dos listas de nombres separados por comas, pero estarán desordenadas: habrá una coma al final de cada una. ¿Sabrías escribir líneas que quiten la última coma en cada caso y añadan un punto al final?
Consulta el artículo [Métodos útiles de cadenas](/es/docs/Learn_web_development/Core/Scripting/Useful_string_methods) si necesitas ayuda.

Si te equivocas, puedes borrar tu trabajo con el botón _Reset_ de MDN Playground. Si te quedas realmente atascado, puedes ver la solución debajo de la salida en vivo.

```html hidden live-sample___loops-2
<div class="output">
  <p class="admitted">Admitir:</p>
  <p class="refused">Rechazar:</p>
</div>
```

```css hidden live-sample___loops-2
html {
  font-family: sans-serif;
}

h2 {
  font-size: 16px;
}

.a11y-label {
  margin: 0;
  text-align: right;
  font-size: 0.7rem;
  width: 98%;
}

body {
  margin: 10px;
  background: #f5f9fa;
}

.output {
  height: 100px;
  overflow: auto;
}
```

```js live-sample___loops-2
const people = [
  "Chris",
  "Anne",
  "Colin",
  "Terri",
  "Phil",
  "Lola",
  "Sam",
  "Kay",
  "Bruce",
];

const admitted = document.querySelector(".admitted");
const refused = document.querySelector(".refused");
admitted.textContent = "Admitir: ";
refused.textContent = "Rechazar: ";

// el bucle empieza aquí

// refused.textContent += ...;
// admitted.textContent += ...;
```

{{ EmbedLiveSample("loops-2", "100%", 200) }}

<details>
<summary>Haz clic aquí para ver la solución</summary>

Tu JavaScript terminado debería verse más o menos así:

```js
const people = [
  "Chris",
  "Anne",
  "Colin",
  "Terri",
  "Phil",
  "Lola",
  "Sam",
  "Kay",
  "Bruce",
];

const admitted = document.querySelector(".admitted");
const refused = document.querySelector(".refused");

admitted.textContent = "Admitir: ";
refused.textContent = "Rechazar: ";

for (const person of people) {
  if (person === "Phil" || person === "Lola") {
    refused.textContent += `${person}, `;
  } else {
    admitted.textContent += `${person}, `;
  }
}

refused.textContent = `${refused.textContent.slice(0, -2)}.`;
admitted.textContent = `${admitted.textContent.slice(0, -2)}.`;
```

</details>

## ¿Qué tipo de bucle debes usar?

Si estás recorriendo un arreglo u otro objeto que lo admita y no necesitas acceder a la posición (índice) de cada elemento, `for...of` es la mejor opción. Es más fácil de leer y hay menos cosas que puedan salir mal.

Para otros usos, los bucles `for`, `while` y `do...while` son en gran medida intercambiables.
Todos se pueden usar para resolver los mismos problemas, y cuál uses dependerá en gran medida de tus preferencias personales: cuál te resulte más fácil de recordar o más intuitivo.
Recomendamos `for`, al menos para empezar, ya que probablemente es el más fácil para recordarlo todo: el inicializador, la condición y la expresión final tienen que ir ordenadamente dentro de los paréntesis, así que es fácil ver dónde están y comprobar que no te falta ninguno.

Veámoslos todos de nuevo.

Primero `for...of`:

```js-nolint
for (const elemento of arreglo) {
  // código a ejecutar
}
```

`for`:

```js-nolint
for (inicializador; condición; expresión-final) {
  // código a ejecutar
}
```

`while`:

```js-nolint
inicializador
while (condición) {
  // código a ejecutar

  expresión-final
}
```

y por último `do...while`:

```js-nolint
inicializador
do {
  // código a ejecutar

  expresión-final
} while (condición)
```

> [!NOTE]
> También hay otros tipos y características de bucles, que son útiles en situaciones avanzadas o especializadas y quedan fuera del alcance de este artículo. Si quieres profundizar en los bucles, lee nuestra [Guía de bucles e iteración](/es/docs/Web/JavaScript/Guide/Loops_and_iteration), de nivel avanzado.

## Resumen

Este artículo te ha mostrado los conceptos básicos y las distintas opciones disponibles para crear bucles de código en JavaScript.
¡Ahora deberías tener claro por qué los bucles son un buen mecanismo para manejar código repetitivo y tener ganas de usarlos en tus propios ejemplos!

En el siguiente artículo te daremos algunas pruebas que puedes usar para comprobar qué tan bien has entendido y retenido esta información.

## Véase también

- [Bucles e iteración en detalle](/es/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [Referencia de for...of](/es/docs/Web/JavaScript/Reference/Statements/for...of)
- [Referencia de la sentencia for](/es/docs/Web/JavaScript/Reference/Statements/for)
- Referencias de [while](/es/docs/Web/JavaScript/Reference/Statements/while) y [do...while](/es/docs/Web/JavaScript/Reference/Statements/do...while)
- Referencias de [break](/es/docs/Web/JavaScript/Reference/Statements/break) y [continue](/es/docs/Web/JavaScript/Reference/Statements/continue)

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Test_your_skills/Conditionals","Learn_web_development/Core/Scripting/Test_your_skills/Loops", "Learn_web_development/Core/Scripting")}}
