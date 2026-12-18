---
title: Décalage à gauche (<<)
slug: Web/JavaScript/Reference/Operators/Left_shift
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **décalage à gauche (`<<`)** retourne un nombre ou un grand entier dont la représentation binaire est celle du premier opérande décalé du nombre de bits défini vers la gauche. Les bits en excès à gauche sont écartés et des bits à zéro sont introduits à droite.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de décalage à gauche (<<)", "shorter")}}

```js interactive-example
const a = 5; // 00000000000000000000000000000101
const b = 2; // 00000000000000000000000000000010

console.log(a << b); // 00000000000000000000000000010100
// Résultat attendu : 20
```

## Syntaxe

```js-nolint
x << y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en un [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou un [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 11 (addition) ou plus. Sa valeur est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou un [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier). Pour les nombres, les cinq bits les plus bas donnent le nombre de décalages. Pour les grands entiers, un nombre négatif inverse la direction du décalage.

### Valeur de retour

Un entier signé sur 32 bits ou un grand entier représentant `x` décalé vers la gauche selon le nombre de décalages.

## Description

L'opérateur `<<` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Pour les nombres, l'opérateur retourne un entier sur 32 bits. Pour les grands entiers, l'opérateur retourne un grand entier. Il commence par [forcer les deux opérandes à des valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue un décalage à gauche sur les grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il convertit les deux opérandes en [entiers sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) et effectue un décalage à gauche sur les nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

L'opérateur agit sur la représentation binaire de l'opérande gauche en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement). Par exemple, `9 << 2` donne 36&nbsp;:

```plain
     9 (base 10): 00000000000000000000000000001001 (base 2)
                  --------------------------------
9 << 2 (base 10): 00000000000000000000000000100100 (base 2) = 36 (base 10)
```

Le décalage binaire d'un entier sur 32 bits `x` vers la gauche de `y` bits donne `x * 2 ** y`. Par exemple, `9 << 3` est équivalent à `9 * (2 ** 3) = 9 * (8) = 72`.

Si l'opérande gauche est un nombre avec plus de 32 bits, les bits les plus significatifs sont supprimés. Par exemple, l'entier suivant avec plus de 32 bits est converti en un entier sur 32 bits&nbsp;:

```plain
Avant : 11100110111110100000000000000110000000000001
Après :             10100000000000000110000000000001
```

L'opérande de droite est converti en un entier non signé sur 32 bits, puis pris modulo 32, de sorte que le décalage réel est toujours un entier positif compris entre 0 et 31, inclus. Par exemple, `100 << 32` est équivalent à `100 << 0` (et produit `100`), car 32 modulo 32 vaut 0.

> [!WARNING]
> Vous pouvez voir des gens utilisant `<< 0` pour tronquer les nombres en entiers. Le décalage à gauche de n'importe quel nombre `x` de `0` retourne `x` converti en un entier sur 32 bits, ce qui supprime également les bits de tête pour les nombres en dehors de la plage -2147483648 à 2147483647. Utilisez plutôt [`Math.trunc()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc#utiliser_des_opérations_bit_à_bit_pour_tronquer_les_nombres).

Pour les grands entiers, il n'y a pas de troncature. Conceptuellement, comprenez que les grands entiers positifs ont un nombre infini de bits de tête `0`, et les grands entiers négatifs ont un nombre infini de bits de tête `1`.

## Exemples

### Utiliser le décalage à gauche

```js
9 << 3; // 72

// 9 * (2 ** 3) = 9 * (8) = 72

9n << 3n; // 72n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs binaires dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_binaires)
- [Affectation après décalage à gauche (`<<=`)](/fr/docs/Web/JavaScript/Reference/Operators/Left_shift_assignment)
