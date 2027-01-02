---
title: Décalage à droite non signé (>>>)
slug: Web/JavaScript/Reference/Operators/Unsigned_right_shift
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **décalage à droite non signé (`>>>`)** retourne un nombre dont la représentation binaire correspond au premier opérande décalé vers la droite du nombre de bits défini par le second opérande. Les bits excédentaires décalés vers la droite sont éliminés, et des zéros sont ajoutés à gauche. Cette opération est également appelée «&nbsp;décalage à droite avec remplissage de zéros&nbsp;», car le bit de signe devient `0`, ce qui fait que le nombre résultant est toujours positif. Le décalage à droite non signé n'accepte pas les valeurs [de grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de décalage à droite non signé (>>>)")}}

```js interactive-example
const a = 5; //  00000000000000000000000000000101
const b = 2; //  00000000000000000000000000000010
const c = -5; //  11111111111111111111111111111011

console.log(a >>> b); //  00000000000000000000000000000001
// Résultat attendu : 1

console.log(c >>> b); //  00111111111111111111111111111110
// Résultat attendu : 1073741822
```

## Syntaxe

```js-nolint
x >>> y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 11 (addition) ou plus. Sa valeur est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe). Les cinq bits les plus bas donnent le nombre de décalages.

### Valeur de retour

Un entier non signé sur 32 bits représentant `x` décalé vers la droite selon le nombre de décalages, avec des zéros ajoutés à gauche.

## Description

Contrairement aux autres opérateurs arithmétiques et binaires, l'opérateur de décalage à droite non signé n'accepte pas les valeurs [de grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Cela s'explique par le fait qu'il remplit les bits les plus à gauche avec des zéros, mais conceptuellement, les grands entiers ont un nombre infini de bits de signe en tête, il n'y a donc pas de «&nbsp;bit le plus à gauche&nbsp;» à remplir avec des zéros.

L'opérateur agit sur la représentation binaire du premier opérande en [complément à deux <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Two's_complement). Considérons les représentations binaires sur 32 bits des nombres décimaux (base 10) `9` et `-9`&nbsp;:

```plain
     9 (base 10) : 00000000000000000000000000001001 (base 2)
    -9 (base 10) : 11111111111111111111111111110111 (base 2)
```

La représentation binaire en complément à deux du nombre décimal négatif (base 10) `-9` est formée en inversant tous les bits de son nombre opposé, qui est `9` et `00000000000000000000000000001001` en binaire, puis en ajoutant `1`.

Dans les deux cas, le signe du nombre binaire est donné par son bit le plus à gauche&nbsp;: pour le nombre décimal positif `9`, le bit le plus à gauche de la représentation binaire est `0`, et pour le nombre décimal négatif `-9`, le bit le plus à gauche de la représentation binaire est `1`.

Étant donné ces représentations binaires des nombres décimaux (base 10) `9` et `-9`&nbsp;:

Pour le nombre positif `9`, le décalage à droite avec remplissage de zéros et le [décalage à droite avec propagation du signe](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift) donnent le même résultat&nbsp;: `9 >>> 2` donne `2`, tout comme `9 >> 2`&nbsp;:

```plain
      9 (base 10) : 00000000000000000000000000001001 (base 2)
                    --------------------------------
9 >>  2 (base 10) : 00000000000000000000000000000010 (base 2) = 2 (base 10)
9 >>> 2 (base 10) : 00000000000000000000000000000010 (base 2) = 2 (base 10)
```

Notez comment les deux bits les plus à droite, `01`, ont été décalés, et deux zéros ont été insérés à gauche.

Cependant, remarquez ce qui se passe pour `-9`&nbsp;: `-9 >> 2` ([décalage à droite avec décomposition du signe](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift)) donne `-3`, mais `-9 >>> 2` (décalage à droite avec remplissage de zéros) donne 1073741821&nbsp;:

```plain
      -9 (base 10) : 11111111111111111111111111110111 (base 2)
                     --------------------------------
-9 >>  2 (base 10) : 11111111111111111111111111111101 (base 2) = -3 (base 10)
-9 >>> 2 (base 10) : 00111111111111111111111111111101 (base 2) = 1073741821 (base 10)
```

Notez comment les deux bits les plus à droite, `11`, ont été décalés. Pour `-9 >> 2` ([décalage à droite avec décomposition du signe](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift)), deux copies du bit `1` le plus à gauche ont été insérées depuis la gauche, ce qui préserve le signe négatif. En revanche, pour `-9 >>> 2` (décalage à droite avec remplissage de zéros), des zéros ont été insérés depuis la gauche, donc le signe négatif du nombre n'est pas préservé, et le résultat est à la place un nombre positif (et grand).

Si l'opérande de gauche est un nombre avec plus de 32 bits, les bits les plus significatifs sont supprimés. Par exemple, l'entier suivant avec plus de 32 bits est converti en un entier sur 32 bits&nbsp;:

```plain
Avant : 11100110111110100000000000000110000000000001
Après :             10100000000000000110000000000001
```

L'opérande de droite est converti en un entier non signé sur 32 bits, puis pris modulo 32, de sorte que le décalage réel est toujours un entier positif compris entre 0 et 31, inclus. Par exemple, `100 >>> 32` est équivalent à `100 >>> 0` (et produit `100`), car 32 modulo 32 vaut 0.

## Exemples

### Utiliser le décalage à droite non signé

```js
9 >>> 2; // 2
-9 >>> 2; // 1073741821
```

Le décalage à droite non signé ne fonctionne pas avec les grands entiers.

```js
9n >>> 2n; // TypeError: BigInts have no unsigned right shift, use >> instead
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs binaires dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_binaires)
- [Affectation après décalage à droite non signé (`>>>=`)](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift_assignment)
