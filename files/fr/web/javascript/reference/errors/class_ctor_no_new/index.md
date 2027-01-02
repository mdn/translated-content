---
title: "TypeError: class constructors must be invoked with 'new'"
slug: Web/JavaScript/Reference/Errors/Class_ctor_no_new
l10n:
  sourceCommit: 1ddd95504b4507beeda0f08bd772eb167922b86a
---

L'exception JavaScript «&nbsp;class constructors must be invoked with 'new'&nbsp;» se produit lorsqu'un [constructeur de classe](/fr/docs/Web/JavaScript/Reference/Classes) est appelé sans le mot-clé {{JSxRef("new")}}. Tous les constructeurs de classe doivent être appelés avec `new`.

## Message

```plain
TypeError: Class constructor X cannot be invoked without 'new' (basé sur le moteur V8)
TypeError: Class constructors cannot be invoked without 'new' (basé sur le moteur V8)
TypeError: class constructors must be invoked with 'new' (Firefox)
TypeError: Cannot call a class constructor without |new| (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

En JavaScript, _appeler_ une fonction sans `new` et _construire_ une fonction avec `new` sont deux opérations distinctes, et les fonctions peuvent se comporter différemment selon la manière dont elles sont appelées.

Traditionnellement, les fonctions JavaScript ont été utilisées à la fois comme constructeurs et comme fonctions normales, et peuvent détecter comment elles ont été appelées en utilisant [`new.target`](/fr/docs/Web/JavaScript/Reference/Operators/new.target). Cependant, les constructeurs de classe sont toujours des constructeurs et ne peuvent pas être appelés comme des fonctions normales.

## Exemples

### Cas invalides

```js example-bad
class X {}

X(); // TypeError: class constructors must be invoked with 'new'
```

### Cas valides

```js example-good
class X {}

new X();
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- L'opérateur {{JSxRef("new")}}
