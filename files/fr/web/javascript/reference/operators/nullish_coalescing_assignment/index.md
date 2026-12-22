---
title: Affectation après coalescence des nuls (??=)
slug: Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après coalescence des nuls (`??=`)**, également connu sous le nom d'opérateur **affectation de nul logique**, évalue uniquement l'opérande de droite et l'attribue à gauche si l'opérande de gauche est {{Glossary("Nullish", "nulle")}} (`null` ou `undefined`).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après coalescence des nuls (??=)")}}

```js interactive-example
const a = { duration: 50 };

a.speed ??= 25;
console.log(a.speed);
// Résultat attendu : 25

a.duration ??= 10;
console.log(a.duration);
// Résultat attendu : 50
```

## Syntaxe

```js-nolint
x ??= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors).
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Évaluée et affectée à `x` uniquement si la valeur originale de `x` est `null` ou `undefined`.

### Valeur de retour

La valeur de `y` si la valeur originale de `x` est `null` ou `undefined`, sinon la valeur originale de `x`.

## Description

L'opérateur de coalescence des nuls est un [_court-circuit_](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#court-circuiter), ce qui signifie que `x ??= y` est équivalent à `x ?? (x = y)`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

Aucune affectation n'est effectuée si le côté gauche n'est pas nul, en raison d'un court-circuit de l'opérateur de [coalescence des nuls](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing). Par exemple, ce qui suit ne génère pas d'erreur, bien que `x` soit une constante `const`&nbsp;:

```js
const x = 1;
x ??= 2;
```

Les éléments suivants ne déclenchent pas non plus le mutateur&nbsp;:

```js
const x = {
  get value() {
    return 1;
  },
  set value(v) {
    console.log("Mutateur appelé");
  },
};

x.value ??= 2;
```

En fait, si `x` n'est pas nul, `y` n'est pas du tout évaluée.

```js
const x = 1;
x ??= console.log("y est évaluée");
// Ne journalise rien
```

## Exemples

### Utiliser l'opérateur d'affectation après coalescence des nuls

Vous pouvez utiliser l'opérateur d'affectation de coalescence des nuls pour appliquer des valeurs par défaut aux propriétés d'objet. Par rapport à l'utilisation de la décomposition et des [valeurs par défaut](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring#valeur_par_défaut), `??=` applique également la valeur par défaut si la propriété a pour valeur `null`.

```js
function config(options) {
  options.duration ??= 100;
  options.speed ??= 25;
  return options;
}

config({ duration: 125 }); // { duration: 125, speed: 25 }
config({}); // { duration: 100, speed: 25 }
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- L'entrée de glossaire {{Glossary("Nullish", "Valeur nulle")}}
- L'entrée de glossaire {{Glossary("Truthy", "Équivalent à vrai")}}
- L'entrée de glossaire {{Glossary("Falsy", "Équivalent à faux")}}
