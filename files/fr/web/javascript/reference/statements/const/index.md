---
title: const
slug: Web/JavaScript/Reference/Statements/const
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`const`** crée des variables locales à portée de bloc. La valeur d'une constante ne peut pas être modifiée par réaffectation à l'aide de [l'opérateur d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment), mais si une constante est un [objet](/fr/docs/Web/JavaScript/Guide/Data_structures#les_objets), ses propriétés peuvent être ajoutées, mises à jour ou supprimées.

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration const")}}

```js interactive-example
const number = 42;

try {
  number = 99;
} catch (err) {
  console.log(err);
  // Résultat attendu : TypeError: invalid assignment to const 'number'
  // (Note : le résultat exact peut dépendre du navigateur)
}

console.log(number);
// Résultat attendu : 42
```

## Syntaxe

```js-nolint
const name1 = value1;
const name1 = value1, name2 = value2;
const name1 = value1, name2 = value2, /* …, */ nameN = valueN;
```

- `nameN`
  - : Le nom de la variable à déclarer. Chacun doit être un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) JavaScript valide ou un [modèle de liaison par décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring).
- `valueN`
  - : La valeur initiale de la variable. Il peut s'agir de n'importe quelle expression légale.

## Description

La déclaration `const` est très similaire à {{JSxRef("let")}}&nbsp;:

- Les déclarations `const` sont limitées aux blocs ainsi qu'aux fonctions.
- Les déclarations `const` ne peuvent être accédées qu'après l'endroit où elles ont été déclarées (voir [zone morte temporaire](/fr/docs/Web/JavaScript/Reference/Statements/let#zone_morte_temporaire_tdz)). Pour cette raison, les déclarations `const` sont généralement considérées comme [n'étant pas remontées](/fr/docs/Glossary/Hoisting).
- Les déclarations `const` ne créent pas de propriétés sur {{JSxRef("globalThis")}} lorsqu'elles sont déclarées au niveau supérieur d'un script.
- Les déclarations `const` ne peuvent pas être [redéclarées](/fr/docs/Web/JavaScript/Reference/Statements/let#redéclarations) par une autre déclaration dans la même portée.
- `const` commence [_déclarations_, pas _instructions_](/fr/docs/Web/JavaScript/Reference/Statements#quest-ce_que_les_instructions_déclarations_et_expressions). Cela signifie que vous ne pouvez pas utiliser une déclaration `const` seule comme corps d'une instruction `if` sans bloc (ce qui est logique, car il n'y a aucun moyen d'accéder à la variable).

  ```js-nolint example-bad
  if (true) const a = 1; // SyntaxError: Lexical declaration cannot appear in a single-statement context
  ```

Une initialisation pour une constante est requise. Vous devez définir sa valeur dans la même déclaration. (C'est logique, étant donné qu'elle ne peut pas être modifiée par la suite.)

```js-nolint example-bad
const TOTO; // SyntaxError: Missing initializer in const declaration
```

La déclaration `const` crée une référence immuable à une valeur. Cela ne signifie _pas_ que la valeur qu'elle contient est immuable — seulement que l'identifiant de la variable ne peut pas être réassigné. Par exemple, dans le cas où le contenu est un objet, cela signifie que le contenu de l'objet (par exemple, ses propriétés) peut être modifié. Vous devez comprendre les déclarations `const` comme «&nbsp;créer une variable dont _l'identité_ reste constante&nbsp;», et non «&nbsp;dont la _valeur_ reste constante&nbsp;» — ou, «&nbsp;créer des {{Glossary("binding", "liaisons")}} immuables&nbsp;», et non «&nbsp;des valeurs immuables&nbsp;».

De nombreux guides de style (y compris celui du [MDN](/fr/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript#déclaration_de_variables)) recommandent d'utiliser `const` plutôt que {{JSxRef("let")}} chaque fois qu'une variable n'est pas réassignée dans sa portée. Cela rend clair que le type d'une variable (ou sa valeur, dans le cas d'un primitif) ne peut jamais changer. D'autres peuvent préférer `let` pour les non-primitifs qui sont modifiés.

La liste qui suit le mot-clé `const` est appelée une _liste de {{Glossary("binding", "liaisons")}}_ et est séparée par des virgules, où les virgules ne sont _pas_ des [opérateurs virgule](/fr/docs/Web/JavaScript/Reference/Operators/Comma_operator) et les signes `=` ne sont _pas_ des [opérateurs d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment). Les initialisations des variables ultérieures peuvent faire référence aux variables précédentes dans la liste.

## Exemples

### Utilisation simple de `const`

Les constantes peuvent être déclarées en majuscules ou en minuscules, mais une convention courante consiste à utiliser des lettres majuscules, en particulier pour les types primitifs, car ils sont véritablement immuables.

```js
// définit MON_FAV comme une constante et lui donne la valeur 7
const MON_FAV = 7;

console.log(`mon nombre préféré est : ${MON_FAV}`);
```

```js-nolint example-bad
// Ré-affecter une variable constante provoque une erreur
MON_FAV = 20; // TypeError: Assignment to constant variable

// Redéclarer une constante provoque une erreur
const MON_FAV = 20; // SyntaxError: Identifier 'MON_FAV' has already been declared
var MON_FAV = 20; // SyntaxError: Identifier 'MON_FAV' has already been declared
let MON_FAV = 20; // SyntaxError: Identifier 'MON_FAV' has already been declared
```

### Portée des blocs

Il est important de noter la nature de la portée des blocs.

```js-nolint
const MON_FAV = 7;

if (MON_FAV === 7) {
  // C'est correct, car c'est dans une nouvelle portée de bloc
  const MON_FAV = 20;
  console.log(MON_FAV); // 20

  // Les déclarations var ne sont pas limitées à la portée des blocs, donc cela provoque une erreur
  var MON_FAV = 20; // SyntaxError: Identifier 'MON_FAV' has already been declared
}

console.log(MON_FAV); // 7
```

### `const` dans les objets et les tableaux

`const` fonctionne également sur les objets et les tableaux. Tenter de réaffecter l'objet provoque une erreur «&nbsp;<i lang="en">Assignment to constant variable</i>&nbsp;».

```js example-bad
const MON_OBJET = { cle: "valeur" };
MON_OBJET = { AUTRE_CLE: "valeur" };
```

Cependant, les clés des objets ne sont pas protégées, donc l'instruction suivante s'exécute sans problème.

```js
MON_OBJET.cle = "autreValeur";
```

Vous devez utiliser {{JSxRef("Object.freeze()")}} pour rendre un objet immuable.

La même chose s'applique aux tableaux. Tenter d'affecter un nouveau tableau à la variable provoque une erreur «&nbsp;<i lang="en">Assignment to constant variable</i>&nbsp;».

```js example-bad
const MON_TABLEAU = [];
MON_TABLEAU = ["B"];
```

Ceci dit, il est possible d'ajouter des éléments au tableau et donc de le muter.

```js
MON_TABLEAU.push("A"); // ["A"]
```

### Déclarer avec décomposition

Le côté gauche de chaque `=` peut également être un modèle de liaison. Cela permet de créer plusieurs variables à la fois.

```js
const resultat = /(a+)(b+)(c+)/.exec("aaabcc");
const [, a, b, c] = resultat;
console.log(a, b, c); // "aaa" "b" "cc"
```

Pour plus d'informations, voir [Décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("var")}}
- La déclaration {{JSxRef("let")}}
- [Les constantes dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Grammar_and_types#constantes)
