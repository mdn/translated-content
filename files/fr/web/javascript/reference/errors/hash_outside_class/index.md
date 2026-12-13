---
title: "SyntaxError: Unexpected '#' used outside of class body"
slug: Web/JavaScript/Reference/Errors/Hash_outside_class
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;Unexpected '#' used outside of class body&nbsp;» se produit lorsqu'un croisillon («&nbsp;#&nbsp;») est rencontré dans un contexte inattendu, notamment [en dehors d'une déclaration de classe](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements). Les croisillons sont valides au début d'un fichier en tant que [commentaire d'environnement](/fr/docs/Web/JavaScript/Reference/Lexical_grammar), ou à l'intérieur d'une classe en tant que partie d'un champ privé. Vous pouvez également rencontrer cette erreur si vous oubliez les guillemets en essayant d'accéder à un identifiant du DOM.

## Message

```plain
SyntaxError: Unexpected '#' used outside of class body.
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Nous rencontrons un `#` quelque part d'inattendu. Cela peut être dû à du code déplacé et qui ne fait plus partie d'une classe, à un commentaire d'environnement trouvé sur une ligne autre que la première ligne d'un fichier, ou à l'oubli accidentel des guillemets autour d'un identifiant du DOM.

## Exemples

### Guillemets manquants

Pour chaque cas, il peut y avoir quelque chose d'un peu incorrect. Par exemple&nbsp;:

```js-nolint example-bad
document.querySelector(#un-element)
```

Corrigez ça avec&nbsp;:

```js example-good
document.querySelector("#un-element");
```

### En dehors d'une classe

```js-nolint example-bad
class ClasseAvecChampPrive {
  #champPrive;

  constructor() {}
}

this.#champPrive = 42;
```

Corrigez ça en déplaçant le champ privé dans la classe&nbsp;:

```js example-good
class ClasseAvecChampPrive {
  #champPrive;

  constructor() {
    this.#champPrive = 42;
  }
}
```

## Voir aussi

- L'objet natif {{JSxRef("SyntaxError")}}
