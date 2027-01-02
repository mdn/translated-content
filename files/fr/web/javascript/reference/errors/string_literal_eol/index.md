---
title: "SyntaxError: string literal contains an unescaped line break"
slug: Web/JavaScript/Reference/Errors/String_literal_EOL
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;string literal contains an unescaped line break&nbsp;» se produit lorsqu'il existe un [littéral de chaîne de caractères](/fr/docs/Web/JavaScript/Guide/Grammar_and_types#littéral_de_chaîne_de_caractères) non terminé quelque part. Les littéraux de chaînes de caractères doivent être délimités par des guillemets simples (`'`) ou des guillemets doubles (`"`) et ne peuvent pas s'étendre sur plusieurs lignes.

## Message

```plain
SyntaxError: Invalid or unexpected token (basé sur le moteur V8)
SyntaxError: '' string literal contains an unescaped line break (Firefox)
SyntaxError: Unexpected EOF (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a un [littéral de chaîne de caractères](/fr/docs/Web/JavaScript/Guide/Grammar_and_types#littéral_de_chaîne_de_caractères) non terminé quelque part. Les littéraux de chaînes de caractères doivent être délimités par des guillemets simples (`'`) ou des guillemets doubles (`"`) et JavaScript ne fait pas de distinction entre les chaînes de caractères délimitées par des guillemets simples et celles délimitées par des guillemets doubles.
Les [séquences d'échappement](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#séquences_déchappement) fonctionnent dans les chaînes de caractères créées avec des guillemets simples ou des guillemets doubles.
Pour corriger cette erreur, vérifiez que&nbsp;:

- vous avez des guillemets ouvrantes et fermantes (simples ou doubles) pour votre littéral de chaîne de caractères,
- vous avez correctement échappé votre littéral de chaîne de caractères,
- votre littéral de chaîne de caractères n'est pas divisé sur plusieurs lignes.

## Exemples

### Lignes multiples

Vous ne pouvez pas écrire une chaîne de caractères sur plusieurs lignes comme ceci en JavaScript&nbsp;:

```js-nolint example-bad
const longueChaineCaracteres = "C'est une très longue chaîne de
                caractères qui nécessite de s'étendre sur plusieurs
                lignes parce que sinon mon code est illisible.";
// SyntaxError: unterminated string literal
```

À la place, utilisez l'opérateur [+](/fr/docs/Web/JavaScript/Reference/Operators/Addition), une barre oblique inversée ou les [littéraux de gabarits](/fr/docs/Web/JavaScript/Reference/Template_literals).
La variante avec l'opérateur `+` ressemble à ceci&nbsp;:

```js example-good
const longueChaineCaracteres =
  "C'est une très longue chaîne de caractères qui nécessite " +
  "de s'étendre sur plusieurs lignes parce que " +
  "sinon mon code est illisible.";
```

Ou vous pouvez utiliser le caractère barre oblique inversée («&nbsp;\\&nbsp;») à la fin de chaque ligne pour indiquer que la chaîne de caractères se poursuit sur la ligne suivante. Assurez-vous qu'il n'y a pas d'espace ou d'autre caractère après la barre oblique inversée (sauf pour un saut de ligne), ou comme indentation&nbsp;; sinon ça ne fonctionne pas. Cette forme ressemble à ceci&nbsp;:

```js example-good
const longueChaineCaracteres =
  "C'est une très longue chaîne de caractères qui nécessite \
de s'étendre sur plusieurs lignes parce que \
sinon mon code est illisible.";
```

Une autre possibilité est d'utiliser les [littéraux de gabarits](/fr/docs/Web/JavaScript/Reference/Template_literals).

```js example-good
const longueChaineCaracteres = `C'est une très longue chaîne de
caractères qui nécessite de s'étendre sur plusieurs lignes parce
que sinon mon code est illisible.`;
```

## Voir aussi

- [Les littéraux de chaîne de caractères](/fr/docs/Web/JavaScript/Guide/Grammar_and_types#littéral_de_chaîne_de_caractères)
- [Les littéraux de gabarits](/fr/docs/Web/JavaScript/Reference/Template_literals)
