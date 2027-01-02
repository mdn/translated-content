---
title: "console : méthode statique countReset()"
short-title: countReset()
slug: Web/API/console/countReset_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.countReset()`** réinitialise le compteur utilisé avec {{DOMxRef("console/count_static", "console.count()")}}.

## Syntaxe

```js-nolint
console.countReset()
console.countReset(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Une chaîne de caractères. Si fourni, `countReset()` réinitialise le compteur associé à ce libellé à 0. Si omis, `countReset()` réinitialise le compteur par défaut à 0.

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
salutation("camille");
console.count();
console.countReset();
```

Le résultat dans la console est le suivant&nbsp;:

```plain
"default: 1"
"default: 2"
"default: 3"
"default: 4"
"default: 0"
```

Notez que l'appel à `console.counterReset()` réinitialise la valeur du compteur par défaut à 0.

Si nous passons la variable `utilisateur` à l'argument `label` avec la chaîne de caractères «&nbsp;olivier&nbsp;» lors du premier appel à `console.count()`, et la chaîne de caractères «&nbsp;camille&nbsp;» lors du second&nbsp;:

```js
function salutation(utilisateur) {
  console.count(utilisateur);
  return `salut ${utilisateur}`;
}

salutation("olivier");
salutation("camille");
salutation("camille");
console.countReset("olivier");
console.count("camille");
```

Nous obtenons le résultat suivant&nbsp;:

```plain
"olivier: 1"
"camille: 1"
"camille: 2"
"olivier: 0"
"camille: 3"
```

En réinitialisant la valeur du compteur `"olivier"`, on ne modifie pas pour autant le compteur `"camille"`.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.countReset()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#countreset)
- [La documentation de Node.js pour `console.countReset()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#countresetlabel)
- [La documentation de Google Chrome pour `console.countReset()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#countreset)
