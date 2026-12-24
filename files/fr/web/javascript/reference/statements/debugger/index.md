---
title: debugger
slug: Web/JavaScript/Reference/Statements/debugger
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

L'instruction **`debugger`** permet de faire appel à un outil de débogage (qui peut par exemple permettre de placer un point d'arrêt). Si cette fonctionnalité de débogage n'est pas disponible, l'instruction n'a aucun effet.

## Syntaxe

```js-nolint
debugger;
```

## Exemples

### Utiliser l'instruction `debugger`

L'exemple suivant montre un code où une instruction `debugger` a été insérée, pour invoquer un débogueur (s'il existe) lorsque la fonction est appelée.

```js
function codePotentiellementBogue() {
  debugger;
  // exécuter des instructions potentiellement boguées à examiner, exécuter pas à pas, etc.
}
```

Lorsque le débogueur est lancé, l'exécution est interrompue au niveau de l'instruction `debugger`. Cela agit comme un point d'arrêt dans le code du script.

![Un navigateur avec les outils de développement ouverts sur le panneau du débogueur montrant comment l'exécution est interrompue au niveau de l'instruction `debugger` pour permettre une inspection détaillée des variables, des portées, des évènements, etc.](screen_shot_2014-02-07_at_9.14.35_am.png)

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'outil de débogage JavaScript de Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/debugger/index.html) dans la documentation source de Firefox
