---
title: Inégalité (!=)
slug: Web/JavaScript/Reference/Operators/Inequality
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'inégalité (`!=`)** vérifie si ses deux opérandes ne sont pas égaux et retourne un booléen correspondant au résultat. À la différence de l'opérateur [d'inégalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_inequality), il tente de convertir et de comparer des opérandes de types différents.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'inégalité (!=)")}}

```js interactive-example
console.log(1 != 1);
// Résultat attendu : false

console.log("bonjour" != "bonjour");
// Résultat attendu : false

console.log("1" != 1);
// Résultat attendu : false

console.log(0 != false);
// Résultat attendu : false
```

## Syntaxe

```js-nolint
x != y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 8 (égalité) ou plus.
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus.

### Valeur de retour

`true` si `x` et `y` sont inégaux selon [l'égalité faible](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#égalité_faible_avec), sinon `false`.

## Description

L'opérateur d'inégalité vérifie si ses opérandes ne sont pas égaux. Il s'agit de la négation de l'opérateur [d'égalité](/fr/docs/Web/JavaScript/Reference/Operators/Equality) et les deux lignes suivantes fournissent donc toujours le même résultat&nbsp;:

```js
x != y;

!(x == y);
```

Pour plus de détails sur l'algorithme de comparaison utilisé, voir la page pour l'opérateur [d'égalité](/fr/docs/Web/JavaScript/Reference/Operators/Equality).

À l'instar de l'opérateur d'égalité, l'opérateur d'inégalité tente de convertir et de comparer des opérandes de types différents&nbsp;:

```js
3 != "3"; // false
```

Pour éviter cela et exiger que des types différents soient considérés comme différents, utilisez l'opérateur [d'inégalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_inequality) à la place&nbsp;:

```js
3 !== "3"; // true
```

## Exemples

### Comparer sans conversion de types

```js
1 != 2; // true
"hello" != "hola"; // true

1 != 1; // false
"bonjour" != "bonjour"; // false
```

### Comparaison avec conversion de types

```js
"1" != 1; // false
1 != "1"; // false
0 != false; // false
0 != null; // true
0 != undefined; // true
0 != !!null; // false, voir l'opérateur NON logique
0 != !!undefined; // false, voir l'opérateur NON logique
null != undefined; // false

const nombre1 = new Number(3);
const nombre2 = new Number(3);
nombre1 != 3; // false
nombre1 != nombre2; // true
```

### Comparer des objets

```js
const objet1 = {
  key: "valeur",
};

const objet2 = {
  key: "valeur",
};

console.log(objet1 != objet2); // true
console.log(objet1 != objet1); // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Égalité (`==`)](/fr/docs/Web/JavaScript/Reference/Operators/Equality)
- [Égalité stricte (`===`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality)
- [Inégalité stricte (`!==`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_inequality)
