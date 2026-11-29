---
title: SuppressedError
slug: Web/JavaScript/Reference/Global_Objects/SuppressedError
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

El objeto **`SuppressedError`** representa un error generado mientras se maneja otro error. Se genera durante la liberación de recursos mediante {{jsxref("Statements/using", "using")}} o {{jsxref("Statements/await_using", "await using")}}.

En comparación con {{jsxref("AggregateError")}}, `SuppressedError` representa un error que ocurrió mientras se manejaba otro error, mientras que `AggregateError` representa una lista de errores no relacionados. Es posible, eso sí, que un `SuppressedError` contenga una cadena de errores suprimidos (`e.suppressed.suppressed.suppressed...`). También es semánticamente distinto de {{jsxref("Error/cause", "cause")}}, porque el error no es _causado_ por otro error, sino que _ocurre al manejar_ otro error.

`SuppressedError` es una subclase de {{jsxref("Error")}}.

## Constructor

- {{jsxref("SuppressedError/SuppressedError", "SuppressedError()")}}
  - : Crea un nuevo objeto `SuppressedError`.

## Propiedades de instancia

_También hereda las propiedades de instancia de su padre {{jsxref("Error")}}_.

Estas propiedades se definen en `SuppressedError.prototype` y se comparten entre todas las instancias de `SuppressedError`.

- {{jsxref("Object/constructor", "SuppressedError.prototype.constructor")}}
  - : La función constructora que creó el objeto instancia. Para las instancias de `SuppressedError`, el valor inicial es el constructor {{jsxref("SuppressedError/SuppressedError", "SuppressedError")}}.
- {{jsxref("Error/name", "SuppressedError.prototype.name")}}
  - : Representa el nombre del tipo de error. Para `SuppressedError.prototype.name`, el valor inicial es `"SuppressedError"`.

> [!NOTE]
> `SuppressedError` nunca tiene la propiedad {{jsxref("Error/cause", "cause")}}, porque la semántica de `cause` se superpone con la de `suppressed`.

Estas propiedades son propias de cada instancia de `SuppressedError`.

- {{jsxref("SuppressedError/error", "error")}}
  - : Una referencia al error que provoca la supresión.
- {{jsxref("SuppressedError/suppressed", "suppressed")}}
  - : Una referencia al error que es suprimido por `error`.

## Métodos de instancia

_Hereda los métodos de instancia de su padre {{jsxref("Error")}}_.

## Ejemplos

### Capturar un SuppressedError

Se lanza un `SuppressedError` cuando ocurre un error durante la [liberación de recursos](/en-US/docs/Web/JavaScript/Guide/Resource_management). Lanzar un error provoca la limpieza del ámbito, y cada disposer durante la limpieza puede lanzar su propio error. Todos estos errores se recopilan en una cadena de instancias de `SuppressedError`, con el error original como propiedad `suppressed` y el nuevo error lanzado por el siguiente disposer como propiedad `error`.

```js
try {
  using resource1 = {
    [Symbol.dispose]() {
      throw new Error("falló la liberación de resource1");
    },
  };
  using resource2 = {
    [Symbol.dispose]() {
      throw new Error("falló la liberación de resource2");
    },
  };
  throw new TypeError("Error original");
} catch (e) {
  console.log(e instanceof SuppressedError); // true
  console.log(e.message); // "An error was suppressed during disposal"
  console.log(e.name); // "SuppressedError"
  console.log(e.error); // Error: falló la liberación de resource1
  console.log(e.suppressed); // SuppressedError: An error was suppressed during disposal
  console.log(e.suppressed.error); // Error: falló la liberación de resource2
  console.log(e.suppressed.suppressed); // TypeError: Error original
}
```

La cadena se ve así:

```plain
     SuppressedError --suppressed--> SuppressedError --suppressed--> TypeError
            |                               |
          error                           error
            |                               |
            v                               v
falló la liberación de resource1   falló la liberación de resource2
 (La liberación ocurre después)    (La liberación ocurre antes)
```

### Crear un SuppressedError

```js
try {
  throw new SuppressedError(
    new Error("Nuevo error"),
    new Error("Error original"),
    "Hola",
  );
} catch (e) {
  console.log(e instanceof SuppressedError); // true
  console.log(e.message); // "Hola"
  console.log(e.name); // "SuppressedError"
  console.log(e.error); // Error: "Nuevo error"
  console.log(e.suppressed); // Error: "Error original"
}
```

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- [Polyfill de `SuppressedError` en `core-js`](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- {{jsxref("Error")}}
- {{jsxref("Statements/using", "using")}}
- {{jsxref("Statements/await_using", "await using")}}
- {{jsxref("DisposableStack")}}
- {{jsxref("AsyncDisposableStack")}}
