---
title: "SyntaxError: missing formal parameter"
slug: Web/JavaScript/Reference/Errors/Missing_formal_parameter
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing formal parameter&nbsp;» se produit lorsqu'il y a une déclaration de fonction avec des paramètres invalides.

## Message

```plain
SyntaxError: missing formal parameter (Firefox)
SyntaxError: Unexpected number '3'. Expected a parameter pattern or a ')' in parameter list. (Safari)
SyntaxError: Unexpected string literal "x". Expected a parameter pattern or a ')' in parameter list. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Un «&nbsp;paramètre formel&nbsp;» est une façon sophistiquée de désigner un «&nbsp;paramètre de fonction&nbsp;». Votre déclaration de fonction est dépourvue de paramètres valides. Dans la déclaration d'une fonction, les paramètres doivent être des [identifiants](/fr/docs/Glossary/Identifier), et non des valeurs comme des nombres, des chaînes de caractères ou des objets. La déclaration et l'appel d'une fonction sont deux étapes distinctes. Les déclarations nécessitent des identifiants comme paramètres, et ce n'est qu'en appelant (invoquant) la fonction que vous fournissez les valeurs que la fonction doit utiliser.

En [JavaScript](/fr/docs/Glossary/JavaScript), les identifiants ne peuvent contenir que des caractères alphanumériques (ou «&nbsp;$&nbsp;» ou «&nbsp;\_&nbsp;»), et ne peuvent pas commencer par un chiffre. Un identifiant diffère d'une **chaîne de caractères** par le fait qu'une chaîne de caractères est une donnée, tandis qu'un identifiant fait partie du code.

## Exemples

### Fournir des paramètres de fonction corrects

Les paramètres de fonction doivent être des identifiants lors de la définition d'une fonction. Toutes ces déclarations de fonction échouent, car elles fournissent des valeurs pour leurs paramètres&nbsp;:

```js-nolint example-bad
function carre(3) {
  return nombre * nombre;
}
// SyntaxError: missing formal parameter

function saluer("Heyoo") {
  return salutation;
}
// SyntaxError: missing formal parameter

function journaliser({ obj: "valeur"}) {
  console.log(arg)
}
// SyntaxError: missing formal parameter
```

Vous devez utiliser des identifiants dans les déclarations de fonction&nbsp;:

```js example-good
function carre(nombre) {
  return nombre * nombre;
}

function saluer(salutation) {
  return salutation;
}

function journaliser(arg) {
  console.log(arg);
}
```

Vous pouvez ensuite appeler ces fonctions avec les arguments que vous souhaitez&nbsp;:

```js
carre(2); // 4

saluer("Heyoo"); // "Heyoo"

journaliser({ obj: "valeur" }); // { obj: "valeur" }
```

## Voir aussi

- [<i lang="en">SyntaxError: redeclaration of formal parameter "x"</i>](/fr/docs/Web/JavaScript/Reference/Errors/Redeclared_parameter)
