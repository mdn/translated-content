---
title: Construye tu propia función
slug: Learn_web_development/Core/Scripting/Build_your_own_function
l10n:
  sourceCommit: a4ff34eef85ccb654c5c3af7974caba396e8adcf
---

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Functions","Learn_web_development/Core/Scripting/Return_values", "Learn_web_development/Core/Scripting")}}

Con la mayor parte de la teoría esencial vista en el artículo anterior, este artículo ofrece experiencia práctica. Aquí practicarás la construcción de tu propia función personalizada. Por el camino, también explicaremos algunos detalles útiles sobre cómo trabajar con funciones.

<table>
  <tbody>
    <tr>
      <th scope="row">Prerrequisitos:</th>
      <td>Comprensión de <a href="/es/docs/Learn_web_development/Core/Structuring_content">HTML</a> y de los <a href="/es/docs/Learn_web_development/Core/Styling_basics">fundamentos de CSS</a>, familiaridad con los conceptos básicos de las funciones de JavaScript vistos en la lección anterior.</td>
    </tr>
    <tr>
      <th scope="row">Resultados de aprendizaje:</th>
      <td>
        <ul>
          <li>Experiencia en la construcción de tus propias funciones personalizadas.</li>
          <li>Añadir parámetros a tus funciones.</li>
          <li>Llamar a tu función.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Construyamos una función

La función personalizada que vamos a construir se llamará `displayMessage()`. Mostrará un cuadro de mensaje personalizado en una página web y servirá como reemplazo personalizado de la función [`alert()`](/es/docs/Web/API/Window/alert) integrada en el navegador. Ya la hemos visto antes, pero refresquemos la memoria. Escribe lo siguiente en la consola de JavaScript de tu navegador, en la página que quieras:

```js
alert("Este es un mensaje");
```

La función `alert()` recibe un único argumento: la cadena que se muestra en el cuadro de alerta. Prueba a cambiar la cadena para modificar el mensaje.

La función `alert()` es limitada: puedes cambiar el mensaje, pero no puedes cambiar fácilmente nada más, como el color o el icono. Construiremos una que resultará más divertida.

## La función básica

Para empezar, armemos una función básica.

