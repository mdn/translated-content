---
title: 'SyntaxError: invalid regular expression flag "x"'
slug: Web/JavaScript/Reference/Errors/Bad_regexp_flag
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid regular expression flag&nbsp;» se produit lorsque les indicateurs d'une expression rationnelle contiennent un indicateur qui n'est pas l'un des suivants&nbsp;: `d`, `g`, `i`, `m`, `s`, `u`, `v` ou `y`. Elle peut également se produire si l'expression contient plus d'une instance d'un indicateur valide, ou lorsque les indicateurs [`u`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode) et [`v`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets) sont utilisés ensemble.

## Message

```plain
SyntaxError: Invalid flags supplied to RegExp constructor 'x' (basé sur le moteur V8)
SyntaxError: Invalid regular expression flags (basé sur le moteur V8)
SyntaxError: invalid regular expression flag x (Firefox)
SyntaxError: Invalid flags supplied to RegExp constructor. (Safari)
SyntaxError: Invalid regular expression: invalid flags (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'expression rationnelle contient des indicateurs invalides, ou des indicateurs valides ont été utilisés plus d'une fois dans l'expression.

Les indicateurs valides (autorisés) sont `d`, `g`, `i`, `m`, `s`, `u`, `v` et `y`. Ils sont présentés plus en détail dans [Expressions rationnelles > Recherche avancée avec des indicateurs](/fr/docs/Web/JavaScript/Guide/Regular_expressions#recherche_avancée_avec_indicateurs).

Les indicateurs [`u`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode) et [`v`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets) sont mutuellement exclusifs, ils ne peuvent donc pas être utilisés ensemble. Vous pouvez consulter les références pour comprendre quelles sont leurs différences de comportement.

## Exemples

Dans un littéral d'expression rationnelle, qui consiste en un motif entouré de barres obliques, les indicateurs sont définis après la deuxième barre oblique.
Les indicateurs d'expression rationnelle peuvent être utilisés séparément ou ensemble dans n'importe quel ordre.
Cette syntaxe montre comment déclarer les indicateurs en utilisant le littéral d'expression rationnelle&nbsp;:

```js
const re = /motif/indicateurs;
```

Ils peuvent également être définis dans la fonction constructeur de l'objet {{JSxRef("RegExp")}} (deuxième paramètre)&nbsp;:

```js
const re = new RegExp("motif", "indicateurs");
```

Voici un exemple montrant l'utilisation uniquement des indicateurs corrects.

```js example-good
/toto/g;
/toto/gims;
/toto/uy;
```

Ci-dessous un exemple montrant l'utilisation de certains indicateurs invalides `t`, `r` et `c`&nbsp;:

```js example-bad
/toto/truc;

// SyntaxError: invalid regular expression flag "t"
```

Le code ci-dessous est incorrect, car `W`, `e` et `b` ne sont pas des indicateurs valides.

```js example-bad
const obj = {
  url: /docs/Web,
};

// SyntaxError: invalid regular expression flag "W"
```

Une expression contenant deux barres obliques est interprétée comme un littéral d'expression rationnelle.
Il est fort probable que l'intention est de créer un littéral de chaîne de caractères, en utilisant des guillemets simples ou doubles comme indiqué ci-dessous&nbsp;:

```js example-good
const obj = {
  url: "/docs/Web",
};
```

## Voir aussi

- Le guide [des expressions rationnelles](/fr/docs/Web/JavaScript/Guide/Regular_expressions)
