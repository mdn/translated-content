---
title: "console : méthode statique clear()"
short-title: clear()
slug: Web/API/console/clear_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}

La méthode statique **`console.clear()`** vide l'affichage de la console, si celle-ci le permet.

Une console graphique, comme celle utilisée par les navigateurs, autorise ce vidage, tandis qu'une console affichée dans un terminal (comme celle de Node.js), tente de le faire en utilisant un code d'échappement ou une API système&nbsp;; sinon, la méthode n'a aucun effet (et ne déclenche pas d'erreur non plus).

## Syntaxe

```js-nolint
console.clear()
```

### Paramètres

Aucune.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.clear()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#clear)
- [La documentation de Node.js pour `console.clear()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoleclear)
- [La documentation de Google Chrome pour `console.clear()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#clear)
