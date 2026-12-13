---
title: "SyntaxError: Using //@ to indicate sourceURL pragmas is deprecated. Use //# instead"
slug: Web/JavaScript/Reference/Errors/Deprecated_source_map_pragma
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'avertissement JavaScript «&nbsp;Using `//@` to indicate sourceURL pragmas is deprecated. Use `//#` instead&nbsp;» se produit lorsqu'une syntaxe de source de correspondance obsolète est utilisée dans un fichier JavaScript.

## Message

```plain
Warning: SyntaxError: Using //@ to indicate sourceURL pragmas is deprecated. Use //# instead

Warning: SyntaxError: Using //@ to indicate sourceMappingURL pragmas is deprecated. Use //# instead
```

## Type d'erreur

Un avertissement indiquant qu'une {{JSxRef("SyntaxError")}} s'est produite. L'exécution du code JavaScript n'est pas interrompue.

## Quel est le problème ?

Il existe une syntaxe de source de correspondance obsolète dans un fichier JavaScript.

Les fichiers sources JavaScript sont souvent combinés et minifiés afin que leur transfert depuis le serveur vers le client soit plus efficace. Grâce aux [correspondances de source <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/debugger/how_to/use_a_source_map/index.html), le débogueur peut faire correspondre le code exécuté aux fichiers sources originaux.

La spécification des correspondances de source a changé de syntaxe en raison d'un conflit avec IE chaque fois qu'elle est trouvée dans la page après que `//@cc_on` ait été interprété pour activer la compilation conditionnelle dans le moteur JScript d'IE. Le [commentaire de compilation conditionnelle <sup>(angl.)</sup>](https://stackoverflow.com/questions/24473882/what-does-this-comment-cc-on-0-do-inside-an-if-statement-in-javascript) dans IE est une fonctionnalité peu connue, mais il a cassé les correspondances de source avec [jQuery <sup>(angl.)</sup>](https://bugs.jquery.com/ticket/13274/) et d'autres bibliothèques.

## Exemples

### Syntaxe obsolète

La syntaxe utilisant le signe «&nbsp;@&nbsp;» est obsolète.

```js example-bad
//@ sourceMappingURL=http://example.com/chemin/vers/la/sourcemap.map
```

### Syntaxe standard

Utilisez le signe «&nbsp;#&nbsp;» à la place.

```js example-good
//# sourceMappingURL=http://example.com/chemin/vers/la/sourcemap.map
```

Ou, d'une autre manière, vous pouvez définir un en-tête {{HTTPHeader("SourceMap")}} pour votre fichier JavaScript afin d'éviter d'avoir un commentaire du tout&nbsp;:

```http example-good
SourceMap: /chemin/vers/fichier.js.map
```

## Voir aussi

- [Utiliser une source de correspondance <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/debugger/how_to/use_a_source_map/index.html) dans la documentation des sources de Firefox
- [Introduction aux sources de correspondance JavaScript <sup>(angl.)</sup>](https://developer.chrome.com/blog/sourcemaps/) sur developer.chrome.com (2012)
- L'en-tête HTTP {{HTTPHeader("SourceMap")}}
