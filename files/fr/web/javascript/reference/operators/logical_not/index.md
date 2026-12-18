---
title: NON logique (!)
slug: Web/JavaScript/Reference/Operators/Logical_NOT
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **NON logique (`!`)** (complément logique, négation) prend le vrai pour le faux et inversement. Il est généralement utilisé avec des valeurs booléennes (logiques). Lorsqu'il est utilisé avec des valeurs non booléennes, il retourne `false` si son unique opérande peut être converti en `true`&nbsp;; sinon, il retourne `true`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur NON logique (!)", "shorter")}}

```js interactive-example
const a = 3;
const b = -2;

console.log(!(a > 0 || b > 0));
// Résultat attendu : false
```

## Syntaxe

```js-nolint
!x
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 14 (opérateurs préfixes) ou plus.

### Valeur de retour

`true` si `x` est {{Glossary("falsy", "équivalent à faux")}}, ou `false` si `x` est {{Glossary("truthy", "équivalent à vrai")}}.

## Description

Retourne `false` si son unique opérande peut être converti en `true`&nbsp;; sinon, retourne `true`.

Si une valeur peut être convertie en `true`, la valeur est ce qu'on appelle {{Glossary("truthy", "équivalente à vrai")}}. Si une valeur peut être convertie en `false`, la valeur est ce qu'on appelle {{Glossary("falsy", "équivalente à faux")}}.

Les exemples d'expressions qui peuvent être converties en faux sont&nbsp;:

- `null`&nbsp;;
- `NaN`&nbsp;;
- `0`&nbsp;;
- une chaîne de caractères vide (`""` ou `''` ou ` `` `)&nbsp;;
- `undefined`.

Même si l'opérateur `!` peut être utilisé avec des opérandes qui ne sont pas des valeurs booléennes, il peut toujours être considéré comme un opérateur booléen puisque sa valeur de retour peut toujours être convertie en [primitif booléen](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_booléen). Pour convertir explicitement sa valeur de retour (ou toute expression en général) en la valeur booléenne correspondante, utilisez un double opérateur NON (`!!`) ou le constructeur {{JSxRef("Boolean/Boolean", "Boolean")}}.

## Exemples

### Utiliser le NON logique

Le code suivant montre des exemples de l'opérateur `!` (NON logique).

```js
!true; // !t retourne false
!false; // !f retourne true
!""; // !f retourne true
!"Cat"; // !t retourne false
```

### Double NON (`!!`)

Il est possible d'utiliser deux opérateurs NON à la suite pour forcer explicitement la conversion de n'importe quelle valeur en [primitif booléen](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_booléen).
La conversion est basée sur la «&nbsp;véracité&nbsp;» ou la «&nbsp;fausseté&nbsp;» de la valeur (voir {{Glossary("truthy", "Équivalent à vrai")}} et {{Glossary("falsy", "Équivalent à faux")}}).

La même conversion peut être effectuée par la fonction {{JSxRef("Boolean/Boolean", "Boolean()")}}.

```js
!!true; // !!truthy retourne true
!!{}; // !!truthy retourne true : tout objet est équivalent à vrai…
!!new Boolean(false); // … même les objets Boolean avec une .valueOf() à false !
!!false; // !!falsy retourne false
!!""; // !!falsy retourne false
!!Boolean(false); // !!falsy retourne false
```

### Convertir différents NON

L'expression qui suit, utilisée avec des **booléens**&nbsp;:

```js-nolint
!!bCondition
```

est toujours égale à&nbsp;:

```js-nolint
bCondition
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Boolean")}}
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
