---
title: yield*
slug: Web/JavaScript/Reference/Operators/yield*
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`yield*`** peut être utilisé dans les fonctions génératrices (synchrones ou asynchrones) pour déléguer à un autre objet [itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»), tel qu'un {{JSxRef("Generator")}}. Dans les fonctions génératrices asynchrones, il peut également être utilisé pour déléguer à un autre objet itérable asynchrone, tel qu'un {{JSxRef("AsyncGenerator")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur yield*")}}

```js interactive-example
function* func1() {
  yield 42;
}

function* func2() {
  yield* func1();
}

const iterator = func2();

console.log(iterator.next().value);
// Résultat attendu : 42
```

## Syntaxe

```js-nolint
yield* expression
```

### Paramètres

- `expression`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou plus qui évalue à un [itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»). Dans un générateur asynchrone, elle peut également évaluer à un [itérable asynchrone](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#les_protocoles_ditérateur_asynchrone_et_ditérable_asynchrone).

### Valeur de retour

La propriété `value` du résultat final de l'itérateur (celui dont la propriété `done` est {{Glossary("truthy", "équivalente à vrai")}}).

## Description

L'expression `yield*` itère sur l'opérande et produit chaque valeur retournée par celui-ci. Elle délègue l'itération du générateur actuel à un itérateur sous-jacent — que nous appelons respectivement «&nbsp;générateur&nbsp;» et «&nbsp;itérateur&nbsp;». `yield*` obtient d'abord l'itérateur à partir de l'opérande en appelant la méthode [`[Symbol.iterator]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator) de ce dernier. Ensuite, chaque fois que la méthode `next()` du générateur est appelée, `yield*` appelle la méthode `next()` de l'itérateur, en passant l'argument reçu par la méthode `next()` du générateur (toujours `undefined` pour le premier appel), et en produisant le même objet résultat que celui retourné par la méthode `next()` de l'itérateur. Si le résultat de l'itérateur a `done: true`, alors l'expression `yield*` cesse de s'exécuter et retourne la `value` de ce résultat.

L'opérateur `yield*` transmet également les méthodes {{JSxRef("Generator/throw", "throw()")}} et {{JSxRef("Generator/return", "return()")}} du générateur actuel à l'itérateur sous-jacent. Si le générateur actuel est fermé prématurément par l'une de ces méthodes, l'itérateur sous-jacent en est informé. Si la méthode `throw()`/`return()` du générateur est appelée, la méthode `throw()`/`return()` de l'itérateur sous-jacent est appelée avec le même argument. La valeur de retour de `throw()`/`return()` est traitée comme le résultat de la méthode `next()`, et si la méthode lève une exception, celle-ci est propagée depuis l'expression `yield*`.

Si l'itérateur sous-jacent n'a pas de méthode `return()`, l'expression `yield*` se transforme en une instruction {{JSxRef("Statements/return", "return")}}, tout comme l'appel à `return()` sur une expression {{JSxRef("Operators/yield", "yield")}} suspendue.

Si l'itérateur sous-jacent n'a pas de méthode `throw()`, cela provoque une exception {{JSxRef("TypeError")}} pour `yield*` — mais avant de lever l'erreur, la méthode `return()` de l'itérateur sous-jacent est appelée si elle existe.

## Exemples

### Déléguer à un autre générateur

Dans le code suivant, les appels à `next()` retournent à la fois les valeurs générées par `g1()` et `g2()`.

```js
function* g1() {
  yield 2;
  yield 3;
  yield 4;
}

function* g2() {
  yield 1;
  yield* g1();
  yield 5;
}

const gen = g2();

console.log(gen.next()); // {value: 1, done: false}
console.log(gen.next()); // {value: 2, done: false}
console.log(gen.next()); // {value: 3, done: false}
console.log(gen.next()); // {value: 4, done: false}
console.log(gen.next()); // {value: 5, done: false}
console.log(gen.next()); // {value: undefined, done: true}
```

### Autres objets itérables

Outre les objets générateurs, `yield*` peut également `yield` d'autres types d'objets itérables (par exemple, des tableaux, des chaînes de caractères ou des objets {{JSxRef("Functions/arguments", "arguments")}}).

```js
function* g3(...args) {
  yield* [1, 2];
  yield* "34";
  yield* args;
}

const gen = g3(5, 6);

console.log(gen.next()); // {value: 1, done: false}
console.log(gen.next()); // {value: 2, done: false}
console.log(gen.next()); // {value: "3", done: false}
console.log(gen.next()); // {value: "4", done: false}
console.log(gen.next()); // {value: 5, done: false}
console.log(gen.next()); // {value: 6, done: false}
console.log(gen.next()); // {value: undefined, done: true}
```

### La valeur de l'expression `yield*` elle-même

L'expression `yield*` est une expression, et non une instruction, elle évalue donc à une valeur.

```js
function* g4() {
  yield* [1, 2, 3];
  return "toto";
}

function* g5() {
  const g4ReturnValue = yield* g4();
  console.log(g4ReturnValue); // 'toto'
  return g4ReturnValue;
}

const gen = g5();

console.log(gen.next()); // {value: 1, done: false}
console.log(gen.next()); // {value: 2, done: false}
console.log(gen.next()); // {value: 3, done: false}
console.log(gen.next()); // {value: 'toto', done: true}
```

### Utiliser avec les générateurs asynchrones

```js
async function* g1() {
  await Promise.resolve(0);
  yield "toto";
}

function* g2() {
  yield "truc";
}

async function* g3() {
  // Peut utiliser yield* sur les itérateurs asynchrones et synchrones
  yield* g1();
  yield* g2();
}

const gen = g3();

console.log(await gen.next()); // {value: "toto", done: false}
console.log(await gen.next()); // {value: "truc", done: false}
console.log(await gen.next()); // {done: true}
```

### Transfert de méthode

Les méthodes `next()`, `throw()` et `return()` du générateur actuel sont toutes transférées à l'itérateur sous-jacent.

```js
const iterable = {
  [Symbol.iterator]() {
    let compte = 0;
    return {
      next(v) {
        console.log("next est appelé avec", v);
        compte++;
        return { value: compte, done: false };
      },
      return(v) {
        console.log("return est appelé avec", v);
        return { value: "l'itérable retourne la valeur", done: true };
      },
      throw(v) {
        console.log("throw est appelé avec", v);
        return { value: "l'itérable a levé une exception", done: true };
      },
    };
  },
};

function* gf() {
  yield* iterable;
  return "valeur de retour de gf";
}

const gen = gf();
console.log(gen.next(10));
// next est appelé avec undefined ; l'argument du premier appel à next() est toujours ignoré
// { value: 1, done: false }
console.log(gen.next(20));
// next est appelé avec 20
// { value: 2, done: false }
console.log(gen.return(30));
// return est appelé avec 30
// { value: "l'itérable retourne la valeur", done: true }
console.log(gen.next(40));
// { value: undefined, done: true } ; gen est déjà fermé

const gen2 = gf();
console.log(gen2.next(10));
// next est appelé avec undefined
// { value: 1, done: false }
console.log(gen2.throw(50));
// throw est appelé avec 50
// { value: 'valeur de retour de gf', done: true }
console.log(gen2.next(60));
// { value: undefined, done: true } ; gen2 est déjà fermé
```

Si la méthode `return()`/`throw()` de l'itérateur sous-jacent retourne `done: false`, le générateur actuel continue à s'exécuter et `yield*` continue à déléguer à l'itérateur sous-jacent.

```js
const iterable = {
  [Symbol.iterator]() {
    let compte = 0;
    return {
      next(v) {
        console.log("next est appelé avec", v);
        compte++;
        return { value: compte, done: false };
      },
      return(v) {
        console.log("return est appelé avec", v);
        return { value: "l'itérable retourne la valeur", done: false };
      },
    };
  },
};

function* gf() {
  yield* iterable;
  return "valeur de retour de gf";
}

const gen = gf();
console.log(gen.next(10));
// next est appelé avec undefined
// { value: 1, done: false }
console.log(gen.return(20));
// return est appelé avec 20
// { value: "l'itérable retourne la valeur", done: false }
console.log(gen.next(30));
// next est appelé avec 30
// { value: 2, done: false } ; gen n'est pas fermé
```

Si l'itérateur sous-jacent n'a pas de méthode `throw()` et que `throw()` du générateur est appelé, `yield*` génère une erreur.

```js
const iterable = {
  [Symbol.iterator]() {
    let compte = 0;
    return {
      next(v) {
        compte++;
        return { value: compte, done: false };
      },
    };
  },
};

function* gf() {
  yield* iterable;
  return "valeur de retour de gf";
}

const gen = gf();
gen.next(); // Le premier next() démarre l'expression yield*
gen.throw(20); // TypeError: The iterator does not provide a 'throw' method.
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Le protocole itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- L'instruction {{JSxRef("Statements/function*", "function*")}}
- L'expression {{JSxRef("Operators/function*", "function*")}}
- L'opérateur {{JSxRef("Operators/yield", "yield")}}
