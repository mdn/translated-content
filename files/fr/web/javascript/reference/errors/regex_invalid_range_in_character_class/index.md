---
title: "SyntaxError: invalid range in character class"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_range_in_character_class
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid range in character class&nbsp;» se produit lorsqu'une [classe de caractères](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class) dans une expression rationnelle utilise un intervalle, mais que le début de l'intervalle est supérieur à la fin.

## Message

```plain
SyntaxError: Invalid regular expression: /[2-1]/: Range out of order in character class (basé sur le moteur V8)
SyntaxError: invalid range in character class (Firefox)
SyntaxError: Invalid regular expression: range out of order in character class (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Dans les classes de caractères, vous pouvez joindre deux caractères avec un tiret `-` pour représenter un intervalle inclusif de caractères basé sur leurs points de code Unicode. Par exemple, `[a-z]` correspond à toute lettre minuscule. Cependant, si la fin de l'intervalle est inférieure au début, l'intervalle ne peut correspondre à rien et est probablement une erreur.

## Exemples

### Cas invalides

```js example-bad
/[9-1]/; // La plage est dans le mauvais ordre
/[_-=]/; // _ a une valeur de 95, = a une valeur de 61
```

### Cas valides

```js example-good
/[1-9]/; // Inversez l'ordre de l'intervalle
/[_\-=]/; // Échappez le tiret pour qu'il corresponde au caractère littéral
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
