---
title: ET binaire (&)
slug: Web/JavaScript/Reference/Operators/Bitwise_AND
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **ET binaire (`&`)** retourne un nombre ou un grand entier dont la représentation binaire a un `1` à chaque position de bit pour laquelle les bits correspondants des deux opérandes valent `1`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: opérateur ET binaire (&)", "shorter")}}

```js interactive-example
const a = 5; // 00000000000000000000000000000101
const b = 3; // 00000000000000000000000000000011

console.log(a & b); // 00000000000000000000000000000001
// Résultat attendu : 1
```

## Syntaxe

```js-nolint
x & y
```

### Paramètres

- `x`
  - : Une expression avec [la précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 7 (ET binaire) ou plus. Sa valeur est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [la précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 8 (égalité) ou plus. Sa valeur est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).

### Valeur de retour

Un entier signé sur 32 bits ou un grand entier avec un `1` à chaque position de bit où les deux opérandes ont un `1`, et un `0` ailleurs.

## Description

L'opérateur `&` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Pour les nombres, l'opérateur retourne un entier sur 32 bits. Pour les grands entiers, l'opérateur retourne un grand entier. Il commence par [convertir les deux opérandes en valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue un ET binaire sur les grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il convertit les deux opérandes en [entiers sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) et effectue un ET binaire sur les nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

L'opérateur agit sur les représentations binaires des opérandes en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement). Chaque bit du premier opérande est associé au bit correspondant du second opérande&nbsp;: _premier bit_ au _premier bit_, _deuxième bit_ au _deuxième bit_, et ainsi de suite. L'opérateur est appliqué à chaque paire de bits, et le résultat est construit bit par bit.

La table de vérité pour l'opérateur ET est&nbsp;:

| x   | y   | x ET y |
| --- | --- | ------ |
| 0   | 0   | 0      |
| 0   | 1   | 0      |
| 1   | 0   | 0      |
| 1   | 1   | 1      |

```plain
     9 (base 10) = 00000000000000000000000000001001 (base 2)
    14 (base 10) = 00000000000000000000000000001110 (base 2)
                   --------------------------------
14 & 9 (base 10) = 00000000000000000000000000001000 (base 2) = 8 (base 10)
```

Les nombres avec plus de 32 bits voient leurs bits les plus significatifs supprimés. Par exemple, l'entier suivant avec plus de 32 bits est converti en un entier sur 32 bits&nbsp;:

```plain
Avant : 11100110111110100000000000000110000000000001
Après :             10100000000000000110000000000001
```

> [!WARNING]
> Vous pouvez voir des gens utiliser `& -1` pour tronquer les nombres en entiers. L'utilisation de l'opérateur ET binaire sur n'importe quel nombre `x` avec `-1` retourne `x` converti en un entier sur 32 bits, ce qui supprime également les bits de tête pour les nombres en dehors de la plage -2147483648 à 2147483647. Utilisez plutôt [`Math.trunc()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc#utiliser_des_opérations_bit_à_bit_pour_tronquer_les_nombres).

Pour les grands entiers, il n'y a pas de troncature. Conceptuellement, comprenez que les grands entiers positifs ont un nombre infini de bits de tête `0`, et les grands entiers négatifs ont un nombre infini de bits de tête `1`.

## Exemples

### Utiliser l'opérateur ET binaire

```js
// 9  (00000000000000000000000000001001)
// 14 (00000000000000000000000000001110)

14 & 9;
// 8  (00000000000000000000000000001000)

14n & 9n; // 8n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs binaires dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_binaires)
- [Affectation après ET binaire (`&=`)](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_AND_assignment)
