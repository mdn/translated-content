---
title: Égalité stricte (===)
slug: Web/JavaScript/Reference/Operators/Strict_equality
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'égalité stricte (`===`)** vérifie si ses deux opérandes sont égaux et retourne un booléen correspondant au résultat. À la différence de [l'opérateur d'égalité](/fr/docs/Web/JavaScript/Reference/Operators/Equality), l'opérateur d'égalité stricte considère toujours des opérandes de types différents comme étant différents.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'égalité stricte (===)")}}

```js interactive-example
console.log(1 === 1);
// Résultat attendu : true

console.log("bonjour" === "bonjour");
// Résultat attendu : true

console.log("1" === 1);
// Résultat attendu : false

console.log(0 === false);
// Résultat attendu : false
```

## Syntaxe

```js-nolint
x === y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 8 (égalité) ou plus.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus.

### Valeur de retour

`true` si `x` et `y` sont égaux selon [l'égalité stricte](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#égalité_stricte_avec), sinon `false`.

## Description

Les opérateurs d'égalité stricte (`===` et `!==`) utilisent la sémantique [IsStrictlyEqual](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#égalité_stricte_avec).

- Si les opérandes sont de types différents, retourne `false`.
- Si les deux opérandes sont des objets, retourne `true` uniquement s'ils réfèrent au même objet.
- Si les deux opérandes sont `null` ou les deux opérandes sont `undefined`, retourne `true`.
- Si l'un des opérandes est `NaN`, retourne `false`.
- Sinon, compare les valeurs des deux opérandes&nbsp;:
  - Les nombres doivent avoir les mêmes valeurs numériques. `+0` et `-0` sont considérés comme ayant la même valeur.
  - Les chaînes de caractères doivent avoir les mêmes caractères dans le même ordre.
  - Les booléens doivent être tous les deux `true` ou tous les deux `false`.

La différence la plus notable entre cet opérateur et [l'égalité](/fr/docs/Web/JavaScript/Reference/Operators/Equality) (`==`) est que si les opérandes sont de types différents, l'opérateur `==` tente de les convertir au même type avant de les comparer.

## Exemples

### Comparer des opérandes du même type

```js
"bonjour" === "bonjour"; // true
"bonjour" === "hola"; // false

3 === 3; // true
3 === 4; // false

true === true; // true
true === false; // false

null === null; // true
```

### Comparer des opérandes de types différents

```js
"3" === 3; // false
true === 1; // false
null === undefined; // false
3 === new Number(3); // false
```

### Comparer des objets

```js
const objet1 = {
  cle: "valeur",
};

const objet2 = {
  cle: "valeur",
};

console.log(objet1 === objet2); // false
console.log(objet1 === objet1); // true
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Égalité (`==`)](/fr/docs/Web/JavaScript/Reference/Operators/Equality)
- [Inégalité (`!=`)](/fr/docs/Web/JavaScript/Reference/Operators/Inequality)
- [Inégalité stricte (`!==`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_inequality)
