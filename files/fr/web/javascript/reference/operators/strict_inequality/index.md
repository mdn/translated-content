---
title: Inégalité stricte (!==)
slug: Web/JavaScript/Reference/Operators/Strict_inequality
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'inégalité stricte (`!==`)** vérifie si ses deux opérandes ne sont pas égaux et retourne un booléen correspondant au résultat. À la différence de [l'opérateur d'inégalité](/fr/docs/Web/JavaScript/Reference/Operators/Inequality), l'opérateur d'inégalité stricte considère toujours des opérandes de types différents comme étant différents.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'inégalité stricte (!==)")}}

```js interactive-example
console.log(1 !== 1);
// Résultat attendu : false

console.log("bonjour" !== "bonjour");
// Résultat attendu : false

console.log("1" !== 1);
// Résultat attendu : true

console.log(0 !== false);
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x !== y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 8 (égalité) ou plus.
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus.

### Valeur de retour

`true` si `x` et `y` sont inégaux selon [l'égalité stricte](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#égalité_stricte_avec), sinon `false`.

## Description

L'opérateur d'inégalité stricte vérifie si ses opérandes ne sont pas égaux.
C'est la négation de [l'égalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality), donc les deux lignes suivantes donnent toujours le même résultat&nbsp;:

```js
x !== y;

!(x === y);
```

Pour plus de détails sur l'algorithme de comparaison, voir la page pour [l'égalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality).

Comme l'opérateur d'égalité stricte, l'opérateur d'inégalité stricte considère toujours les opérandes de types différents comme étant différents&nbsp;:

```js
3 !== "3"; // true
```

## Exemples

### Comparer des opérandes du même type

```js
"bonjour" !== "bonjour"; // false
"bonjour" !== "hola"; // true

3 !== 3; // false
3 !== 4; // true

true !== true; // false
true !== false; // true

null !== null; // false
```

### Comparer des opérandes de types différents

```js
"3" !== 3; // true
true !== 1; // true
null !== undefined; // true
```

### Comparer des objets

```js
const objet1 = {
  cle: "valeur",
};

const objet2 = {
  cle: "valeur",
};

console.log(objet1 !== objet2); // true
console.log(objet1 !== objet1); // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Égalité (`==`)](/fr/docs/Web/JavaScript/Reference/Operators/Equality)
- [Inégalité (`!=`)](/fr/docs/Web/JavaScript/Reference/Operators/Inequality)
- [Égalité stricte (`===`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality)
