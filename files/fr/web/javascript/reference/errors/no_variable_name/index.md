---
title: "SyntaxError: missing variable name"
slug: Web/JavaScript/Reference/Errors/No_variable_name
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing variable name&nbsp;» est une erreur courante.
Elle est généralement causée par l'omission d'un nom de variable ou par une erreur typographique.

## Message

```plain
SyntaxError: missing variable name (Firefox)
SyntaxError: Unexpected token '='. Expected a parameter pattern or a ')' in parameter list. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une variable n'a pas de nom. La cause est très probablement une faute de frappe ou un nom de variable oublié.
Assurez-vous d'avoir fourni le nom de la variable avant le signe `=`.

Lors de la déclaration de plusieurs variables en même temps, assurez-vous que les lignes/déclarations précédentes ne se terminent pas par une virgule au lieu d'un point-virgule.

## Exemples

### Nom de variable manquant

```js-nolint example-bad
const = "toto";
```

Il est facile d'oublier d'assigner un nom à votre variable&nbsp;!

```js example-good
const description = "toto";
```

### Les mots-clés réservés ne peuvent pas être des noms de variables

Il existe quelques noms de variables qui sont des [mots-clés réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots-clés).
Vous ne pouvez pas les utiliser. Désolé :(

```js-nolint example-bad
const deboguer = "oups";
// SyntaxError: missing variable name
```

### Déclarer plusieurs variables

Accordez une attention particulière aux virgules lorsque vous déclarez plusieurs variables.
Y a-t-il une virgule en trop, ou avez-vous utilisé des virgules au lieu de points-virgules&nbsp;?
Vous souvenez-vous d'assigner des valeurs à toutes vos variables `const`&nbsp;?

```js-nolint example-bad
let x, y = "toto",
const z, = "toto"

const premier = document.getElementById("un"),
const second = document.getElementById("deux"),

// SyntaxError: missing variable name
```

La version corrigée&nbsp;:

```js example-good
let x,
  y = "toto";
const z = "toto";

const premier = document.getElementById("un");
const second = document.getElementById("deux");
```

### Tableaux

Les littéraux {{JSxRef("Array")}} en JavaScript nécessitent des crochets autour des valeurs.
Cela ne fonctionne pas&nbsp;:

```js-nolint example-bad
const tableau = 1,2,3,4,5;
// SyntaxError: missing variable name
```

Ceci est correct&nbsp;:

```js example-good
const tableau = [1, 2, 3, 4, 5];
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
- La déclaration {{JSxRef("Statements/var", "var")}}
- Le guide [de la grammaire et des types](/fr/docs/Web/JavaScript/Guide/Grammar_and_types)
