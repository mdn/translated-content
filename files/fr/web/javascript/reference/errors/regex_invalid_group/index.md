---
title: "SyntaxError: invalid regexp group"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_group
l10n:
  sourceCommit: a055fad7a07ef41ec3c8f90a3f1d2ad65f22826c
---

L'exception JavaScript «&nbsp;invalid regexp group&nbsp;» se produit lorsque la séquence `(?` ne commence pas une syntaxe de groupe valide. Les syntaxes de groupe reconnues qui commencent par `(?` incluent&nbsp;:

- `(?:` pour les [groupes non capturant](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group)
- `(?=` pour les [assertions anticipées positives](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Lookahead_assertion)
- `(?!` pour les assertions anticipées négatives
- `(?<=` pour les [assertions de précédence positives](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Lookbehind_assertion)
- `(?<!` pour les assertions de précédence négatives
- `(?<` pour les [groupes capturant nommés](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
- `(?-i:`, `(?i:`, `(?m:`, `(?ims-:`, etc. pour les [modificateurs](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Modifier)

`(?` suivi de tout autre caractère provoque cette erreur.

## Message

```plain
SyntaxError: Invalid regular expression: /(?1)/: Invalid group (basé sur le moteur V8)
SyntaxError: invalid regexp group (Firefox)
SyntaxError: Invalid regular expression: unrecognized character after (? (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

`?` n'est pas un [atome](/fr/docs/Web/JavaScript/Reference/Regular_expressions#atomes), donc il n'a pas de sens qu'il apparaisse au début d'un [groupe capturant](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group) (`?` est un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) et doit être placé après un atome). Peut-être voulez-vous correspondre au caractère `?` littéralement, auquel cas vous devez l'échapper avec une barre oblique inverse (`\?`). Peut-être vous êtes-vous trompé dans la syntaxe de l'expression rationnelle et vous avez l'intention d'utiliser l'une des syntaxes de groupe reconnues listées ci-dessus. Peut-être utilisez-vous une fonctionnalité qui n'est pas prise en charge par le moteur JavaScript actuel.

## Exemples

### Cas invalides

```js example-bad
/Bonjour(?|!)/;
// Ceci est la syntaxe Perl
/(?[\p{Thai}&\p{Digit}])/;
```

### Cas valides

```js example-good
/Bonjour(\?|!)/;
// Ceci est la syntaxe JavaScript pour les opérations sur les ensembles de caractères
/[\p{Script=Thai}&&\p{Nd}]/v;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Groupe capturant&nbsp;: `(...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)
- [Assertion anticipée&nbsp;: `(?=...)`, `(?!...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Lookahead_assertion)
- [Assertion de précédence&nbsp;: `(?<=...)`, `(?<!...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Lookbehind_assertion)
- [Modificateur&nbsp;: `(?ims-ims:...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Modifier)
- [Groupe capturant nommé&nbsp;: `(?<name>...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
- [Groupe non capturant&nbsp;: `(?:...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group)
