---
title: continue
slug: Web/JavaScript/Reference/Statements/continue
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'instruction **`continue`** arrête l'exécution des instructions pour l'itération en cours de la boucle actuelle ou étiquetée, et reprend l'exécution de la boucle à l'itération suivante.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction continue")}}

```js interactive-example
let text = "";

for (let i = 0; i < 10; i++) {
  if (i === 3) {
    continue;
  }
  text += i;
}

console.log(text);
// Résultat attendu : "012456789"
```

## Syntaxe

```js-nolint
continue;
continue label;
```

- `label` {{Optional_Inline}}
  - : Identifiant associé à l'étiquette de l'instruction pour laquelle on souhaite finir l'itération en cours.

## Description

Contrairement à l'instruction {{JSxRef("break")}}, `continue` ne termine pas complètement l'exécution de la boucle, mais&nbsp;:

- Dans une boucle {{JSxRef("while")}} ou {{JSxRef("Statements/do...while", "do...while")}}, elle repart à la phase de la condition.
- Dans une boucle {{JSxRef("for")}}, elle repart à l'expression de mise à jour.
- Dans une boucle {{JSxRef("Statements/for...in", "for...in")}}, {{JSxRef("Statements/for...of", "for...of")}}, ou {{JSxRef("Statements/for-await...of", "for await...of")}}, elle repart à l'itération suivante.

L'instruction `continue` peut inclure une étiquette optionnelle qui permet au programme de passer à l'itération suivante d'une boucle étiquetée au lieu de la boucle la plus interne. Dans ce cas, l'instruction `continue` doit être imbriquée dans cette instruction étiquetée.

Une instruction `continue`, avec ou sans étiquette suivante, ne peut pas être utilisée au niveau supérieur d'un script, d'un module, du corps d'une fonction ou d'un [bloc d'initialisation statique](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks), même lorsque la fonction ou la classe est contenue dans une boucle.

## Exemples

### Utiliser `continue` avec `while`

L'exemple suivant montre une boucle {{JSxRef("while")}} qui contient une instruction `continue` qui s'exécute lorsque la valeur de `i` est 3. Ainsi, `n` prend les valeurs 1, 3, 7 et 12.

```js
let i = 0;
let n = 0;

while (i < 5) {
  i++;

  if (i === 3) {
    continue;
  }

  n += i;
}
```

### Utiliser `continue` avec une étiquette

Dans l'exemple suivant, une instruction étiquetée `verifierIetJ` contient une instruction étiquetée `checkJ`. Si l'instruction `continue` est rencontrée, le programme reprend au début de l'instruction `checkJ`. Chaque fois que `continue` est rencontré, `checkJ` réitère jusqu'à ce que sa condition retourne `false`. Lorsque `false` est retourné, le reste de l'instruction `verifierIetJ` est exécuté.

Si `continue` a eu une étiquette de `verifierIetJ`, le programme continue au début de l'instruction `verifierIetJ`.

```js
let i = 0;
let j = 8;

verifierIetJ: while (i < 4) {
  console.log(`i : ${i}`);
  i += 1;

  verifierJ: while (j > 4) {
    console.log(`j : ${j}`);
    j -= 1;

    if (j % 2 === 0) continue;
    console.log(`${j} est impair.`);
  }
  console.log(`i = ${i}`);
  console.log(`j = ${j}`);
}
```

Résultat&nbsp;:

```plain
i : 0

// début vérifierJ
j : 8
7 est impair.
j : 7
j : 6
5 est impair.
j : 5
// fin vérifierJ

i = 1
j = 4

i : 1
i = 2
j = 4

i : 2
i = 3
j = 4

i : 3
i = 4
j = 4
```

### Instructions `continue` qui ne sont pas syntaxiquement valides

L'instruction `continue` ne peut pas être utilisée dans des boucles à travers les frontières des fonctions.

```js-nolint example-bad
for (let i = 0; i < 10; i++) {
  (() => {
    continue; // SyntaxError: Illegal continue statement: no surrounding iteration statement
  })();
}
```

Lors de la référence à une étiquette, l'instruction étiquetée doit contenir l'instruction `continue`.

```js-nolint example-bad
etiquette: for (let i = 0; i < 10; i++) {
  console.log(i);
}

for (let i = 0; i < 10; i++) {
  continue etiquette; // SyntaxError: Undefined label 'etiquette'
}
```

L'instruction étiquetée doit être une boucle.

```js-nolint example-bad
etiquette: {
  for (let i = 0; i < 10; i++) {
    continue etiquette; // SyntaxError: Illegal continue statement: 'etiquette' does not denote an iteration statement
  }
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("break")}}
- {{JSxRef("Statements/label", "Étiquettes", "", 1)}}
