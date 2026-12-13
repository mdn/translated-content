---
title: "SyntaxError: invalid assignment left-hand side"
slug: Web/JavaScript/Reference/Errors/Invalid_assignment_left-hand_side
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

L'exception JavaScript «&nbsp;invalid assignment left-hand side&nbsp;» se produit lorsqu'une affectation inattendue a eu lieu quelque part. Elle peut être déclenchée lorsqu'un seul signe `=` est utilisé au lieu de `==` ou `===`.

## Message

```plain
SyntaxError: Invalid left-hand side in assignment (basé sur le moteur V8)
SyntaxError: invalid assignment left-hand side (Firefox)
SyntaxError: Left side of assignment is not a reference. (Safari)

ReferenceError: Invalid left-hand side in assignment (basé sur le moteur V8)
ReferenceError: cannot assign to function call (Firefox)
ReferenceError: Left side of assignment is not a reference. (Safari)
```

## Type d'erreur

Une {{JSxRef("SyntaxError")}} ou une {{JSxRef("ReferenceError")}}, selon la syntaxe.

## Quel est le problème ?

Une affectation inattendue a eu lieu quelque part. Cela peut être dû à un mélange entre [un opérateur d'affectation](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_daffectation) et [un opérateur de comparaison](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_dégalité), par exemple. Un seul signe égal affecte une valeur à une variable, tandis que les opérateurs `==` ou `===` comparent des valeurs entre elles.

## Exemples

### Affectations typiquement invalides

```js-nolint example-bad
if (Math.PI + 1 = 3 || Math.PI + 1 = 4) {
  console.log("pas possible !");
}
// SyntaxError: invalid assignment left-hand side

const str = "Bonjour, "
+= "c'est moi "
+= "que tu cherches ?";
// SyntaxError: invalid assignment left-hand side
```

Dans l'instruction `if`, vous voulez utiliser un opérateur d'égalité (`===`), et pour la concaténation de chaînes de caractères, l'opérateur plus (`+`) est nécessaire.

```js-nolint example-good
if (Math.PI + 1 === 3 || Math.PI + 1 === 4) {
  console.log("pas possible !");
}

const str = "Bonjour, "
  + "depuis "
  + "l'autre côté !";
```

### Affectations produisant des `ReferenceError`

Les affectations invalides ne produisent pas toujours des erreurs de syntaxe. Parfois, la syntaxe est presque correcte, mais à l'exécution, l'expression du côté gauche est évaluée comme une _valeur_ au lieu d'une _référence_, donc l'affectation est toujours invalide. De telles erreurs se produisent plus tard dans l'exécution, lorsque l'instruction est réellement exécutée.

```js-nolint example-bad
function toto() {
  return { a: 1 };
}
toto() = 1; // ReferenceError: invalid assignment left-hand side
```

Les appels de fonction, les appels {{JSxRef("new")}}, les appels {{JSxRef("Operators/super", "super()")}} et {{JSxRef("this")}} sont tous des valeurs au lieu de références. Si vous voulez les utiliser du côté gauche, la cible de l'affectation doit être une propriété des valeurs qu'ils produisent à la place.

```js example-good
function toto() {
  return { a: 1 };
}
toto().a = 1;
```

> [!NOTE]
> Dans Firefox et Safari, le premier exemple produit une `ReferenceError` en mode non strict, et une `SyntaxError` en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). Chrome lève une `ReferenceError` à l'exécution pour les modes strict et non strict.

### Utiliser l'opérateur de chaînage optionnel comme cible d'affectation

[Le chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining) n'est pas une cible valide pour une affectation.

```js-nolint example-bad
obj?.toto = 1; // SyntaxError: invalid assignment left-hand side
```

À la place, vous devez d'abord protéger le cas équivalent à nul.

```js example-good
if (obj) {
  obj.toto = 1;
}
```

## Voir aussi

- [Les opérateurs d'affectation](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_daffectation)
- [Les opérateurs d'égalité](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_dégalité)
