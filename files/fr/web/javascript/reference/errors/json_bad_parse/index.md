---
title: "SyntaxError: JSON.parse: bad parsing"
slug: Web/JavaScript/Reference/Errors/JSON_bad_parse
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript levée par {{JSxRef("JSON.parse()")}} se produit lorsque la chaîne de caractères ne peut pas être analysée en JSON.

## Message

```plain
SyntaxError: JSON.parse: unterminated string literal
SyntaxError: JSON.parse: bad control character in string literal
SyntaxError: JSON.parse: bad character in string literal
SyntaxError: JSON.parse: bad Unicode escape
SyntaxError: JSON.parse: bad escape character
SyntaxError: JSON.parse: unterminated string
SyntaxError: JSON.parse: no number after minus sign
SyntaxError: JSON.parse: unexpected non-digit
SyntaxError: JSON.parse: missing digits after decimal point
SyntaxError: JSON.parse: unterminated fractional number
SyntaxError: JSON.parse: missing digits after exponent indicator
SyntaxError: JSON.parse: missing digits after exponent sign
SyntaxError: JSON.parse: exponent part is missing a number
SyntaxError: JSON.parse: unexpected end of data
SyntaxError: JSON.parse: unexpected keyword
SyntaxError: JSON.parse: unexpected character
SyntaxError: JSON.parse: end of data while reading object contents
SyntaxError: JSON.parse: expected property name or '}'
SyntaxError: JSON.parse: end of data when ',' or ']' was expected
SyntaxError: JSON.parse: expected ',' or ']' after array element
SyntaxError: JSON.parse: end of data when property name was expected
SyntaxError: JSON.parse: expected double-quoted property name
SyntaxError: JSON.parse: end of data after property name when ':' was expected
SyntaxError: JSON.parse: expected ':' after property name in object
SyntaxError: JSON.parse: end of data after property value in object
SyntaxError: JSON.parse: expected ',' or '}' after property value in object
SyntaxError: JSON.parse: expected ',' or '}' after property-value pair in object literal
SyntaxError: JSON.parse: property names must be double-quoted strings
SyntaxError: JSON.parse: expected property name or '}'
SyntaxError: JSON.parse: unexpected character
SyntaxError: JSON.parse: unexpected non-whitespace character after JSON data
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

{{JSxRef("JSON.parse()")}} analyse une chaîne de caractères en JSON. Cette chaîne de caractères doit être du JSON valide et une exception est levée si la syntaxe est incorrecte.

## Exemples

### `JSON.parse()` ne permet pas les virgules finales

Les deux lignes lèvent une `SyntaxError`&nbsp;:

```js example-bad
JSON.parse("[1, 2, 3, 4,]");
JSON.parse('{"toto": 1,}');
// SyntaxError JSON.parse: unexpected character
// at line 1 column 14 of the JSON data
```

Omettez les virgules finales pour analyser correctement le JSON&nbsp;:

```js example-good
JSON.parse("[1, 2, 3, 4]");
JSON.parse('{"toto": 1}');
```

### Mettre les noms des propriétés entre guillemets doubles

Vous ne pouvez pas utiliser de guillemets simples autour des propriétés, comme «&nbsp;toto&nbsp;».

```js example-bad
JSON.parse("{'toto': 1}");
// SyntaxError: JSON.parse: expected property name or '}'
// at line 1 column 2 of the JSON data
```

À la place, écrivez «&nbsp;toto&nbsp;»&nbsp;:

```js example-good
JSON.parse('{"toto": 1}');
```

### Zéros initiaux et points décimaux

Vous ne pouvez pas utiliser de zéros initiaux, comme 01, et les points décimaux doivent être suivis d'au moins un chiffre.

```js example-bad
JSON.parse('{"toto": 01}');
// SyntaxError: JSON.parse: expected ',' or '}' after property value
// in object at line 1 column 2 of the JSON data

JSON.parse('{"toto": 1.}');
// SyntaxError: JSON.parse: unterminated fractional number
// at line 1 column 2 of the JSON data
```

Écrivez plutôt simplement 1 sans zéro et utilisez au moins un chiffre après le point décimal&nbsp;:

```js example-good
JSON.parse('{"toto": 1}');
JSON.parse('{"toto": 1.0}');
```

## Voir aussi

- L'objet natif {{JSxRef("JSON")}}
- La méthode statique {{JSxRef("JSON.parse()")}}
- La méthode statique {{JSxRef("JSON.stringify()")}}
