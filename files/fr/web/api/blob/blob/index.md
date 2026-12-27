---
title: "Blob : constructeur Blob()"
short-title: Blob()
slug: Web/API/Blob/Blob
l10n:
  sourceCommit: 6d97bc4fcbb8896f7b15e32d5128df5bb3b4efe4
---

{{APIRef("File API")}}{{AvailableInWorkers}}

Le constructeur **`Blob()`** retourne un nouvel objet {{DOMxRef("Blob")}}. Le contenu d'un blob consiste en une concaténation des valeurs données dans le paramètre `blobParts`.

## Syntaxe

```js-nolint
new Blob(blobParts)
new Blob(blobParts, options)
```

### Paramètres

- `blobParts` {{Optional_Inline}}
  - : Un objet [itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_») tel qu'un tableau ({{JSxRef("Array")}}), contenant des {{JSxRef("ArrayBuffer")}}, des {{JSxRef("TypedArray")}}, des {{JSxRef("DataView")}}, des {{DOMxRef("Blob")}}, des chaînes de caractères, ou un mélange de ces éléments, qui sont placés à l'intérieur du {{DOMxRef("Blob")}}. Les chaînes de caractères doivent être des Unicode bien formés, et les substituts isolés sont assainis en utilisant le même algorithme que {{JSxRef("String.prototype.toWellFormed()")}}.
    La chaîne de caractères résultante est encodée en UTF-8.

- `options` {{Optional_Inline}}
  - : Un objet qui peut définir l'une des propriétés suivantes&nbsp;:
    - `type` {{Optional_Inline}}
      - : Le {{Glossary("MIME type", "type MIME")}} des données qui sont stockées dans le blob. La valeur par défaut est la chaîne de caractères vide, (`""`).
    - `endings` {{Optional_Inline}}
      - : Comment interpréter les caractères de nouvelle ligne (`\n`) dans le contenu, si les données sont du texte. La valeur par défaut, `transparent`, copie les caractères de nouvelle ligne dans le blob sans les modifier. Pour convertir les nouvelles lignes selon la convention native du système hôte, définissez la valeur `native`.

### Valeur de retour

Un nouvel objet {{DOMxRef("Blob")}} contenant les données définies.

## Exemples

```js
const blobParts = ['<q id="a"><span id="b">salut !</span></q>']; // un tableau contenant une seule chaîne de caractères
const blob = new Blob(blobParts, { type: "text/html" }); // le blob
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}
