---
title: Inférieur ou égal (<=)
slug: Web/JavaScript/Reference/Operators/Less_than_or_equal
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **inférieur ou égal (`<=`)** retourne `true` si l'opérande gauche est inférieur ou égal à l'opérande droit, sinon `false`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur inférieur ou égal (<=)")}}

```js interactive-example
console.log(5 <= 3);
// Résultat attendu : false

console.log(3 <= 3);
// Résultat attendu : true

// Compare bigint to number
console.log(3n <= 5);
// Résultat attendu : true

console.log("aa" <= "ab");
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x <= y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.

### Valeur de retour

`true` si `x` est inférieur ou égal à `y`, sinon `false`.

## Description

Les opérandes sont comparées avec le même algorithme que l'opérateur [d'inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than), avec les opérandes échangés et le résultat inversé. `x <= y` est généralement équivalent à `!(y < x)`, sauf dans deux cas où `x <= y` et `x > y` sont tous deux `false`&nbsp;:

- Si l'une des valeurs est convertie en grand entier, tandis que l'autre est convertie en une chaîne de caractères qui ne peut pas être convertie en valeur de grand entier (cela lève une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax) lorsqu'elle est passée à {{JSxRef("BigInt/BigInt", "BigInt()")}}).
- Si l'une des valeurs est convertie en `NaN`. (Par exemple, des chaînes de caractères qui ne peuvent pas être converties en nombres, ou `undefined`.)

De plus, `x <= y` convertit `x` en primitif avant `y`, tandis que `y < x` convertit `y` en primitif avant `x`. Comme la coercition peut avoir des effets secondaires, l'ordre des opérandes peut avoir de l'importance.

`x <= y` est généralement équivalent à `x < y || x == y`, sauf dans quelques cas&nbsp;:

- Lorsqu'une des valeurs `x` ou `y` est `null`, et que l'autre est quelque chose qui n'est pas `null` et devient 0 lorsqu'elle est [convertie en numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) (y compris `0`, `0n`, `false`, `""`, `"0"`, `new Date(0)`, etc.)&nbsp;: `x <= y` est `true`, tandis que `x < y || x == y` est `false`.
- Lorsqu'une des valeurs `x` ou `y` est `undefined`, et que l'autre est `null` ou `undefined`&nbsp;: `x <= y` est `false`, tandis que `x == y` est `true`.
- Lorsque `x` et `y` sont le même objet qui devient `NaN` après la première étape de [l'opérateur d'inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than) (comme `new Date(NaN)`)&nbsp;: `x <= y` est `false`, tandis que `x == y` est `true`.
- Lorsque `x` et `y` sont des objets différents qui deviennent la même valeur après la première étape de [l'opérateur d'inférieur strict](/fr/docs/Web/JavaScript/Reference/Operators/Less_than)&nbsp;: `x <= y` est `true`, tandis que `x < y || x == y` est `false`.

## Exemples

### Comparaison de chaîne de caractères à chaîne de caractères

```js
"a" <= "b"; // true
"a" <= "a"; // true
"a" <= "3"; // false
```

### Comparaison de chaîne de caractères à nombre

```js
"5" <= 3; // false
"3" <= 3; // true
"3" <= 5; // true

"bonjour" <= 5; // false
5 <= "bonjour"; // false
```

### Comparaison de nombre à nombre

```js
5 <= 3; // false
3 <= 3; // true
3 <= 5; // true
```

### Comparaison de nombre à grand entier

```js
5n <= 3; // false
3 <= 3n; // true
3 <= 5n; // true
```

### Comparaison de booléen, `null`, `undefined`, `NaN`

```js
true <= false; // false
true <= true; // true
false <= true; // true

true <= 0; // false
true <= 1; // true

null <= 0; // true
1 <= null; // false

undefined <= 3; // false
3 <= undefined; // false

3 <= NaN; // false
NaN <= 3; // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Supérieur strict (`>`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than)
- [Supérieur ou égal (`>=`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal)
- [Inférieur strict (`<`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than)
