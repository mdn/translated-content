---
title: Supérieur ou égal (>=)
slug: Web/JavaScript/Reference/Operators/Greater_than_or_equal
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **supérieur ou égal (`>=`)** retourne `true` si l'opérande gauche est supérieur ou égal à l'opérande droit, sinon `false`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur supérieur ou égal (>=)")}}

```js interactive-example
console.log(5 >= 3);
// Résultat attendu : true

console.log(3 >= 3);
// Résultat attendu : true

// Compare bigint to number
console.log(3n >= 5);
// Résultat attendu : false

console.log("ab" >= "aa");
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x >= y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.

### Valeur de retour

`true` si `x` est supérieur ou égal à `y`, sinon `false`.

## Description

Les opérandes sont comparés avec le même algorithme que l'opérateur [inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than), sauf que le résultat est inversé. `x >= y` est généralement équivalent à `!(x < y)`, sauf pour deux cas où `x >= y` et `x < y` sont tous deux `false`&nbsp;:

- Si l'un des opérandes est converti en grand entier, tandis que l'autre est converti en chaîne de caractères qui ne peut pas être convertie en valeur de grand entier (cela lève une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax) lorsqu'elle est passée à {{JSxRef("BigInt/BigInt", "BigInt()")}}).
- Si l'un des opérandes est converti en `NaN`. (Par exemple, des chaînes de caractères qui ne peuvent pas être converties en nombres, ou `undefined`.)

`x >= y` est généralement équivalent à `x > y || x == y`, sauf pour quelques cas&nbsp;:

- Lorsqu'un des opérandes `x` ou `y` est `null`, et que l'autre est quelque chose qui n'est pas `null` et devient 0 lorsqu'il est [converti en numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) (y compris `0`, `0n`, `false`, `""`, `"0"`, `new Date(0)`, etc.)&nbsp;: `x >= y` est `true`, tandis que `x > y || x == y` est `false`.
- Lorsqu'un des opérandes `x` ou `y` est `undefined`, et que l'autre est l'un de `null` ou `undefined`&nbsp;: `x >= y` est `false`, tandis que `x == y` est `true`.
- Lorsque `x` et `y` sont le même objet qui devient `NaN` après la première étape de [inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than) (comme `new Date(NaN)`)&nbsp;: `x >= y` est `false`, tandis que `x == y` est `true`.
- Lorsque `x` et `y` sont des objets différents qui deviennent la même valeur après la première étape de [inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than)&nbsp;: `x >= y` est `true`, tandis que `x > y || x == y` est `false`.

## Exemples

### Comparaison de chaîne de caractères à chaîne de caractères

```js
"a" >= "b"; // false
"a" >= "a"; // true
"a" >= "3"; // true
```

### Comparaison de chaîne de caractères à nombre

```js
"5" >= 3; // true
"3" >= 3; // true
"3" >= 5; // false

"hello" >= 5; // false
5 >= "hello"; // false
```

### Comparaison de nombre à nombre

```js
5 >= 3; // true
3 >= 3; // true
3 >= 5; // false
```

### Comparaison de nombre à grand entier

```js
5n >= 3; // true
3 >= 3n; // true
3 >= 5n; // false
```

### Comparaison de booléen, `null`, `undefined`, `NaN`

```js
true >= false; // true
true >= true; // true
false >= true; // false

true >= 0; // true
true >= 1; // true

null >= 0; // true
1 >= null; // true

undefined >= 3; // false
3 >= undefined; // false

3 >= NaN; // false
NaN >= 3; // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Supérieur strict (`>`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than)
- [Inférieur strict (`<`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than)
- [Inférieur ou égal (`<=`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)
