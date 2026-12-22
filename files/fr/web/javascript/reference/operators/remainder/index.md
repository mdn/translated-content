---
title: Reste (%)
slug: Web/JavaScript/Reference/Operators/Remainder
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur du **reste (`%`)** retourne le reste de la division d'un opérande par un second opérande. Il prend toujours le signe du dividende.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur du reste (%)")}}

```js interactive-example
console.log(13 % 5);
// Résultat attendu : 3

console.log(-13 % 5);
// Résultat attendu : -3

console.log(4 % 2);
// Résultat attendu : 0

console.log(-4 % 2);
// Résultat attendu : -0
```

## Syntaxe

```js-nolint
x % y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 12 (multiplication) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 13 (exponentiation) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier représentant le reste de la division de `x` par `y`.

## Description

L'opérateur `%` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir les deux opérandes en valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue le reste de grand entier si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il effectue le reste de nombre. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Pour l'opération `n % d`, `n` est appelé le numérateur et `d` est appelé le diviseur. L'opération retourne `NaN` si l'un des opérandes est `NaN`, si `n` est ±Infini, ou si `d` est ±0. Sinon, si `d` est ±Infini ou si `n` est ±0, le numérateur `n` est retourné.

Lorsque les deux opérandes sont non nulles et finies, le reste `r` est calculé comme `r := n - d * q` où `q` est l'entier tel que `r` ait le même signe que le numérateur `n` tout en étant aussi proche de 0 que possible.

Notez que, bien que dans la plupart des langages, '%' soit un opérateur de reste, dans certains (par exemple, [Python, Perl <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Modulo_operation#In_programming_languages)) il s'agit d'un opérateur modulo. Le modulo est défini comme `k := n - d * q` où `q` est l'entier tel que `k` ait le même signe que le diviseur `d` tout en étant aussi proche de 0 que possible. Pour deux valeurs du même signe, les deux sont équivalents, mais lorsque les opérandes ont des signes différents, le résultat du modulo a toujours le même signe que le _diviseur_, tandis que le reste a le même signe que le _numérateur_, ce qui peut les faire différer d'une unité de `d`. Pour obtenir un modulo en JavaScript, à la place de `n % d`, utilisez `((n % d) + d) % d`. En JavaScript, l'opération modulo (qui n'a pas d'opérateur dédié) est utilisée pour normaliser le deuxième opérande des opérateurs de décalage binaire ([`<<`](/fr/docs/Web/JavaScript/Reference/Operators/Left_shift), [`>>`](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift), etc.), ce qui rend le décalage toujours une valeur positive.

Pour le reste de grand entier, une {{JSxRef("RangeError")}} est levée si le diviseur `y` est `0n`. En effet, le reste d'un nombre par zéro retourne `NaN`, mais les grands entiers n'ont pas de concept de `NaN`.

## Exemples

### Reste avec numérateur positif

```js
13 % 5; // 3
1 % -2; // 1
1 % 2; // 1
2 % 3; // 2
5.5 % 2; // 1.5

3n % 2n; // 1n
```

### Reste avec numérateur négatif

```js
-13 % 5; // -3
-1 % 2; // -1
-4 % 2; // -0

-3n % 2n; // -1n
```

### Reste avec `NaN`

```js
NaN % 2; // NaN
```

### Reste avec l'infini

```js
Infinity % 2; // NaN
Infinity % 0; // NaN
Infinity % Infinity; // NaN
2 % Infinity; // 2
0 % Infinity; // 0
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
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
- [Opérateur de reste et opérateur modulo <sup>(angl.)</sup>](https://2ality.com/2019/08/remainder-vs-modulo.html) par Dr. Axel Rauschmayer (2019)
