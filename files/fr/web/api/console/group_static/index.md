---
title: "console : méthode statique group()"
short-title: group()
slug: Web/API/console/group_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.group()`** crée un nouveau groupe en incise dans le journal de la [console Web <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html), ce qui fait que tous les messages de la console suivants sont indentés d'un niveau supplémentaire, jusqu'à ce que {{DOMxRef("console/groupEnd_static", "console.groupEnd()")}} soit appelée.

## Syntaxe

```js-nolint
console.group()
console.group(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Le libellé pour le groupe.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Exemples

Vous pouvez utiliser des groupes imbriqués pour organiser l'affichage dans la console et regrouper visuellement les messages associés. Pour créer un nouveau bloc imbriqué, appelez `console.group()`. La méthode `console.groupCollapsed()` est similaire, mais le nouveau bloc est replié et nécessite de cliquer sur un bouton de divulgation pour le lire.

Pour quitter le groupe actuel, appelez `console.groupEnd()`. Par exemple, étant donné ce code&nbsp;:

```js
console.log("Il s'agit du niveau extérieur");
console.group();
console.log("Niveau 2");
console.group();
console.log("Niveau 3");
console.warn("Un avertissement au niveau 3");
console.groupEnd();
console.log("Retour au niveau 2");
console.groupEnd();
console.log("Retour au niveau extérieur");
```

Le résultat ressemble à ceci&nbsp;:

![Une capture d'écran des messages imbriqués dans la sortie de la console.](nesting.png)

Voir [Utiliser des groupes dans la console](/fr/docs/Web/API/console#utiliser_des_groupes_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/groupEnd_static", "console.groupEnd()")}}
- La méthode statique {{DOMxRef("console/groupCollapsed_static", "console.groupCollapsed()")}}
- [La documentation de Microsoft Edge pour `console.group()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#group)
- [La documentation de Node.js pour `console.group()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consolegrouplabel)
- [La documentation de Google Chrome pour `console.group()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#group)