> [!NOTE]
> Para nombrar funciones, debes seguir las mismas reglas que las [convenciones de nombres de variables](/es/docs/Learn_web_development/Core/Scripting/Variables#un_consejo_sobre_las_reglas_de_nomenclatura_de_variables). No hay problema, porque puedes distinguirlas: los nombres de las funciones llevan paréntesis después y los de las variables no.

1. Empieza creando un nuevo archivo HTML en tu sistema de archivos local y añádele el siguiente código:

   ```html
   <!doctype html>
   <html lang="en-US">
     <head>
       <meta charset="utf-8" />
       <meta name="viewport" content="width=device-width" />
       <title>Inicio de la función</title>
       <style>
         .msgBox {
           position: absolute;
           top: 50%;
           left: 50%;
           transform: translate(-50%, -50%);
           width: 200px;
           border-radius: 10px;
           background-color: #eeeeee;
           background-image: linear-gradient(
             to bottom,
             rgb(0 0 0 / 0),
             rgb(0 0 0 / 0.1)
           );
         }

         .msgBox p {
           line-height: 1.5;
           padding: 10px 20px;
           color: #333333;
         }

         .msgBox button {
           background: none;
           border: none;
           position: absolute;
           top: 0;
           right: 0;
           font-size: 1.1rem;
           color: #aaaaaa;
         }
       </style>
     </head>
     <body>
       <button>Mostrar cuadro de mensaje</button>

       <script></script>
     </body>
   </html>
   ```

   El HTML es sencillo: el `body` contiene un único `<button>`. También hemos incluido algo de CSS básico para dar estilo al cuadro de mensaje personalizado y un elemento {{htmlelement("script")}} vacío donde poner nuestro JavaScript.

2. Luego, añade lo siguiente dentro del elemento `<script>`:

   ```js
   function displayMessage() {
     // …
   }
   ```

   Empezamos con la palabra clave `function`, que indica que estamos definiendo una función. Le sigue el nombre que queremos darle a nuestra función, unos paréntesis y unas llaves. Los parámetros que queramos darle a la función van dentro de los paréntesis, y el código que se ejecuta cuando llamamos a la función va dentro de las llaves.

3. Por último, añade el siguiente código dentro de las llaves:

   ```js
   const body = document.body;

   const panel = document.createElement("div");
   panel.setAttribute("class", "msgBox");
   body.appendChild(panel);

   const msg = document.createElement("p");
   msg.textContent = "Este es un cuadro de mensaje";
   panel.appendChild(msg);

   const closeBtn = document.createElement("button");
   closeBtn.textContent = "x";
   panel.appendChild(closeBtn);

   closeBtn.addEventListener("click", () => body.removeChild(panel));
   ```

### Explicación del código de la función

Es bastante código para revisar, así que lo explicaremos parte por parte.

La primera línea selecciona el elemento {{htmlelement("body")}} usando la [API del DOM](/es/docs/Web/API/Document_Object_Model) para obtener la propiedad [`body`](/es/docs/Web/API/Document/body) del objeto global [`document`](/es/docs/Web/API/Document), y la asigna a una constante llamada `body`, para poder hacer cosas con ella más adelante:

```js
const body = document.body;
```

La siguiente sección usa una función de la API del DOM llamada {{domxref("Document.createElement()")}} para crear un elemento {{htmlelement("div")}} y guardar una referencia a él en una constante llamada `panel`. Este elemento será el contenedor exterior de nuestro cuadro de mensaje.

Luego usamos otra función de la API del DOM, {{domxref("Element.setAttribute()")}}, para establecer en nuestro panel un atributo `class` con el valor `msgBox`. Esto facilita dar estilo al elemento: si miras el CSS de la página, verás que usamos un selector de clase `.msgBox` para dar estilo al cuadro de mensaje y a su contenido.

Por último, llamamos a una función del DOM llamada {{domxref("Node.appendChild()")}} sobre la constante `body` que guardamos antes, que anida un elemento dentro de otro como hijo suyo. Indicamos el `<div>` del panel como el hijo que queremos añadir dentro del elemento `<body>`. Tenemos que hacerlo porque el elemento que creamos no aparecerá en la página por sí solo: hay que indicar dónde ponerlo.

```js
const panel = document.createElement("div");
panel.setAttribute("class", "msgBox");
body.appendChild(panel);
```

Las dos secciones siguientes usan las mismas funciones `createElement()` y `appendChild()` que ya vimos para crear dos elementos nuevos, un {{htmlelement("p")}} y un {{htmlelement("button")}}, e insertarlos en la página como hijos del `<div>` del panel. Usamos su propiedad {{domxref("Node.textContent")}}, que representa el contenido de texto de un elemento, para insertar un mensaje dentro del párrafo y una "x" dentro del botón. Este botón será el que haya que pulsar o activar cuando el usuario quiera cerrar el cuadro de mensaje.

```js
const msg = document.createElement("p");
msg.textContent = "Este es un cuadro de mensaje";
panel.appendChild(msg);

const closeBtn = document.createElement("button");
closeBtn.textContent = "x";
panel.appendChild(closeBtn);
```

Por último, llamamos a {{domxref("EventTarget/addEventListener", "addEventListener()")}} para añadir una función que se llamará cuando el usuario haga clic en el botón de "cerrar". El código eliminará todo el panel de la página, para cerrar el cuadro de mensaje.

En pocas palabras, el método `addEventListener()` se puede llamar sobre cualquier elemento de la página y normalmente recibe dos argumentos: el nombre de un evento y una función que se ejecutará cuando ocurra el evento. En este caso, el nombre del evento es `click`, lo que significa que la función se ejecutará cuando el usuario haga clic en el botón. Aprenderás mucho más sobre los eventos en nuestro [artículo sobre eventos](/es/docs/Learn_web_development/Core/Scripting/Events). El código dentro de la función usa el método {{domxref("Node.removeChild()", "removeChild()")}} para indicar que queremos eliminar un elemento hijo concreto del elemento `<body>`: en este caso, el `<div>` del panel.

```js
closeBtn.addEventListener("click", () => body.removeChild(panel));
```

Básicamente, todo este bloque de código genera un bloque de HTML como el siguiente y lo inserta en la página:

```html
<div class="msgBox">
  <p>Este es un cuadro de mensaje</p>
  <button>x</button>
</div>
```

Fue mucho código para revisar: ¡no te preocupes demasiado si ahora no recuerdas exactamente cómo funciona cada parte! Lo principal en lo que queremos centrarnos aquí es la estructura y el uso de la función, pero queríamos mostrar algo interesante en este ejemplo.

## Llamar a la función

Ya tienes la definición de tu función escrita dentro del elemento `<script>`, pero tal como está no hará nada.

1. Prueba a incluir la siguiente línea debajo de tu función para llamarla:

   ```js
   displayMessage();
   ```

   Esta línea invoca la función y hace que se ejecute de inmediato. Cuando guardes el código y lo recargues en el navegador, verás que el pequeño cuadro de mensaje aparece de inmediato, una sola vez. Al fin y al cabo, solo la llamamos una vez.

2. Ahora abre las herramientas de desarrollo del navegador en la página de ejemplo, ve a la consola de JavaScript y escribe ahí la línea otra vez: ¡verás que vuelve a aparecer! Esto es divertido: ahora tenemos una función reutilizable que podemos llamar cuando queramos.

Sin embargo, probablemente queramos que el cuadro de mensaje aparezca en respuesta a acciones del usuario y del sistema. En una aplicación real, un cuadro de mensaje así probablemente se llamaría en respuesta a que hay datos nuevos disponibles, a que ocurrió un error, a que el usuario intenta eliminar su perfil ("¿estás seguro?"), o a que el usuario añade un contacto nuevo y la operación se completa con éxito, etc.

En esta demostración, haremos que el cuadro de mensaje aparezca cuando el usuario haga clic en el botón.
Estos son los pasos que debes seguir para que funcione:

1. Borra la línea que añadiste antes (`displayMessage();`).
2. Selecciona el elemento `<button>` y guarda una referencia a él en una constante. Añade la siguiente línea a tu código, encima de la definición de la función:

   ```js
   const btn = document.querySelector("button");
   ```

3. Crea un detector de eventos para los clics en el botón que llame a nuestra función. Añade la siguiente línea después de la línea `const btn =`:

   ```js
   btn.addEventListener("click", displayMessage);
   ```

   De forma parecida al manejador del evento `click` de `closeBtn`, aquí llamamos a un código en respuesta a un clic en un botón. Pero en este caso, en lugar de llamar a una función anónima que contiene código, llamamos a nuestra función `displayMessage()` por su nombre.

4. Por último, prueba a guardar y recargar la página: ahora deberías ver aparecer el cuadro de mensaje al hacer clic en el botón.

Quizás te preguntes por qué no incluimos los paréntesis después del nombre de la función. Es porque no queremos llamar a la función de inmediato, sino solo después de hacer clic en el botón. Si pruebas a cambiar la línea a

```js example-bad
btn.addEventListener("click", displayMessage());
```

y guardas y recargas, ¡verás que el cuadro de mensaje aparece sin hacer clic en el botón! A veces, a los paréntesis en este contexto se les llama "operador de invocación de función". Solo se usan cuando quieres ejecutar la función de inmediato en el ámbito actual.

Si probaste el último experimento, asegúrate de deshacer el cambio antes de continuar.

> [!NOTE]
> Para practicar más con funciones, prueba el desafío de Scrimba<sup>[_socio de aprendizaje de MDN_](/es/docs/MDN/Writing_guidelines/Learning_content#enlaces_externos_o_embebidos)</sup> [Write your first function](https://scrimba.com/fullstack-path-c0fullstack/~04h?via=mdn).

## Mejorar la función con parámetros

Tal como está, la función todavía no es muy útil: no queremos mostrar siempre el mismo mensaje predeterminado. Mejoremos nuestra función añadiéndole algunos parámetros, para poder llamarla con distintas opciones.

1. En primer lugar, cambia la primera línea de la función:

   ```js
   function displayMessage() {
   ```

   por esta:

   ```js
   function displayMessage(msgText, msgType) {
   ```

   Ahora, cuando llamemos a la función, podremos pasar dos valores dentro de los paréntesis para indicar el mensaje que se mostrará en el cuadro y el tipo de mensaje que es.

2. Para usar el primer parámetro, cambia la siguiente línea dentro de tu función:

   ```js
   msg.textContent = "Este es un cuadro de mensaje";
   ```

   por

   ```js
   msg.textContent = msgText;
   ```

3. Por último, pero no menos importante, tienes que actualizar la llamada a la función para incluir el texto del mensaje. Cambia la siguiente línea:

   ```js
   btn.addEventListener("click", displayMessage);
   ```

   por este bloque:

   ```js
   btn.addEventListener("click", () =>
     displayMessage("¡Vaya, este es un mensaje diferente!"),
   );
   ```

   Si queremos indicar parámetros entre paréntesis para la función que llamamos, no podemos llamarla directamente: tenemos que ponerla dentro de una función anónima para que no esté en el ámbito inmediato y, por lo tanto, no se llame de inmediato. Ahora no se llamará hasta que se haga clic en el botón.

4. Recarga y prueba el código otra vez: verás que sigue funcionando bien, ¡con la diferencia de que ahora también puedes cambiar el mensaje dentro del parámetro para mostrar distintos mensajes en el cuadro!

### Un parámetro más complejo

Pasemos al siguiente parámetro. Este requiere un poco más de trabajo: haremos que, según el valor del parámetro `msgType`, la función muestre un icono diferente y un color de fondo diferente.

1. En primer lugar, descarga de GitHub los iconos necesarios para este ejercicio ([warning](https://github.com/mdn/learning-area/blob/main/javascript/building-blocks/functions/icons/warning.png) y [chat](https://github.com/mdn/learning-area/blob/main/javascript/building-blocks/functions/icons/chat.png)). En cada caso, haz clic en el botón de descarga y guárdalos en la misma ubicación que tu archivo HTML.

   > [!NOTE]
   > Los iconos de advertencia y de chat se encontraban originalmente en iconfinder.com y fueron diseñados por Nazarrudin Ansyari. ¡Gracias! (Las páginas de los iconos se movieron o eliminaron desde entonces).

2. Luego, busca el CSS dentro de tu archivo HTML. Haremos algunos cambios para dejar sitio a los iconos. Primero, cambia el ancho de `.msgBox` de:

   ```css
   width: 200px;
   ```

   a

   ```css
   width: 242px;
   ```

3. Después, dentro de la regla `.msgBox p { }`, cambia la siguiente línea:

   ```css
   padding: 10px 20px;
   ```

   por

   ```css
   padding: 10px 20px 10px 82px;
   background-position: 25px center;
   background-repeat: no-repeat;
   ```

4. Ahora tenemos que añadir código a nuestra función `displayMessage()` para mostrar los iconos. Añade el siguiente bloque justo encima de la llave de cierre (`}`) de tu función:

   ```js
   if (msgType === "warning") {
     msg.style.backgroundImage = 'url("warning.png")';
     panel.style.backgroundColor = "red";
   } else if (msgType === "chat") {
     msg.style.backgroundImage = 'url("chat.png")';
     panel.style.backgroundColor = "aqua";
   } else {
     msg.style.paddingLeft = "20px";
   }
   ```

   Aquí, si el parámetro `msgType` tiene el valor `"warning"`, se muestra el icono de advertencia y el color de fondo del panel pasa a ser rojo. Si tiene el valor `"chat"`, se muestra el icono de chat y el color de fondo del panel pasa a ser azul aguamarina. Si el parámetro `msgType` no tiene ningún valor (o tiene otro distinto), entra en juego la parte `else { }` del código: el párrafo recibe el relleno predeterminado y ningún icono, y tampoco se establece un color de fondo para el panel. Esto ofrece un estado predeterminado si no se proporciona el parámetro `msgType`, lo que significa que es un parámetro opcional.

5. Probemos nuestra función actualizada. Prueba a cambiar la llamada a `displayMessage()` de esto:

   ```js
   btn.addEventListener("click", () =>
     displayMessage("¡Vaya, este es un mensaje diferente!"),
   );
   ```

   a una de estas:

   ```js
   btn.addEventListener("click", () =>
     displayMessage(
       "Tu bandeja de entrada está casi llena: elimina algunos correos",
       "warning",
     ),
   );

   btn.addEventListener("click", () =>
     displayMessage("Brian: Hola, ¿cómo estás hoy?", "chat"),
   );
   ```

   Puedes ver lo útil que se está volviendo nuestra (ya no tan) pequeña función.

## Resultado final

Si seguiste todos los pasos anteriores, tu ejemplo debería verse así:

```html hidden live-sample___final-result
<button>Mostrar cuadro de mensaje</button>
```

```css hidden live-sample___final-result
.msgBox {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 242px;
  border-radius: 10px;
  background-color: #eeeeee;
  background-image: linear-gradient(
    to bottom,
    rgb(0 0 0 / 0),
    rgb(0 0 0 / 0.1)
  );
}

.msgBox p {
  line-height: 1.5;
  padding: 10px 20px 10px 82px;
  background-position: 25px center;
  background-repeat: no-repeat;
  color: #333333;
}

.msgBox button {
  background: none;
  border: none;
  position: absolute;
  top: 0;
  right: 0;
  font-size: 1.1rem;
  color: #aaaaaa;
}
```

```js hidden live-sample___final-result
const btn = document.querySelector("button");
btn.addEventListener("click", () =>
  displayMessage("Brian: Hola, ¿cómo estás hoy?", "chat"),
);

function displayMessage(msgText, msgType) {
  const body = document.body;

  const panel = document.createElement("div");
  panel.setAttribute("class", "msgBox");
  body.appendChild(panel);

  const msg = document.createElement("p");
  msg.textContent = msgText;
  panel.appendChild(msg);

  const closeBtn = document.createElement("button");
  closeBtn.textContent = "x";
  panel.appendChild(closeBtn);

  closeBtn.addEventListener("click", () => body.removeChild(panel));

  if (msgType === "warning") {
    msg.style.backgroundImage = 'url("warning.png")';
    panel.style.backgroundColor = "red";
  } else if (msgType === "chat") {
    msg.style.backgroundImage = 'url("chat.png")';
    panel.style.backgroundColor = "aqua";
  } else {
    msg.style.paddingLeft = "20px";
  }
}
```

{{embedlivesample("final-result","100%", "300")}}

> [!NOTE]
> Si tienes problemas para que el ejemplo funcione, compara tu código con nuestra versión terminada: haz clic en el botón Play del ejemplo renderizado para ver el código fuente completo en MDN Playground.

## Resumen

¡Felicidades por llegar al final! Este artículo te guio por todo el proceso de construir una función personalizada práctica, que con un poco más de trabajo podría trasladarse a un proyecto real. En el siguiente artículo terminaremos con las funciones explicando otro concepto esencial relacionado: los valores de retorno.

{{PreviousMenuNext("Learn_web_development/Core/Scripting/Functions","Learn_web_development/Core/Scripting/Return_values", "Learn_web_development/Core/Scripting")}}
