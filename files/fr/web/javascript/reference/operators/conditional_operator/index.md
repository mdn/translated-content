---
title: L'opérateur conditionnel (ternaire)
slug: Web/JavaScript/Reference/Operators/Conditional_operator
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **conditionnel (ternaire)** est le seul opérateur JavaScript qui comporte trois opérandes&nbsp;: une condition suivie d'un point d'interrogation (`?`), puis une expression à exécuter si la condition est {{Glossary("truthy", "équivalente à vrai")}} suivie d'un deux-points (`:`), et enfin l'expression à exécuter si la condition est {{Glossary("falsy", "équivalente à faux")}}.
Cet opérateur est fréquemment utilisé comme alternative à une déclaration {{JSxRef("Statements/if...else", "if...else")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur conditionnel")}}

```js interactive-example
function getFee(isMember) {
  return isMember ? "2,00 €" : "10,00 €";
}

console.log(getFee(true));
// Résultat attendu : "2,00 €"

console.log(getFee(false));
// Résultat attendu : "10,00 €"

console.log(getFee(null));
// Résultat attendu : "10,00 €"
```

## Syntaxe

```js-nolint
condition ? exprIfTrue : exprIfFalse
```

### Paramètres

- `condition`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 3 (OU logique ou coalescence nulle) ou plus, dont la valeur est utilisée comme condition. Outre `false`, les valeurs falsy possibles sont&nbsp;: `null`, `NaN`, `0`, `0n`, la chaîne de caractères vide (`""`) et `undefined`.
- `exprIfTrue`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus, évaluée uniquement si `condition` est {{Glossary("truthy", "équivalente à vrai")}}.
- `exprIfFalse`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus, évaluée uniquement si `condition` est {{Glossary("falsy", "équivalente à faux")}}.

### Valeur de retour

La valeur de `exprIfTrue` si `condition` est équivalente à vrai, ou la valeur de `exprIfFalse` sinon.

## Exemples

### Exemple simple

```js
const age = 26;
const boisson = age >= 21 ? "Bière" : "Jus";
console.log(boisson); // "Bière"
```

### Gérer les valeurs nulles

Une utilisation courante consiste à gérer une valeur qui peut être `null`&nbsp;:

```js
const salue = (personne) => {
  const nom = personne ? personne.name : "étranger";
  return `Salutation, ${nom}`;
};

console.log(salue({ name: "Alice" })); // "Salutation, Alice"
console.log(salue(null)); // "Salutation, étranger"
```

### Chaînes conditionnelles

L'opérateur ternaire est associatif à droite, ce qui signifie qu'il peut être «&nbsp;enchaîné&nbsp;» de la manière suivante, similaire à une chaîne `if … else if … else if … else`&nbsp;:

```js-nolint
function exemple() {
  return condition1 ? valeur1
    : condition2 ? valeur2
    : condition3 ? valeur3
    : valeur4;
}
```

C'est équivalent à la chaîne {{JSxRef("Statements/if...else", "if...else")}} suivante.

```js
function exemple() {
  if (condition1) {
    return valeur1;
  } else if (condition2) {
    return valeur2;
  } else if (condition3) {
    return valeur3;
  } else {
    return valeur4;
  }
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("Statements/if...else", "if...else")}}
- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [Chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [Apprendre&nbsp;: Prendre des décisions dans votre code — instructions conditionnelles](/fr/docs/Learn_web_development/Core/Scripting/Conditionals)
- Le guide [des expressions et des opérateurs](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators)
