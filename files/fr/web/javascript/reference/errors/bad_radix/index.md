---
title: "RangeError: radix must be an integer"
slug: Web/JavaScript/Reference/Errors/Bad_radix
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;radix must be an integer at least 2 and no greater than 36&nbsp;» se produit lorsque le paramètre optionnel `radix` de la méthode {{JSxRef("Number.prototype.toString()")}} ou de la méthode {{JSxRef("BigInt.prototype.toString()")}} a été défini et n'est pas compris entre 2 et 36.

## Message

```plain
RangeError: toString() radix argument must be between 2 and 36 (basé sur le moteur V8 & Safari)
RangeError: radix must be an integer at least 2 and no greater than 36 (Firefox)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

Le paramètre optionnel `radix` de la méthode {{JSxRef("Number.prototype.toString()")}} ou de la méthode {{JSxRef("BigInt.prototype.toString()")}} est défini. Sa valeur doit être un entier (un nombre) compris entre 2 et 36, définissant la base du système numérique à utiliser pour représenter les valeurs numériques. Par exemple, le nombre décimal (base 10) 169 est représenté en hexadécimal (base 16) comme A9.

Pourquoi la valeur de ce paramètre est-elle limitée à 36&nbsp;? Une base supérieure à 10 utilise des caractères alphabétiques comme chiffres&nbsp;; par conséquent, la base ne peut pas être supérieure à 36, puisque l'alphabet latin (utilisé par le français et de nombreuses autres langues) ne comporte que 26 caractères.

Les bases les plus courantes&nbsp;:

- 2 pour [les nombres binaires <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Binary_number),
- 8 pour [les nombres octaux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Octal),
- 10 pour [les nombres décimaux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Decimal),
- 16 pour [les nombres hexadécimaux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Hexadecimal).

## Exemples

### Cas invalides

```js example-bad
(42).toString(0);
(42).toString(1);
(42).toString(37);
(42).toString(150);
// Vous ne pouvez pas utiliser une chaîne de caractères comme ceci pour le formatage :
(12071989).toString("MM-dd-yyyy");
```

### Cas valides

```js example-good
(42).toString(2); // "101010" (binaire)
(13).toString(8); // "15" (octal)
(0x42).toString(10); // "66" (décimal)
(100000).toString(16); // "186a0" (hexadécimal)
```

## Voir aussi

- La méthode {{JSxRef("Number.prototype.toString()")}}
- La méthode {{JSxRef("BigInt.prototype.toString()")}}
