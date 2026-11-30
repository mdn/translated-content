---
title: "console : méthode statique groupCollapsed()"
short-title: groupCollapsed()
slug: Web/API/console/groupCollapsed_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.groupCollapsed()`** crée un nouveau groupe en incise dans la console. À la différence de {{DOMxRef("console/group_static", "console.group()")}}, le nouveau groupe est créé replié. L'utilisateur·ice doit utiliser le bouton de divulgation à côté pour l'ouvrir, révélant les entrées créées dans le groupe.

Appelez {{DOMxRef("console/groupEnd_static", "console.groupEnd()")}} pour revenir au groupe parent.

Voir [Utiliser des groupes dans la console](/fr/docs/Web/API/console#utiliser_des_groupes_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails et d'exemples.

## Syntaxe

```js-nolint
console.groupCollapsed()
console.groupCollapsed(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Le libellé pour le groupe.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/group_static", "console.group()")}}
- La méthode statique {{DOMxRef("console/groupEnd_static", "console.groupEnd()")}}
- [La documentation de Microsoft Edge pour `console.groupCollapsed()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#groupcollapsed)
- [La documentation de Node.js pour `console.groupCollapsed()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consolegroupcollapsed)
- [La documentation de Google Chrome pour `console.groupCollapsed()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#groupcollapsed)
