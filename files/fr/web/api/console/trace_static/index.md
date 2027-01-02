---
title: "console : méthode statique trace()"
short-title: trace()
slug: Web/API/console/trace_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.trace()`** affiche une trace de la pile d'appels dans la console.

> [!NOTE]
> Dans certains navigateurs, `console.trace()` peut également afficher la séquence des appels et des évènements asynchrones qui ont mené à l'appel courant de `console.trace()` et qui ne sont pas nécessairement dans la pile d'appels, pour aider à déterminer l'origine de la boucle d'évaluation courante.

Voir [Traces de pile d'appels](/fr/docs/Web/API/console#traces_de_piles_dappels) dans la documentation de {{DOMxRef("console")}} pour plus de détails et d'exemples.

## Syntaxe

```js-nolint
console.trace()
console.trace(object1, /* …, */ objectN)
```

### Paramètres

- `object1`, …, `objectN` {{Optional_Inline}}
  - : De zéro ou plusieurs objets à afficher dans la console avec la trace d'appels. Ces objets sont assemblés et formatés de la même manière qu'ils sont passés à la méthode {{DOMxRef("console/log_static", "console.log()")}}.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Exemples

```js
function toto() {
  function truc() {
    console.trace();
  }
  truc();
}

toto();
```

Dans la console, la trace suivante est affichée&nbsp;:

```plain
truc
toto
<anonymous>
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.trace()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#trace)
- [La documentation de Node.js pour `console.trace()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoletracemessage-args)
- [La documentation de Google Chrome pour `console.trace()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#trace)
