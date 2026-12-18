---
title: OU logique (||)
slug: Web/JavaScript/Reference/Operators/Logical_OR
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **OU logique (`||`)** (disjonction logique) retourne vrai si et seulement si au moins un de ses opérandes est vrai. Il est généralement utilisé avec des valeurs booléennes (logiques). Lorsqu'il est utilisé avec des valeurs booléennes, il retourne une valeur booléenne. Cependant, l'opérateur `||` retourne en réalité la valeur de l'un des opérandes définie, donc si cet opérateur est utilisé avec des valeurs qui ne sont pas booléennes, il retourne une valeur qui n'est pas booléenne.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur OU logique (||)", "shorter")}}

```js interactive-example
const a = 3;
const b = -2;

console.log(a > 0 || b > 0);
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x || y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 3 (OU logique) ou plus. Mettez entre parenthèses une expression de coalescence nulle (`??`) utilisée ici.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 4 (ET logique) ou plus. Évaluée uniquement si `x` est {{Glossary("falsy", "équivalent à faux")}}.

### Valeur de retour

La valeur de `x` si `x` est {{Glossary("truthy", "équivalent à vrai")}}, sinon la valeur de `y`.

## Description

Si `x` peut être converti en `true`, retourne `x`&nbsp;; sinon, retourne `y`.

Si une valeur peut être convertie en `true`, la valeur est ce qu'on appelle {{Glossary("truthy", "équivalente à vrai")}}. Si une valeur peut être convertie en `false`, la valeur est ce qu'on appelle {{Glossary("falsy", "équivalente à faux")}}.

Les exemples d'expressions qui peuvent être converties en faux sont&nbsp;:

- `null`&nbsp;;
- `NaN`&nbsp;;
- `0`&nbsp;;
- chaîne de caractères vide (`""` ou `''` ou ` `` `)&nbsp;;
- `undefined`.

Même si l'opérateur `||` peut être utilisé avec des opérandes qui ne sont pas des valeurs booléennes, il peut toujours être considéré comme un opérateur booléen puisque sa valeur de retour peut toujours être convertie en [primitif booléen](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_booléen).
Pour convertir explicitement sa valeur de retour (ou toute expression en général) en la valeur booléenne correspondante, utilisez un double {{JSxRef("Operators/Logical_NOT", "opérateur NON", "", 1)}} ou le constructeur {{JSxRef("Boolean/Boolean", "Boolean()")}}.

### Évaluation à court-circuit

L'expression OU logique est évaluée de gauche à droite, elle est testée pour une éventuelle évaluation «&nbsp;à court-circuit&nbsp;» en utilisant la règle suivante&nbsp;:

`(une expression équivalente à vrai) || expr` est évaluée à court-circuit sur l'expression équivalente à vrai.

L'évaluation à court-circuit signifie que la partie `expr` ci-dessus **n'est pas évaluée**, donc tout effet secondaire de son évaluation ne se produit pas (par exemple, si `expr` est un appel de fonction, l'appel n'a jamais lieu). Cela se produit parce que la valeur de l'opérateur est déjà déterminée après l'évaluation du premier opérande. Voir l'exemple&nbsp;:

```js
function A() {
  console.log("appel de A");
  return false;
}
function B() {
  console.log("appel de B");
  return true;
}

console.log(B() || A());
// Affiche "appel de B" en raison de l'appel de fonction,
// puis affiche true (qui est la valeur résultante de l'opérateur)
```

### Précédence des opérateurs

Les expressions suivantes peuvent sembler équivalentes, mais elles ne le sont pas, car l'opérateur `&&` se regroupe plus fortement que l'opérateur `||` (voir [précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence)).

```js-nolint
true || false && false; // retourne true ; équivalent à true || (false && false)
(true || false) && false; // retourne false, car le regroupement a la plus haute priorité
```

## Exemples

### Utiliser le OU logique

Le code suivant montre des exemples de l'opérateur `||` (OU logique).

```js
true || true; // t || t retourne true
false || true; // f || t retourne true
true || false; // t || f retourne true
false || 3 === 4; // f || f retourne false
"Chat" || "Chien"; // t || t retourne "Chat"
false || "Chat"; // f || t retourne "Chat"
"Chat" || false; // t || f retourne "Chat"
"" || false; // f || f retourne false
false || ""; // f || f retourne ""
false || varObject; // f || object retourne varObject
```

> [!NOTE]
> Si vous utilisez cet opérateur pour fournir une valeur par défaut à une variable, sachez que toute valeur _équivalente à faux_ n'est pas utilisée. Si vous avez seulement besoin de filtrer {{JSxRef("null")}} ou {{JSxRef("undefined")}}, envisagez d'utiliser [l'opérateur de coalescence des nuls](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing).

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

L'opération composite suivante, utilisant des **booléens**&nbsp;:

```js-nolint
bCondition1 && (bCondition2 || bCondition3)
```

est toujours équivalente à&nbsp;:

```js-nolint
!(!bCondition1 || !bCondition2 && !bCondition3)
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- L'objet natif {{JSxRef("Boolean")}}
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
