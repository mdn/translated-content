---
title: "SyntaxError: 'arguments'/'eval' can't be defined or assigned to in strict mode code"
slug: Web/JavaScript/Reference/Errors/Bad_strict_arguments_eval
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript [en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement «&nbsp;'arguments' can't be defined or assigned to in strict mode code&nbsp;» ou «&nbsp;'eval' can't be defined or assigned to in strict mode code&nbsp;» se produit lorsqu'on tente de créer une {{Glossary("binding", "liaison")}} appelée `arguments` ou `eval`, ou d'assigner à un tel nom.

## Message

```plain
SyntaxError: Unexpected eval or arguments in strict mode (basé sur le moteur V8)
SyntaxError: 'arguments' can't be defined or assigned to in strict mode code (Firefox)
SyntaxError: Cannot modify 'arguments' in strict mode. (Safari)
SyntaxError: Cannot destructure to a parameter name 'arguments' in strict mode. (Safari)
SyntaxError: Cannot declare a variable named arguments in strict mode. (Safari)
SyntaxError: Cannot declare a catch variable named 'arguments' in strict mode. (Safari)
SyntaxError: 'arguments' is not a valid function name in strict mode. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En mode strict, les noms {{JSxRef("Functions/arguments", "arguments")}} et {{JSxRef("Global_Objects/eval", "eval")}} se comportent comme s'ils sont des [mots réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots_réservés)&nbsp;: vous ne pouvez pas les faire référer à autre chose que l'objet `arguments` dans les fonctions ou la fonction native `eval`.

## Exemples

### Cas invalides

```js example-bad
"use strict";

const arguments = [1, 2, 3];
console.log(Math.max(...arguments));

function toto(...arguments) {
  console.log(arguments);
}
```

### Cas valides

```js example-good
"use strict";

const args = [1, 2, 3];
console.log(Math.max(...args));

function toto(...args) {
  console.log(args);
}
```

## Voir aussi

- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- L'objet {{JSxRef("Functions/arguments", "arguments")}}
- La fonction native {{JSxRef("eval()")}}
