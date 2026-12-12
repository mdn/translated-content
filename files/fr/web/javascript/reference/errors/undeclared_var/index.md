---
title: 'ReferenceError: assignment to undeclared variable "x"'
slug: Web/JavaScript/Reference/Errors/Undeclared_var
l10n:
  sourceCommit: 6190afbbd086e1db1158730d10a4c7896fc8f0c2
---

L'exception JavaScript «&nbsp;assignment to undeclared variable&nbsp;» ne se produit qu'en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) lorsqu'une valeur est affectée à une variable non déclarée.

## Message

```plain
ReferenceError: x is not defined (basé sur le moteur V8)
ReferenceError: assignment to undeclared variable x (Firefox)
ReferenceError: Can't find variable: x (Safari)
```

## Type d'erreur

{{JSxRef("ReferenceError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement.

## Quel est le problème ?

Vous avez une affectation de la forme `x = ...`, mais `x` n'a pas été préalablement déclaré avec le mot-clé `var`, `let` ou `const`.
Cette erreur se produit uniquement dans le [code en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode).
Dans le code qui n'est pas strict, l'affectation à une variable non déclarée crée implicitement une propriété dans la portée globale.

## Exemples

### Cas invalides

Dans ce cas, la variable «&nbsp;truc&nbsp;» est une variable non déclarée.

```js example-bad
function toto() {
  "use strict";
  truc = true;
}
toto(); // ReferenceError: assignment to undeclared variable truc
```

### Cas valides

Pour déclarer la variable «&nbsp;truc&nbsp;», vous pouvez ajouter le mot-clé {{JSxRef("let")}}, {{JSxRef("const")}} ou {{JSxRef("var")}} devant.

```js example-good
function toto() {
  "use strict";
  const truc = true;
}
toto();
```

## Voir aussi

- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- La déclaration {{JSxRef("let")}}
- La déclaration {{JSxRef("const")}}
- La déclaration {{JSxRef("var")}}
