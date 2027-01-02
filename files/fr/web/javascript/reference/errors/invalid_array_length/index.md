---
title: "RangeError: invalid array length"
slug: Web/JavaScript/Reference/Errors/Invalid_array_length
l10n:
  sourceCommit: 1474534461893381d54c502e655f334b5568e597
---

L'exception JavaScript «&nbsp;Invalid array length&nbsp;» se produit lorsque la longueur d'un tableau est définie comme étant négative, un nombre à virgule flottante ou dépasse le maximum pris en charge par la plateforme (c'est-à-dire lors de la création d'un {{JSxRef("Array")}} ou d'un {{JSxRef("ArrayBuffer")}}, ou lors de la définition de la propriété {{JSxRef("Array/length", "length")}}).

La longueur maximale autorisée pour un tableau dépend de la plateforme, du navigateur et de la version du navigateur.
Pour {{JSxRef("Array")}} la longueur maximale est 2<sup>32</sup>-1.
Pour {{JSxRef("ArrayBuffer")}} la longueur maximale est 2<sup>31</sup>-1 (2GiB-1) sur les systèmes 32 bits.
À partir de la version 89 de Firefox, la valeur maximale de {{JSxRef("ArrayBuffer")}} est 2<sup>33</sup> (8GiB) sur les systèmes 64 bits.

> [!NOTE]
> `Array` et `ArrayBuffer` sont des structures de données indépendantes (l'implémentation de l'une n'affecte pas l'autre).

## Message

```plain
RangeError: invalid array length (basé sur le moteur V8 & Firefox)
RangeError: Array size is not a small enough positive integer. (Safari)

RangeError: Invalid array buffer length (basé sur le moteur V8)
RangeError: length too large (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

L'erreur peut apparaître lorsqu'on tente de produire un {{JSxRef("Array")}} ou un {{JSxRef("ArrayBuffer")}} avec une longueur invalide, ce qui inclut&nbsp;:

- Une longueur négative, par le biais du constructeur ou de la définition de la propriété {{JSxRef("Array/length", "length")}}.
- Une longueur non entière, par le biais du constructeur ou de la définition de la propriété {{JSxRef("Array/length", "length")}}. (Le constructeur `ArrayBuffer` convertit la longueur en entier, mais le constructeur `Array` ne le fait pas.)
- Un dépassement de la longueur maximale prise en charge par la plateforme. Pour les tableaux, la longueur maximale est 2<sup>32</sup>-1. Pour `ArrayBuffer`, la longueur maximale est 2<sup>31</sup>-1 (2GiB-1) sur les systèmes 32 bits, ou 2<sup>33</sup> (8GiB) sur les systèmes 64 bits. Cela peut se produire par le biais du constructeur, de la définition de la propriété `length`, ou des méthodes de tableau qui définissent implicitement la propriété `length` (comme {{JSxRef("Array/push", "push")}} et {{JSxRef("Array/concat", "concat")}}).

Si vous créez un `Array` en utilisant le constructeur, vous voulez probablement utiliser la notation littérale à la place, car le premier argument est interprété comme la longueur du `Array`. Sinon, vous voulez peut-être limiter la longueur avant de définir la propriété `length`, ou de l'utiliser comme argument du constructeur.

## Exemples

### Cas invalides

```js example-bad
new Array(2 ** 40);
new Array(-1);
new ArrayBuffer(2 ** 32); // Système 32 bits
new ArrayBuffer(-1);

const a = [];
a.length -= 1; // définit la propriété length à -1

const b = new Array(2 ** 32 - 1);
b.length += 1; // définit la propriété length à 2^32
b.length = 2.5; // définit la propriété length à un nombre à virgule flottante

const c = new Array(2.5); // passe un nombre à virgule flottante

// Modification concurrente qui fait accidentellement croître le tableau à l'infini
const arr = [1, 2, 3];
for (const e of arr) {
  arr.push(e * 10);
}
```

### Cas valides

```js example-good
[2 ** 40]; // [ 1099511627776 ]
[-1]; // [ -1 ]
new ArrayBuffer(2 ** 31 - 1);
new ArrayBuffer(2 ** 33); // Système 64 bits après Firefox 89
new ArrayBuffer(0);

const a = [];
a.length = Math.max(0, a.length - 1);

const b = new Array(2 ** 32 - 1);
b.length = Math.min(0xffffffff, b.length + 1);
// 0xffffffff est la notation hexadécimale pour 2^32 - 1
// ce qui peut également s'écrire (-1 >>> 0)

b.length = 3;

const c = new Array(3);

// Puisque les méthodes de tableau enregistrent la longueur avant
// d'itérer, il est sûr de faire croître le tableau pendant l'itération
const arr = [1, 2, 3];
arr.forEach((e) => arr.push(e * 10));
```

## Voir aussi

- L'objet natif {{JSxRef("Array")}}
- La propriété {{JSxRef("Array/length", "length")}}
- L'objet natif {{JSxRef("ArrayBuffer")}}
