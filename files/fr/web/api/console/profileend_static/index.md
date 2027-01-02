---
title: "console : méthode statique profileEnd()"
short-title: profileEnd()
slug: Web/API/console/profileEnd_static
l10n:
  sourceCommit: d0e6d8d712a33b9d3c7a9fb9a8ba85d4dd1b7002
---

{{APIRef("Console API")}}{{Non-standard_Header}}{{AvailableInWorkers}}

La méthode statique **`console.profileEnd()`** arrête l'enregistrement d'un profil précédemment initié avec {{DOMxRef("console/profile_static", "console.profile()")}}.

Vous pouvez éventuellement fournir un argument pour nommer le profil. Cela permet d'arrêter uniquement ce profil si plusieurs profils sont enregistrés.

- Si `console.profileEnd()` est utilisée avec un nom de profil et que celui-ci correspond à un profil en cours d'enregistrement, l'enregistrement de ce profil est arrêté.
- Si `console.profileEnd()` est utilisée avec un nom de profil qui ne correspond à aucun profil en cours d'enregistrement, rien ne se passe.
- Si `console.profileEnd()` est utilisée sans nom de profil, c'est le profil dont l'enregistrement a démarré en dernier qui est arrêté.

## Syntaxe

```js-nolint
console.profileEnd(profileName)
```

### Paramètres

- `profileName` {{Optional_Inline}}
  - : Le nom à donner au profil.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/profile_static", "console.profile()")}}
