---
title: String.prototype.padEnd()
short-title: padEnd()
slug: Web/JavaScript/Reference/Global_Objects/String/padEnd
l10n:
  sourceCommit: 3e7da1d2a751f3295e23ba1f394eea58da14a189
---

El método **`padEnd()`** de los valores {{jsxref("String")}} rellena esta cadena con una cadena dada (repetida o recortada, si hace falta) para que la cadena resultante tenga una longitud dada. El relleno se aplica desde el final de esta cadena.

{{InteractiveExample("JavaScript Demo: String.prototype.padEnd()")}}

```js interactive-example
const str1 = "Breaded Mushrooms";

console.log(str1.padEnd(25, "."));
// Expected output: "Breaded Mushrooms........"

const str2 = "200";

console.log(str2.padEnd(5));
// Expected output: "200  "
```

## Sintaxis

```js-nolint
padEnd(targetLength)
padEnd(targetLength, padString)
```

### Parámetros

- `targetLength`
  - : La longitud de la cadena resultante una vez que se haya rellenado la cadena actual `str`. Si el valor es menor o igual que `str.length`, se devuelve `str` tal cual.
- `padString` {{optional_inline}}
  - : La cadena con la que se rellena la cadena actual `str`. Si `padString` es demasiado larga para caber en `targetLength`, se recorta desde el final. El valor predeterminado es el carácter de espacio (U+0020).

### Valor devuelto

Un {{jsxref("String")}} de la longitud `targetLength` especificada, con `padString` aplicada al final.

## Ejemplos

### Uso de String.prototype.padEnd()

```js
"abc".padEnd(10); // "abc       "
"abc".padEnd(10, "foo"); // "abcfoofoof"
"abc".padEnd(6, "123456"); // "abc123"
"abc".padEnd(1); // "abc"
```

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Ver también

- [Polyfill de `String.prototype.padEnd` en `core-js`](https://core-js.io/docs/features/ecmascript/string-regexp)
- [Polyfill de `String.prototype.padEnd` de es-shims](https://www.npmjs.com/package/string.prototype.padend)
- {{jsxref("String.prototype.padStart()")}}
