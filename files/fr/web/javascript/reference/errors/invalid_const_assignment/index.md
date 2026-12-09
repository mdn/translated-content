---
title: 'TypeError: invalid assignment to const "x"'
slug: Web/JavaScript/Reference/Errors/Invalid_const_assignment
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid assignment to const&nbsp;» se produit lorsqu'une tentative de modification d'une valeur constante a été effectuée. Les déclarations JavaScript {{JSxRef("const")}} ne peuvent pas être réaffectées ni redéclarées.

## Message

```plain
TypeError: Assignment to constant variable. (basé sur le moteur V8)
TypeError: invalid assignment to const 'x' (Firefox)
TypeError: Attempted to assign to readonly property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Une constante est une valeur qui ne peut pas être modifiée lors de l'exécution normale du programme. Elle ne peut pas être modifiée grâce à une réaffectation et elle ne peut pas être redéclarée. En JavaScript, les constantes sont déclarées grâce au mot-clé {{JSxRef("const")}}.

## Exemples

### Cas de re-déclaration invalide

L'affectation d'une valeur au même nom de constante dans le même bloc de portée lève une erreur.

```js example-bad
const COLONNES = 80;

// …

COLONNES = 120; // TypeError: invalid assignment to const `COLONNES'
```

### Corriger l'erreur

Voici plusieurs options pour corriger cette erreur. Vérifiez ce que vous voulez accomplir avec la constante en question.

#### Renommer

Si vous voulez déclarer une autre constante, choisissez un autre nom et renommez-la. Ce nom de constante est déjà utilisé dans cette portée.

```js example-good
const COLONNES = 80;
const GRANDES_COLONNES = 120;
```

#### `const`, `let` ou `var` ?

N'utilisez pas une constante si vous ne voulez pas déclarer une constante. Peut-être voulez-vous déclarer une variable à portée de bloc avec {{JSxRef("let")}} ou une variable globale avec {{JSxRef("var")}}.

```js example-good
let colonnes = 80;

// …

colonnes = 120;
```

#### Portée

Vérifiez si vous êtes dans la bonne portée. Cette constante doit-elle apparaître dans cette portée ou est-elle censée apparaître dans une fonction, par exemple&nbsp;?

```js example-good
const COLONNES = 80;

function configurerEnvironnementGrandEcran() {
  const COLONNES = 120;
}
```

### `const` et l'immutabilité

La déclaration `const` crée une référence en lecture seule à une valeur. Cela ne signifie **pas** que la valeur qu'elle contient est immuable, seulement que l'identifiant de la variable ne peut pas être réaffecté. Par exemple, si le contenu est un objet, cela signifie que l'objet lui-même peut encore être modifié. Cela signifie que vous ne pouvez pas muter la valeur stockée dans une variable&nbsp;:

```js example-bad
const obj = { toto: "truc" };
obj = { toto: "bidule" }; // TypeError: invalid assignment to const `obj'
```

Mais vous pouvez muter les propriétés d'une variable&nbsp;:

```js example-good
obj.toto = "bidule";
obj; // { toto: "bidule" }
```

## Voir aussi

- La déclaration {{JSxRef("const")}}
- La déclaration {{JSxRef("let")}}
- La déclaration {{JSxRef("var")}}
