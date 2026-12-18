---
title: "SyntaxError: getter and setter for private name #x should either be both static or non-static"
slug: Web/JavaScript/Reference/Errors/Either_be_both_static_or_non-static
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;mismatched placement&nbsp;» se produit lorsqu'un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get) et un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) privés sont incompatibles quant au fait qu'ils soient ou non {{JSxRef("Classes/static", "static")}}.

## Message

```plain
SyntaxError: Identifier '#x' has already been declared (basé sur le moteur V8)
SyntaxError: getter and setter for private name #x should either be both static or non-static (Firefox)
SyntaxError: Cannot declare a private non-static getter if there is a static private setter with used name. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les [accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get) et [mutateurs](/fr/docs/Web/JavaScript/Reference/Functions/set) privés pour le même nom doivent être soit tous deux {{JSxRef("Classes/static", "static")}}, soit tous deux non statiques. Cette limitation n'existe pas pour les méthodes publiques.

## Exemples

### Placement incompatible

```js-nolint example-bad
class Test {
  static set #toto(_) {}
  get #toto() {}
}

// SyntaxError: getter and setter for private name #toto should either be both static or non-static
```

Puisque `toto` est [privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements), les méthodes doivent être soit toutes deux {{JSxRef("Classes/static", "static")}}&nbsp;:

```js example-good
class Test {
  static set #toto(_) {}
  static get #toto() {}
}
```

Ou ne pas être statique&nbsp;:

```js example-good
class Test {
  set #toto(_) {}
  get #toto() {}
}
```

## Voir aussi

- L'opérateur {{JSxRef("Functions/get", "get")}}
- L'opérateur {{JSxRef("Functions/set", "set")}}
- Le mot-clé {{JSxRef("Classes/static", "static")}}
- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
