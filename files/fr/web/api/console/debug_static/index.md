---
title: "console : méthode statique debug()"
short-title: debug()
slug: Web/API/console/debug_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.debug()`** affiche un message dans la console au niveau de journalisation «&nbsp;débogage&nbsp;». Le message n'est affiché à l'utilisateur·ice que si la console est configurée pour afficher les messages de débogage. Dans la plupart des cas, le niveau de journalisation est configuré par l'interface utilisateur de la console. Ce niveau de journalisation peut correspondre au niveau `Debug` ou `Verbose`.

## Syntaxe

```js-nolint
console.debug(val1)
console.debug(val1, /* …, */ valN)
console.debug(msg)
console.debug(msg, subst1, /* …, */ substN)
```

### Paramètres

- `val1` … `valN`
  - : Une liste de valeurs JavaScript à afficher. Une représentation de chacune de ces valeurs est affichée dans la console dans l'ordre donné avec une certaine séparation entre chacune d'elles. Il y a un cas particulier si `val1` est une chaîne de caractères, qui est décrit ci-après.
- `msg`
  - : Une chaîne de caractères JavaScript contenant zéro ou plusieurs chaînes de caractères de substitution, qui sont remplacées par `subst1` à `substN` dans l'ordre consécutif jusqu'au nombre de chaînes de caractères de substitution. Voir [Utiliser les substitutions de chaînes de caractères](/fr/docs/Web/API/console#utiliser_les_substitutions_de_chaînes_de_caractères) pour une description du fonctionnement des substitutions.
- `subst1` … `substN`
  - : Les valeurs JavaScript avec lesquelles remplacer les chaînes de caractères de substitution dans `msg`. S'il y a plus de valeurs de substitution qu'il n'y a de chaînes de caractères de substitution, les valeurs supplémentaires sont elles-mêmes écrites dans la console après le message d'assertion détaillé de la même manière que lorsqu'il n'y a pas de format de chaîne de caractères.

Voir [Rendre du texte dans la console](/fr/docs/Web/API/console#rendre_du_texte_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.debug()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#debug)
- [La documentation de Node.js pour `console.debug()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoledebugdata-args)
- [La documentation de Google Chrome pour `console.debug()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#debug)
