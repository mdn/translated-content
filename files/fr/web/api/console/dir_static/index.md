---
title: "console : méthode statique dir()"
short-title: dir()
slug: Web/API/console/dir_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.dir()`** affiche une liste des propriétés de l'objet JavaScript défini. Dans les consoles de navigateur, la sortie est présentée sous forme de liste hiérarchique avec des triangles de divulgation qui permettent de voir le contenu des objets enfants.

Contrairement aux autres méthodes de journalisation, `console.dir()` n'essaie pas de formater joliment l'objet. Par exemple, si vous passez un élément DOM à `console.dir()`, il n'est pas affiché comme dans l'inspecteur d'éléments, mais affiche plutôt une liste de propriétés.

![Une capture d'écran de la console Firefox où console.dir(document.location) est exécuté. Nous pouvons voir l'URL de la page, suivie d'un bloc de propriétés. Si la propriété est une fonction ou un objet, un triangle de divulgation est ajouté.](console-dir.png)

Dans les environnements d'exécution comme {{Glossary("Node.js", "Node")}} et {{Glossary("Deno")}}, où la sortie de la console est envoyée au terminal et n'est donc pas interactive, le paramètre `options` fournit un moyen de personnaliser la manière dont l'objet est présenté.

## Syntaxe

```js-nolint
console.dir(object)
console.dir(object, options)
```

### Paramètres

- `object`
  - : Un objet JavaScript dont on souhaite afficher les propriétés.
- `options` {{Optional_Inline}}
  - : Un objet avec les propriétés suivantes, toutes optionnelles&nbsp;:
    - `colors` {{Non-standard_Inline}} {{Optional_Inline}}
      - : Une valeur booléenne&nbsp;: si `true`, met en forme les propriétés de l'objet en fonction de leur type. Par défaut, `true`.
    - `depth` {{Non-standard_Inline}} {{Optional_Inline}}
      - : Un nombre représentant le nombre de niveaux d'imbrication à afficher lorsqu'un objet contient d'autres objets ou tableaux. La valeur `null` signifie&nbsp;: afficher tous les niveaux. Par défaut, 2.
    - `showHidden` {{Non-standard_Inline}} {{Optional_Inline}}
      - : Une valeur booléenne&nbsp;: si `true`, affiche les propriétés non énumérables et symboliques de l'objet. Par défaut, `false`.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.dir()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#dir)
- [La documentation de Node.js pour `console.dir()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoledirobj-options)
- [La documentation de Google Chrome pour `console.dir()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#dir)
