---
title: Opérateur de coalescence des nuls (??)
slug: Web/JavaScript/Reference/Operators/Nullish_coalescing
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **coalescence des nuls** (`??`) est un opérateur logique qui retourne son opérande de droite lorsque son opérande de gauche vaut {{JSxRef("null")}} ou {{JSxRef("undefined")}}, sinon il retourne son opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de coalescence des nuls (??)")}}

```js interactive-example
const toto = null ?? "chaîne de caractères par défaut";
console.log(toto);
// Résultat attendu : "chaîne de caractères par défaut"

const truc = 0 ?? 42;
console.log(truc);
// Résultat attendu : 0
```

## Syntaxe

```js-nolint
x ?? y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 5 (OU binaire) ou plus, ou une autre expression de coalescence des nuls.
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 5 (OU binaire) ou plus. Évaluée uniquement si `x` vaut `null` ou `undefined`.

### Valeur de retour

La valeur de `y` si `x` vaut `null` ou `undefined`, sinon la valeur de `x`.

## Description

L'opérateur de coalescence des nuls peut être considéré comme un cas particulier de [l'opérateur de OU logique (`||`)](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR). Ce dernier retourne l'opérande de droite si l'opérande de gauche est _n'importe quelle_ valeur {{Glossary("falsy", "équivalente à faux")}}, pas seulement `null` ou `undefined`. En d'autres termes, si vous utilisez `||` pour fournir une valeur par défaut à une autre variable `foo`, vous pouvez rencontrer des comportements inattendus si vous considérez certaines valeurs falsy comme utilisables (par exemple, `''` ou `0`). Voir [ci-dessous](#affecter_une_valeur_par_défaut_à_une_variable) pour plus d'exemples.

L'opérateur de coalescence des nuls a la cinquième plus basse [précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence), directement inférieure à `||` et directement supérieure à [l'opérateur conditionnel (ternaire)](/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator).

Il n'est pas possible de combiner directement les opérateurs ET (`&&`) ou OU (`||`) avec `??`. Une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Cant_use_nullish_coalescing_unparenthesized) est levée dans de tels cas.

```js-nolint example-bad
null || undefined ?? "toto"; // lève une SyntaxError
true && undefined ?? "toto"; // lève une SyntaxError
```

Au lieu de cela, utilisez des parenthèses pour indiquer explicitement la priorité&nbsp;:

```js example-good
(null || undefined) ?? "toto"; // retourne "toto"
```

## Exemples

### Utiliser l'opérateur de coalescence des nuls

Dans cet exemple, nous fournissons des valeurs par défaut mais conservons des valeurs autres que `null` ou `undefined`.

```js
const valeurNulle = null;
const texteVide = ""; // falsy
const unNombre = 42;

const valA = valeurNulle ?? "valeur par défaut pour A";
const valB = texteVide ?? "valeur par défaut pour B";
const valC = unNombre ?? 0;

console.log(valA); // "valeur par défaut pour A"
console.log(valB); // "" (car la chaîne de caractères vide n'est ni `null` ni `undefined`)
console.log(valC); // 42
```

### Affecter une valeur par défaut à une variable

Auparavant, lorsque l'on voulait attribuer une valeur par défaut à une variable, une solution fréquente consistait à utiliser l'opérateur logique OU ([`||`](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR))&nbsp;:

```js
let toto;

// toto ne se voit jamais attribuer de valeur, il vaut donc undefined
const unTexteBateau = toto || "Coucou !";
```

Cependant, parce que `||` est un opérateur logique booléen, l'opérande de gauche a été converti en un booléen pour l'évaluation et aucune valeur _équivalente à faux_ (y compris `0`, `''`, `NaN`, `false`, etc.) n'est retournée. Ce comportement peut entraîner des conséquences inattendues si vous considérez `0`, `''` ou `NaN` comme des valeurs valides.

```js
const compteur = 0;
const texte = "";

const quantite = compteur || 42;
const message = texte || "Coucou !";
console.log(quantite); // 42 et non 0
console.log(message); // "Coucou !" et non ""
```

L'opérateur de coalescence des nuls évite ce piège en ne retournant le deuxième opérande que lorsque le premier vaut `null` ou `undefined` (mais pas d'autres valeurs _équivalentes à faux_)&nbsp;:

```js
const monTexte = ""; // Une chaîne de caractères vide (qui est aussi une valeur équivalente à faux)

const texteNonEquivalentFaux = monTexte || "Bonjour, le monde";
console.log(texteNonEquivalentFaux); // Bonjour, le monde

const preservantEquivalentFaux = monTexte ?? "Bonjour voisin";
console.log(preservantEquivalentFaux); // '' (car monTexte n'est ni undefined ni null)
```

### Court-circuiter

Comme les opérateurs logiques «&nbsp;OU&nbsp;» et «&nbsp;ET&nbsp;», l'expression de droite n'est pas évaluée si celle de gauche ne vaut ni `null` ni `undefined`.

```js
function a() {
  console.log("A est appelée");
  return undefined;
}
function b() {
  console.log("B est appelée");
  return false;
}
function c() {
  console.log("C est appelée");
  return "toto";
}

console.log(a() ?? c());
// Journalise "a est appelée" puis "c est appelée" et enfin "toto"
// comme a() retourne undefined, les deux expressions sont évaluées

console.log(b() ?? c());
// Journalise "b est appelée" puis "false"
// comme b() retourne false (et non null ou undefined), l'expression de
// droite n'est pas évaluée
```

### Relation avec l'opérateur de chaînage optionnel (`?.`)

L'opérateur de coalescence des nuls traite `undefined` et `null` comme des valeurs spécifiques. Il en va de même pour [l'opérateur de chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining), qui est utile pour accéder à une propriété d'un objet qui peut être `null` ou `undefined`. En les combinant, vous pouvez accéder en toute sécurité à une propriété d'un objet qui peut être nulle et fournir une valeur par défaut si c'est le cas.

```js
const toto = { unePropToto: "salut" };

console.log(toto.unePropToto?.toUpperCase() ?? "indisponible"); // "SALUT"
console.log(toto.unePropTruc?.toUpperCase() ?? "indisponible"); // "indisponible"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Affectation après coalescence des nuls (`??=`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment)
- [Le chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [OU logique (`||`)](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR)
- [Paramètres par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters)
