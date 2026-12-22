---
title: "SyntaxError: function statement requires a name"
slug: Web/JavaScript/Reference/Errors/Unnamed_function_statement
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;function statement requires a name&nbsp;» se produit lorsqu'il y a une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function) dans le code qui nécessite un nom.

## Message

```plain
SyntaxError: Function statements require a function name (basé sur le moteur V8)
SyntaxError: function statement requires a name (Firefox)
SyntaxError: Function statements must have a name. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function) dans le code qui nécessite un nom.
Il faut alors vérifier la façon dont les fonctions sont définies et s'il est nécessaire de leur fournir un nom, ou si la fonction en question doit être une expression de fonction, une {{Glossary("IIFE")}}, ou si le code de la fonction est correctement placé dans ce contexte.

## Exemples

### Déclarations et expressions

Une _[déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function)_ (ou _function statement_) nécessite un nom.
Ça ne fonctionne pas&nbsp;:

```js-nolint example-bad
function () {
  return "Bonjour, le monde";
}
// SyntaxError: function statement requires a name
```

Vous pouvez utiliser une [expression de fonction](/fr/docs/Web/JavaScript/Reference/Operators/function) (affectation) à la place&nbsp;:

```js example-good
const saluer = function () {
  return "Bonjour, le monde";
};
```

Si votre fonction est destinée à être une [<abbr lang="en">IIFE</abbr> <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Immediately-invoked_function_expression) (<i lang="en">Immediately Invoked Function Expression</i>, c'est-à-dire une fonction qui s'exécute dès qu'elle est définie), vous devez ajouter quelques accolades supplémentaires&nbsp;:

```js example-good
(function () {
  // …
})();
```

### Fonctions étiquetées

Les [étiquettes](/fr/docs/Web/JavaScript/Reference/Statements/label) sont une fonctionnalité entièrement différente des noms de fonction. Vous ne pouvez pas utiliser une étiquette comme nom de fonction.

```js-nolint example-bad
function Saluer() {
  german: function () {
    return "Moin";
  }
}
// SyntaxError: function statement requires a name
```

De plus, les déclarations de fonction étiquetées elles-mêmes sont une fonctionnalité obsolète. Utilisez plutôt des déclarations de fonction régulières.

```js example-good
function Saluer() {
  function german() {
    return "Moin";
  }
}
```

### Méthodes d'objet

Si vous souhaitez créer une méthode d'un objet, vous devez créer un objet.
La syntaxe suivante sans nom après le mot-clé `function` est alors valide.

```js example-good
const saluer = {
  german: function () {
    return "Moin";
  },
};
```

Vous pouvez également utiliser la [syntaxe des méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions).

```js
const saluer = {
  german() {
    return "Moin";
  },
};
```

### Syntaxe des fonctions de rappel

Vérifiez également votre syntaxe lors de l'utilisation des fonctions de rappel.
Les accolades et les virgules peuvent rapidement devenir confuses.

```js-nolint example-bad
promise.then(
  function () {
    console.log("success");
  });
  function () {
    console.log("error");
}
// SyntaxError: function statement requires a name
```

La correction est&nbsp;:

```js example-good
promise.then(
  function () {
    console.log("success");
  },
  function () {
    console.log("error");
  },
);
```

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- La déclaration [`function`](/fr/docs/Web/JavaScript/Reference/Statements/function)
- L'expression [`function`](/fr/docs/Web/JavaScript/Reference/Operators/function)
- L'entrée de glossaire {{Glossary("IIFE")}}
- [Instruction étiquetée](/fr/docs/Web/JavaScript/Reference/Statements/label)
