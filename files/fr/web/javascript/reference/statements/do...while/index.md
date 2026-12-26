---
title: do...while
slug: Web/JavaScript/Reference/Statements/do...while
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'instruction **`do...while`** crée une boucle qui exécute une instruction définie tant que la condition de test est évaluée à `true`. La condition est évaluée après l'exécution de l'instruction, ce qui fait que l'instruction définie est exécutée au moins une fois.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction do...while")}}

```js interactive-example
let result = "";
let i = 0;

do {
  i += 1;
  result += i;
} while (i < 5);

console.log(result);
// Résultat attendu : "12345"
```

## Syntaxe

```js-nolint
do
  statement
while (condition);
```

- `statement`
  - : Une instruction exécutée au moins une fois et ré-exécutée tant que la condition est évaluée à `true`. Vous pouvez utiliser un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) pour exécuter plusieurs instructions.
- `condition`
  - : Une expression évaluée _après_ chaque passage dans la boucle. Si cette condition [évalue à vrai](/fr/docs/Glossary/Truthy), `statement` est ré-exécutée. Lorsque la condition [évalue à faux](/fr/docs/Glossary/Falsy), l'exécution continue avec l'instruction suivant la boucle `do...while`.

## Description

Comme pour les autres instructions de boucle, vous pouvez utiliser des [instructions de contrôle de flux](/fr/docs/Web/JavaScript/Reference/Statements#contrôle_de_flux) à l'intérieur de `statement`&nbsp;:

- {{JSxRef("Statements/break", "break")}} arrête l'exécution de `statement` et passe à la première instruction après la boucle.
- {{JSxRef("Statements/continue", "continue")}} arrête l'exécution de `statement` et réévalue `condition`.

La syntaxe de l'instruction `do...while` nécessite un point-virgule à la fin, mais le processus de [insertion automatique de points-virgules](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules) peut en insérer un pour vous si l'absence de point-virgule entraîne une syntaxe invalide.

## Exemples

### Utiliser `do...while`

Dans l'exemple suivant, la boucle `do...while` est parcourue au moins une fois et répétée jusqu'à ce que `i` ne soit plus strictement inférieur à 5.

```js
let resultat = "";
let i = 0;
do {
  i += 1;
  resultat += `${i} `;
} while (i > 0 && i < 5);
// Malgré i === 0, ça boucle quand même, car la boucle commence sans le test

console.log(resultat);
```

### Utiliser `false` comme condition de `do...while`

Comme l'instruction est toujours exécutée une fois, `do...while (false)` est équivalent à exécuter l'instruction elle-même. C'est un idiome courant dans les langages de type C, qui permet d'utiliser `break` pour sortir prématurément d'une logique conditionnelle.

```js
do {
  if (!user.loggedIn) {
    console.log("Vous n'êtes pas connecté");
    break;
  }
  const amis = user.getFriends();
  if (!amis.length) {
    console.log("Aucun ami trouvé");
    break;
  }
  for (const ami of amis) {
    gererAmis(ami);
  }
} while (false);
// Le reste du code
```

En JavaScript, il existe quelques alternatives, comme l'utilisation d'un [bloc d'instructions étiqueté](/fr/docs/Web/JavaScript/Reference/Statements/label) avec `break`&nbsp;:

```js
gererAmis: {
  if (!user.loggedIn) {
    console.log("Vous n'êtes pas connecté");
    break gererAmis;
  }
  const amis = user.getFriends();
  if (!amis.length) {
    console.log("Aucun ami trouvé");
    break gererAmis;
  }
  for (const ami of amis) {
    gererAmis(ami);
  }
}
```

Ou en utilisant une fonction&nbsp;:

```js
function gererAmis() {
  if (!user.loggedIn) {
    console.log("Vous n'êtes pas connecté");
    return;
  }
  const amis = user.getFriends();
  if (!amis.length) {
    console.log("Aucun ami trouvé");
    return;
  }
  for (const ami of amis) {
    gererAmis(ami);
  }
}
```

### Utiliser une affectation comme condition

Dans certains cas, il peut être judicieux d'utiliser une affectation comme condition, comme ceci&nbsp;:

```js
do {
  // …
} while ((match = regexp.exec(str)));
```

Mais lorsque vous le faites, il y a des compromis en termes de lisibilité. La documentation sur {{JSxRef("while")}} contient une section [Utiliser une affectation comme condition](/fr/docs/Web/JavaScript/Reference/Statements/while#utiliser_une_affectation_comme_condition) avec nos recommandations.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("while")}}
- L'instruction {{JSxRef("for")}}
- L'instruction {{JSxRef("break")}}
- L'instruction {{JSxRef("continue")}}
