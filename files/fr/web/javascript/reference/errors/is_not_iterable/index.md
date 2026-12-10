---
title: "TypeError: 'x' is not iterable"
slug: Web/JavaScript/Reference/Errors/is_not_iterable
l10n:
  sourceCommit: 1474534461893381d54c502e655f334b5568e597
---

L'exception JavaScript «&nbsp;is not iterable&nbsp;» se produit lorsque la valeur qui est [déployée](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) dans un tableau ou un appel de fonction, donnée comme opérande droit de {{JSxRef("Statements/for...of", "for...of")}}, comme argument d'une fonction telle que {{JSxRef("Promise.all")}} ou {{JSxRef("Set/Set", "Set()")}}, ou comme opérande droit d'une [destructuration](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) de tableau, n'est pas un [objet itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols). Cette erreur se produit également lorsque {{JSxRef("Array.fromAsync()")}} ou {{JSxRef("Statements/for-await...of", "for await...of")}} est utilisé avec un [objet itérable qui n'est pas asynchrone](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#les_protocoles_ditérateur_asynchrone_et_ditérable_asynchrone).

## Message

```plain
TypeError: Spread syntax requires ...iterable[Symbol.iterator] to be a function (basé sur le moteur V8 & Safari)
TypeError: %Array%.from requires that the property of the first argument, items[Symbol.iterator], when exists, be a function (basé sur le moteur V8 & Safari)
TypeError: Array.fromAsync requires that the property of the first argument, items[Symbol.asyncIterator], when exists, be a function (basé sur le moteur V8 & Safari)
TypeError: object is not iterable (cannot read property Symbol(Symbol.iterator)) (basé sur le moteur V8)
TypeError: x is not async iterable (basé sur le moteur V8)
TypeError: x is not iterable (basé sur le moteur V8 & Firefox)
TypeError: undefined is not a function (near '...y of x...') (Safari)
TypeError: Array.from: no function (Safari)
TypeError: Type error (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

La valeur qui est [décomposée](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) dans un tableau ou un appel de fonction, donnée comme opérande droit de {{JSxRef("Statements/for...of", "for...of")}}, ou comme argument d'une fonction telle que {{JSxRef("Promise.all")}} ou {{JSxRef("Set/Set", "Set()")}}, ou comme source d'un motif de [destructuration](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) de tableau, n'est pas un [objet itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols). Un itérable peut être un type itérable natif tel que {{JSxRef("Array")}}, {{JSxRef("String")}} ou {{JSxRef("Map")}}, le résultat d'un générateur, ou un objet implémentant le [protocole itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»).

```js
const nonIterable1 = {};
const nonIterable2 = { [Symbol.iterator]: 1 };

[...nonIterable1];
Math.max(...nonIterable1);
for (const x of nonIterable1);
new Set(nonIterable1);
Array.from(nonIterable2);
new Int8Array(nonIterable2);
const [] = nonIterable1;
```

## Exemples

### Déstructurer un tableau non itérable

```js example-bad
const monObj = { tableauOuObj1: {}, tableauOuObj2: [42] };

const {
  tableauOuObj1: [valeur1],
  tableauOuObj2: [valeur2],
} = monObj; // TypeError: object is not iterable

console.log(valeur1, valeur2);
```

La valeur non itérable peut se révéler être `undefined` dans certains environnements d'exécution.

### Itérer sur les propriétés d'un objet

En JavaScript, les {{JSxRef("Object")}} ne sont pas itérables à moins qu'ils n'implémentent le [protocole itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»).
Par conséquent, vous ne pouvez pas utiliser {{JSxRef("Statements/for...of", "for...of")}} pour itérer sur les propriétés d'un objet.

```js example-bad
const obj = { France: "Paris", England: "London" };
for (const p of obj) {
  // …
} // TypeError: obj is not iterable
```

À la place, vous devez utiliser {{JSxRef("Object.keys")}} ou {{JSxRef("Object.entries")}}, pour itérer sur les propriétés ou les entrées d'un objet.

```js example-good
const obj = { France: "Paris", England: "London" };
// Parcourt les noms des propriétés :
for (const pays of Object.keys(obj)) {
  const capitale = obj[pays];
  console.log(pays, capitale);
}

for (const [pays, capitale] of Object.entries(obj)) {
  console.log(pays, capitale);
}
```

Une autre option pour ce cas d'utilisation peut être d'utiliser un {{JSxRef("Map")}}&nbsp;:

```js example-good
const tabAssociatif = new Map();
tabAssociatif.set("France", "Paris");
tabAssociatif.set("England", "London");
// Parcourt les noms des propriétés :
for (const pays of tabAssociatif.keys()) {
  const capitale = tabAssociatif.get(pays);
  console.log(pays, capitale);
}

for (const capitale of tabAssociatif.values()) {
  console.log(capitale);
}

for (const [pays, capitale] of tabAssociatif.entries()) {
  console.log(pays, capitale);
}
```

### Itérer sur un générateur

[Les fonctions génératrices](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators#fonctions_génératrices) sont des fonctions que vous appelez pour produire un objet itérable.

```js example-bad
function* generate(a, b) {
  yield a;
  yield b;
}

for (const x of generate) {
  console.log(x);
} // TypeError: generate is not iterable
```

Lorsqu'elles ne sont pas appelées, l'objet {{JSxRef("Function")}} correspondant à la fonction génératrice est appelable, mais pas itérable. Appeler une fonction génératrice produit un objet itérable qui parcourt les valeurs produites pendant l'exécution de la fonction génératrice.

```js example-good
function* generate(a, b) {
  yield a;
  yield b;
}

for (const x of generate(1, 2)) {
  console.log(x);
}
```

### Itérer sur un itérable personnalisé

Les itérables personnalisés peuvent être créés en implémentant la méthode {{JSxRef("Symbol.iterator")}}. Vous devez vous assurer que votre méthode d'itérateur retourne un objet qui est un itérateur, c'est-à-dire qu'il doit avoir une méthode next.

```js example-bad
const monIterableVide = {
  [Symbol.iterator]() {
    return []; // [] est itérable, mais ce n'est pas un itérateur — il n'a pas de méthode next.
  },
};

Array.from(monIterableVide); // TypeError: monIterableVide is not iterable
```

Voici une implémentation correcte&nbsp;:

```js example-good
const monIterableVide = {
  [Symbol.iterator]() {
    return [][Symbol.iterator]();
  },
};

Array.from(monIterableVide); // []
```

## Voir aussi

- [Le protocole itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»)
- La méthode statique {{JSxRef("Object.keys()")}}
- La méthode statique {{JSxRef("Object.entries()")}}
- L'objet natif {{JSxRef("Map")}}
- [Les fonctions génératrices](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators#fonctions_génératrices)
- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
