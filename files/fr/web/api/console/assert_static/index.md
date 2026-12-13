---
title: "console : méthode statique assert()"
short-title: assert()
slug: Web/API/console/assert_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.assert()`** écrit un message d'erreur dans la console si l'assertion est fausse. Si l'assertion est vraie, rien ne se passe.

## Syntaxe

```js-nolint
console.assert(assertion)

console.assert(assertion, val1)
console.assert(assertion, val1, val2)
console.assert(assertion, val1, val2, /* …, */ valN)

console.assert(assertion, msg)
console.assert(assertion, msg, subst1)
console.assert(assertion, msg, subst1, /* …, */ substN)
```

### Paramètres

- `assertion`
  - : Toute expression booléenne. Si l'assertion est fausse, un message générique indiquant l'échec de l'assertion est écrit dans la console.
- `val1` … `valN`
  - : Une liste de valeurs JavaScript à afficher. Une représentation de chacune de ces valeurs est affichée dans la console après un message générique d'échec de l'assertion (qui peut différer du message affiché lorsque ces valeurs sont absentes), dans l'ordre indiqué et avec un type de séparation entre le message et chacune des valeurs. Un cas particulier s'applique si `val1` est une chaîne de caractères, comme décrit plus loin.
- `msg`
  - : Une chaîne de caractères JavaScript contenant zéro ou plusieurs chaînes de caractères de substitution, qui sont remplacées par `subst1` à `substN` dans l'ordre, jusqu'au nombre de chaînes de caractères de substitution. Un deux-points, une espace, puis la chaîne de caractères substituée sont ajoutés au message générique d'échec de l'assertion pour former un message détaillé, qui est ensuite affiché dans la console. Consultez [Utiliser les substitutions de chaînes de caractères](/fr/docs/Web/API/console#utiliser_les_substitutions_de_chaînes_de_caractères) pour savoir comment fonctionnent les substitutions.
- `subst1` … `substN`
  - : Les valeurs JavaScript qui remplacent les chaînes de caractères de substitution dans `msg`. Si le nombre de valeurs de substitution dépasse celui des chaînes de caractères de substitution, les valeurs restantes sont elles-mêmes écrites dans la console après le message détaillé de l'assertion, de la même manière qu'en l'absence de chaîne de caractères de format.

Consultez [Rendre du texte dans la console](/fr/docs/Web/API/console#rendre_du_texte_dans_la_console) dans la documentation de {{DOMxRef("console")}} pour plus de détails.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Exemples

L'exemple de code suivant illustre l'utilisation d'un objet JavaScript après l'assertion&nbsp;:

```js
const messageErreur = "le n° n'est pas pair";
for (let nombre = 2; nombre <= 5; nombre++) {
  console.log(`le n° est ${nombre}`);
  console.assert(nombre % 2 === 0, "%o", { nombre, messageErreur });
}
// Résultat :
// le n° est 2
// le n° est 3
// Assertion failed: {nombre: 3, messageErreur: "le n° n'est pas pair"}
// le n° est 4
// le n° est 5
// Assertion failed: {nombre: 5, messageErreur: "le n° n'est pas pair"}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.assert()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#assert)
- [La documentation de Node.js pour `console.assert()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoleassertvalue-message)
- [La documentation de Google Chrome pour `console.dir()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#dir)
