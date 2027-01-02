---
title: "SyntaxError: missing = in const declaration"
slug: Web/JavaScript/Reference/Errors/Missing_initializer_in_const
l10n:
  sourceCommit: 5f2a755c4fa7d126f85b56fbca90b15c5f039eff
---

L'exception JavaScript «&nbsp;missing = in const declaration&nbsp;» se produit lorsqu'une déclaration de constante n'a pas été initialisée dans la même instruction (comme `const DRAPEAU_ROUGE;`). Il faut en fournir une (`const DRAPEAU_ROUGE = true`).

## Message

```plain
SyntaxError: Missing initializer in const declaration (basé sur le moteur V8)
SyntaxError: missing = in const declaration (Firefox)
SyntaxError: Unexpected token ';'. const declared variable 'x' must have an initializer. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une constante est une valeur qui ne peut pas être modifiée par le programme pendant l'exécution. Elle ne peut pas être changée avec une réaffectation ou une re-déclaration. En JavaScript, les constantes sont déclarées grâce au mot-clé {{JSxRef("const")}}. Il est également nécessaire de fournir une valeur d'initialisation dans l'instruction où on déclare la constante (ce qui est logique vu qu'on ne peut pas la modifier ensuite).

## Exemples

### Valeur d'initialisation manquante

Contrairement à `var` ou `let`, vous devez définir une valeur pour une déclaration `const`. Cela lève&nbsp;:

```js example-bad
const COLONNES;
// SyntaxError: missing = in const declaration
```

### Résoudre le problème

Il existe plusieurs options pour résoudre cette erreur. Vérifiez ce que l'on veut accomplir avec la constante en question.

#### Ajouter une valeur constante

Définissez la valeur de la constante dans la même instruction où elle est déclarée&nbsp;:

```js example-good
const COLONNES = 80;
```

#### `const`, `let` ou `var` ?

N'utilisez pas `const` si vous ne souhaitez pas déclarer une constante. Peut-être voulez-vous déclarer une variable avec une portée de bloc grâce à {{JSxRef("let")}} ou une variable globale avec {{JSxRef("var")}}. Ces deux instructions ne nécessitent pas de valeur initiale.

```js example-good
let colonnes;
```

## Voir aussi

- La déclaration {{JSxRef("const")}}
- La déclaration {{JSxRef("let")}}
- La déclaration {{JSxRef("var")}}
