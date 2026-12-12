---
title: "ReferenceError: must call super constructor before using 'this' in derived class constructor"
slug: Web/JavaScript/Reference/Errors/Super_not_called
l10n:
  sourceCommit: 1ddd95504b4507beeda0f08bd772eb167922b86a
---

L'exception JavaScript «&nbsp;must call super constructor before using 'this' in derived class constructor&nbsp;» se produit lorsque {{JSxRef("super()")}} n'est pas appelé pour un constructeur de classe dérivée donné, et que le constructeur dérivé tente d'accéder à la valeur de {{JSxRef("this")}}, ou que le constructeur dérivé a déjà retourné et que la valeur de retour n'est pas un objet.

## Message

```plain
ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor (basé sur le moteur V8)
ReferenceError: must call super constructor before using 'this' in derived class constructor (Firefox)
ReferenceError: 'super()' must be called in derived constructor before accessing |this| or returning non-object. (Safari)
```

## Type d'erreur

{{JSxRef("ReferenceError")}}.

## Quel est le problème ?

L'appel à `super()` ne peut être effectué qu'au maximum une seule fois pour chaque appel à `new` d'un constructeur de classe dérivée. Souvent, vous devez l'appeler exactement une fois, car si vous ne l'appelez pas, le constructeur parent ne peut pas initialiser la valeur de `this`, vous ne pouvez donc pas accéder à `this` dans le constructeur dérivé et `this` n'est pas considéré comme un objet construit valide (et génère une exception si le constructeur dérivé se termine dans cet état). La solution consiste à retourner un objet depuis le constructeur de la classe dérivée, auquel cas l'objet retourné est utilisé comme objet construit à la place de `this`, ce qui permet de ne pas appeler `super()`. C'est toutefois rarement fait.

## Exemples

### Cas invalides

```js example-bad
class Base {
  constructor() {
    this.x = 1;
  }
}

class Derive extends Base {
  constructor() {
    console.log(this.x);
    // Le constructeur de la classe de base n'est pas encore appelé, donc this.x n'est pas défini
    // ReferenceError: must call super constructor before using 'this' in derived class constructor
  }
}
```

### Cas valides

```js example-good
class Base {
  constructor() {
    this.x = 1;
  }
}

class Derive extends Base {
  constructor() {
    super();
    console.log(this.x); // 1
  }
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- Le mot-clé {{JSxRef("super")}}
