---
title: "SyntaxError: missing } after property list"
slug: Web/JavaScript/Reference/Errors/Missing_curly_after_property_list
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing } after property list&nbsp;» se produit lorsqu'il y a une erreur dans la syntaxe de [l'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer).
Il peut s'agir en fait d'une accolade manquante, mais cela peut aussi être une virgule manquante.

## Message

```plain
SyntaxError: missing } after property list (Firefox)
SyntaxError: Unexpected identifier 'c'. Expected '}' to end an object literal. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a une erreur dans la syntaxe de [l'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) quelque part. Il peut s'agir en fait d'une accolade manquante, mais cela peut aussi être une virgule manquante, par exemple. Vérifiez également que toutes les accolades et parenthèses fermantes sont dans le bon ordre. Indenter ou formater un peu mieux le code peut aussi vous aider à y voir plus clair.

## Exemples

### Virgule oubliée

Il arrive parfois que ce soit une virgule absente dans le littéral qui entraîne cette erreur&nbsp;:

```js example-bad
const obj = {
  a: 1,
  b: { maProp: 2 }
  c: 3
};
```

La version correcte correspondante est&nbsp;:

```js example-good
const obj = {
  a: 1,
  b: { maProp: 2 },
  c: 3,
};
```

## Voir aussi

- [L'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
