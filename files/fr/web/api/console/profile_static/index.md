---
title: "console : méthode statique profile()"
short-title: profile()
slug: Web/API/console/profile_static
l10n:
  sourceCommit: d0e6d8d712a33b9d3c7a9fb9a8ba85d4dd1b7002
---

{{APIRef("Console API")}}{{Non-standard_Header}}{{AvailableInWorkers}}

La méthode statique **`console.profile()`** commence l'enregistrement d'un profil de performance (par exemple, [l'outil de performance de Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/performance/index.html)).

Vous pouvez éventuellement fournir un argument pour nommer le profil, ce qui vous permet ensuite d'arrêter uniquement ce profil si plusieurs profils sont enregistrés. Voir {{DOMxRef("console/profileEnd_static", "console.profileEnd()")}} pour voir comment cet argument est interprété.

Pour arrêter l'enregistrement, appelez {{DOMxRef("console/profileEnd_static", "console.profileEnd()")}}.

## Syntaxe

```js-nolint
console.profile(profileName)
```

### Paramètres

- `profileName` {{Optional_Inline}}
  - : Le nom à donner au profil.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/profileEnd_static", "console.profileEnd()")}}
