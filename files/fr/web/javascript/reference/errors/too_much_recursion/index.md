---
title: "InternalError: too much recursion"
slug: Web/JavaScript/Reference/Errors/Too_much_recursion
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;too much recursion&nbsp;» ou «&nbsp;Maximum call stack size exceeded&nbsp;» se produit lorsqu'il y a trop d'appels de fonction, ou lorsqu'une fonction n'a pas de cas initial.

## Message

```plain
RangeError: Maximum call stack size exceeded (Chrome)
InternalError: too much recursion (Firefox)
RangeError: Maximum call stack size exceeded. (Safari)
```

## Type d'erreur

{{JSxRef("InternalError")}} dans Firefox&nbsp;; {{JSxRef("RangeError")}} dans Chrome et Safari.

## Quel est le problème ?

Une fonction qui s'appelle elle-même est appelée une fonction _récursive_. Une fois qu'une condition est remplie, la fonction cesse de s'appeler elle-même. C'est ce qu'on appelle un _cas initial_.

D'une certaine façon, la récursion est analogue à une boucle. Les deux exécutent le même code plusieurs fois, et les deux nécessitent une condition (pour éviter une boucle infinie, ou plutôt, une récursion infinie dans ce cas). Lorsqu'il y a trop d'appels de fonction, ou qu'une fonction n'a pas de cas initial, JavaScript lève cette erreur.

## Exemples

Cette fonction récursive s'exécute 10 fois, comme l'indique la condition de sortie.

```js
function boucle(x) {
  if (x >= 10)
    // "x >= 10" est la condition de sortie
    return;
  // faire quelque chose
  boucle(x + 1); // l'appel récursif
}
boucle(0);
```

Définir cette condition à une valeur extrêmement élevée ne fonctionne pas&nbsp;:

```js example-bad
function boucle(x) {
  if (x >= 1000000000000) return;
  // faire quelque chose
  boucle(x + 1);
}
boucle(0);

// InternalError: too much recursion
```

Cette fonction récursive n'a pas de cas initial. Comme il n'y a pas de condition de sortie, la fonction s'appelle elle-même indéfiniment.

```js example-bad
function boucle(x) {
  // Le cas initial est manquant
  boucle(x + 1); // Appel récursif
}

boucle(0);

// InternalError: too much recursion
```

### Erreur de classe : trop de récursion

```js example-bad
class Personne {
  constructor() {}
  set nom(nom) {
    this.nom = nom; // Appel récursif
  }
}

const tony = new Personne();
tony.nom = "Tonisha"; // InternalError: too much recursion
```

Lorsque une valeur est assignée à la propriété nom (this.nom = nom;), JavaScript doit définir cette propriété. Lorsque cela se produit, la fonction de mutation est déclenchée.

Dans cet exemple, lorsque le mutateur est déclenché, il est invité à faire la même chose à nouveau&nbsp;: _définir la même propriété qu'il est censé gérer._ Cela fait que la fonction s'appelle elle-même, encore et encore, la rendant récursive de manière infinie.

Ce problème apparaît également si la même variable est utilisée dans l'accesseur.

```js example-bad
class Personne {
  get nom() {
    return this.nom; // Appel récursif
  }
}
```

Pour éviter ce problème, assurez-vous que la propriété à laquelle vous assignez une valeur à l'intérieur de la fonction de mutation est différente de celle qui a initialement déclenché le mutateur. Il en va de même pour l'accesseur.

```js
class Personne {
  constructor() {}
  set nom(nom) {
    this._nom = nom;
  }
  get nom() {
    return this._nom;
  }
}
const tony = new Personne();
tony.nom = "Tonisha";
console.log(tony);
```

## Voir aussi

- L'entrée de glossaire {{Glossary("Recursion", "Récursion")}}
- [Les fonctions récursives](/fr/docs/Web/JavaScript/Guide/Functions#la_récursivité)
