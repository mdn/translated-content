---
title: "SyntaxError: duplicate formal argument x"
slug: Web/JavaScript/Reference/Errors/Duplicate_parameter
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;duplicate formal argument x&nbsp;» ou «&nbsp;duplicate argument names not allowed in this context&nbsp;» se produit lorsqu'une fonction crée deux paramètres ou plus {{Glossary("binding", "bindings")}} portant le même nom, et que la fonction n'est pas une fonction [qui n'est pas stricte](/fr/docs/Web/JavaScript/Reference/Strict_mode) avec uniquement des paramètres simples.

## Message

```plain
SyntaxError: Duplicate parameter name not allowed in this context (basé sur le moteur V8)
SyntaxError: duplicate formal argument x (Firefox)
SyntaxError: duplicate argument names not allowed in this context (Firefox)
SyntaxError: Cannot declare a parameter named 'x' in strict mode as it has already been declared. (Safari)
SyntaxError: Duplicate parameter 'x' not allowed in function with default parameter values. (Safari)
SyntaxError: Duplicate parameter 'x' not allowed in function with a rest parameter. (Safari)
SyntaxError: Duplicate parameter 'x' not allowed in function with destructuring parameters. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Avoir deux paramètres formels portant le même nom est probablement une erreur&nbsp;: la deuxième occurrence rend la première inaccessible avec le nom du paramètre. Dans le JavaScript hérité, c'est autorisé. Par conséquent, pour ne pas casser le code existant, il ne s'agit d'une erreur que si le code est garanti de ne pas être hérité&nbsp;: soit parce qu'il est en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), soit parce qu'il utilise une syntaxe de paramètre moderne ([reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters), [défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) ou [déstructuré](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring)).

## Exemples

### Cas invalides

```js-nolint example-bad
"use strict";

function add(x, x) {
  // Comment pouvez-vous accéder aux deux paramètres "x" ?
  // SyntaxError: duplicate formal argument x
}
```

```js-nolint example-bad
function faireQuelqueChose(nom, { nom }) {
  // Comment pouvez-vous accéder aux deux paramètres « nom » ?
  // SyntaxError: duplicate argument names not allowed in this context
}
```

### Cas valides

```js example-good
function faireQuelqueChose(nomOperation, { nom: nomUtilisateur }) {
  // Vous pouvez accéder aux paramètres « nomOperation » et « nomUtilisateur ».
}

function faireQuelqueChose(nom, utilisateur) {
  // VVous pouvez accéder aux paramètres « nom » et « utilisateur.nom ».
}
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
