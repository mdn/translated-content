---
title: arguments[Symbol.iterator]()
short-title: "[Symbol.iterator]()"
slug: Web/JavaScript/Reference/Functions/arguments/Symbol.iterator
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

La méthode **`[Symbol.iterator]()`** des objets {{JSxRef("Functions/arguments", "arguments")}} implémente le [protocole d'itération](/fr/docs/Web/JavaScript/Reference/Iteration_protocols) et permet aux objets `arguments` d'être utilisés par la plupart des syntaxes qui attendent des itérables, comme la [syntaxe de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) et les boucles {{JSxRef("Statements/for...of", "for...of")}}. Elle retourne un [objet itérateur de tableau](/fr/docs/Web/JavaScript/Reference/Global_Objects/Iterator) qui retourne la valeur de chaque indice dans l'objet `arguments`.

La valeur initiale de cette propriété est le même objet fonction que la valeur initiale de la propriété {{JSxRef("Array.prototype.values")}} (et également le même que [`Array.prototype[Symbol.iterator]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.iterator)).

## Syntaxe

```js-nolint
arguments[Symbol.iterator]()
```

### Paramètres

Aucun.

### Valeur de retour

La même valeur de retour que {{JSxRef("Array.prototype.values()")}}&nbsp;: un nouvel [objet itérable](/fr/docs/Web/JavaScript/Reference/Global_Objects/Iterator) qui retourne la valeur de chaque index dans l'objet `arguments`.

## Exemples

### Utiliser une boucle `for...of`

Notez que vous avez rarement besoin d'appeler cette méthode directement. L'existence de la méthode `[Symbol.iterator]()` rend les objets `arguments` [itérables](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol), et les syntaxes d'itération comme la boucle `for...of` appellent automatiquement cette méthode pour obtenir l'itérateur à parcourir.

```js
function f() {
  for (const letter of arguments) {
    console.log(letter);
  }
}
f("w", "y", "k", "o", "p");
```

### Implémenter manuellement l'itérateur

Vous pouvez toujours appeler manuellement la méthode `next()` de l'objet itérateur retourné pour obtenir un contrôle maximal sur le processus d'itération.

```js
function f() {
  const argsIter = arguments[Symbol.iterator]();
  console.log(argsIter.next().value); // w
  console.log(argsIter.next().value); // y
  console.log(argsIter.next().value); // k
  console.log(argsIter.next().value); // o
  console.log(argsIter.next().value); // p
}
f("w", "y", "k", "o", "p");
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet {{JSxRef("Functions/arguments", "arguments")}}
- La méthode {{JSxRef("Array.prototype.values()")}}
- La propriété statique {{JSxRef("Symbol.iterator")}}
- [Le protocole d'itération](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
