---
title: "ReferenceError: can't access lexical declaration 'X' before initialization"
slug: Web/JavaScript/Reference/Errors/Cant_access_lexical_declaration_before_init
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

L'exception JavaScript «&nbsp;can't access lexical declaration 'X' before initialization&nbsp;» se produit lorsqu'une variable lexicale est accédée avant d'avoir été initialisée.
Cela se produit dans n'importe quelle portée (global, module, fonction ou bloc) lorsqu'une variable déclarée avec {{JSxRef("let")}} ou {{JSxRef("const")}} est accédée avant l'endroit où elle est déclarée.

## Message

```plain
ReferenceError: Cannot access 'X' before initialization (basé sur le moteur V8)
ReferenceError: can't access lexical declaration 'X' before initialization (Firefox)
ReferenceError: Cannot access uninitialized variable. (Safari)
```

## Type d'erreur

{{JSxRef("ReferenceError")}}.

## Quel est le problème ?

Une variable lexicale a été accédée avant d'avoir été initialisée.
Cela se produit dans n'importe quelle portée (global, module, fonction ou bloc) lorsqu'une variable déclarée avec {{JSxRef("let")}} ou {{JSxRef("const")}} est accédée avant l'endroit où elle est déclarée.

Notez que c'est l'ordre d'exécution de l'accès et de la déclaration de la variable qui compte, et non l'ordre dans lequel les instructions apparaissent dans le code.
Pour plus d'informations, voir la description de la [zone morte temporaire](/fr/docs/Web/JavaScript/Reference/Statements/let#zone_morte_temporaire_tdz).

Ce problème ne se produit pas pour les variables déclarées avec `var`, car elles sont initialisées avec une valeur par défaut de `undefined` lorsqu'elles sont [remontées](/fr/docs/Glossary/Hoisting).

Cette erreur peut également se produire dans le cas des [importations cycliques](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#importations_cycliques) lorsqu'un module utilise une variable qui dépend de l'évaluation du module lui-même.

## Exemple

### Cas invalides

Dans ce cas, la variable `toto` est accédée avant d'être déclarée.
À ce stade, `toto` n'a pas été initialisée avec une valeur, donc accéder à la variable déclenche une erreur de référence.

```js example-bad
function test() {
  // Accède à la variable 'const' toto avant qu'elle ne soit déclarée
  console.log(toto); // ReferenceError: toto is not initialized
  const toto = 33; // 'toto' est déclarée et initialisée ici avec le mot-clé 'const'
}

test();
```

Dans cet exemple, la variable importée `a` est accédée mais n'est pas initialisée, car l'évaluation de `a.js` est bloquée par l'évaluation du module actuel `b.js`.

```js example-bad
// -- a.js (entrée du module) --
import { b } from "./b.js";

export const a = 2;

// -- b.js --
import { a } from "./a.js";

console.log(a); // ReferenceError: Cannot access 'a' before initialization
export const b = 1;
```

### Cas valides

Dans l'exemple suivant, nous déclarons correctement une variable en utilisant le mot-clé `const` avant d'y accéder.

```js example-good
function test() {
  // Déclare la variable toto
  const toto = 33;
  console.log(toto); // 33
}
test();
```

Dans cet exemple, la variable importée `a` est accédée de manière asynchrone, donc les deux modules sont évalués avant que l'accès à `a` n'a lieu.

```js example-good
// -- a.js (entrée du module) --
import { b } from "./b.js";

export const a = 2;

// -- b.js --
import { a } from "./a.js";

setTimeout(() => {
  console.log(a); // 2
}, 10);
export const b = 1;
```

## Voir aussi

- L'instruction {{JSxRef("let")}}
- L'instruction {{JSxRef("const")}}
- L'instruction {{JSxRef("var")}}
- L'instruction {{JSxRef("Statements/class", "class")}}
