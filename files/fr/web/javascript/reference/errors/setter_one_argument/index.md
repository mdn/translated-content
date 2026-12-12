---
title: "SyntaxError: setter functions must have one argument"
slug: Web/JavaScript/Reference/Errors/Setter_one_argument
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;setter functions must have one argument&nbsp;» se produit lorsqu'un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) est déclaré et que la liste des paramètres ne contient pas exactement un paramètre formel.

## Message

```plain
SyntaxError: Setter must have exactly one formal parameter. (basé sur le moteur V8)
SyntaxError: Setter function argument must not be a rest parameter (basé sur le moteur V8)
SyntaxError: setter functions must have one argument (Firefox)
SyntaxError: Unexpected token ','. setter functions must have one parameter. (Safari)
SyntaxError: Unexpected token '...'. Expected a parameter pattern or a ')' in parameter list. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La syntaxe de la propriété [`set`](/fr/docs/Web/JavaScript/Reference/Functions/set) ressemble à une fonction, mais elle est plus stricte et toute la syntaxe des fonctions n'est pas autorisée. Un mutateur est toujours invoqué avec exactement un argument, donc le définir avec un autre nombre de paramètres est probablement une erreur. Ce paramètre peut être [déstructuré](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) ou avoir une [valeur par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters), mais il ne peut pas être un [paramètre du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters).

Notez que cette erreur ne s'applique qu'aux mutateurs de propriétés utilisant la syntaxe `set`. Si vous définissez le mutateur en utilisant {{JSxRef("Object.defineProperty()")}}, etc., le mutateur est défini comme une fonction normale, bien qu'il soit probablement toujours une erreur si le mutateur attend un autre nombre d'arguments, car il l'appelle avec exactement un.

## Exemples

### Cas invalides

```js-nolint example-bad
const obj = {
  set valeur() {
    this._valeur = Math.random();
  },
};
```

### Cas valides

```js example-good
// Vous devez déclarer un paramètre, même si vous ne l'utilisez pas
const obj = {
  set valeur(_ignore) {
    this._valeur = Math.random();
  },
};

// Vous pouvez également déclarer une méthode normale à la place
const obj = {
  setValeur() {
    this._valeur = Math.random();
  },
};
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- La syntaxe [`set`](/fr/docs/Web/JavaScript/Reference/Functions/set)
