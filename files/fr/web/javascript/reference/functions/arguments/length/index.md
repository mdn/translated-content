---
title: arguments.length
short-title: length
slug: Web/JavaScript/Reference/Functions/arguments/length
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

La propriété de données **`arguments.length`** contient le nombre d'arguments passés à la fonction.

## Valeur

Un entier qui n'est pas négatif.

{{js_property_attributes(1, 0, 1)}}

## Description

La propriété `arguments.length` fournit le nombre d'arguments réellement passés à une fonction. Ce nombre peut être inférieur ou supérieur au nombre de paramètres définis (voir {{JSxRef("Function.prototype.length")}}). Par exemple, pour la fonction ci-dessous&nbsp;:

```js
function func1(a, b, c) {
  console.log(arguments.length);
}
```

`func1.length` retourne `3`, car `func1` déclare trois paramètres formels. Cependant, `func1(1, 2, 3, 4, 5)` affiche `5`, car `func1` a été appelé avec cinq arguments. De même, `func1(1)` affiche `1`, car `func1` a été appelé avec un argument.

## Exemples

### Utiliser `arguments.length`

Dans cet exemple, on définit une fonction qui permet d'additionner plusieurs nombres.

```js
function addition(base /*, num1, …, numN */) {
  base = Number(base);
  for (let i = 1; i < arguments.length; i++) {
    base += Number(arguments[i]);
  }
  return base;
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet {{JSxRef("Functions/arguments", "arguments")}}
- [`Function`&nbsp;: `length`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/length)
