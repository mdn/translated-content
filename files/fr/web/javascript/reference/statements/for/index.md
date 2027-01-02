---
title: for
slug: Web/JavaScript/Reference/Statements/for
l10n:
  sourceCommit: 56f3d7018159127dbe92842413fb45d0aa7e8193
---

L'instruction **`for`** crée une boucle composée de trois expressions optionnelles, encadrées par des parenthèses et séparées par des points-virgules, suivies d'une instruction (généralement un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block)) à exécuter dans la boucle.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction for")}}

```js interactive-example
let str = "";

for (let i = 0; i < 9; i++) {
  str += i;
}

console.log(str);
// Résultat attendu : "012345678"
```

## Syntaxe

```js-nolint
for (initialization; condition; afterthought)
  statement
```

- `initialization` {{Optional_Inline}}
  - : Une expression (y compris les [expressions d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment)) ou une déclaration de variable évaluée une seule fois avant le début de la boucle. Elle est généralement utilisée pour initialiser une variable compteur. Cette expression peut éventuellement déclarer de nouvelles variables avec les mots-clés `var` ou `let`. Les variables déclarées avec `var` ne sont pas locales à la boucle, c'est-à-dire qu'elles se trouvent dans la même portée que la boucle `for`. Les variables déclarées avec `let` sont locales à l'instruction.

    Le résultat de cette expression est ignoré.

- `condition` {{Optional_Inline}}
  - : Une expression à évaluer avant chaque itération de la boucle. Si cette expression [évalue à vrai](/fr/docs/Glossary/Truthy), `statement` est exécutée. Si l'expression [évalue à faux](/fr/docs/Glossary/Falsy), l'exécution sort de la boucle et passe à la première instruction après la construction `for`.

    Ce test conditionnel est optionnel. S'il est omis, la condition est toujours évaluée à vrai.

- `afterthought` {{Optional_Inline}}
  - : Une expression à évaluer à la fin de chaque itération de la boucle. Cela se produit avant la prochaine évaluation de `condition`. Généralement utilisée pour mettre à jour ou incrémenter la variable compteur.
- `statement`
  - : Une instruction qui est exécutée tant que la condition est évaluée à vrai. Vous pouvez utiliser un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) pour exécuter plusieurs instructions. Pour n'exécuter aucune instruction dans la boucle, utilisez une [instruction vide](/fr/docs/Web/JavaScript/Reference/Statements/Empty) (`;`).

## Description

