---
title: Bloc d'instructions
slug: Web/JavaScript/Reference/Statements/block
l10n:
  sourceCommit: b6a36de3428f4b42c7707c8f190a349db13bf531
---

Un **bloc d'instructions** est utilisé afin de grouper de zéro à plusieurs instructions. Le bloc est délimité par une paire d'accolades («&nbsp;{}&nbsp;») et contient une liste de zéro ou plusieurs instructions et déclarations.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Bloc d'instructions", "taller")}}

```js interactive-example
var x = 1;
let y = 1;

if (true) {
  var x = 2;
  let y = 2;
}

console.log(x);
// Résultat attendu : 2

console.log(y);
// Résultat attendu : 1
```

## Syntaxe

```js-nolint
{
  StatementList
}
```

- `StatementList`
  - : Instructions et déclarations regroupées au sein du bloc d'instructions.

## Description

Le bloc d'instructions est souvent appelé _instruction composée_ dans d'autres langages. Il permet d'utiliser plusieurs instructions là où JavaScript n'en attend qu'une seule. Combiner des instructions en blocs est une pratique courante en JavaScript, en particulier lorsqu'elle est utilisée en association avec des instructions de contrôle de flux comme {{JSxRef("Statements/if...else", "if...else")}} et {{JSxRef("for")}}. Le comportement inverse est possible en utilisant une [instruction vide](/fr/docs/Web/JavaScript/Reference/Statements/Empty), où vous ne fournissez aucune instruction, bien qu'une soit requise.

De plus, combinées avec des déclarations à portée de bloc comme {{JSxRef("let")}}, {{JSxRef("const")}}, et {{JSxRef("Statements/class", "class")}}, les blocs d'instructions peuvent empêcher les variables temporaires de polluer l'espace de noms global, tout comme le font les {{Glossary("IIFE")}}.

### Règles de portée des blocs avec `var` ou déclaration de fonction hors mode strict

Les variables déclarées avec `var` ou créées par des [déclarations de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function) hors mode strict **n'ont pas** de portée de bloc. Les variables introduites dans un bloc sont portées à la fonction ou au script contenant, et les effets de leur affectation persistent au-delà du bloc lui-même. Par exemple&nbsp;:

```js
var x = 1;
{
  var x = 2;
}
console.log(x); // 2
```

Cela affiche 2, car l'instruction `var x` à l'intérieur du bloc est dans la même portée que l'instruction `var x` avant le bloc.

En dehors du mode strict, les déclarations de fonction à l'intérieur des blocs se comportent de manière étrange. Ne les utilisez pas.

### Règles de portée des blocs avec `let`, `const`, `class` ou déclaration de fonction en mode strict

En revanche, les identifiants déclarés avec {{JSxRef("let")}}, {{JSxRef("const")}}, et {{JSxRef("Statements/class", "class")}} ont une portée de bloc&nbsp;:

```js
let x = 1;
{
  let x = 2;
}
console.log(x); // 1
```

La variable `x = 2` est limitée à la portée du bloc dans lequel elle a été définie.

Il en va de même pour `const`&nbsp;:

```js
const c = 1;
{
  const c = 2;
}
console.log(c); // 1 ; ne lève pas de SyntaxError
```

Notez que le `const c = 2` à portée de bloc _ne_ lève _pas_ de `SyntaxError: Identifier 'c' has already been declared`, car il peut être déclaré de manière unique à l'intérieur du bloc.

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les déclarations de fonction à l'intérieur des blocs ont une portée limitée à ce bloc et sont remontées en haut du bloc.

```js
"use strict";

{
  toto(); // Journalise "toto"
  function toto() {
    console.log("toto");
  }
}

toto(); // ReferenceError: toto is not defined
```

## Exemples

### Utiliser un bloc d'instructions comme corps d'une boucle `for`

Une boucle {{JSxRef("for")}} n'accepte qu'une seule instruction comme corps.

```js
for (let i = 0; i < 10; i++) console.log(i);
```

Si vous souhaitez utiliser plusieurs instructions dans le corps de la boucle, vous pouvez les regrouper dans un bloc d'instructions&nbsp;:

```js
for (let i = 0; i < 10; i++) {
  console.log(i);
  console.log(i ** 2);
}
```

### Utiliser un bloc d'instructions pour encapsuler des données

Les déclarations `let` et `const` sont limitées à la portée du bloc contenant. Cela permet de masquer des données depuis la portée globale sans les encapsuler dans une fonction.

```js
let secteur;
{
  // Ces variables sont limitées à la portée de ce bloc et ne sont pas
  // accessibles après le bloc
  const angle = Math.PI / 3;
  const rayon = 10;
  secteur = {
    rayon,
    angle,
    aire: (angle / 2) * rayon ** 2,
    perimetre: 2 * rayon + angle * rayon,
  };
}
console.log(secteur);
// {
//   rayon: 10,
//   angle: 1.0471975511965976,
//   aire: 52.35987755982988,
//   perimetre: 30.471975511965976
// }
console.log(typeof rayon); // "undefined"
```

### Déclarations `using` dans un bloc

Vous pouvez déclarer des variables avec {{JSxRef("using")}} ou {{JSxRef("Statements/await_using", "await using")}} dans un bloc, ce qui entraîne la libération de l'objet stocké dans la variable lorsque le contrôle quitte le bloc. Pour plus d'informations, voir [gestion des ressources](/fr/docs/Web/JavaScript/Guide/Resource_management).

```js
{
  using lecteur1 = stream1.getReader();
  using lecteur2 = stream2.getReader();

  // faire quelque chose avec lecteur1 et lecteur2

  // Avant de quitter le bloc, lecteur1 et lecteur2 sont automatiquement libérés
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("while")}}
- L'instruction {{JSxRef("Statements/if...else", "if...else")}}
- La déclaration {{JSxRef("let")}}
