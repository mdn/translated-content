---
title: ET logique (&&)
slug: Web/JavaScript/Reference/Operators/Logical_AND
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **ET logique (`&&`)** (conjonction logique) pour un ensemble d'opérandes booléens est `true` si et seulement si tous les opérandes sont `true`. Sinon, il est `false`.

De manière plus générale, l'opérateur retourne la valeur du premier opérande {{Glossary("falsy", "équivalent à faux")}} rencontré lors de l'évaluation de gauche à droite, ou la valeur du dernier opérande si tous sont {{Glossary("truthy", "équivalent à vrai")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur ET logique (&&)", "shorter")}}

```js interactive-example
const a = 3;
const b = -2;

console.log(a > 0 && b > 0);
// Résultat attendu : false
```

## Syntaxe

```js-nolint
x && y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 4 (ET logique) ou plus.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 5 (OU binaire) ou plus. Évaluée uniquement si `x` est {{Glossary("truthy", "équivalent à vrai")}}.

### Valeur de retour

La valeur de `x` si `x` est {{Glossary("falsy", "équivalent à faux")}}, sinon la valeur de `y`.

## Description

Le ET logique (`&&`) évalue les opérandes de gauche à droite, retournant immédiatement la valeur du premier opérande {{Glossary("falsy", "équivalent à faux")}} rencontré&nbsp;; si toutes les valeurs sont {{Glossary("truthy", "équivalente à vrai")}}, la valeur du dernier opérande est retournée.

Si une valeur peut être convertie en `true`, la valeur est dite {{Glossary("truthy", "équivalente à vrai")}}. Si une valeur peut être convertie en `false`, la valeur est dite {{Glossary("falsy", "équivalente à faux")}}.

Exemples d'expressions qui peuvent être converties en `false`&nbsp;:

- `false`&nbsp;;
- `null`&nbsp;;
- `NaN`&nbsp;;
- `0`&nbsp;;
- une chaîne de caractères vide (`""` ou `''` ou ` `` `)&nbsp;;
- `undefined`.

L'opérateur ET préserve les valeurs qui ne sont pas booléennes et les retourne telles quelles&nbsp;:

```js
resultat = "" && "toto"; // le résultat est affecté à "" (chaîne de caractères vide)
resultat = 2 && 0; // le résultat est affecté à 0
resultat = "toto" && 4; // le résultat est affecté à 4
```

Même si l'opérateur `&&` peut être utilisé avec des opérandes qui ne sont pas booléens, il est toujours considéré comme un opérateur booléen puisque sa valeur de retour peut toujours être convertie en un [primitif booléen](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_booléen).
Pour convertir explicitement sa valeur de retour (ou toute expression en général) en la valeur booléenne correspondante, utilisez un double [opérateur NON](/fr/docs/Web/JavaScript/Reference/Operators/Logical_NOT) ou le constructeur {{JSxRef("Boolean/Boolean", "Boolean")}}.

### Évaluation en court-circuit

L'expression ET logique est un opérateur à court-circuit.
Comme chaque opérande est convertie en booléen, si le résultat d'une conversion est `false`, l'opérateur ET s'arrête et retourne la valeur originale de cet opérande {{Glossary("falsy", "équivalent à faux")}}&nbsp;; il n'évalue **pas** les opérandes restantes.

Considérons le pseudocode ci-dessous.

```plain
(une expression équivalente à faux) && expr
```

La partie `expr` n'est **jamais évaluée** parce que le premier opérande `(une expression équivalente à faux)` est évalué comme {{Glossary("falsy", "équivalent à faux")}}.
Si `expr` est une fonction, la fonction n'est jamais appelée.
Voir l'exemple ci-dessous&nbsp;:

```js
function A() {
  console.log("appel de A");
  return false;
}
function B() {
  console.log("appel de B");
  return true;
}

console.log(A() && B());
// Affiche "appel de A" dans la console en raison de l'appel de la
// fonction A, && évalue à false (la fonction A retourne false), puis
// false est affiché dans la console ; l'opérateur ET fait un
// court-circuit ici et ignore la fonction B
```

### Précédence des opérateurs

L'opérateur ET a une priorité plus élevée que l'opérateur OU, ce qui signifie que l'opérateur `&&` se regroupe plus étroitement que l'opérateur `||` (voir [précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence)).

```js-nolint
true || false && false; // true
true && (false || false); // false
(2 === 3) || (4 < 0) && (1 === 1); // false
```

## Exemples

### Utiliser le ET logique

Le code suivant illustre quelques usages de l'opérateur `&&` (ET logique).

```js
a1 = true && true; // t && t retourne true
a2 = true && false; // t && f retourne false
a3 = false && true; // f && t retourne false
a4 = false && 3 === 4; // f && f retourne false
a5 = "Chat" && "Chien"; // t && t retourne "Chien"
a6 = false && "Chat"; // f && t retourne false
a7 = "Chat" && false; // t && f retourne false
a8 = "" && false; // f && f retourne ""
a9 = false && ""; // f && f retourne false
```

### Règles de conversion pour les booléens

#### Convertir ET en OU

L'opération suivante, utilisant des **booléens**&nbsp;:

```js-nolint
bCondition1 && bCondition2
```

est toujours équivalente à&nbsp;:

```js-nolint
!(!bCondition1 || !bCondition2)
```

#### Convertir OU en ET

L'opération suivante, utilisant des **booléens**&nbsp;:

```js-nolint
bCondition1 || bCondition2
```

est toujours équivalente à&nbsp;:

```js-nolint
!(!bCondition1 && !bCondition2)
```

### Retrait des parenthèses imbriquées

Les expressions logiques sont évaluées de gauche à droite, il est donc possible de retirer les parenthèses d'une expression complexe en suivant quelques règles.

L'opération composite suivant, qui utilise des **booléens**&nbsp;:

```js-nolint
bCondition1 || (bCondition2 && bCondition3)
```

est toujours égale à&nbsp;:

```js-nolint
bCondition1 || bCondition2 && bCondition3
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Boolean")}}
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
