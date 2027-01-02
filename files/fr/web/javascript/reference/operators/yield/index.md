---
title: yield
slug: Web/JavaScript/Reference/Operators/yield
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`yield`** est utilisé pour suspendre et reprendre une [fonction génératrice](/fr/docs/Web/JavaScript/Reference/Statements/function*).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur yield", "taller")}}

```js interactive-example
function* toto(index) {
  while (index < 2) {
    yield index;
    index++;
  }
}

const iterator = toto(0);

console.log(iterator.next().value);
// Résultat attendu : 0

console.log(iterator.next().value);
// Résultat attendu : 1
```

## Syntaxe

```js-nolint
yield
yield expression
```

### Paramètres

- `expression` {{Optional_Inline}}
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est retournée depuis la fonction génératrice par [le protocole itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_»). Si omise, `undefined` est retourné.

### Valeur de retour

Retourne la valeur optionnelle passée à la méthode `next()` du générateur pour reprendre son exécution.

> [!NOTE]
> Cela signifie que `next()` est asymétrique&nbsp;: il envoie toujours une valeur au `yield` actuellement suspendu, mais retourne l'opérande du `yield` suivant. L'argument passé au premier appel de `next()` ne peut pas être récupéré, car il n'y a pas de `yield` actuellement suspendu.

## Description

Le mot-clé `yield` met en pause l'exécution d'une fonction génératrice et la valeur de l'expression suivant le mot-clé `yield` est retournée à l'appelant du générateur. On peut le considérer comme une version basée sur les générateurs du mot-clé `return`.

`yield` peut uniquement être utilisé directement dans la fonction génératrice qui le contient. Il ne peut pas être utilisé dans des fonctions imbriquées.

L'appel d'une fonction génératrice construit un objet {{JSxRef("Generator")}}. Chaque fois que la méthode {{JSxRef("Generator/next", "next()")}} du générateur est appelée, le générateur reprend l'exécution et s'exécute jusqu'à ce qu'il atteigne l'un des cas suivants&nbsp;:

- Une expression `yield`. Dans ce cas, le générateur se met en pause, et la méthode `next()` retourne un objet [résultat d'itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_») avec deux propriétés&nbsp;: `value` et `done`. La propriété `value` est la valeur de l'expression après l'opérateur `yield`, et `done` est `false`, indiquant que la fonction génératrice n'est pas complètement terminée.
- La fin de la fonction génératrice. Dans ce cas, l'exécution du générateur se termine, et la méthode `next()` retourne un objet résultat d'itérateur où la `value` est {{JSxRef("undefined")}} et `done` est `true`.
- Une instruction {{JSxRef("Statements/return", "return")}}. Dans ce cas, l'exécution du générateur se termine, et la méthode `next()` retourne un objet résultat d'itérateur où la `value` est la valeur de retour définie et `done` est `true`.
- Une instruction {{JSxRef("Statements/throw", "throw")}}. Dans ce cas, l'exécution du générateur s'arrête complètement, et la méthode `next()` lève l'exception définie.

Une fois mis en pause sur une expression `yield`, l'exécution du code du générateur reste en pause jusqu'à ce que la méthode `next()` du générateur soit appelée à nouveau. Si une valeur optionnelle est passée à la méthode `next()` du générateur, cette valeur devient la valeur retournée par l'opération `yield` actuelle du générateur. Le premier appel à `next()` n'a pas d'opération `yield` suspendue correspondante, il n'y a donc aucun moyen de récupérer l'argument passé au premier appel à `next()`.

Si la méthode {{JSxRef("Generator/return", "return()")}} ou {{JSxRef("Generator/throw", "throw()")}} du générateur est appelée, cela agit comme si une instruction {{JSxRef("Statements/return", "return")}} ou {{JSxRef("Statements/throw", "throw")}} est exécutée sur l'expression `yield` en pause. Vous pouvez utiliser {{JSxRef("Statements/try...catch", "try...catch...finally")}} dans le corps de la fonction génératrice pour gérer ces terminaisons anticipées. Si la méthode `return()` ou `throw()` est appelée mais qu'il n'y a pas d'expression `yield` suspendue (parce que `next()` n'a pas encore été appelé, ou parce que le générateur est déjà terminé), alors les terminaisons anticipées ne peuvent pas être gérées et terminent toujours le générateur.

## Exemples

### Utiliser l'opérateur `yield`

Le code suivant est la déclaration d'un exemple de fonction génératrice.

```js
function* compteVentesPommes() {
  const listeVentes = [3, 7, 5];
  for (const vente of listeVentes) {
    yield vente;
  }
}
```

Une fois qu'une fonction génératrice est définie, elle peut être utilisée en construisant un itérateur comme indiqué.

```js
const magasinPommes = compteVentesPommes(); // Generator { }
console.log(magasinPommes.next()); // { value: 3, done: false }
console.log(magasinPommes.next()); // { value: 7, done: false }
console.log(magasinPommes.next()); // { value: 5, done: false }
console.log(magasinPommes.next()); // { value: undefined, done: true }
```

Vous pouvez également envoyer une valeur avec `next(value)` dans le générateur. `step` est évalué comme une valeur de retour de l'expression `yield` — bien que la valeur passée à la méthode `next()` du générateur la première fois que `next()` est appelée soit ignorée.

```js
function* compteur(valeur) {
  while (true) {
    const etape = yield valeur++;

    if (etape) {
      valeur += etape;
    }
  }
}

const foncGeneratrice = compteur(0);
console.log(foncGeneratrice.next().value); // 0
console.log(foncGeneratrice.next().value); // 1
console.log(foncGeneratrice.next().value); // 2
console.log(foncGeneratrice.next().value); // 3
console.log(foncGeneratrice.next(10).value); // 14
console.log(foncGeneratrice.next().value); // 15
console.log(foncGeneratrice.next(10).value); // 26
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Le protocole itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- L'instruction {{JSxRef("Statements/function*", "function*")}}
- L'expression {{JSxRef("Operators/function*", "function*")}}
- L'opérateur {{JSxRef("Operators/yield*", "yield*")}}
