---
title: Falsy
slug: Glossary/Falsy
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

<!-- cSpell:ignore falsey -->

Un valor **falsy** (a veces escrito **falsey**) es un valor que se considera falso cuando aparece en un contexto {{Glossary("Boolean", "booleano")}}.

{{Glossary("JavaScript")}} usa la {{Glossary("Type_Conversion", "conversión de tipos")}} para forzar cualquier valor a booleano en los contextos que lo requieren, como las {{Glossary("Conditional", "condicionales")}} y los {{Glossary("Loop", "bucles")}}.

La siguiente tabla contiene la lista completa de los valores falsy de JavaScript:

| Valor                       | Tipo      | Descripción                                                                                                                                                         |
| --------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| {{Glossary("null")}}        | Null      | La palabra clave [`null`](/es/docs/Web/JavaScript/Reference/Operators/null): la ausencia de cualquier valor.                                                        |
| {{Glossary("undefined")}}   | Undefined | [`undefined`](/es/docs/Web/JavaScript/Reference/Global_Objects/undefined): el valor primitivo.                                                                      |
| `false`                     | Boolean   | La palabra clave [`false`](/es/docs/Web/JavaScript/Reference/Lexical_grammar).                                                                                      |
| {{Glossary("NaN")}}         | Number    | [`NaN`](/es/docs/Web/JavaScript/Reference/Global_Objects/NaN): no es un número.                                                                                     |
| `0`                         | Number    | El cero de tipo {{jsxref("Number")}}, así como `0.0`, `0x0`, etc.                                                                                                   |
| `-0`                        | Number    | El cero negativo de tipo {{jsxref("Number")}}, así como `-0.0`, `-0x0`, etc.                                                                                        |
| `0n`                        | BigInt    | El cero de tipo {{jsxref("BigInt")}}, así como `0x0n`, etc. Ten en cuenta que no existe un cero negativo de tipo {{jsxref("BigInt")}}: la negación de `0n` es `0n`. |
| `""`                        | String    | Valor de [cadena](/es/docs/Web/JavaScript/Reference/Global_Objects/String) vacía, así como `''` y ` `` `.                                                           |
| {{domxref("document.all")}} | Object    | El único objeto falsy de JavaScript es el objeto integrado {{domxref("document.all")}}.                                                                             |

Los valores `null` y `undefined` también son {{Glossary("nullish")}}.

## Ejemplos

Ejemplos de valores _falsy_ en JavaScript (que en contextos booleanos se fuerzan a false y, por tanto, _se saltan_ el bloque `if`):

```js
if (false) {
  // Inalcanzable
}

if (null) {
  // Inalcanzable
}

if (undefined) {
  // Inalcanzable
}

if (0) {
  // Inalcanzable
}

if (-0) {
  // Inalcanzable
}

if (0n) {
  // Inalcanzable
}

if (NaN) {
  // Inalcanzable
}

if ("") {
  // Inalcanzable
}
```

### El operador lógico AND, &&

Si el primer objeto es falsy, el operador devuelve ese objeto:

```js
console.log(false && "perro");
// ↪ false

console.log(0 && "perro");
// ↪ 0
```

## Véase también

- Términos relacionados del glosario:
  - {{Glossary("Truthy")}}
  - {{Glossary("Type_coercion", "Coerción")}}
  - {{Glossary("Boolean", "Booleano")}}
- [Coerción a booleano](/es/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
