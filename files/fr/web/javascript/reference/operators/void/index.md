---
title: L'opérateur void
slug: Web/JavaScript/Reference/Operators/void
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`void`** évalue une `expression` donnée puis retourne {{JSxRef("undefined")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur void", "taller")}}

```js interactive-example
const output = void 1;
console.log(output);
// Résultat attendu : undefined

void console.log("expression évaluée");
// Résultat attendu : "expression évaluée"

void (function iife() {
  console.log("iife est exécutée");
})();
// Résultat attendu : "iife est exécutée"

void function test() {
  console.log("fonction test exécutée");
};
try {
  test();
} catch (e) {
  console.log("la fonction test n'est pas définie");
  // Résultat attendu : "la fonction test n'est pas définie"
}
```

## Syntaxe

```js-nolint
void expression
```

### Paramètres

- `expression`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 14 (opérateurs préfixés) ou plus.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Description

Cet opérateur permet d'évaluer des expressions qui produisent une valeur dans des endroits où une expression qui évalue à {{JSxRef("undefined")}} est souhaitée.

L'opérateur `void` est souvent utilisé simplement pour obtenir la valeur primitive `undefined`, généralement en utilisant `void(0)` (ce qui est équivalent à `void 0`). Dans ces cas, la variable globale {{JSxRef("undefined")}} peut être utilisée.

Il convient de noter que [la précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) de l'opérateur `void` doit être prise en compte et que les parenthèses peuvent aider à clarifier la résolution de l'expression suivant l'opérateur `void`&nbsp;:

```js
void 2 === "2"; // (void 2) === '2', retourne false
void (2 === "2"); // void (2 === '2'), retourne undefined
```

## Exemples

## Expressions de fonction immédiatement invoquées

Lors de l'utilisation d'une [expression de fonction immédiatement invoquée](/fr/docs/Glossary/IIFE), le mot-clé `function` ne peut pas se trouver au début immédiat de la [déclaration](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement), car c'est interprété comme une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function) et lève une erreur de syntaxe lorsque les parenthèses représentant l'invocation sont atteintes. Si la fonction n'a pas de nom, l'analyse en tant que déclaration lève immédiatement une erreur de syntaxe.

```js-nolint example-bad
function iife() {
  console.log("Exécutée !");
}(); // SyntaxError: Unexpected token ')'

function () {
  console.log("Exécutée !");
}(); // SyntaxError: Function statements require a function name
```

Pour que la fonction soit analysée comme une [expression](/fr/docs/Web/JavaScript/Reference/Operators/function), le mot-clé `function` doit apparaître à un endroit qui n'accepte que des expressions, et non des instructions. Cela peut être réalisé en préfixant le mot-clé avec un [opérateur unaire](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_unaires), qui n'accepte que des expressions comme opérandes. L'invocation de fonction a une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) plus élevée que les opérateurs unaires, elle est donc exécutée en premier. Sa valeur de retour (qui est presque toujours `undefined`) est passée à l'opérateur unaire puis immédiatement ignorée.

Parmi tous les opérateurs unaires, `void` offre la meilleure sémantique, car il indique clairement que la valeur de retour de l'invocation de fonction doit être ignorée.

```js-nolint
void function () {
  console.log("Exécutée !");
}();

// Journalise "Exécutée !"
```

Ceci est un peu plus long que d'encapsuler l'expression de fonction entre parenthèses, ce qui a le même effet de forcer le mot-clé `function` à être analysé comme le début d'une expression plutôt que comme une instruction.

```js
(function () {
  console.log("Exécutée !");
})();
```

Notez que cette astuce ne s'applique qu'aux IIFE définies avec le mot-clé `function`. Tenter d'utiliser l'opérateur `void` pour éviter les parenthèses pour une fonction fléchée entraîne une erreur de syntaxe. Les expressions de fonction fléchée nécessitent toujours des parenthèses autour d'elles lorsqu'elles sont appelées.

```js example-bad
void () => { console.log("iife!"); }(); // SyntaxError: Malformed arrow function parameter list
```

### URI JavaScript

Lorsqu'un navigateur suit une [URI `javascript:`](/fr/docs/Web/URI/Reference/Schemes/javascript), il évalue le code dans l'URI puis remplace le contenu de la page par la valeur retournée si la valeur retournée est une chaîne de caractères. L'opérateur `void` peut être utilisé pour retourner {{JSxRef("undefined")}}. Par exemple&nbsp;:

```html
<a href="javascript:void(0);">Cliquez ici pour ne rien faire</a>

<a href="javascript:void(document.body.style.backgroundColor='green');">
  Cliquez ici pour un fond vert
</a>
```

> [!NOTE]
> Le pseudo-protocole `javascript:` est déconseillé au profit d'autres alternatives, telles que les gestionnaires d'évènements qui ne sont pas intrusifs.

### Fonctions fléchées sans fuite

Les fonctions fléchées introduisent une syntaxe abrégée sans accolades qui retourne une expression.
Cela peut provoquer des effets secondaires inattendus si l'expression est un appel de fonction dont la valeur retournée passe de `undefined` à une autre valeur.

Par exemple, si `faireQuelqueChose()` retourne `false` dans le code ci-dessous, la case à cocher n'est plus marquée comme cochée ou décochée lorsque la case à cocher est cliqué (retourner `false` depuis le gestionnaire désactive l'action par défaut).

```js example-bad
checkbox.onclick = () => faireQuelqueChose();
```

Ceci est peu susceptible d'être le comportement souhaité&nbsp;!
Pour être sûr, lorsque la valeur de retour d'une fonction n'est pas destinée à être utilisée, elle peut être passée à l'opérateur `void` pour s'assurer que (par exemple) la modification des API ne change pas le comportement des fonctions fléchées.

```js example-good
checkbox.onclick = () => void faireQuelqueChose();
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La propriété {{JSxRef("undefined")}}
