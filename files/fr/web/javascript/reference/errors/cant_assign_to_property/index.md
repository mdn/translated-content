---
title: 'TypeError: can''t assign to property "x" on "y": not an object'
slug: Web/JavaScript/Reference/Errors/Cant_assign_to_property
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript en mode strict «&nbsp;can't assign to property&nbsp;» se produit lorsqu'on tente de créer une propriété sur une valeur [primitive](/fr/docs/Glossary/Primitive) telle qu'un [symbole](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol), une [chaîne de caractères](/fr/docs/Glossary/String), un [nombre](/fr/docs/Glossary/Number) ou un [booléen](/fr/docs/Glossary/Boolean). Les valeurs [primitives](/fr/docs/Glossary/Primitive) ne peuvent pas contenir de [propriété](/fr/docs/Glossary/Property/JavaScript).

## Message

```plain
TypeError: Cannot create property 'x' on number '1' (basé sur le moteur V8)
TypeError: can't assign to property "x" on 1: not an object (Firefox)
TypeError: Attempted to assign to readonly property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), une exception {{JSxRef("TypeError")}} est déclenchée lorsqu'on tente de créer une propriété sur une valeur [primitive](/fr/docs/Glossary/Primitive) telle qu'un [symbole](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol), une [chaîne de caractères](/fr/docs/Glossary/String), un [nombre](/fr/docs/Glossary/Number) ou un [booléen](/fr/docs/Glossary/Boolean). Les valeurs [primitives](/fr/docs/Glossary/Primitive) ne peuvent pas contenir de [propriété](/fr/docs/Glossary/Property/JavaScript).

Le problème peut être lié à une valeur qui se trouve à un endroit inattendu ou qu'un équivalent objet d'une valeur primitive est attendu (ex. {{JSxRef("String")}} pour la chaîne de caractères ou {{JSxRef("Number")}} pour un nombre).

## Exemples

### Cas invalides

```js example-bad
"use strict";

const toto = "ma chaîne de caractères";
// La ligne suivante ne fait rien si on n'est pas en mode strict.
toto.truc = {}; // TypeError: can't assign to property "truc" on "ma chaîne de caractères": not an object
```

### Cas valides

Il faut soit corriger le code pour éviter que la [valeur primitive](/fr/docs/Glossary/Primitive) ne soit utilisée à de tels endroits, soit corriger le problème en créant l'équivalent objet avec {{JSxRef("Object")}}.

```js example-good
"use strict";

const toto = new String("ma chaîne de caractères");
toto.truc = {};
```

## Voir aussi

- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- L'entrée du glossaire {{Glossary("primitive")}}
