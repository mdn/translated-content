---
title: "console : méthode statique warn()"
short-title: warn()
slug: Web/API/console/warn_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.warn()`** affiche un message d'avertissement dans la console au niveau de journalisation «&nbsp;avertissement&nbsp;». Le message n'est affiché à l'utilisateur·ice que si la console est configurée pour afficher les avertissements. Dans la plupart des cas, le niveau de journalisation est configuré dans l'interface utilisateur de la console. Le message peut recevoir un formatage spécial, tel que des couleurs jaunes et une icône d'avertissement.

## Syntaxe

```js-nolint
console.warn(val1)
console.warn(val1, /* …, */ valN)
console.warn(msg)
console.warn(msg, subst1, /* …, */ substN)
```

### Paramètres

- `val1` … `valN`
  - : Une liste de valeurs JavaScript à afficher. Une représentation de chacune de ces valeurs est affichée dans la console dans l'ordre donné avec un certain type de séparation entre chacune d'elles. Il y a un cas particulier si `val1` est une chaîne de caractères, qui est décrit ci-après.
- `msg`
  - : Une chaîne de caractères JavaScript contenant zéro ou plusieurs chaînes de caractères de substitution, qui sont remplacées successivement par `subst1` à `substN`, dans la limite du nombre de chaînes de caractères de substitution. Voir [Utiliser les substitutions de chaînes de caractères](/fr/docs/Web/API/console#utiliser_les_substitutions_de_chaînes_de_caractères) pour une description du fonctionnement des substitutions.
- `subst1` … `substN`
  - : Les valeurs JavaScript qui remplacent les chaînes de caractères de substitution dans `msg`. S'il y a plus de valeurs de substitution que de chaînes de caractères de substitution, les valeurs supplémentaires sont écrites dans la console après le message d'assertion détaillé, de la même manière qu'en l'absence de chaîne de caractères de format.

Voir [Rendre du texte dans la console](/fr/docs/Web/API/console#rendre_du_texte_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.warn()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#warn)
- [La documentation de Node.js pour `console.warn()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consolewarndata-args)
- [La documentation de Google Chrome pour `console.warn()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#warn)
