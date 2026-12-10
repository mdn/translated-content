---
title: "TypeError: cyclic object value"
slug: Web/JavaScript/Reference/Errors/Cyclic_object_value
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;cyclic object value&nbsp;» se produit lorsqu'on trouve des références d'objet dans [JSON <sup>(angl.)</sup>](https://www.json.org/). {{JSxRef("JSON.stringify()")}} ne tente pas de les résoudre et échoue en conséquence.

## Message

```plain
TypeError: Converting circular structure to JSON (basé sur le moteur V8)
TypeError: cyclic object value (Firefox)
TypeError: JSON.stringify cannot serialize cyclic structures. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Le [format JSON <sup>(angl.)</sup>](https://www.json.org/) en lui-même ne prend pas en charge les références d'objet (bien qu'un [brouillon IETF existe <sup>(angl.)</sup>](https://datatracker.ietf.org/doc/html/draft-pbryan-zyp-json-ref-03)), donc {{JSxRef("JSON.stringify()")}} ne tente pas de les résoudre et échoue en conséquence.

## Exemples

### Références circulaires

Dans une structure circulaire comme la suivante&nbsp;:

```js
const referenceCirculaire = { autreDonnee: 123 };
referenceCirculaire.moi = referenceCirculaire;
```

{{JSxRef("JSON.stringify()")}} échoue&nbsp;:

```js example-bad
JSON.stringify(referenceCirculaire);
// TypeError: cyclic object value
```

Pour sérialiser des références circulaires, vous pouvez utiliser une bibliothèque qui les prend en charge (par exemple, [cycle.js <sup>(angl.)</sup>](https://github.com/douglascrockford/JSON-js/blob/master/cycle.js)) ou implémenter une solution par vous-même, ce qui nécessite de trouver et de remplacer (ou de supprimer) les références circulaires par des valeurs converties.

Le code ci-dessous illustre comment trouver et filtrer (ce qui entraîne une perte de données) une référence circulaire en utilisant le paramètre `replacer` de {{JSxRef("JSON.stringify()")}}&nbsp;:

```js
function obtenirRemplaceurCirculaire() {
  const ancetres = [];
  return function (cle, valeur) {
    if (typeof valeur !== "object" || valeur === null) {
      return valeur;
    }
    // `this` est l'objet qui contient valeur,
    // c'est-à-dire son parent direct.
    while (ancetres.length > 0 && ancetres.at(-1) !== this) {
      ancetres.pop();
    }
    if (ancetres.includes(valeur)) {
      return "[Circulaire]";
    }
    ancetres.push(valeur);
    return valeur;
  };
}

JSON.stringify(referenceCirculaire, obtenirRemplaceurCirculaire());
// {"autreDonnee":123,"moi":"[Circulaire]"}

const o = {};
const pasUneReferenceCirculaire = [o, o];
JSON.stringify(pasUneReferenceCirculaire, obtenirRemplaceurCirculaire());
// [{},{}]
```

## Voir aussi

- La méthode statique {{JSxRef("JSON.stringify()")}}
- [cycle.js <sup>(angl.)</sup>](https://github.com/douglascrockford/JSON-js/blob/master/cycle.js) sur GitHub
