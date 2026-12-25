---
title: Instruction vide
slug: Web/JavaScript/Reference/Statements/Empty
l10n:
  sourceCommit: cd22b9f18cf2450c0cc488379b8b780f0f343397
---

Une **instruction vide** est utilisée pour ne fournir aucune instruction là où la syntaxe JavaScript en attend une.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Instruction vide")}}

```js interactive-example
const array = [1, 2, 3];

// Affecte toutes les valeurs du tableau à 0
for (let i = 0; i < array.length; array[i++] = 0 /* instruction vide */);

console.log(array);
// Résultat attendu : Array [0, 0, 0]
```

## Syntaxe

```js-nolint
;
```

## Description

L'instruction vide est un point-virgule (`;`) indiquant qu'aucune instruction n'est exécutée, même si la syntaxe JavaScript en requiert une.

Le comportement inverse, où l'on souhaite exécuter plusieurs instructions là où JavaScript n'en autorise qu'une, est possible grâce à un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block), qui combine plusieurs instructions en une seule.

## Exemples

### Corps de boucle vide

L'instruction vide est parfois utilisée avec les instructions de boucle. Voir l'exemple suivant avec un corps de boucle vide&nbsp;:

```js-nolint
const tab = [1, 2, 3];

// Affecte toutes les valeurs du tableau à 0
for (let i = 0; i < tab.length; tab[i++] = 0) /* instruction vide */ ;

console.log(tab);
// [0, 0, 0]
```

### Utilisation non intentionnelle

Il est conseillé de commenter l'utilisation _intentionnelle_ de l'instruction vide, car il n'est pas vraiment évident de la distinguer d'un point-virgule normal.

Dans l'exemple suivant, l'utilisation n'est probablement pas intentionnelle&nbsp;:

```js-nolint example-bad
if (condition);  // Attention, ce « if » ne fait rien !
  tuerUnivers(); // Cette fonction est donc toujours exécutée !!!
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Le bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block)
