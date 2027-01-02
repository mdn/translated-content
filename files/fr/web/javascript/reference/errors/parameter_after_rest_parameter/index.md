---
title: "SyntaxError: parameter after rest parameter"
slug: Web/JavaScript/Reference/Errors/Parameter_after_rest_parameter
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;parameter after rest parameter&nbsp;» se produit lorsqu'un [paramètre du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) est suivi de tout autre élément dans une liste de paramètres, y compris un autre paramètre rest, un paramètre formel ou une [virgule finale](/fr/docs/Web/JavaScript/Reference/Trailing_commas).

## Message

```plain
SyntaxError: Rest parameter must be last formal parameter (basé sur le moteur V8)
SyntaxError: parameter after rest parameter (Firefox)
SyntaxError: Unexpected token ','. Rest parameter should be the last parameter in a function declaration. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Un paramètre du reste doit être le dernier paramètre dans une définition de fonction. En effet, le paramètre du reste collecte tous les arguments restants passés à la fonction, il n'est donc pas logique d'avoir d'autres paramètres après lui. Le prochain caractère non blanc doit être la parenthèse fermante de la liste des paramètres.

## Exemples

### Cas invalides

```js-nolint example-bad
function remplacer(correspondance, ...groupes, decalage, chaineDeCaracteres) {}

function faireQuelqueChose(
  arg1,
  arg2,
  ...autresArgs, // Virgule finale accidentelle
) {}
```

### Cas valides

```js example-good
function remplacer(correspondance, ...args) {
  const decalage = args.at(-2);
  const chaineDeCaracteres = args.at(-1);
}

function faireQuelqueChose(arg1, arg2, ...autresArgs) {}
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Le paramètre du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters)
