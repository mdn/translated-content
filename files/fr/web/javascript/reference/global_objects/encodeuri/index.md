---
title: encodeURI()
slug: Web/JavaScript/Reference/Global_Objects/encodeURI
l10n:
  sourceCommit: 0c3c464abb1422b0534a5e3f5e81e9bbae13544c
---

La fonction **`encodeURI()`** encode un {{Glossary("URI")}} en remplaçant chaque occurrence de certains caractères par une, deux, trois ou quatre séquences d'échappement représentant l'encodage {{Glossary("UTF-8")}} du caractère (il n'y a quatre séquences d'échappement que pour les caractères composés de deux codets suppléants). Par rapport à {{JSxRef("encodeURIComponent()")}}, cette fonction encode moins de caractères, préservant ceux qui font partie de la syntaxe de l'URI.

{{InteractiveExample("Démonstration JavaScript&nbsp;: encodeURI()")}}

```js interactive-example
const uri = "https://mozilla.org/?x=шеллы";
const encoded = encodeURI(uri);
console.log(encoded);
// Résultat attendu : "https://mozilla.org/?x=%D1%88%D0%B5%D0%BB%D0%BB%D1%8B"

try {
  console.log(decodeURI(encoded));
  // Résultat attendu : "https://mozilla.org/?x=шеллы"
} catch (e) {
  // Capture une URI mal formée
  console.error(e);
}
```

## Syntaxe

```js-nolint
encodeURI(uri)
```

### Paramètres

- `uri`
  - : Une chaîne de caractères à encoder en tant qu'URI.

### Valeur de retour

Une nouvelle chaîne de caractères représentant la chaîne de caractères fournie encodée en tant qu'URI.

### Exceptions

- {{JSxRef("URIError")}}
  - : Levée si `uri` contient un [codet suppléant isolé](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#caractères_utf-16_points_de_code_unicode_et_clusters_de_graphèmes).

## Description

`encodeURI()` est une propriété fonction de l'objet global.

La fonction `encodeURI()` échappe les caractères par unités de code UTF-8, chaque octet étant encodé au format `%XX`, complété à gauche par 0 si nécessaire. Comme les codets suppléants isolés en UTF-16 ne codent aucun caractère Unicode valide, ils provoquent une levée de {{JSxRef("URIError")}} par `encodeURI()`.

`encodeURI()` échappe tous les caractères **sauf**&nbsp;:

```plain
A—Z a—z 0—9 - _ . ! ~ * ' ( )

; / ? : @ & = + $ , #
```

Les caractères de la seconde ligne sont ceux qui peuvent faire partie de la syntaxe d'un URI, et ne sont échappés que par `encodeURIComponent()`. `encodeURI()` et `encodeURIComponent()` n'encodent pas les caractères `-.!~*'()`, appelés «&nbsp;marques non réservées&nbsp;», qui n'ont pas de rôle réservé mais sont autorisés dans un URI «&nbsp;tels quels&nbsp;». (Voir {{RFC("2396")}})

La fonction `encodeURI()` n'encode pas les caractères qui ont une signification spéciale (caractères réservés) pour un URI. L'exemple suivant montre toutes les parties qu'un URI peut contenir. Notez comment certains caractères servent à signifier une signification particulière&nbsp;:

```url
http://preudo:motdepasse@www.example.com:80/chemin/du/fichier.php?toto=316&tata=ceci+est+un+espace#ancre
```

`encodeURI`, comme son nom l'indique, sert à encoder une URL dans son ensemble, en supposant qu'elle est déjà bien formée. Si vous souhaitez assembler dynamiquement des valeurs de chaîne de caractères dans une URL, il est préférable d'utiliser {{JSxRef("encodeURIComponent()")}} sur chaque segment dynamique, afin d'éviter la présence de caractères de syntaxe d'URL à des endroits non souhaités.

```js
const nom = "Thomas & Jerry";

// Ceci est mauvais :
const mauvaisLien = encodeURI(`https://example.com/?choice=${nom}`); // "https://example.com/?choice=Thomas%20&%20Jerry"
console.log([...new URL(mauvaisLien).searchParams]); // [['choice', 'Thomas '], [' Jerry', '']

// Au lieu de cela :
const bonLien = `https://example.com/?choice=${encodeURIComponent(nom)}`;
// "https://example.com/?choice=Thomas%20%26%20Jerry"
console.log([...new URL(bonLien).searchParams]); // [['choice', 'Thomas & Jerry']]
```

## Exemples

### `encodeURI()` contre `encodeURIComponent()`

`encodeURI()` diffère de {{JSxRef("encodeURIComponent()")}} comme suit&nbsp;:

```js
const collection1 = ";,/?:@&=+$#"; // Caractères réservés
const collection2 = "-_.!~*'()"; // Caractères non-réservés
const collection3 = "ABC abc 123"; // Caractères alphanumériques et espace

console.log(encodeURI(collection1)); // ;,/?:@&=+$#
console.log(encodeURI(collection2)); // -_.!~*'()
console.log(encodeURI(collection3)); // ABC%20abc%20123 (l'espace est encodé en %20)

console.log(encodeURIComponent(collection1)); // %3B%2F%3F%3A%40%26%3D%2B%24%2C%23
console.log(encodeURIComponent(collection2)); // -_.!~*'()
console.log(encodeURIComponent(collection3)); // ABC%20abc%20123 (l'espace est encodé en %20)
```

### Encodage pour RFC3986

La {{RFC("3986")}} plus récente rend les crochets réservés (pour {{Glossary("IPv6")}}) et donc non encodés lors de la formation de quelque chose qui peut faire partie d'une URL (comme un hôte). Elle réserve aussi `!`, `'`, `(`, `)`, et `*`, même si ces caractères n'ont pas d'usage de délimitation d'URI formalisé. La fonction suivante encode une chaîne de caractères au format d'URL conforme à la RFC3986.

```js
function encodeRFC3986URI(str) {
  return encodeURI(str)
    .replace(/%5B/g, "[")
    .replace(/%5D/g, "]")
    .replace(
      /[!'()*]/g,
      (c) => `%${c.charCodeAt(0).toString(16).toUpperCase()}`,
    );
}
```

### Encodage d'un codet suppléant isolé

Une exception {{JSxRef("URIError")}} est levée si on tente d'encoder un codet suppléant qui ne fait pas partie d'une paire haut-bas. Par exemple&nbsp;:

```js
// On a une paire de codets suppléants
console.log(encodeURI("\uD800\uDFFF"));

// Ici, seul le caractère "haut"
// ce qui déclenche une "URIError: malformed URI sequence"
console.log(encodeURI("\uD800"));

// Ici, seul le caractère "bas"
// ce qui déclenche une "URIError: malformed URI sequence"
console.log(encodeURI("\uDFFF"));
```

Vous pouvez utiliser {{JSxRef("String.prototype.toWellFormed()")}}, qui remplace les codets suppléants isolés par le caractère de remplacement Unicode (U+FFFD), pour éviter cette erreur. Vous pouvez aussi utiliser {{JSxRef("String.prototype.isWellFormed()")}} pour vérifier si une chaîne de caractères contient des codets suppléants isolés avant de la passer à `encodeURI()`.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La fonction {{JSxRef("decodeURI()")}}
- La fonction {{JSxRef("encodeURIComponent()")}}
- La fonction {{JSxRef("decodeURIComponent()")}}
