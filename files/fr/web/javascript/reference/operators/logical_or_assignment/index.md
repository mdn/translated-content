---
title: Affectation après OU logique (||=)
slug: Web/JavaScript/Reference/Operators/Logical_OR_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après OU logique (`||=`)** n'évalue l'opérande droit et ne l'affecte à l'opérande gauche que si ce dernier est {{Glossary("falsy", "équivalent à faux")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après OU logique (||=)")}}

```js interactive-example
const a = { duration: 50, title: "" };

a.duration ||= 10;
console.log(a.duration);
// Résultat attendu : 50

a.title ||= "le titre est vide.";
console.log(a.title);
// Résultat attendu : "le titre est vide."
```

## Syntaxe

```js-nolint
x ||= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou plus. Évaluée et affectée à `x` uniquement si la valeur originale de `x` est {{Glossary("falsy", "équivalent à faux")}}.

### Valeur de retour

La valeur de `y` si la valeur originale de `x` est équivalente à faux, sinon la valeur originale de `x`.

## Description

L'affectation après OU logique [_court-circuite_](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#court-circuiter), ce qui signifie que `x ||= y` est équivalent à `x || (x = y)`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

Aucune affectation n'est effectuée si l'opérande gauche n'est pas équivalente à faux, en raison du court-circuit de l'opérateur [OU logique](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR). Par exemple, ce qui suit ne génère pas d'erreur, même si `x` est `const`&nbsp;:

```js
const x = 1;
x ||= 2;
```

De même, ce qui suit ne déclenche pas le mutateur&nbsp;:

```js
const x = {
  get value() {
    return 1;
  },
  set value(v) {
    console.log("Mutateur appelé");
  },
};

x.value ||= 2;
```

En fait, si `x` n'est pas équivalente à faux, `y` n'est pas évaluée du tout.

```js
const x = 1;
x ||= console.log("y est évaluée");
// Ne journalise rien
```

## Exemples

### Affecter une valeur par défaut

Si l'élément «&nbsp;paroles&nbsp;» est vide, afficher une valeur par défaut&nbsp;:

```js
document.getElementById("paroles").textContent ||= "Aucune parole.";
```

Ici, la notion de court-circuit est particulièrement utile, car l'élément n'est pas mis à jour inutilement et ne provoque pas d'effets secondaires indésirables tels qu'un travail de rendu ou d'analyse supplémentaire, ou une perte de sélection, etc.

Note&nbsp;: Faites attention à la valeur retournée par l'API que vous vérifiez. Si une chaîne de caractères vide est retournée (une valeur {{Glossary("falsy", "équivalente à faux")}}), `||=` doit être utilisé, afin que «&nbsp;Aucune parole.&nbsp;» soit affiché au lieu d'un espace vide. Cependant, si l'API retourne {{JSxRef("null")}} ou {{JSxRef("undefined")}} en cas de contenu vide, [`??=`](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment) doit être utilisé à la place.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [OU logique (`||`)](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR)
- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [Affectation après OU binaire (`|=`)](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_OR_assignment)
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
