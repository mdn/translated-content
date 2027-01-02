---
title: "SyntaxError: reference to undeclared private field or method #x"
slug: Web/JavaScript/Reference/Errors/Undeclared_private_field_or_method
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;reference to undeclared private field or method #x&nbsp;» se produit lorsqu'un [nom privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) est utilisé, mais que ce nom privé n'est pas déclaré dans la portée de la classe.

## Message

```plain
SyntaxError: Private field '#x' must be declared in an enclosing class (basé sur le moteur V8)
SyntaxError: reference to undeclared private field or method #x (Firefox)
SyntaxError: Cannot reference undeclared private names: "#x" (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Contrairement aux propriétés normales de type chaîne de caractères ou symbole, qui retournent `undefined` si la propriété n'existe pas, les noms privés sont très stricts et ne peuvent être légalement accessibles que s'ils existent réellement. L'accès à un nom privé non déclaré entraîne une erreur de syntaxe, tandis que l'accès à un nom privé déclaré mais qui n'existe pas sur l'objet entraîne une [erreur de type](/fr/docs/Web/JavaScript/Reference/Errors/Get_set_missing_private).

## Exemples

### Champ privé non déclaré

Vous ne pouvez pas accéder à un champ privé qui n'est pas déclaré dans la portée de la classe.

```js example-bad
class MaClasse {
  faireQuelqueChose() {
    console.log(this.#x);
  }
}
```

La même erreur se produit si vous utilisez l'opérateur {{JSxRef("in")}} pour effectuer une vérification sur un champ privé non déclaré.

```js example-bad
class MaClasse {
  faireQuelqueChose() {
    console.log(#x in this);
  }
}
```

Ces codes sont probablement des erreurs, car il est impossible que `#x` existe sur `this` s'il n'est pas déclaré dans la portée de la classe. Notez que vous ne pouvez pas _ajouter_ dynamiquement des éléments privés à des objets non liés. Vous devez soit supprimer ce code, soit déclarer le champ privé dans la portée de la classe.

```js example-good
class MaClasse {
  #x = 0;
  faireQuelqueChose() {
    console.log(this.#x);
  }
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
