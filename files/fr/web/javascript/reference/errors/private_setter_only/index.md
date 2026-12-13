---
title: "TypeError: getting private setter-only property"
slug: Web/JavaScript/Reference/Errors/Private_setter_only
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;getting private setter-only property&nbsp;» se produit lorsqu'on lit la valeur d'un [élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) pour lequel seul un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) est défini.

## Message

```plain
TypeError: '#x' was defined without a getter (basé sur le moteur V8)
TypeError: getting private setter-only property (Firefox)
TypeError: Trying to access an undefined private getter (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Il y a une tentative de lecture de la valeur d'un élément privé pour lequel seul un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) est défini. Contrairement aux objets normaux, où un accesseur non défini signifie simplement que la propriété retourne toujours `undefined`, pour les éléments privés, c'est une erreur.

## Exemples

### Élément privé sans accesseur

Ici, `#name` n'a pas d'accesseur, donc essayer de le lire avec `this.#name` provoque une erreur.

```js example-bad
class Personne {
  set #nom(valeur) {}

  get nom() {
    return this.#nom;
  }
}

const personne = new Personne();
console.log(personne.nom);
```

Il n'est pas habituel pour un élément privé d'avoir un mutateur sans accesseur. Ajoutez un accesseur ou réécrivez votre programme afin de pouvoir également supprimer le mutateur.

## Voir aussi

- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
- La propriété [`set`](/fr/docs/Web/JavaScript/Reference/Functions/set)
