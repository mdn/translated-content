---
title: "null"
slug: Web/JavaScript/Reference/Operators/null
l10n:
  sourceCommit: b94841f0e5f0578297954ef4276a4e2d319a8720
---

Le mot-clé **`null`** fait référence à la {{Glossary("Primitive", "valeur primitive")}} [`null`](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_null), qui représente l'absence intentionnelle de toute valeur d'objet.

{{InteractiveExample("Démonstration JavaScript&nbsp;: null")}}

```js interactive-example
function getVowels(str) {
  const m = str.match(/[aeiou]/gi);
  if (m === null) {
    return 0;
  }
  return m.length;
}

console.log(getVowels("sky"));
// Résultat attendu : 0
```

## Syntaxe

```js-nolint
null
```

## Description

Le mot-clé `null` est un littéral pour la valeur `null`. Contrairement à {{JSxRef("undefined")}}, qui est une variable globale, `null` n'est pas un identifiant mais un mot-clé de syntaxe.

`null` présente les comportements suivants&nbsp;:

- Comme `undefined`, accéder à une propriété de `null` lève une {{JSxRef("TypeError")}} au lieu de retourner `undefined` ou de rechercher dans les chaînes de prototypes.
- Comme `undefined`, `null` est traité comme {{Glossary("Falsy", "équivalent à faux")}} pour les opérations booléennes, et comme {{Glossary("Nullish", "une valeur nulle")}} pour [l'opérateur de coalescence des nuls](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) et [l'opérateur de chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining).
- Le résultat de [`typeof null`](/fr/docs/Web/JavaScript/Reference/Operators/typeof#typeof_null) est `"object"`. Il s'agit d'un bogue dans JavaScript qui ne peut pas être corrigé pour des raisons de compatibilité.
- Contrairement à `undefined`, {{JSxRef("JSON.stringify()")}} peut représenter `null` fidèlement.

JavaScript inclut de manière unique deux valeurs nulles&nbsp;: `null` et `undefined`. Sémantiquement, leur différence est très mineure&nbsp;: `undefined` représente l'absence d'une valeur, tandis que `null` représente l'absence d'un _objet_. Par exemple, la fin de la [chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain) est `null` parce que la chaîne de prototypes est composée d'objets&nbsp;; {{DOMxRef("document.querySelector()")}} retourne `null` si aucun élément ne correspond, car si un élément correspond, le résultat est un objet. Si vous concevez une API, vous devez probablement accepter `null` et `undefined` comme entrées équivalentes, car de nombreuses bases de code ont des règles stylistiques sur le moment où utiliser `null` ou `undefined` par défaut.

## Exemples

### Différence entre `null` et `undefined`

Lors de la vérification de `null` ou `undefined`, faites attention aux [différences entre les opérateurs d'égalité (==) et d'identité (===)](/fr/docs/Web/JavaScript/Reference/Operators), car le premier effectue une conversion de type.

```js
typeof null; // "object" (n'est pas "null" pour des raisons de compatibilité)
typeof undefined; // "undefined"
null === undefined; // false
null == undefined; // true
null === null; // true
null == null; // true
!null; // true
Number.isNaN(1 + null); // false
Number.isNaN(1 + undefined); // true
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La propriété globale {{JSxRef("undefined")}}
- La propriété globale {{JSxRef("NaN")}}
- L'opérateur {{JSxRef("Operators/void", "void")}}
