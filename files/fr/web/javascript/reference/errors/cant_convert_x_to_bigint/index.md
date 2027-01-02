---
title: "TypeError: can't convert x to BigInt"
slug: Web/JavaScript/Reference/Errors/Cant_convert_x_to_BigInt
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;x can't be converted to BigInt&nbsp;» se produit lorsqu'on essaie de convertir un {{JSxRef("Symbol")}}, {{JSxRef("null")}}, ou {{JSxRef("undefined")}} en une valeur {{JSxRef("BigInt")}}, ou si une opération qui s'applique à un paramètre d'un grand entier reçoit un nombre.

## Message

```plain
TypeError: Cannot convert null to a BigInt (basé sur le moteur V8)
TypeError: can't convert null to BigInt (Firefox)
TypeError: Invalid argument type in ToBigInt operation (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Lorsqu'on utilise la fonction {{JSxRef("BigInt/BigInt", "BigInt()")}} afin de convertir une valeur en grand entier, la valeur doit d'abord être convertie en une valeur primitive. Une fois cette conversion effectuée, si la valeur n'est pas un grand entier, une chaîne de caractères, un nombre ou un booléen, une erreur est levée.

Certaines opérations, comme {{JSxRef("BigInt.asIntN")}}, prennent uniquement un grand entier en paramètre. Leur passer un nombre à la place déclenche également cette erreur.

## Exemples

### Utiliser `BigInt()` sur des valeurs invalides

```js example-bad
const a = BigInt(null);
// TypeError: can't convert null to BigInt
const b = BigInt(undefined);
// TypeError: can't convert undefined to BigInt
const c = BigInt(Symbol("1"));
// TypeError: can't convert Symbol("1") to BigInt
```

```js example-good
const a = BigInt(1);
const b = BigInt(true);
const c = BigInt("1");
const d = BigInt(Symbol("1").description);
```

> [!NOTE]
> Convertir simplement la valeur en une chaîne de caractères ou en un nombre à l'aide de {{JSxRef("String/String", "String()")}} ou {{JSxRef("Number/Number", "Number()")}} avant de la passer à `BigInt()` ne suffit généralement pas à éviter toutes les erreurs. Si la chaîne de caractères n'est pas une chaîne de caractères valide pour décrire un nombre entier, une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax) est levée&nbsp;; si le nombre n'est pas un entier (notamment {{JSxRef("NaN")}}), une [erreur de plage](/fr/docs/Web/JavaScript/Reference/Errors/Cant_be_converted_to_BigInt_because_it_isnt_an_integer) est levée. Si le domaine de la valeur d'entrée est inconnu, veillez à la valider correctement avant d'utiliser `BigInt()`.

### Passer un nombre à une opération qui utilise un grand entier

```js example-bad
const a = BigInt.asIntN(4, 8);
// TypeError: can't convert 8 to BigInt
const b = new BigInt64Array(3).fill(3);
// TypeError: can't convert 3 to BigInt
```

```js example-good
const a = BigInt.asIntN(4, 8n);
const b = new BigInt64Array(3).fill(3n);
```

## Voir aussi

- Le constructeur {{JSxRef("BigInt/BigInt", "BigInt()")}}
