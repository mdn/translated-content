---
title: "TypeError: can't set prototype: it would cause a prototype chain cycle"
slug: Web/JavaScript/Reference/Errors/Cyclic_prototype
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;TypeError: can't set prototype: it would cause a prototype chain cycle&nbsp;» se produit lorsqu'on définit le prototype d'un objet sur un objet de telle sorte que la [chaîne de prototypes](/fr/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects/Object_prototypes#chaîne_de_prototypes) devienne circulaire (`a` et `b` ont chacun l'autre dans leur chaîne de prototypes).

## Message

```plain
TypeError: Cyclic __proto__ value (basé sur le moteur V8)
TypeError: can't set prototype: it would cause a prototype chain cycle (Firefox)
TypeError: cyclic __proto__ value (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Une boucle, également appelée cycle, a été introduite dans une chaîne de prototypes. Cela signifie que lorsqu'on parcourt cette chaîne de prototypes, le même endroit est accédé encore et encore, au lieu d'atteindre finalement `null`.

Cette erreur est levée au moment de la définition du prototype. Dans une opération comme `Object.setPrototypeOf(a, b)`, si `a` existe déjà dans la chaîne de prototypes de `b`, cette erreur est levée.

## Exemples

```js example-bad
const a = {};
Object.setPrototypeOf(a, a);
// TypeError: can't set prototype: it would cause a prototype chain cycle
```

```js example-bad
const a = {};
const b = {};
const c = {};
Object.setPrototypeOf(a, b);
Object.setPrototypeOf(b, c);
Object.setPrototypeOf(c, a);
// TypeError: can't set prototype: it would cause a prototype chain cycle
```

## Voir aussi

- [Les prototypes d'objets](/fr/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects/Object_prototypes)
- [L'héritage et la chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
