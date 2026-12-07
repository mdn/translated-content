---
title: "SyntaxError: tagged template cannot be used with optional chain"
slug: Web/JavaScript/Reference/Errors/Bad_optional_template
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;tagged template cannot be used with optional chain&nbsp;» se produit lorsque l'expression de l'étiquette d'un [littéral de gabarit étiqueté](/fr/docs/Web/JavaScript/Reference/Template_literals#gabarits_étiquetés) est un [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining), ou s'il y a un chaînage optionnel entre l'étiquette et le gabarit.

## Message

```plain
SyntaxError: Invalid tagged template on optional chain (basé sur le moteur V8)
SyntaxError: tagged template cannot be used with optional chain (Firefox)
SyntaxError: Cannot use tagged templates in an optional chain. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a deux façons d'obtenir cette erreur. La première est si l'expression de l'étiquette est une expression de chaînage optionnel, comme ceci&nbsp;:

```js-nolint example-bad
String?.raw`Bonjour, le monde !`;
console.log?.()`Bonjour, le monde !`;
Number?.[parseMethod]`Bonjour, le monde !`;
```

La deuxième est si `?.` se produit entre l'étiquette et le gabarit, comme ceci&nbsp;:

```js-nolint example-bad
String.raw?.`Bonjour, le monde !`;
```

Le chaînage optionnel dans l'étiquette est spécifiquement interdit, car il n'y a pas de cas d'utilisation pertinent, et le résultat attendu est flou (doit-il être `undefined` ou la valeur du gabarit comme s'il n'est pas étiqueté&nbsp;?). Il faut traduire le chaînage optionnel en sa condition sous-jacente (voir [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining) pour plus d'informations).

```js example-good
const resultat =
  String.raw === null || String.raw === undefined
    ? undefined
    : String.raw`Bonjour, le monde !`;
```

Rappelez-vous que le chaînage optionnel ne court-circuite que dans une unité entre parenthèses. Si vous mettez votre expression de l'étiquette entre parenthèses, le chaînage optionnel ne provoque pas d'erreur, car maintenant l'étiquette ne court-circuite pas et le résultat est clair (l'étiquette produit `undefined` puis provoque une erreur lors de l'utilisation du gabarit étiqueté).

```js-nolint
(console?.log)`Bonjour, le monde !`; // Levée si console?.log n'est pas défini
```

Cependant, cela n'a pas beaucoup de sens de toute façon, car le chaînage optionnel empêche les erreurs à l'intérieur de la chaîne d'accès aux propriétés, mais est ensuite garanti de générer une erreur lors de l'appel du gabarit étiqueté. Vous voulez probablement toujours utiliser une vérification conditionnelle.

Notez que le chaînage optionnel n'est interdit que dans l'expression de l'étiquette. Vous pouvez utiliser le chaînage optionnel à l'intérieur des expressions intégrées, ou utiliser le chaînage optionnel sur l'expression du gabarit étiqueté dans son ensemble.

```js example-good
console.log`Bonjour, ${true.constructor?.name}!`; // ['Bonjour, ', '!', raw: Array(2)] 'Boolean'
console.log`Bonjour`?.toString(); // undefined
```

## Voir aussi

- [Les gabarits littéraux](/fr/docs/Web/JavaScript/Reference/Template_literals)
- [Le chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [Discussion originale sur la question de savoir si le chaînage optionnel doit être autorisé dans les gabarits étiquetés <sup>(angl.)</sup>](https://github.com/tc39/proposal-optional-chaining/issues/54)
