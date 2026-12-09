---
title: "SyntaxError: getter functions must have no arguments"
slug: Web/JavaScript/Reference/Errors/Getter_no_arguments
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;getter functions must have no arguments&nbsp;» se produit lorsqu'un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get) est déclaré et que la liste des paramètres n'est pas vide.

## Message

```plain
SyntaxError: Getter must not have any formal parameters. (basé sur le moteur V8)
SyntaxError: getter functions must have no arguments (Firefox)
SyntaxError: Unexpected identifier 'x'. getter functions must have no parameters. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La syntaxe de propriété {{JSxRef("Functions/get", "get")}} ressemble à une fonction, mais elle est plus stricte et toute la syntaxe des fonctions n'est pas autorisée. Un accesseur est toujours invoqué sans arguments, donc le définir avec un paramètre est probablement une erreur.

Notez que cette erreur ne s'applique qu'aux accesseurs de propriété utilisant la syntaxe `get`. Si vous définissez l'accesseur en utilisant {{JSxRef("Object.defineProperty()")}}, etc., l'accesseur est défini comme une fonction normale, bien qu'il soit probablement toujours une erreur si l'accesseur attend des arguments, car il l'appelle sans aucun.

## Exemples

### Cas invalides

```js-nolint example-bad
const obj = {
  get valeur(type) {
    return type === "string" ? String(Math.random()) : Math.random();
  },
};
```

### Cas valides

```js example-good
// Supprime le paramètre
const obj = {
  get valeur() {
    return Math.random();
  },
};

// Utilise une méthode normale, si tu as besoin d'un paramètre
const obj = {
  obtenirValeur(type) {
    return type === "string" ? String(Math.random()) : Math.random();
  },
};
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'opérateur {{JSxRef("Functions/get", "get")}}
