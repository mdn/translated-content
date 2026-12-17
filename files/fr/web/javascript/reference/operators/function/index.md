---
title: L'expression function
slug: Web/JavaScript/Reference/Operators/function
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

Le mot-clé **`function`** permet de définir une fonction à l'intérieur d'une expression.

Vous pouvez également définir des fonctions grâce à la [déclaration `function`](/fr/docs/Web/JavaScript/Reference/Statements/function) ou à la [syntaxe fléchée](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression function", "shorter")}}

```js interactive-example
const getRectArea = function (width, height) {
  return width * height;
};

console.log(getRectArea(3, 4));
// Résultat attendu : 12
```

## Syntaxe

```js-nolint
function (param0) {
  statements
}
function (param0, param1) {
  statements
}
function (param0, param1, /* …, */ paramN) {
  statements
}

function name(param0) {
  statements
}
function name(param0, param1) {
  statements
}
function name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Une [instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) ne peut pas commencer par le mot-clé `function` afin d'éviter toute ambiguïté avec une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function). Le mot-clé `function` ne commence une expression que lorsqu'il apparaît dans un contexte qui ne peut pas accepter d'instructions.

### Paramètres

- `name` {{Optional_Inline}}
  - : Le nom de la fonction. Peut être omis, auquel cas la fonction est _anonyme_. Le nom n'est accessible que dans le corps de la fonction.
- `paramN` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Pour la syntaxe des paramètres, consultez la [référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions constituant le corps de la fonction.

### Valeur de retour

Un objet {{JSxRef("Function")}}.

## Description

Une expression `function` est très similaire et a presque la même syntaxe qu'une [`déclaration de fonction`](/fr/docs/Web/JavaScript/Reference/Statements/function). La principale différence entre une expression `function` et une déclaration de fonction est le _nom de la fonction_, qui peut être omis dans les expressions `function` pour créer des fonctions _anonymes_. Une expression `function` peut être utilisée comme {{Glossary("IIFE")}} (<i lang="en">Immediately Invoked Function Expression</i>) qui s'exécute dès qu'elle est définie. Consultez également le chapitre sur les [fonctions](/fr/docs/Web/JavaScript/Reference/Functions) pour plus d'informations.

### Remontée des expressions de fonction

Les expressions de fonction en JavaScript ne sont pas remontées (<i lang="en">hoisted</i> en anglais) (à la différence des [déclarations de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function#remontée)). Il est impossible d'utiliser une expression de fonction avant de l'avoir créée&nbsp;:

```js
console.log(nonRemontee); // undefined
// Même si le nom de la variable est remonté,
// la définition ne l'est pas. donc c'est undefined.
nonRemontee(); // TypeError: nonRemontee is not a function

var nonRemontee = function () {
  console.log("truc");
};
```

### Expression de fonction nommée

Si vous souhaitez faire référence à la fonction actuelle à l'intérieur du corps de la fonction, vous devez créer une expression de fonction nommée. Ce nom est alors local uniquement au corps de la fonction (portée). Cela permet d'éviter d'utiliser la propriété obsolète {{JSxRef("Functions/arguments/callee", "arguments.callee")}} pour appeler la fonction de manière récursive.

```js
const math = {
  factorial: function factorial(n) {
    console.log(n);
    if (n <= 1) {
      return 1;
    }
    return n * factorial(n - 1);
  },
};

math.factorial(3); // 3;2;1;
```

Si une expression de fonction est nommée, la propriété [`name`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/name) de la fonction est définie sur ce nom, au lieu du nom implicite déduit de la syntaxe (comme la variable à laquelle la fonction est affectée).

Contrairement aux déclarations, le nom des expressions de fonction est en lecture seule.

```js
"use strict";

function toto() {
  toto = 1;
}
toto();
console.log(toto); // 1
(function toto() {
  toto = 1; // TypeError: Assignment to constant variable.
})();
```

## Exemples

### Utiliser une expression de fonction

L'exemple suivant définit une fonction non nommée et l'affecte à `x`. La fonction retourne le carré de son argument&nbsp;:

```js
const x = function (y) {
  return y * y;
};
```

### Utiliser une fonction comme rappel

Plus couramment, elle est utilisée comme {{Glossary("Callback_function", "fonction de rappel")}}&nbsp;:

```js
button.addEventListener("click", function (event) {
  console.log("le bouton est cliqué !");
});
```

### Utiliser une expression de fonction immédiatement invoquée (IIFE)

Les {{Glossary("IIFE")}} sont un modèle courant utilisé pour exécuter un nombre arbitraire d'instructions dans leur propre portée (et éventuellement retourner une valeur), dans un emplacement qui nécessite une seule expression. De nombreux cas d'utilisation traditionnels des IIFE ont été rendus obsolètes par de nouvelles fonctionnalités de syntaxe telles que les [modules](/fr/docs/Web/JavaScript/Guide/Modules) et les [déclarations à portée de bloc](/fr/docs/Web/JavaScript/Reference/Statements/let). Les IIFE eux-mêmes sont désormais plus couramment écrits avec des [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions), mais l'idée reste la même. En général, les IIFE ressemblent à ceci&nbsp;:

```js
// IIFE standard
(function () {
  // instructions…
})();

// IIFE avec des arguments
(function (a, b) {
  console.log(a + b);
})(1, 2); // journalise 3

// IIFE utilisé pour initialiser une variable
const valeur = (() => {
  const valeurAleatoire = Math.random();
  if (valeurAleatoire > 0.5) {
    return "pile";
  }
  return "face";
})();
```

Ici, nous présentons plusieurs cas d'utilisation avec des exemples.

### Éviter de polluer l'espace de noms global dans le code de script

La portée de niveau supérieur de tous les scripts est partagée, ce qui peut inclure de nombreuses fonctions et variables globales provenant de différents fichiers. Pour éviter les conflits de noms, il est important de limiter le nombre de noms déclarés globalement (c'est grandement atténué dans les [modules](/fr/docs/Web/JavaScript/Guide/Modules#philosophie_du_module), mais parfois, limiter la portée des variables temporaires est encore utile, surtout lorsque le fichier est très long). Si nous avons du code d'initialisation que nous n'avons pas besoin d'utiliser à nouveau, nous pourrions utiliser le modèle IIFE, ce qui est préférable à l'utilisation d'une déclaration de fonction ou d'une expression de fonction, car cela garantit que le code n'est exécuté qu'ici et une seule fois.

```js
// script de niveau supérieur (pas un module)

var variableGlobale = (() => {
  // du code d'initialisation
  let premiereVariable = quelqueChose();
  let secondeVariable = quelqueChoseAutre();
  return premiereVariable + secondeVariable;
})();

// premiereVariable et secondeVariable ne peuvent pas être accessibles en dehors du corps de la fonction.
```

### Le modèle de module

Nous utilisons également les IIFE pour créer des variables et des méthodes privées et publiques. Pour une utilisation plus sophistiquée du modèle de module et d'autres utilisations des IIFE, vous pouvez consulter le livre Learning JavaScript Design Patterns d'Addy Osmani.

```js
const effectuerUnRetrait = (solde) =>
  ((copieDuSolde) => {
    let solde = copieDuSolde; // Cette variable est privée
    const faireDeMauvaisesChoses = () => {
      console.log("Je vais faire de mauvaises choses avec votre argent");
    };
    faireDeMauvaisesChoses();
    return {
      retirer(montant) {
        if (solde >= montant) {
          solde -= montant;
          return solde;
        }
        return "Argent insuffisant";
      },
    };
  })(solde);

const premierCompte = effectuerUnRetrait(100); // "Je vais faire de mauvaises choses avec votre argent"
console.log(premierCompte.solde); // undefined
console.log(premierCompte.retirer(20)); // 80
console.log(premierCompte.retirer(30)); // 50
console.log(premierCompte.faireDeMauvaisesChoses); // undefined ; cette méthode est privée
const secondCompte = effectuerUnRetrait(20); // "Je vais faire de mauvaises choses avec votre argent"
console.log(secondCompte.retirer(30)); // "Argent insuffisant"
console.log(secondCompte.retirer(20)); // 0
```

### Boucle `for` avec `var` avant ES6

Nous pouvons voir l'utilisation suivante des IIFE dans certains anciens codes, avant l'introduction des déclarations `let` et `const` à portée de bloc. Avec l'instruction `var`, nous n'avons que des portées de fonction et la portée globale.
Supposons que nous voulons créer 2 boutons avec les étiquettes «&nbsp;Bouton 0&nbsp;» et «&nbsp;Bouton 1&nbsp;», et lorsque nous cliquons dessus, nous voulons qu'ils affichent 0 et 1. Le code suivant ne fonctionne pas&nbsp;:

```js
for (var i = 0; i < 2; i++) {
  const bouton = document.createElement("button");
  bouton.innerText = `Bouton ${i}`;
  bouton.onclick = function () {
    console.log(i);
  };
  document.body.appendChild(bouton);
}
console.log(i); // 2
```

Lorsqu'ils sont cliqué, les deux boutons affichent `2`, car `i` est global, avec la dernière valeur étant `2`. Pour résoudre ce problème avant ES6, nous pourrions utiliser le modèle IIFE&nbsp;:

```js
for (var i = 0; i < 2; i++) {
  const bouton = document.createElement("button");
  bouton.innerText = `Bouton ${i}`;
  bouton.onclick = (function (copyOfI) {
    return function () {
      console.log(copyOfI);
    };
  })(i);
  document.body.appendChild(bouton);
}
console.log(i); // 2
```

Lorsqu'ils sont cliqué, les boutons 0 et 1 affichent `0` et `1`. La variable `i` est définie globalement. En utilisant l'instruction `let`, nous pourrions faire ceci&nbsp;:

```js
for (let i = 0; i < 2; i++) {
  const bouton = document.createElement("button");
  bouton.innerText = `Bouton ${i}`;
  bouton.onclick = function () {
    console.log(i);
  };
  document.body.appendChild(bouton);
}
console.log(i); // Uncaught ReferenceError: i is not defined.
```

Lorsqu'ils sont cliqué, ces boutons affichent 0 et 1.

### Contrôler le flux d'exécution dans les positions d'expression

Les IIFE nous permettent d'utiliser des constructions de langage telles que `switch` dans une expression.

```js
unObjet.property = (() => {
  switch (uneVariable) {
    case 0:
      return "zero";
    case 1:
      return "un";
    default:
      return "inconnu";
  }
})();
```

Cette approche peut être particulièrement utile dans les scénarios où vous souhaitez rendre une variable `const`, mais êtes obligé d'utiliser `let` ou `var` lors de l'initialisation&nbsp;:

```js
let seulementAffecteUneFois;
try {
  seulementAffecteUneFois = uneFonctionQuiPeutLeverEchouer();
} catch (e) {
  seulementAffecteUneFois = null;
}
```

En utilisant les IIFE, nous pouvons rendre la variable `const`&nbsp;:

```js
const seulementAffecteUneFois = (() => {
  try {
    return uneFonctionQuiPeutLeverEchouer();
  } catch (e) {
    return null;
  }
})();
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- La déclaration {{JSxRef("Statements/function", "function")}}
- L'objet natif {{JSxRef("Function")}}
- {{JSxRef("Functions/Arrow_functions", "Les fonctions fléchées", "", 1)}}
