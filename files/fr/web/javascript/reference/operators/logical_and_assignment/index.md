---
title: Affectation après ET logique (&&=)
slug: Web/JavaScript/Reference/Operators/Logical_AND_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après ET logique (`&&=`)** n'affecte la valeur de l'opérande droit uniquement si l'opérande gauche est {{Glossary("truthy", "équivalent à vrai")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après ET logique (&&=)")}}

```js interactive-example
let a = 1;
let b = 0;

a &&= 2;
console.log(a);
// Résultat attendu : 2

b &&= 2;
console.log(b);
// Résultat attendu : 0
```

## Syntaxe

```js-nolint
x &&= y
```

### Parameters

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors).
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Évaluée et affectée à `x` uniquement si la valeur originale de `x` est {{Glossary("truthy", "équivalent à vrai")}}.

### Valeur de retour

La valeur de `y` si la valeur originale de `x` est équivalente à vrai, sinon la valeur originale de `x`.

## Description

L'affectation après ET logique [_court-circuite_](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#court-circuiter), ce qui signifie que `x &&= y` est équivalent à `x && (x = y)`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

Aucune affectation n'est effectuée si l'opérande gauche n'est pas équivalente à vrai, en raison du court-circuit de l'opérateur [ET logique](/fr/docs/Web/JavaScript/Reference/Operators/Logical_AND). Par exemple, ce qui suit ne lève pas d'erreur, même si `x` est `const`&nbsp;:

```js
const x = 0;
x &&= 2;
```

De même, ce qui suit ne déclenche pas le mutateur&nbsp;:

```js
const x = {
  get value() {
    return 0;
  },
  set value(v) {
    console.log("Mutateur appelé");
  },
};

x.value &&= 2;
```

En fait, si `x` n'est pas équivalente à vrai, `y` n'est pas évaluée du tout.

```js
const x = 0;
x &&= console.log("y est évaluée");
// Ne journalise rien
```

## Exemples

### Utiliser l'affectation après ET logique

```js
let x = 0;
let y = 1;

x &&= 0; // 0
x &&= 1; // 0
y &&= 1; // 1
y &&= 0; // 0
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [ET logique (`&&`)](/fr/docs/Web/JavaScript/Reference/Operators/Logical_AND)
- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [Affectation après ET binaire (`&=`)](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_AND_assignment)
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
