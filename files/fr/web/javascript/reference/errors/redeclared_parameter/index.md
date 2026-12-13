---
title: 'SyntaxError: redeclaration of formal parameter "x"'
slug: Web/JavaScript/Reference/Errors/Redeclared_parameter
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;redeclaration of formal parameter&nbsp;» se produit lorsqu'un même nom de variable est utilisé comme paramètre de fonction, puis redéclaré à l'aide d'une affectation {{JSxRef("let")}} dans le corps de la fonction.

## Message

```plain
SyntaxError: Identifier "x" has already been declared (basé sur le moteur V8)
SyntaxError: redeclaration of formal parameter "x" (Firefox)
SyntaxError: Cannot declare a let variable twice: 'x'. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Le même nom de variable est présent comme paramètre de la fonction et est ensuite redéclaré à l'aide d'une affectation {{JSxRef("let")}} dans le corps de la fonction. Il n'est pas possible de redéclarer la même variable dans la même fonction ou dans le même bloc avec `let`.

## Exemples

### Argument redéclaré

Dans ce cas, la variable «&nbsp;arg&nbsp;» redéclare l'argument.

```js-nolint example-bad
function f(arg) {
  let arg = "toto";
}

// SyntaxError: redeclaration of formal parameter "arg"
```

Si vous souhaitez changer la valeur de «&nbsp;arg&nbsp;» dans le corps de la fonction, c'est possible mais il ne faut pas la redéclarer. Autrement dit, on peut retirer le mot-clé `let`. Si on souhaite plutôt créer une nouvelle variable, il vaut mieux utiliser un autre nom afin d'éviter les conflits avec les noms des paramètres existants.

```js example-good
function f(arg) {
  arg = "toto";
}

function g(arg) {
  let truc = "toto";
}
```

## Voir aussi

- La déclaration {{JSxRef("let")}}
- La déclaration {{JSxRef("const")}}
- La déclaration {{JSxRef("var")}}
- Le guide [de la grammaire et des types](/fr/docs/Web/JavaScript/Guide/Grammar_and_types)
