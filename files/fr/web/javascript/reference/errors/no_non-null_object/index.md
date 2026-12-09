---
title: 'TypeError: "x" is not a non-null object'
slug: Web/JavaScript/Reference/Errors/No_non-null_object
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;is not a non-null object&nbsp;» se produit lorsqu'un objet est attendu quelque part et n'a pas été fourni. {{JSxRef("null")}} n'est pas un objet et ne fonctionne pas.

## Message

```plain
TypeError: Property description must be an object: x (basé sur le moteur V8)
TypeError: Property descriptor must be an object, got "x" (Firefox)
TypeError: Property description must be an object. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Un objet est attendu quelque part et n'a pas été fourni. {{JSxRef("null")}} n'est pas un objet et ne fonctionne pas. Vous devez fournir un objet approprié dans la situation donnée.

## Exemples

### Descripteur de propriété attendu

Lorsque des méthodes comme {{JSxRef("Object.create()")}} ou {{JSxRef("Object.defineProperty()")}} et {{JSxRef("Object.defineProperties()")}} sont utilisées, le paramètre de descripteur facultatif attend un objet descripteur de propriété. Ne pas fournir d'objet (comme un nombre) lève une erreur&nbsp;:

```js example-bad
Object.defineProperty({}, "cle", 1);
// TypeError: 1 is not a non-null object

Object.defineProperty({}, "cle", null);
// TypeError: null is not a non-null object
```

Un objet descripteur de propriété valide peut ressembler à ceci&nbsp;:

```js example-good
Object.defineProperty({}, "cle", { value: "toto", writable: false });
```

## Voir aussi

- La méthode statique {{JSxRef("Object.create()")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- La méthode statique {{JSxRef("Object.defineProperties()")}}
