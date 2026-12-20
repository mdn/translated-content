---
title: Décalage à droite (>>)
slug: Web/JavaScript/Reference/Operators/Right_shift
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **décalage à droite (`>>`)** retourne un nombre ou un grand entier dont la représentation binaire est celle du premier opérande décalée du nombre de bits défini vers la droite. Les bits en excès décalés vers la droite sont écartés, et des copies du bit le plus à gauche sont insérées à gauche. Cette opération est également appelée «&nbsp;décalage à droite avec propagation du signe&nbsp;» ou «&nbsp;décalage arithmétique à droite&nbsp;», car le signe du nombre résultant est le même que celui du premier opérande.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de décalage à droite (>>)")}}

```js interactive-example
const a = 5; //  00000000000000000000000000000101
const b = 2; //  00000000000000000000000000000010
const c = -5; //  11111111111111111111111111111011

console.log(a >> b); //  00000000000000000000000000000001
// Résultat attendu : 1

console.log(c >> b); //  11111111111111111111111111111110
// Résultat attendu : -2
```

## Syntaxe

```js-nolint
x >> y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 11 (addition) ou plus. Sa valeur est convertie en [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier). Pour les nombres, les cinq bits les plus bas donnent le nombre de décalages. Pour les grands entiers, un compte négatif inverse la direction du décalage.

### Valeur de retour

Un entier signé sur 32 bits ou un grand entier représentant `x` décalé vers la droite du nombre de décalages.

## Description

L'opérateur `>>` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Pour les nombres, l'opérateur retourne un entier sur 32 bits. Pour les grands entiers, l'opérateur retourne un grand entier. Il commence par [forcer les deux opérandes à des valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre) et teste leurs types. Il effectue un décalage à droite sur les grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il convertit les deux opérandes en [entiers sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) et effectue un décalage à droite sur les nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Comme le nouveau bit le plus à gauche a la même valeur que le bit le plus à gauche précédent, le bit de signe (le bit le plus à gauche) ne change pas. D'où le nom «&nbsp;propagation du signe&nbsp;».

L'opérateur agit sur la représentation binaire de l'opérande de gauche en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement). Considérons les représentations binaires sur 32 bits des nombres décimaux (base 10) `9` et `-9`&nbsp;:

```plain
     9 (base 10) : 00000000000000000000000000001001 (base 2)
    -9 (base 10) : 11111111111111111111111111110111 (base 2)
```

La représentation binaire en complément à deux du nombre décimal négatif (base 10) `-9` est formée en inversant tous les bits de son nombre opposé, qui est `9` et `00000000000000000000000000001001` en binaire, puis en ajoutant `1`.

Dans les deux cas, le signe du nombre binaire est donné par son bit le plus à gauche&nbsp;: pour le nombre décimal positif `9`, le bit le plus à gauche de la représentation binaire est `0`, et pour le nombre décimal négatif `-9`, le bit le plus à gauche de la représentation binaire est `1`.

Étant donné ces représentations binaires des nombres décimaux (base 10) `9` et `-9`&nbsp;:

`9 >> 2` produit `2`&nbsp;:

```plain
     9 (base 10) : 00000000000000000000000000001001 (base 2)
                   --------------------------------
9 >> 2 (base 10) : 00000000000000000000000000000010 (base 2) = 2 (base 10)
```

Notez comment les deux bits les plus à droite, `01`, ont été décalés, et comment deux copies du bit le plus à gauche, `0`, ont été décalées depuis la gauche.

`-9 >> 2` produit `-3`&nbsp;:

```plain
     -9 (base 10) : 11111111111111111111111111110111 (base 2)
                    --------------------------------
-9 >> 2 (base 10) : 11111111111111111111111111111101 (base 2) = -3 (base 10)
```

Notez comment les deux bits les plus à droite, `11`, ont été décalés. Mais en ce qui concerne les bits les plus à gauche&nbsp;: dans ce cas, le bit le plus à gauche est `1`. Donc deux copies de ce bit `1` le plus à gauche ont été décalées depuis la gauche — ce qui préserve le signe négatif.

La représentation binaire `11111111111111111111111111111101` est égale au nombre décimal négatif (base 10) `-3`, car tous les entiers négatifs sont stockés en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement), et celui-ci peut être calculé en inversant tous les bits de la représentation binaire du nombre décimal positif (base 10) `3`, qui est `00000000000000000000000000000011`, puis en ajoutant un.

Si l'opérande de gauche est un nombre avec plus de 32 bits, les bits les plus significatifs sont supprimés. Par exemple, l'entier suivant avec plus de 32 bits est converti en un entier sur 32 bits&nbsp;:

```plain
Avant : 11100110111110100000000000000110000000000001
Après :             10100000000000000110000000000001
```

L'opérande de droite est converti en un entier non signé sur 32 bits, puis pris modulo 32, donc le décalage réel est toujours un entier positif compris entre 0 et 31, inclus. Par exemple, `100 >> 32` est équivalent à `100 >> 0` (et produit `100`), car 32 modulo 32 est 0.

> [!WARNING]
> Vous pouvez voir des gens utilisant `>> 0` pour tronquer les nombres en entiers. Le décalage à droite de n'importe quel nombre `x` par `0` retourne `x` converti en un entier sur 32 bits, ce qui supprime également les bits de tête pour les nombres en dehors de la plage -2147483648 à 2147483647. Utilisez plutôt [`Math.trunc()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc#utiliser_des_opérations_bit_à_bit_pour_tronquer_les_nombres).

Pour les grands entiers, il n'y a pas de troncature. Conceptuellement, comprenez les grands entiers positifs comme ayant un nombre infini de bits de tête `0`, et les grands entiers négatifs comme ayant un nombre infini de bits de tête `1`.

## Exemples

### Utiliser le décalage à droite

```js
9 >> 2; // 2
-9 >> 2; // -3

9n >> 2n; // 2n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs binaires dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_binaires)
- [Affectation après décalage à droite (`>>=`)](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift_assignment)
- [Décalage à droite non signé (`>>>`)](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift)
