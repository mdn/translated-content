---
title: "TypeError: cannot use 'in' operator to search for 'x' in 'y'"
slug: Web/JavaScript/Reference/Errors/in_operator_no_object
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;right-hand side of 'in' should be an object&nbsp;» se produit lorsque [l'opérateur `in`](/fr/docs/Web/JavaScript/Reference/Operators/in) est utilisé pour rechercher dans des chaînes de caractères, des nombres ou d'autres types primitifs. Il ne peut être utilisé que pour vérifier si une propriété appartient à un objet.

## Message

```plain
TypeError: Cannot use 'in' operator to search for 'x' in 'y' (basé sur le moteur V8 & Firefox)
TypeError: right-hand side of 'in' should be an object, got null (Firefox)
TypeError: "y" is not an Object. (evaluating '"x" in "y"') (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

[L'opérateur `in`](/fr/docs/Web/JavaScript/Reference/Operators/in) ne peut être utilisé que pour vérifier si une propriété appartient à un objet.
Vous ne pouvez pas rechercher dans des chaînes de caractères, des nombres ou d'autres types primitifs.

## Exemples

### Rechercher dans les chaînes de caractères

Comme dans d'autres langages de programmation (par exemple, Python), vous ne pouvez pas rechercher dans des chaînes de caractères en utilisant [l'opérateur `in`](/fr/docs/Web/JavaScript/Reference/Operators/in).

```js example-bad
"Bonjour" in "Bonjour, le monde";
// TypeError: cannot use 'in' operator to search for 'Bonjour' in 'Bonjour, le monde'
```

Au lieu de cela, vous devez utiliser {{JSxRef("String.prototype.includes()")}}, par exemple.

```js example-good
"Bonjour, le monde".includes("Bonjour");
// true
```

### L'opérande ne peut pas être `null` ou `undefined`

Assurez-vous que l'objet que vous inspectez n'est pas en réalité {{JSxRef("null")}} ou {{JSxRef("undefined")}}.

```js example-bad
const toto = null;
"truc" in toto;
// TypeError: cannot use 'in' operator to search for 'truc' in 'toto' (Chrome)
// TypeError: right-hand side of 'in' should be an object, got null (Firefox)
```

L'opérateur `in` attend toujours un objet.

```js example-good
const toto = { machin: "truc" };
"truc" in toto; // false

"PI" in Math; // true
"pi" in Math; // false
```

### Rechercher dans les tableaux

Faites attention lorsque vous utilisez l'opérateur `in` pour rechercher dans des objets {{JSxRef("Array")}}. L'opérateur `in` vérifie le numéro d'indice, et non la valeur à cet indice.

```js
const arbres = ["bouleau", "chêne", "cèdre", "chêne", "érable"];
3 in arbres; // true
"chêne" in arbres; // false
```

## Voir aussi

- L'opérateur {{JSxRef("in")}}
