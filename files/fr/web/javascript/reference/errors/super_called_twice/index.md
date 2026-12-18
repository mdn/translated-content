---
title: "ReferenceError: super() called twice in derived class constructor"
slug: Web/JavaScript/Reference/Errors/Super_called_twice
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;super() called twice in derived class constructor&nbsp;» se produit lorsque {{JSxRef("super()")}} est appelé une deuxième fois pour un constructeur de classe dérivée donné.

## Message

```plain
ReferenceError: Super constructor may only be called once (basé sur le moteur V8)
ReferenceError: super() called twice in derived class constructor (Firefox)
ReferenceError: 'super()' can't be called more than once in a constructor. (Safari)
```

## Type d'erreur

{{JSxRef("ReferenceError")}}.

## Quel est le problème ?

L'appel à `super()` ne peut être effectué qu'au maximum une seule fois pour chaque appel à `new` d'un constructeur de classe dérivée. Cela s'explique par le fait que `super()` est responsable de l'initialisation de la classe parente, et l'appeler plus d'une fois entraîne l'appel multiple du constructeur parent.

La meilleure façon de prévenir c'est de s'assurer que `super()` est placé en dehors de toute structure de contrôle. Sinon, assurez-vous que tous les chemins de code dans le constructeur mènent à un seul appel à `super()`.

L'appel à `super()` peut être «&nbsp;sauvegardé&nbsp;» dans une fonction fléchée imbriquée dans le constructeur. Ensuite, lorsque vous appelez la fonction fléchée, vous appelez également `super()`, et la même règle s'applique&nbsp;: la fonction fléchée ne peut être appelée qu'au maximum une seule fois.

## Exemples

### Cas invalides

```js example-bad
class Base {}

class Derive extends Base {
  constructor() {
    super();
    super();
  }
}
```

Parfois, le bogue peut être plus subtil.

```js example-bad
class Base {
  constructor(saveur) {
    // Faire quelque chose avec la saveur
  }
}

class Derive extends Base {
  constructor(saveurs) {
    if (saveurs.includes("chocolat")) {
      super("chocolat");
    }
    if (saveurs.includes("vanille")) {
      super("vanille");
    }
  }
}
```

À l'origine, `saveurs` ne peut jamais inclure simultanément à la fois «&nbsp;chocolat&nbsp;» et «&nbsp;vanille&nbsp;», mais si cela se produit, le constructeur appelle `super()` deux fois. Vous devez repenser la structure de votre classe pour éviter ce problème.

### Cas valides

```js example-good
class Base {}

class Derive extends Base {
  constructor() {
    super();
    // D'avantage de logique d'initialisation
  }
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- Le mot-clé {{JSxRef("super")}}
