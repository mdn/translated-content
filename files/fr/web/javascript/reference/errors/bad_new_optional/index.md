---
title: "SyntaxError: new keyword cannot be used with an optional chain"
slug: Web/JavaScript/Reference/Errors/Bad_new_optional
l10n:
  sourceCommit: 1ddd95504b4507beeda0f08bd772eb167922b86a
---

L'exception JavaScript «&nbsp;new keyword cannot be used with an optional chain&nbsp;» se produit lorsque le constructeur d'une expression {{JSxRef("new")}} est un [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining), ou s'il y a un chaînage optionnel entre le constructeur et la liste d'arguments entre parenthèses.

## Message

```plain
SyntaxError: Invalid optional chain from new expression (basé sur le moteur V8)
SyntaxError: new keyword cannot be used with an optional chain (Firefox)
SyntaxError: Cannot call constructor in an optional chain. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a deux façons d'obtenir cette erreur. La première est si l'expression du constructeur est une expression de chaînage optionnel, comme ceci&nbsp;:

```js-nolint example-bad
new Intl?.DateTimeFormat();
Number?.[parseMethod]`Hello, world!`;
```

La deuxième est si `?.` se produit entre le constructeur et la liste d'arguments, comme ceci&nbsp;:

```js-nolint
new Intl.DateTimeFormat?.();
```

Le `new` optionnel est spécifiquement interdit, car sa syntaxe est compliquée (`new` avec et sans arguments), et le résultat est ambigu (c'est le seul cas où `new` ne retourne pas une valeur objet). Vous devez traduire le chaînage optionnel en sa condition sous-jacente (voir [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining) pour plus d'informations).

```js
const resultat =
  Intl.DateTimeFormat === null || Intl.DateTimeFormat === undefined
    ? undefined
    : new Intl.DateTimeFormat();
```

Rappelez-vous que le chaînage optionnel ne s'interrompt que dans une unité entre parenthèses. Si vous mettez votre expression de constructeur entre parenthèses, le chaînage optionnel ne provoque pas d'erreur, car maintenant le constructeur ne s'interrompt pas et le résultat est clair (le constructeur produit `undefined` puis provoque une exception lors de l'exécution de l'expression `new`).

```js-nolint
new (Intl?.DateTimeFormat)(); // Levée si Intl?.DateTimeFormat n'est pas défini
```

Cependant, cela n'a pas beaucoup de sens de toute façon, car le chaînage optionnel empêche les erreurs à l'intérieur de la chaîne d'accès aux propriétés, mais est ensuite garantie de générer une erreur lors de l'appel de `new`. Vous voulez probablement toujours utiliser une vérification conditionnelle.

Notez que le chaînage optionnel n'est interdite que pour l'expression du constructeur. Vous pouvez utiliser le chaînage optionnel à l'intérieur de la liste d'arguments, ou utiliser le chaînage optionnel sur l'expression `new` dans son ensemble.

```js example-good
new Intl.DateTimeFormat(navigator?.languages);
new Intl.DateTimeFormat().resolvedOptions?.();
```

Notez qu'il n'est pas nécessaire d'utiliser `?.` sur l'expression `new` elle-même&nbsp;: `new a()?.b`, car `new` est garanti de produire une valeur objet non nulle.

## Voir aussi

- L'opérateur {{JSxRef("new")}}
- [La chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [La discussion originale sur la question de savoir si le «&nbsp;new optionnel&nbsp;» doit être autorisé <sup>(angl.)</sup>](https://github.com/tc39/proposal-optional-chaining/issues/22)
