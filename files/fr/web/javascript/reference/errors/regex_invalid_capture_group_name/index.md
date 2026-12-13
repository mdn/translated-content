---
title: "SyntaxError: invalid capture group name in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_capture_group_name
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid capture group name in regular expression&nbsp;» se produit lorsqu'un [groupe de capture nommé](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group) ou une [rétro-référence nommée](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference) contient un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) invalide.

## Message

```plain
SyntaxError: Invalid regular expression: /(?<1>)/: Invalid capture group name (basé sur le moteur V8)
SyntaxError: invalid capture group name in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid group specifier name (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Chaque groupe de capture nommé doit avoir un nom qui est un identifiant valide. Vous ne pouvez pas utiliser des chaînes de caractères arbitraires comme identifiant de groupe.

## Exemples

### Cas invalides

```js example-bad
/(?<1>\d+) (?<2>\d+)/;
```

Ou vous pouvez construire l'expression rationnelle dynamiquement&nbsp;:

```js example-bad
const typesJetons = {
  "nombre littéral": /\d+/,
  "chaîne de caractères littérale": /".+?"/,
  identifier: /[a-zA-Z_]\w*/,
};

const gabaritJetons = new RegExp(
  Object.entries(typesJetons)
    .map(([nom, motif]) => `(?<${nom}>${motif.source})`)
    .join("|"),
);
```

### Cas valides

```js example-good
/(?<group1>\d+) (?<group2>\d+)/;
```

Si l'expression rationnelle est construite dynamiquement, assurez-vous que tous les noms sont des identifiants valides. Par exemple&nbsp;:

```js example-good
const typesJetons = {
  nombreLitteral: /\d+/,
  chaineDeCaracteresLitterale: /".+?"/,
  identifier: /[a-zA-Z_]\w*/,
};

const tokenPattern = new RegExp(
  Object.entries(typesJetons)
    .map(([nom, motif]) => `(?<${nom}>${motif.source})`)
    .join("|"),
);
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Groupe de capture nommé&nbsp;: `(?<name>...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
