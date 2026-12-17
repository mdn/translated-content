---
title: 'ReferenceError: "x" is not defined'
slug: Web/JavaScript/Reference/Errors/Not_defined
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;_variable_ is not defined&nbsp;» se produit lorsqu'une variable inexistante est référencée quelque part.

## Message

```plain
ReferenceError: "x" is not defined (basé sur le moteur V8 & Firefox)
ReferenceError: Can't find variable: x (Safari)
```

## Type d'erreur

{{JSxRef("ReferenceError")}}.

## Quel est le problème ?

Une variable qui n'existe pas est référencée quelque part. Cette variable doit être déclarée ou il faut vérifier qu'elle est disponible dans le script actuel ou dans la [portée](/fr/docs/Glossary/Scope) utilisée.

> [!NOTE]
> Lors du chargement d'une bibliothèque (comme jQuery), assurez-vous qu'elle est chargée avant d'accéder aux variables de la bibliothèque, comme «&nbsp;$&nbsp;». Placez l'élément HTML {{HTMLElement("script")}} qui charge la bibliothèque avant votre code qui l'utilise.

## Exemples

### Variable non déclarée

```js example-bad
toto.substring(1); // ReferenceError: toto is not defined
```

La variable «&nbsp;toto&nbsp;» n'est définie nulle part. Il faut qu'elle soit une chaîne de caractères afin que la méthode {{JSxRef("String.prototype.substring()")}} puisse fonctionner.

```js example-good
const toto = "truc";
toto.substring(1); // "ruc"
```

### Mauvaise portée

Une variable doit être disponible dans le contexte d'exécution actuel. Les variables définies à l'intérieur d'une [fonction](/fr/docs/Web/JavaScript/Reference/Functions) ne peuvent pas être accessibles depuis l'extérieur de la fonction, car la variable n'est définie que dans la portée de la fonction.

```js example-bad
function nombres() {
  const nomb1 = 2;
  const nomb2 = 3;
  return nomb1 + nomb2;
}

console.log(nomb1); // ReferenceError nomb1 is not defined.
```

Cependant, une fonction peut accéder à toutes les variables et fonctions définies à l'intérieur de la portée dans laquelle elle est définie. En d'autres termes, une fonction définie dans la portée globale peut accéder à toutes les variables définies dans la portée globale.

```js example-good
const nomb1 = 2;
const nomb2 = 3;

function nombres() {
  return nomb1 + nomb2;
}

console.log(nombres()); // 5
```

## Voir aussi

- L'entrée de glossaire {{Glossary("Scope", "Portée")}}
- Le guide [de déclaration de variables JavaScript](/fr/docs/Web/JavaScript/Guide/Grammar_and_types#déclaration_de_variables)
- Le guide [de la portée des fonctions dans JavaScript](/fr/docs/Web/JavaScript/Guide/Functions#portées_des_fonctions_et_fermetures)
