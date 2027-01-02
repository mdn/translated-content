---
title: "TypeError: Iterator/AsyncIterator constructor can't be used directly"
slug: Web/JavaScript/Reference/Errors/Constructor_cant_be_used_directly
l10n:
  sourceCommit: 00dc3734dd99fc76ef964f8ac96e49b0c95d6f8e
---

L'exception JavaScript «&nbsp;Iterator constructor can't be used directly&nbsp;» ou «&nbsp;AsyncIterator constructor can't be used directly&nbsp;» se produit lorsqu'on tente d'utiliser directement les constructeurs {{JSxRef("Iterator/Iterator", "Iterator()")}} ou {{JSxRef("AsyncIterator")}} pour créer des instances. Ces constructeurs sont des _classes abstraites_ et ne doivent être hérités que de celles-ci.

## Message

```plain
TypeError: Abstract class Iterator not directly constructable (basé sur le moteur V8)
TypeError: Iterator constructor can't be used directly (Firefox)
TypeError: Iterator cannot be constructed directly (Safari)

TypeError: Abstract class AsyncIterator not directly constructable (basé sur le moteur V8)
TypeError: AsyncIterator constructor can't be used directly (Firefox)
TypeError: AsyncIterator cannot be constructed directly (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Les constructeurs {{JSxRef("Iterator")}} et {{JSxRef("AsyncIterator")}} sont des classes abstraites et ne doivent pas être utilisés directement. Ils vérifient la valeur de [`new.target`](/fr/docs/Web/JavaScript/Reference/Operators/new.target) et lèvent une exception si elle est identique au constructeur lui-même. La seule façon d'utiliser ces constructeurs est d'en hériter dans une sous-classe et d'appeler `super()` dans le constructeur de la sous-classe. La sous-classe doit également définir une méthode `next()` pour être utile.

## Exemples

### Cas invalides

```js example-bad
new Iterator();
```

### Cas valides

```js example-good
class MonIterateur extends Iterator {
  #etape;
  #fin;
  constructor(debut, fin) {
    // Appelle implicitement new Iterator(), mais avec un `new.target` différent
    super();
    this.#etape = debut;
    this.#fin = fin;
  }
  next() {
    if (this.#etape >= this.#fin) {
      return { fait: true };
    }
    return { valeur: this.#etape++, fait: false };
  }
}

new MonIterateur();
```

## Voir aussi

- L'objet natif {{JSxRef("AsyncIterator")}}
- L'objet natif {{JSxRef("Iterator")}}
