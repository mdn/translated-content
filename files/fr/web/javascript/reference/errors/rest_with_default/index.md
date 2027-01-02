---
title: "SyntaxError: rest parameter may not have a default"
slug: Web/JavaScript/Reference/Errors/Rest_with_default
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;rest parameter may not have a default&nbsp;» se produit lorsqu'un [paramètre du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) a une [valeur par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters). Comme le paramètre du reste crée toujours un tableau, la valeur par défaut ne s'applique jamais.

## Message

```plain
SyntaxError: Rest parameter may not have a default initializer (basé sur le moteur V8)
SyntaxError: rest parameter may not have a default (Firefox)
SyntaxError: Unexpected token '='. Expected a ')' or a ',' after a parameter declaration. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Un [paramètre par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) donne à un paramètre une valeur par défaut si l'argument n'est pas passé ou passé comme `undefined`. Un [paramètre du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) collecte tous les arguments restants passés à la fonction et crée toujours un tableau. Par conséquent, il n'est pas logique d'avoir une valeur par défaut pour un paramètre du reste.

## Exemples

### Cas invalides

```js-nolint example-bad
function faireQuelqueChose(...args = []) {}
```

### Cas valides

```js example-good
function faireQuelqueChose(...args) {
  // args est toujours un tableau
}
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Les paramètres par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- [Les paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters)
