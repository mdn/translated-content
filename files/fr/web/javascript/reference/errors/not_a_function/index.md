---
title: 'TypeError: "x" is not a function'
slug: Web/JavaScript/Reference/Errors/Not_a_function
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;is not a function&nbsp;» se produit lorsqu'il y a eu une tentative d'appeler une valeur comme une fonction, mais que cette valeur n'est pas réellement une fonction.

## Message

```plain
TypeError: "x" is not a function. (basé sur le moteur V8 & Firefox & Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Il y a eu une tentative d'appeler une valeur comme une fonction, mais la valeur n'est pas réellement une fonction.
Certaines parties du code s'attendent à ce qu'une fonction soit fournie, mais ce n'est pas le cas.

Peut-être y a-t-il une faute de frappe dans le nom de la fonction&nbsp;? Peut-être que l'objet sur lequel vous appelez la méthode n'a pas cette fonction&nbsp;? Par exemple, les objets (`Object`) JavaScript n'ont pas de fonction `map`, mais l'objet JavaScript `Array` en possède une.

Il existe de nombreuses fonctions natives qui nécessitent une fonction de rappel. Vous devez fournir une fonction afin que ces méthodes fonctionnent correctement&nbsp;:

- Lorsqu'elles sont utilisées avec des objets {{JSxRef("Array")}} ou {{JSxRef("TypedArray")}}&nbsp;:
  - {{JSxRef("Array.prototype.every()")}}, {{JSxRef("Array.prototype.some()")}}, {{JSxRef("Array.prototype.forEach()")}}, {{JSxRef("Array.prototype.map()")}}, {{JSxRef("Array.prototype.filter()")}}, {{JSxRef("Array.prototype.reduce()")}}, {{JSxRef("Array.prototype.reduceRight()")}}, {{JSxRef("Array.prototype.find()")}}.

- Lorsqu'elles sont utilisées avec des objets {{JSxRef("Map")}} et {{JSxRef("Set")}}&nbsp;:
  - {{JSxRef("Map.prototype.forEach()")}} et {{JSxRef("Set.prototype.forEach()")}}.

## Exemples

### Faute de frappe dans le nom de la fonction

Dans ce cas, qui se produit beaucoup trop souvent, il y a une faute de frappe dans le nom de la méthode&nbsp;:

```js example-bad
const x = document.getElementByID("toto");
// TypeError: document.getElementByID is not a function
```

Le nom correct de la fonction est `getElementById`&nbsp;:

```js example-good
const x = document.getElementById("toto");
```

### Fonction appelée sur le mauvais objet

Pour certaines méthodes, vous devez fournir une fonction (de rappel) et elle ne fonctionne que sur des objets spécifiques. Dans cet exemple, {{JSxRef("Array.prototype.map()")}} est utilisé, ce qui ne fonctionne qu'avec des objets {{JSxRef("Array")}}.

```js example-bad
const obj = { a: 13, b: 37, c: 42 };

obj.map((nomb) => nomb * 2);

// TypeError: obj.map is not a function
```

Utilisez plutôt un tableau&nbsp;:

```js example-good
const nombres = [1, 4, 9];

nombres.map((nomb) => nomb * 2); // [2, 8, 18]
```

### Function partagée avec une propriété préexistante

Parfois, lors de la création d'une classe, vous pouvez avoir une propriété et une fonction portant le même nom. Lors de l'appel de la fonction, le compilateur pense que la fonction cesse d'exister.

```js example-bad
function Chien() {
  this.age = 11;
  this.couleur = "noir";
  this.nom = "Ralph";
  return this;
}

Chien.prototype.nom = function (nom) {
  this.nom = nom;
  return this;
};

const monNouveauChien = new Chien();
monNouveauChien.nom("Cassidy"); // TypeError: monNouveauChien.nom is not a function
```

Utilisez plutôt un nom de propriété différent&nbsp;:

```js example-good
function Chien() {
  this.age = 11;
  this.couleur = "noir";
  this.nomChien = "Ralph"; // Utilisation de this.nomChien au lieu de .nom
  return this;
}

Chien.prototype.nom = function (nom) {
  this.nomChien = nom;
  return this;
};

const monNouveauChien = new Chien();
monNouveauChien.nom("Cassidy"); // Chien { age: 11, couleur: 'noir', nomChien: 'Cassidy' }
```

### Utiliser des parenthèses pour la multiplication

En mathématiques, vous pouvez écrire 2 × (3 + 5) comme 2\*(3 + 5) ou simplement 2(3 + 5).

Utiliser cette dernière forme lève une erreur&nbsp;:

```js example-bad
const seize = 2(3 + 5);
console.log(`2 x (3 + 5) vaut ${seize}`);
// Uncaught TypeError: 2 is not a function
```

Vous pouvez corriger le code en ajoutant un opérateur `*`&nbsp;:

```js example-good
const seize = 2 * (3 + 5);
console.log(`2 x (3 + 5) vaut ${seize}`);
// 2 x (3 + 5) vaut 16
```

### Importer correctement le module exporté

Assurez-vous d'importer le module correctement.

Un exemple de bibliothèque d'aides (`helpers.js`)

```js
function helpers() {}

helpers.groupBy = function (objectArray, property) {
  return objectArray.reduce((acc, obj) => {
    const key = obj[property];
    acc[key] ??= [];
    acc[key].push(obj);
    return acc;
  }, {});
};

export default helpers;
```

L'utilisation correcte de l'importation (`App.js`)&nbsp;:

```js
import helpers from "./helpers";
```

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
