---
title: "SyntaxError: private fields can't be deleted"
slug: Web/JavaScript/Reference/Errors/Cant_delete_private_fields
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;SyntaxError: private fields can't be deleted&nbsp;» se produit lorsqu'on utilise {{JSxRef("delete")}} sur un [élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) d'une classe ou d'un objet.

## Message

```plain
SyntaxError: Private fields can not be deleted (basé sur le moteur V8)
SyntaxError: private fields can't be deleted (Firefox)
SyntaxError: Cannot delete private field X (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une tentative de suppression d'un élément privé (champ ou méthode) d'un objet ou d'une classe est effectuée. C'est interdit par JavaScript&nbsp;: les éléments privés ne peuvent pas être ajoutés ou supprimés à la volée.

## Exemples

```js example-bad
class MaClasse {
  #monChampPrive;
  leSupprimer() {
    delete this.#monChampPrive; // SyntaxError: private fields can't be deleted
  }
}
```

```js example-bad
class MaClasse {
  #maMethodePrivee() {
  }
  #leSupprimer() {
    delete this.#maMethodePrivee; // SyntaxError: private fields can't be deleted
  }
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
