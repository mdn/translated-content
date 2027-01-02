---
title: "console : méthode statique info()"
short-title: info()
slug: Web/API/console/info_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.info()`** affiche un message d'information dans la console. Le message n'est affiché à l'utilisateur·ice que si la console est configurée pour afficher les messages d'information. Dans la plupart des cas, le niveau de journalisation est configuré dans l'interface utilisateur de la console. Le message peut recevoir un formatage spécial, tel qu'une petite icône «&nbsp;i&nbsp;» à côté.

## Syntaxe

```js-nolint
console.info(val1)
console.info(val1, /* …, */ valN)
console.info(msg)
console.info(msg, subst1, /* …, */ substN)
```

### Paramètres

- `val1` … `valN`
  - : Une liste de valeurs JavaScript à afficher. Une représentation de chacune de ces valeurs est affichée dans la console dans l'ordre indiqué avec un type de séparation entre chacune d'elles. Un cas particulier s'applique si `val1` est une chaîne de caractères, comme décrit plus loin.
- `msg`
  - : Une chaîne de caractères JavaScript contenant zéro ou plusieurs chaînes de caractères de substitution, qui sont remplacées par `subst1` à `substN` dans l'ordre, jusqu'au nombre de chaînes de caractères de substitution. Consultez [Utiliser les substitutions de chaînes de caractères](/fr/docs/Web/API/console#utiliser_les_substitutions_de_chaînes_de_caractères) pour savoir comment fonctionnent les substitutions.
- `subst1` … `substN`
  - : Les valeurs JavaScript qui remplacent les chaînes de caractères de substitution dans `msg`. Si le nombre de valeurs de substitution dépasse celui des chaînes de caractères de substitution, les valeurs restantes sont elles-mêmes écrites dans la console après le message détaillé de l'assertion, de la même manière qu'en l'absence de chaîne de caractères de format.

Voir [Rendre du texte dans la console](/fr/docs/Web/API/console#rendre_du_texte_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.info()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#info)
- [La documentation de Node.js pour `console.info()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoleinfodata-args)
- [La documentation de Google Chrome pour `console.info()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#info)
