---
title: Supérieur strict (>)
slug: Web/JavaScript/Reference/Operators/Greater_than
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **supérieur strict (`>`)** retourne `true` si l'opérande gauche est supérieur à l'opérande droit, sinon `false`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur supérieur strict (>)")}}

```js interactive-example
console.log(5 > 3);
// Résultat attendu : true

console.log(3 > 3);
// Résultat attendu : false

// Compare bigint to number
console.log(3n > 5);
// Résultat attendu : false

console.log("ab" > "aa");
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x > y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.

### Valeur de retour

`true` si `x` est supérieur à `y`, sinon `false`.

## Description

Les opérandes sont comparés avec le même algorithme que l'opérateur [inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than), sauf que les deux opérandes sont inversés. `x > y` est généralement équivalent à `y < x`, sauf que `x > y` convertit `x` en primitif avant `y`, tandis que `y < x` convertit `y` en primitif avant `x`. Comme la conversion peut avoir des effets secondaires, l'ordre des opérandes peut avoir de l'importance.

## Exemples

### Comparaison de chaîne de caractères à chaîne de caractères

```js
"a" > "b"; // false
"a" > "a"; // false
"a" > "3"; // true
```

### Comparaison de chaîne de caractères à nombre

```js
"5" > 3; // true
"3" > 3; // false
"3" > 5; // false

"hello" > 5; // false
5 > "hello"; // false

"5" > 3n; // true
"3" > 5n; // false
```

### Comparaison de nombre à nombre

```js
5 > 3; // true
3 > 3; // false
3 > 5; // false
```

### Comparaison de nombre à grand entier

```js
5n > 3; // true
3 > 5n; // false
```

### Comparaison de booléen, `null`, `undefined`, `NaN`

```js
true > false; // true
false > true; // false

true > 0; // true
true > 1; // false

null > 0; // false
1 > null; // true

undefined > 3; // false
3 > undefined; // false

3 > NaN; // false
NaN > 3; // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Supérieur ou égal (`>=`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal)
- [Inférieur strict (`<`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than)
- [Inférieur ou égal (`<=`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)
