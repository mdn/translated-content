---
title: "URIError: malformed URI sequence"
slug: Web/JavaScript/Reference/Errors/Malformed_URI
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;URIError: malformed URI sequence&nbsp;» se produit lorsque l'encodage ou le décodage d'une URI n'a pas réussi.

## Message

```plain
URIError: URI malformed (basé sur le moteur V8)
URIError: malformed URI sequence (Firefox)
URIError: String contained an illegal UTF-16 sequence. (Safari)
```

## Type d'erreur

{{JSxRef("URIError")}}.

## Quel est le problème ?

Il y a eu une erreur lors de l'encodage ou du décodage de l'URI. Un argument fourni à {{JSxRef("decodeURI")}}, {{JSxRef("encodeURI")}}, {{JSxRef("encodeURIComponent")}} ou à {{JSxRef("decodeURIComponent")}} n'est pas valide et la fonction concernée n'a pas pu encoder ou décoder la valeur correctement.

## Exemples

### Encodage

L'encodage remplace chaque occurrence de certains caractères par une, deux, trois ou quatre séquences d'échappement représentant l'encodage UTF-8 du caractère. Vous obtenez une erreur {{JSxRef("URIError")}} si vous tentez d'encoder un substitut qui ne fait pas partie d'une paire de substituts haut-bas, par exemple&nbsp;:

```js example-bad
encodeURI("\uD800");
// "URIError: malformed URI sequence"

encodeURI("\uDFFF");
// "URIError: malformed URI sequence"
```

Une paire haut-bas est correcte. Par exemple&nbsp;:

```js example-good
encodeURI("\uD800\uDFFF");
// "%F0%90%8F%BF"
```

### Décodage

Le décodage remplace chaque séquence d'échappement dans le composant de l'URI encodée par le caractère qu'elle représente. Si aucun caractère de ce type n'existe, une erreur est levée&nbsp;:

```js example-bad
decodeURIComponent("%E0%A4%A");
// "URIError: malformed URI sequence"
```

Avec une entrée correcte, cela doit généralement ressembler à quelque chose comme ceci&nbsp;:

```js example-good
decodeURIComponent("JavaScript_%D1%88%D0%B5%D0%BB%D0%BB%D1%8B");
// "JavaScript_шеллы"
```

## Voir aussi

- L'objet natif {{JSxRef("URIError")}}
- La fonction {{JSxRef("decodeURI()")}}
- La fonction {{JSxRef("encodeURI()")}}
- La fonction {{JSxRef("encodeURIComponent()")}}
- La fonction {{JSxRef("decodeURIComponent()")}}
