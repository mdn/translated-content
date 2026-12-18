---
title: "TypeError: 'caller', 'callee', and 'arguments' properties may not be accessed"
slug: Web/JavaScript/Reference/Errors/Deprecated_caller_or_arguments_usage
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript [en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement «&nbsp;'caller', 'callee', and 'arguments' properties may not be accessed on strict mode functions or the arguments objects for calls to them&nbsp;» se produit lorsque les propriétés obsolètes {{JSxRef("Functions/arguments/callee", "arguments.callee")}}, {{JSxRef("Function.prototype.caller")}} ou {{JSxRef("Function.prototype.arguments")}} sont utilisées.

## Message

```plain
TypeError: 'caller', 'callee', and 'arguments' properties may not be accessed on strict mode functions or the arguments objects for calls to them (basé sur le moteur V8 & Firefox)
TypeError: 'arguments', 'callee', and 'caller' cannot be accessed in this context. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement.

## Quel est le problème ?

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les propriétés {{JSxRef("Functions/arguments/callee", "arguments.callee")}}, {{JSxRef("Function.prototype.caller")}}, ou {{JSxRef("Function.prototype.arguments")}} sont utilisées alors qu'elles ne doivent pas l'être. Elles sont obsolètes, car elles font fuiter l'appelant de la fonction, ne sont pas standard, sont difficiles à optimiser et peuvent nuire aux performances.

## Exemples

### Les propriétés obsolètes `function.caller` ou `arguments.callee`

{{JSxRef("Function.prototype.caller")}} et [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee) sont obsolètes (se référer aux articles de la référence pour plus d'informations).

```js example-bad
"use strict";

function maFonc() {
  if (maFonc.caller === null) {
    return "La fonction a été appelée depuis la portée globale !";
  }
  return `L'appelant de cette fonction est ${maFonc.caller}`;
}

maFonc();
// TypeError: 'caller', 'callee', and 'arguments' properties may not be accessed on strict mode functions or the arguments objects for calls to them
```

### `Function.prototype.arguments`

{{JSxRef("Function.prototype.arguments")}} est obsolète (se référer à l'article de référence pour plus d'informations).

```js example-bad
"use strict";

function f(n) {
  g(n - 1);
}

function g(n) {
  console.log(`avant : ${g.arguments[0]}`);
  if (n > 0) {
    f(n);
  }
  console.log(`après : ${g.arguments[0]}`);
}

f(2);

console.log(`retourné : ${g.arguments}`);
// TypeError: 'caller', 'callee', and 'arguments' properties may not be accessed on strict mode functions or the arguments objects for calls to them
```

## Voir aussi

- [Les fonctionnalités obsolètes et dépréciées](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features)
- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- La propriété {{JSxRef("Function.prototype.arguments")}}
- La propriété {{JSxRef("Function.prototype.caller")}}
- La propriété de donnée [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee)
