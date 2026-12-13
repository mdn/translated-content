---
title: "SyntaxError: missing ) after argument list"
slug: Web/JavaScript/Reference/Errors/Missing_parenthesis_after_argument_list
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing ) after argument list&nbsp;» se produit lorsqu'il y a une erreur dans la manière dont une fonction est appelée. Cela peut être une faute de frappe, un opérateur manquant ou une chaîne de caractères qui n'est pas échappée.

## Message

```plain
SyntaxError: missing ) after argument list (basé sur le moteur V8 & Firefox)
SyntaxError: Unexpected identifier 'x'. Expected ')' to end an argument list. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a une erreur dans la manière dont une fonction est appelée. Cela peut être une faute de frappe, un opérateur manquant ou une chaîne de caractères qui n'est pas échappée, par exemple.

## Exemple

Comme il n'y a pas d'opérateur «&nbsp;+&nbsp;» pour concaténer la chaîne de caractères, JavaScript s'attend à ce que l'argument de la fonction `log` soit simplement `"PI : "`. Dans ce cas, l'argument se termine par une parenthèse fermante.

```js-nolint example-bad
console.log("PI : " Math.PI);
// SyntaxError: missing ) after argument list
```

Vous pouvez corriger l'appel à `log` en ajoutant l'opérateur `+`&nbsp;:

```js example-good
console.log("PI : " + Math.PI);
// "PI : 3.141592653589793"
```

Vous pouvez également envisager d'utiliser un [littéral de gabarit](/fr/docs/Web/JavaScript/Reference/Template_literals), ou tirer parti du fait que [`console.log`](/fr/docs/Web/API/console/log_static) accepte plusieurs paramètres&nbsp;:

```js example-good
console.log(`PI : ${Math.PI}`);
console.log("PI :", Math.PI);
```

### Chaînes de caractères non terminées

```js-nolint example-bad
console.log('"Java" + "Script" = \"' + "Java" + 'Script\");
// SyntaxError: missing ) after argument list
```

Ici, JavaScript pense que vous voulez placer `);` dans la chaîne de caractères et l'ignore, et finit par ne pas savoir que vous voulez que `);` termine la fonction `console.log`. Pour corriger cela, vous pouvez placer un `'` après la chaîne de caractères «&nbsp;Script&nbsp;»&nbsp;:

```js example-good
console.log('"Java" + "Script" = "' + "Java" + 'Script"');
// '"Java" + "Script" = "JavaScript"'
```

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
