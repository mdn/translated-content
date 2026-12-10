---
title: "Warning: -file- is being assigned a //# sourceMappingURL, but already has one"
slug: Web/JavaScript/Reference/Errors/Already_has_pragma
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'avertissement JavaScript «&nbsp;-file- is being assigned a //# sourceMappingURL, but already has one.&nbsp;» se produit lorsqu'une carte source a été définie plus d'une fois pour un fichier JavaScript donné.

## Message

```plain
Warning: -file- is being assigned a //# sourceMappingURL, but already has one.
```

## Type d'erreur

Un avertissement. L'exécution du script JavaScript n'est pas interrompue.

## Quel est le problème ?

Une correspondance de source est définie plus d'une fois pour un fichier source JavaScript donné.

Les sources JavaScript sont souvent combinées et minifiées afin de rendre leur livraison depuis le serveur plus efficace. Avec les [correspondances de sources <sup>(angl.)</sup>](https://developer.chrome.com/blog/sourcemaps/), le débogueur peut faire correspondre le code exécuté aux fichiers sources originaux. Il existe deux manières d'assigner une correspondance de sources, soit en utilisant un commentaire, soit en définissant un en-tête pour le fichier JavaScript.

## Exemples

### Définir des correspondances de sources

Définir une correspondance de sources en utilisant un commentaire dans le fichier&nbsp;:

```js example-good
//# sourceMappingURL=http://example.com/chemin/vers/la/sourcemap.map
```

Ou, alternativement, vous pouvez définir un en-tête pour votre fichier JavaScript&nbsp;:

```http example-good
X-SourceMap: /chemin/vers/le/fichier.js.map
```

## Voir aussi

- [Utiliser une correspondance de source <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/debugger/how_to/use_a_source_map/index.html) dans la documentation source de Firefox
- [Introduction aux correspondances de sources JavaScript <sup>(angl.)</sup>](https://developer.chrome.com/blog/sourcemaps/) sur developer.chrome.com (2012)