Comme pour les autres instructions de boucle, vous pouvez utiliser des [instructions de contrôle de flux](/fr/docs/Web/JavaScript/Reference/Statements#control_flow) à l'intérieur de `statement`&nbsp;:

- {{JSxRef("break")}} arrête l'exécution de `statement` et passe à la première instruction après la boucle.
- {{JSxRef("continue")}} arrête l'exécution de `statement` et réévalue `afterthought` puis `condition`.

## Exemples

### Utiliser `for`

L'instruction `for` suivante commence par déclarer la variable `i` et l'initialiser à `0`. Elle vérifie que `i` est inférieur à neuf, exécute les deux instructions suivantes, et incrémente `i` de 1 après chaque passage dans la boucle.

```js
for (let i = 0; i < 9; i++) {
  console.log(i);
  // d'autres instructions
}
```

### Syntaxe du bloc d'initialisation

Le bloc d'initialisation accepte à la fois des expressions et des déclarations de variables. Cependant, les expressions ne peuvent pas utiliser l'opérateur {{JSxRef("in")}} sans parenthèses, car c'est ambigu avec une boucle {{JSxRef("Statements/for...in", "for...in")}}.

```js-nolint example-bad
for (let i = "start" in window ? window.start : 0; i < 9; i++) {
  console.log(i);
}
// SyntaxError: 'for-in' loop variable declaration may not have an initializer.
```

```js-nolint example-good
// Mettre entre parenthèses tout l'initialisation
for (let i = ("start" in window ? window.start : 0); i < 9; i++) {
  console.log(i);
}

// Mettre entre parenthèses l'expression `in`
for (let i = ("start" in window) ? window.start : 0; i < 9; i++) {
  console.log(i);
}
```

### Optionnel pour les expressions

Les trois expressions dans la tête de la boucle `for` sont optionnelles. Par exemple, il n'est pas nécessaire d'utiliser le bloc `initialization` pour initialiser des variables&nbsp;:

```js
let i = 0;
for (; i < 9; i++) {
  console.log(i);
  // d'autres instructions
}
```

Comme le bloc `initialization`, la partie `condition` est également optionnelle. Si vous omettez cette expression, vous devez vous assurer de sortir de la boucle dans le corps afin de ne pas créer une boucle infinie.

```js
for (let i = 0; ; i++) {
  console.log(i);
  if (i > 3) break;
  // d'autres instructions
}
```

Vous pouvez également omettre les trois expressions. Encore une fois, assurez-vous d'utiliser une instruction {{JSxRef("break")}} pour terminer la boucle et également modifier (augmenter) une variable, de sorte que la condition pour l'instruction break soit vraie à un moment donné.

```js
let i = 0;

for (;;) {
  if (i > 3) break;
  console.log(i);
  i++;
}
```

Cependant, dans le cas où vous n'utilisez pas pleinement les trois positions d'expression — en particulier si vous ne déclarez pas de variables avec la première expression mais modifiez quelque chose dans la portée supérieure — envisagez d'utiliser une boucle {{JSxRef("while")}} à la place, ce qui rend l'intention plus claire.

```js
let i = 0;

while (i <= 3) {
  console.log(i);
  i++;
}
```

### Déclarations lexicales dans le bloc d'initialisation

Déclarer une variable dans le bloc d'initialisation présente des différences importantes par rapport à la déclaration dans la {{Glossary("Scope", "portée")}} supérieure, en particulier lors de la création d'une [fermeture](/fr/docs/Web/JavaScript/Guide/Closures) dans le corps de la boucle. Par exemple, pour le code ci-dessous&nbsp;:

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
```

Il affiche `0`, `1` et `2`, comme prévu. Cependant, si la variable est définie dans la portée supérieure&nbsp;:

```js
let i = 0;
for (; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
```

Il affiche `3`, `3` et `3`. La raison est que chaque `setTimeout` crée une nouvelle fermeture qui capture la variable `i`, mais si `i` n'est pas dans la portée du corps de la boucle, toutes les fermetures font référence à la même variable lorsqu'elles sont finalement appelées — et en raison de la nature asynchrone de {{DOMxRef("Window.setTimeout", "setTimeout()")}}, cela se produit après que la boucle se soit déjà terminée, ce qui fait que la valeur de `i` dans tous les corps des fonctions de rappel en attente a la valeur `3`.

Cela se produit également si vous utilisez une instruction `var` comme initialisation, car les variables déclarées avec `var` sont uniquement à portée de fonction, mais pas à portée lexicale (c'est-à-dire qu'elles ne peuvent pas être limitées au corps de la boucle).

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 1000);
}
// Affiche 3, 3, 3
```

L'effet de portée du bloc d'initialisation peut être compris comme si la déclaration se produit à l'intérieur du corps de la boucle, mais qu'elle est simplement accessible dans les parties `condition` et `afterthought`. Plus précisément, les déclarations `let` sont traitées de manière spéciale par les boucles `for` — si `initialization` est une déclaration `let`, alors à chaque fois, après l'évaluation du corps de la boucle, les opérations suivantes se produisent&nbsp;:

1. Une nouvelle portée lexicale est créée avec de nouvelles variables déclarées avec `let`.
2. Les valeurs des liaisons de la dernière itération sont utilisées pour réinitialiser les nouvelles variables.
3. `afterthought` est évalué dans la nouvelle portée.

Ainsi, la réaffectation des nouvelles variables dans `afterthought` n'affecte pas les liaisons de l'itération précédente.

Une nouvelle portée lexicale est également créée après `initialization`, juste avant que `condition` ne soit évaluée pour la première fois. Ces détails peuvent être observés en créant des fermetures, ce qui vous permet de récupérer une liaison à un moment donné. Par exemple, dans ce code, une fermeture créée dans la section `initialization` n'est pas mise à jour par les réaffectations de `i` dans `afterthought`&nbsp;:

```js
for (let i = 0, getI = () => i; i < 3; i++) {
  console.log(getI());
}
// Affiche 0, 0, 0
```

Cela n'affiche pas «&nbsp;0, 1, 2&nbsp;», comme cela se produit si `getI` est déclaré dans le corps de la boucle. C'est dû au fait que `getI` n'est pas réévalué à chaque itération — la fonction est plutôt créée une seule fois et ferme sur la variable `i`, qui fait référence à la variable déclarée lorsque la boucle a été initialisée pour la première fois. Les mises à jour ultérieures de la valeur de `i` créent en fait de nouvelles variables appelées `i`, que `getI` ne voit pas. Une façon de résoudre ce problème est de recalculer `getI` chaque fois que `i` est mis à jour&nbsp;:

```js
for (let i = 0, getI = () => i; i < 3; i++, getI = () => i) {
  console.log(getI());
}
// Affiche 0, 1, 2
```

La variable `i` à l'intérieur de `initialization` est distincte de la variable `i` à l'intérieur de chaque itération, y compris la première. Ainsi, dans cet exemple, `getI` retourne 0, même si la valeur de `i` à l'intérieur de l'itération est incrémentée au préalable&nbsp;:

```js
for (let i = 0, getI = () => i; i < 3;) {
  i++;
  console.log(getI());
}
// Affiche 0, 0, 0
```

En fait, vous pouvez capturer cette liaison initiale de la variable `i` et la réaffecter plus tard, et cette valeur mise à jour n'est pas visible dans le corps de la boucle, qui voit la nouvelle liaison suivante de `i`.

```js
for (
  let i = 0, getI = () => i, incrementI = () => i++;
  getI() < 3;
  incrementI()
) {
  console.log(i);
}
// Affiche 0, 0, 0
```

Cela affiche «&nbsp;0, 0, 0&nbsp;», parce que la variable `i` dans chaque évaluation de la boucle est en fait une variable distincte, mais `getI` et `incrementI` lisent et écrivent toutes deux la liaison _initiale_ de `i`, et non ce qui a été déclaré par la suite.

### Utiliser `for` sans corps

Le cycle `for` suivant calcule la position de décalage d'un nœud dans la section `afterthought`, et il ne nécessite donc pas l'utilisation d'une section `statement`, un point-virgule est utilisé à la place.

```js
function showOffsetPos(id) {
  let left = 0;
  let top = 0;
  for (
    let itNode = document.getElementById(id); // initialisation
    itNode; // condition
    left += itNode.offsetLeft,
      top += itNode.offsetTop,
      itNode = itNode.offsetParent // après coup
  ); // point-virgule

  console.log(
    `Décalage de la position de l'élément "${id}" :
left: ${left}px;
top: ${top}px;`,
  );
}

showOffsetPos("content");

// Affiche :
// Décalage de la position de l'élément "content" :
// left: 0px;
// top: 153px;
```

Notez que le point-virgule après l'instruction `for` est obligatoire, car il constitue une [instruction vide](/fr/docs/Web/JavaScript/Reference/Statements/Empty). Sinon, l'instruction `for` prend la ligne `console.log` suivante comme section `statement`, ce qui fait que le `log` s'exécute plusieurs fois.

### Utiliser `for` avec deux variables d'itération

Vous pouvez créer deux compteurs qui sont mis à jour simultanément dans une boucle `for` en utilisant [l'opérateur virgule](/fr/docs/Web/JavaScript/Reference/Operators/Comma_operator). Plusieurs déclarations `let` et `var` peuvent également être combinées avec des virgules.

```js
const tab = [1, 2, 3, 4, 5, 6];
for (let l = 0, r = tab.length - 1; l < r; l++, r--) {
  console.log(tab[l], tab[r]);
}
// 1 6
// 2 5
// 3 4
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Instruction vide](/fr/docs/Web/JavaScript/Reference/Statements/Empty)
- L'instruction {{JSxRef("break")}}
- L'instruction {{JSxRef("continue")}}
- L'instruction {{JSxRef("while")}}
- L'instruction {{JSxRef("Statements/do...while", "do...while")}}
- L'instruction {{JSxRef("Statements/for...in", "for...in")}}
- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
