---
title: "console : méthode statique count()"
short-title: count()
slug: Web/API/console/count_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.count()`** affiche le nombre de fois que cet appel particulier à `count()` a été effectué.

## Syntaxe

```js-nolint
console.count()
console.count(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Une chaîne de caractères. Si cet argument est fourni, `count()` affiche le nombre de fois qu'elle a été appelée avec ce libellé. Si cet argument est absent, `count()` se comporte comme si elle est appelée avec le libellé `"default"`.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Exemples

Par exemple, étant donné le code suivant&nbsp;:

```js
function salutation(utilisateur) {
  console.count();
  return `salut ${utilisateur}`;
}

salutation("olivier");
salutation("camille");
salutation();
console.count();
```

Le résultat de la console ressemble à quelque-chose comme ceci&nbsp;:

```plain
"default: 1"
"default: 2"
"default: 3"
"default: 4"
```

Le libellé affiché est `default`, car aucun libellé explicite n'a été fourni à `count()`.

Si on passe la variable `utilisateur` comme argument pour le premier appel à `console.count()`, puis la chaîne de caractères `"camille"` lors du second&nbsp;:

```js
function salutation(utilisateur) {
  console.count(utilisateur);
  return `salut ${utilisateur}`;
}

salutation("olivier");
salutation("camille");
salutation("camille");
console.count("camille");
```

Nous obtenons un résultat suivant&nbsp;:

```plain
"olivier: 1"
"camille: 1"
"camille: 2"
"camille: 3"
```

Nous avons maintenant maintenu des compteurs séparés basés uniquement sur la valeur de `label`.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.count()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#count)
- [La documentation de Node.js pour `console.count()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consolecountlabel)
- [La documentation de Google Chrome pour `console.count()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#count)
