---
title: "SyntaxError: applying the 'delete' operator to an unqualified name is deprecated"
slug: Web/JavaScript/Reference/Errors/Delete_in_strict_mode
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript, uniquement en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), «&nbsp;applying the 'delete' operator to an unqualified name is deprecated&nbsp;» se produit lorsqu'on tente de supprimer des variables à l'aide de l'opérateur {{JSxRef("delete")}}.

## Message

```plain
SyntaxError: Delete of an unqualified identifier in strict mode. (basé sur le moteur V8)
SyntaxError: applying the 'delete' operator to an unqualified name is deprecated (Firefox)
SyntaxError: Cannot delete unqualified property 'a' in strict mode. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}, uniquement en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode).

## Quel est le problème ?

Les variables normales en JavaScript ne peuvent pas être supprimées à l'aide de l'opérateur {{JSxRef("delete")}}. En mode strict, toute tentative de suppression d'une variable lève une erreur et n'est pas autorisée.

L'opérateur `delete` peut uniquement supprimer des propriétés sur un objet. Les propriétés d'objet sont «&nbsp;qualifiées&nbsp;» si elles sont configurables.

Contrairement à ce que la croyance populaire peut suggérer, l'opérateur `delete` n'a **rien** à voir avec la libération directe de la mémoire. La gestion de la mémoire se fait indirectement en rompant les références, voir la page [gestion de la mémoire](/fr/docs/Web/JavaScript/Guide/Memory_management) et la page de l'opérateur {{JSxRef("delete")}} pour plus de détails.

Cette erreur ne se produit que dans le [code en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). Dans le code non strict, l'opération retourne simplement `false`.

## Exemples

### Geler le contenu d'une variable

Essayez de supprimer une variable normale avec `delete` en mode strict&nbsp;:

```js-nolint example-bad
"use strict";

var x;

// …

delete x;

// SyntaxError: applying the 'delete' operator to an unqualified name
// is deprecated
```

Pour libérer le contenu d'une variable, vous pouvez la passer à {{JSxRef("null")}}&nbsp;:

```js example-good
"use strict";

var x;

// …

x = null;

// x peut être ramassée par le ramasse-miettes
```

## Voir aussi

- L'opérateur {{JSxRef("delete")}}
- [La gestion de la mémoire](/fr/docs/Web/JavaScript/Guide/Memory_management)
- [TypeError: property "x" is non-configurable and can't be deleted](/fr/docs/Web/JavaScript/Reference/Errors/Cant_delete)
