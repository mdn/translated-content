---
title: Exponentiation (**)
slug: Web/JavaScript/Reference/Operators/Exponentiation
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'exponentiation (`**`)** retourne le résultat de l'élévation du premier opérande à la puissance du second. Il est équivalent à {{JSxRef("Math.pow()")}}, sauf qu'il accepte également des [grands entiers](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt) comme opérandes.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'exponentiation (**)")}}

```js interactive-example
console.log(3 ** 4);
// Résultat attendu : 81

console.log(10 ** -2);
// Résultat attendu : 0.01

console.log(2 ** (3 ** 2));
// Résultat attendu : 512

console.log((2 ** 3) ** 2);
// Résultat attendu : 64
```

## Syntaxe

```js-nolint
x ** y
```

### Paramètres

- `x`
  - : Une incrémentation préfixée (`++x`), une décrémentation préfixée (`--x`), ou une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 15 (opérateurs en suffixe) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 13 (exponentiation) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier représentant `x` élevé à la puissance `y`.

## Description

L'opérateur `**` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir les deux opérandes en valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue l'exponentiation de grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il effectue l'exponentiation sur les nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Pour les nombres et les grands entiers, `0` élevé à une puissance positive retourne `0`, et `0` élevé à une puissance de `0` retourne `1`. Pour les nombres, `0` élevé à un nombre négatif retourne `Infinity`, `-0` élevé à un entier impair négatif retourne `-Infinity`, et `-0` élevé à tout autre nombre négatif retourne `Infinity`.

`NaN ** 0` (et l'équivalent `Math.pow(NaN, 0)`) est l'un des rares cas où {{JSxRef("NaN")}} ne se propage pas à travers les opérations mathématiques — il retourne `1` malgré le fait que l'opérande soit `NaN`. De plus, le comportement où la `base` est 1 et un `exposant` est non fini (±Infini ou `NaN`) est différent de la norme IEEE 754, qui définit que le résultat doit être 1, tandis que JavaScript retourne `NaN` pour préserver la compatibilité avec son comportement original.

Pour l'exponentiation des grands entiers, une {{JSxRef("RangeError")}} est levée si l'exposant `y` est négatif. En effet, tout exposant négatif donne probablement un résultat compris entre 0 et 1 (sauf si la base est `1`, `-1` ou `0`), qui est arrondi à zéro, et c'est probablement une erreur de développement.

L'opérateur d'exponentiation est [associatif à droite](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau)&nbsp;: `a ** b ** c` est égal à `a ** (b ** c)`.

Dans la plupart des langages, tels que PHP, Python et d'autres qui possèdent un opérateur d'exponentiation (`**`), l'opérateur d'exponentiation est défini pour avoir une priorité plus élevée que les opérateurs unaires, tels que l'unaire `+` et l'unaire `-`, mais il existe quelques exceptions. Par exemple, dans Bash, l'opérateur `**` est défini pour avoir une priorité inférieure à celle des opérateurs unaires.

En JavaScript, vous ne pouvez pas écrire une expression d'exponentiation ambiguë. C'est-à-dire que vous ne pouvez pas mettre un opérateur unaire (avec [précédence 14](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau), y compris `+`/`-`/`~`/`!`/`delete`/`void`/`typeof`/`await`) immédiatement avant le nombre de base&nbsp;: [le faire lève une SyntaxError](/fr/docs/Web/JavaScript/Reference/Errors/Unparenthesized_unary_expr_lhs_exponentiation). Notez que `++` et `--` sont autorisés, car chacun n'a qu'une seule interprétation syntaxiquement valide.

Par exemple, `-2 ** 2` est 4 dans Bash, mais est -4 dans d'autres langages (comme Python). C'est invalide en JavaScript, car l'opération est ambiguë. Vous devez mettre des parenthèses autour de l'un ou l'autre côté — par exemple, comme `-(2 ** 2)` — pour rendre l'intention non ambiguë.

Notez que certains langages de programmation utilisent le symbole caret `^` pour l'exponentiation, mais JavaScript utilise ce symbole pour [l'opérateur XOR binaire](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR).

## Exemples

### Exponentiation en utilisant des nombres

```js
2 ** 3; // 8
3 ** 2; // 9
3 ** 2.5; // 15.588457268119896
10 ** -1; // 0.1
2 ** 1024; // Infinity
NaN ** 2; // NaN
NaN ** 0; // 1
1 ** Infinity; // NaN
```

D'autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
2 ** "3"; // 8
2 ** "bonjour"; // NaN
```

### Exponentiation en utilisant des grands entiers

```js
2n ** 3n; // 8n
2n ** 1024n; // Un très grand nombre, mais pas Infinity
```

Vous ne pouvez pas mélanger des opérandes de grands entiers et des nombres dans l'exponentiation.

```js example-bad
2n ** 2; // TypeError: Cannot mix BigInt and other types, use explicit conversions
2 ** 2n; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

Pour effectuer une exponentiation avec un grand entier et un nombre qui n'est pas un grand entier, convertissez l'un ou l'autre des opérandes&nbsp;:

```js
2n ** BigInt(2); // 4n
Number(2n) ** 2; // 4
```

### Associativité

```js-nolint
2 ** 3 ** 2; // 512
2 ** (3 ** 2); // 512
(2 ** 3) ** 2; // 64
```

### Utiliser avec les opérateurs unaire

Pour inverser le signe du résultat d'une expression d'exponentiation&nbsp;:

```js
-(2 ** 2); // -4
```

Pour forcer la base d'une expression d'exponentiation à être un nombre négatif&nbsp;:

```js
(-2) ** 2; // 4
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Addition (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Addition)
- [Soustraction (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Subtraction)
- [Division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
- [Multiplication (`*`)](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
