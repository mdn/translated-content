---
title: NON binaire (~)
slug: Web/JavaScript/Reference/Operators/Bitwise_NOT
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **NON binaire (`~`)** retourne un nombre ou un grand entier dont la représentation binaire a un `1` à chaque position de bit pour laquelle le bit correspondant de l'opérande est `0`, et un `0` sinon.

{{InteractiveExample("Démonstration JavaScript&nbsp;: opérateur NON binaire (~)")}}

```js interactive-example
const a = 5; // 00000000000000000000000000000101
const b = -3; // 11111111111111111111111111111101

console.log(~a); // 11111111111111111111111111111010
// Résultat attendu : -6

console.log(~b); // 00000000000000000000000000000010
// Résultat attendu : 2
```

## Syntaxe

```js-nolint
~x
```

### Paramètres

- `x`
  - : Une expression avec [la précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 14 (opérateurs préfixes) ou plus. Sa valeur est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).

### Valeur de retour

Un entier signé sur 32 bits ou un grand entier avec chaque bit de `x` inversé.

## Description

L'opérateur `~` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Pour les nombres, l'opérateur retourne un entier sur 32 bits. Pour les grands entiers, l'opérateur retourne un grand entier. Il commence par [forcer l'opérande à une valeur numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre) et teste son type. Il effectue le NON sur grand entier si l'opérande devient un grand entier&nbsp;; sinon, il convertit l'opérande en un [entier sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) et effectue le NON binaire sur le nombre.

L'opérateur agit sur les représentations binaires des opérandes en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement). L'opérateur est appliqué à chaque bit, et le résultat est construit bit par bit.

La table de vérité pour l'opération NON est&nbsp;:

| a   | NON a |
| --- | ----- |
| 0   | 1     |
| 1   | 0     |

```plain
 9 (base 10) = 00000000000000000000000000001001 (base 2)
               --------------------------------
~9 (base 10) = 11111111111111111111111111110110 (base 2) = -10 (base 10)
```

Appliquer un NON binaire sur n'importe quel entier signé sur 32 bits `x` fournit la valeur `-(x + 1)`. Par exemple, `~-5` retourne `4`.

Les nombres avec plus de 32 bits voient leurs bits les plus significatifs supprimés. Par exemple, l'entier suivant avec plus de 32 bits est converti en un entier sur 32 bits&nbsp;:

```plain
Avant : 11100110111110100000000000000110000000000001
Après :             10100000000000000110000000000001
```

> [!WARNING]
> Vous pouvez voir des gens utiliser `~~` pour tronquer les nombres en entiers. Appliquer le NON binaire à un nombre `x` deux fois retourne `x` converti en entier sur 32 bits, ce qui supprime également les bits de tête pour les nombres en dehors de la plage -2147483648 à 2147483647. Utilisez plutôt [`Math.trunc()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc#utiliser_des_opérations_bit_à_bit_pour_tronquer_les_nombres).

Pour les grands entiers, il n'y a pas de troncature. Conceptuellement, comprenez les grands entiers positifs comme ayant un nombre infini de bits de tête `0`, et les grands entiers négatifs comme ayant un nombre infini de bits de tête `1`.

## Exemples

### Utiliser l'opérateur de NON binaire

```js
~0; // -1
~-1; // 0
~1; // -2

~0n; // -1n
~4294967295n; // -4294967296n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs binaires dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_binaires)
