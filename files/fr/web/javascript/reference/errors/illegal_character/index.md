---
title: "SyntaxError: illegal character"
slug: Web/JavaScript/Reference/Errors/Illegal_character
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;illegal character&nbsp;» se produit lorsque [l'analyseur lexical](/fr/docs/Web/JavaScript/Reference/Lexical_grammar) rencontre un caractère qui ne fait pas partie d'une chaîne de caractères et qui ne peut pas constituer un jeton valide dans le langage.

## Message

```plain
SyntaxError: Invalid or unexpected token (basé sur le moteur V8)
SyntaxError: illegal character U+201C (Firefox)
SyntaxError: Invalid character '\u201c' (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a un caractère invalide que l'interpréteur ne comprend pas. Vous devez soit le mettre dans un littéral de chaîne de caractères, soit le remplacer par un autre caractère. Utilisez un éditeur qui prend en charge la coloration syntaxique et vérifiez attentivement votre code pour détecter les incohérences comme un signe moins (`-`) par rapport à un tiret (`–`) ou des guillemets simples (`"`) par rapport à des guillemets non standard (`“`).

## Exemples

### Caractères non concordants

Certains caractères se ressemblent, mais empêchent l'analyseur d'interpréter votre code.
Les exemples les plus connus sont les guillemets, le signe moins ou le point-virgule ([point d'interrogation grec (U+37e) <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Question_mark#Greek_question_mark) lui ressemble).

```js-nolint example-bad
“Ceci ressemble à une chaîne de caractères”; // SyntaxError: illegal character
// “ et ” ne sont pas " mais y ressemblent

42 – 13; // SyntaxError: illegal character
// – (tiret demi-cadratin) n'est pas - mais y ressemble

const toto = "truc"; // SyntaxError: illegal character
// <37e> n'est pas ; mais y ressemble
```

Ceci fonctionne&nbsp;:

```js example-good
"Ceci est vraiment une chaîne de caractères";
42 - 13;
const toto = "truc";
```

Certains éditeurs et environnements de développement intégrés vous avertissent ou utilisent au moins une coloration légèrement différente pour ce caractère, mais pas tous. Lorsque cela arrive dans votre code et que vous ne parvenez pas à trouver la source du problème, il est souvent préférable de supprimer simplement la ligne problématique et de la retaper.

### Oublier des caractères

Il est facile d'oublier un caractère ici et là.

```js-nolint example-bad
const operateurs = ["+", "-", ×", "÷"];
// SyntaxError: illegal character U+00D7
```

Ajoutez le guillemet manquant pour `"×"`.

```js example-good
const operateurs = ["+", "-", "×", "÷"];
```

### Caractères cachés

Lorsque vous copiez-collez du code depuis des sources externes, il peut contenir des caractères invalides. Prenez garde&nbsp;!

```js-nolint example-bad
const toto = "truc";​
// SyntaxError: illegal character
```

En inspectant ce code dans un éditeur comme VIM, vous pouvez voir qu'il y a effectivement un [espace sans chasse (U+200B) <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Zero-width_space).

```js-nolint
const toto = "truc";<200b>
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
