---
title: L'expression function*
slug: Web/JavaScript/Reference/Operators/function*
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

Le mot-clé **`function*`** peut être utilisé pour définir une fonction génératrice à l'intérieur d'une expression.

Vous pouvez également définir des fonctions génératrices grâce à la [déclaration `function*`](/fr/docs/Web/JavaScript/Reference/Statements/function*).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression function*", "taller")}}

```js interactive-example
const toto = function* () {
  yield "a";
  yield "b";
  yield "c";
};

let str = "";
for (const val of toto()) {
  str += val;
}

console.log(str);
// Résultat attendu : "abc"
```

## Syntaxe

```js-nolint
function* (param0) {
  statements
}
function* (param0, param1) {
  statements
}
function* (param0, param1, /* …, */ paramN) {
  statements
}

function* name(param0) {
  statements
}
function* name(param0, param1) {
  statements
}
function* name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Une [instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) ne peut pas commencer par le mot-clé `function` afin d'éviter toute ambiguïté avec une [déclaration `function*`](/fr/docs/Web/JavaScript/Reference/Statements/function*). Le mot-clé `function` ne commence une expression que lorsqu'il apparaît dans un contexte qui ne peut pas accepter d'instructions.

### Paramètres

- `name` {{Optional_Inline}}
  - : Le nom de la fonction. Peut être omis, auquel cas la fonction est _anonyme_. Le nom n'est accessible que dans le corps de la fonction.
- `paramN` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Pour la syntaxe des paramètres, consultez la [référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions constituant le corps de la fonction.

### Valeur de retour

Un objet {{JSxRef("GeneratorFunction")}}.

## Description

Une expression `function*` est très semblable à une instruction {{JSxRef("Statements/function*", "function*")}}, elle possède également une syntaxe similaire. La différence principale entre une expression `function*` et une instruction `function*` est le nom de la fonction. En effet, dans les expressions, le nom peut être omis pour créer une fonction génératrice _anonyme_. Une expression `function*` peut être utilisée comme une {{Glossary("IIFE")}} (<i lang="en">Immediately Invoked Function Expression</i>) qui s'exécute dès qu'elle est définie, ce qui permet de créer un [objet itérable itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_») ad hoc. Voir également le chapitre sur les [fonctions](/fr/docs/Web/JavaScript/Reference/Functions) pour plus d'informations.

## Exemples

### Utiliser une expression `function*`

L'exemple suivant définit une fonction génératrice non nommée et l'affecte à `x`. La fonction génère le carré de son argument&nbsp;:

```js
const x = function* (y) {
  yield y * y;
};
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- La déclaration {{JSxRef("Statements/function*", "function*")}}
- L'objet natif {{JSxRef("GeneratorFunction")}}
- [Le protocole itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- L'opérateur {{JSxRef("Operators/yield", "yield")}}
- L'opérateur {{JSxRef("Operators/yield*", "yield*")}}
