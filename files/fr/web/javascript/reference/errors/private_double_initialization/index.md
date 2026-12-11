---
title: "TypeError: Initializing an object twice is an error with private fields/methods"
slug: Web/JavaScript/Reference/Errors/Private_double_initialization
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;Initializing an object twice is an error with private fields/methods&nbsp;» se produit lorsqu'un objet créé par un constructeur de classe subit à nouveau la construction de la classe, et que la classe contient un [élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements). C'est généralement causé par l'astuce du [retour d'un objet surchargé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#retourner_un_objet_différent).

## Message

```plain
TypeError: Cannot initialize #x twice on the same object (basé sur le moteur V8)
TypeError: Initializing an object twice is an error with private fields (Firefox)
TypeError: Cannot redefine existing private field (evaluating 'super(o)') (Safari)

TypeError: Cannot initialize private methods of class X twice on the same object (basé sur le moteur V8)
TypeError: Initializing an object twice is an error with private methods (Firefox)
TypeError: Cannot install same private methods on object more than once (evaluating 'super(o)') (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Pour tout objet, s'il contient déjà un champ ou une méthode privée, il est erroné d'installer à nouveau le même champ. Les éléments privés sont installés sur la valeur de `this` lorsque le constructeur de la classe est appelé, donc cette erreur peut se produire si la valeur de `this` est une instance déjà construite de cette classe.

En général, `this` dans un constructeur est un objet nouvellement créé qui n'a pas de propriétés préexistantes. Cependant, il peut être remplacé par la valeur de retour de la classe parente. Si la classe parente retourne un autre objet, cet objet remplace l'objet actuel en tant que valeur de `this`&nbsp;:

```js
class Base {
  constructor(o) {
    // Cet objet devient la valeur de `this` de toute sous-classe
    return o;
  }
}

class Derive extends Base {
  #x = 0;
}
```

Si vous appelez `new Derive(anyObject)`, où `anyObject` n'est pas une instance de `Derive`, le constructeur de `Derive` est appelé avec `anyObject` comme valeur de `this`, et installe donc le champ privé `#x` sur `anyObject`. C'est le truc du «&nbsp;retour surchargé&nbsp;», qui permet de définir des informations arbitraires sur des objets non liés. Cependant, si vous appelez `new Derive(new Derive())`, ou appelez `new Derive(anyObject)` à nouveau, le constructeur de `Derive` tente d'installer à nouveau le champ privé `#x` sur un objet qui possède déjà le champ privé `#x`, provoquant cette erreur.

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
