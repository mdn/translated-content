---
title: console
slug: Web/API/console
l10n:
  sourceCommit: 6c8fe847cba7ba4c85b003a21eb7e6d4005054e3
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

L'objet **`console`** fournit un accès à la console de débogage (par exemple, la [console web <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html) dans Firefox).

Les implémentations de l'API console peuvent différer selon les environnements d'exécution. En particulier, certaines méthodes de la console peuvent fonctionner différemment ou ne pas fonctionner du tout dans certains éditeurs en ligne et IDE. Pour observer le comportement décrit dans cette documentation, essayez les méthodes dans les outils de développement de votre navigateur, bien qu'il existe également des différences entre navigateurs.

```js
console.log("Erreur à l'ouverture du lien indiqué.");
```

## Méthodes d'instance

- {{DOMxRef("console/assert_static", "console.assert()")}}
  - : Journalise un message d'erreur dans la console si le premier argument est `false`.
- {{DOMxRef("console/clear_static", "console.clear()")}}
  - : Efface la console.
- {{DOMxRef("console/context_static", "console.context()")}} {{Non-standard_Inline}}
  - : Crée un nouveau contexte de console, un objet avec la plupart des méthodes `console` dont les messages sont associés à une étiquette optionnelle.
- {{DOMxRef("console/count_static", "console.count()")}}
  - : Journalise le nombre de fois que cette ligne a été appelée avec l'étiquette donnée.
- {{DOMxRef("console/countReset_static", "console.countReset()")}}
  - : Réinitialise la valeur du compteur avec l'étiquette donnée.
- {{DOMxRef("console/debug_static", "console.debug()")}}
  - : Rend un message dans la console avec le niveau de journalisation de débogage.
- {{DOMxRef("console/dir_static", "console.dir()")}}
  - : Affiche une liste interactive des propriétés d'un objet JavaScript donné. Cette liste permet d'utiliser les triangles de divulgation pour examiner le contenu des objets enfants.
- {{DOMxRef("console/dirxml_static", "console.dirxml()")}}
  - : Affiche une représentation sous forme d'élément XML/HTML de l'objet donné si possible, ou la vue Objet JavaScript si cela n'est pas possible.
- {{DOMxRef("console/error_static", "console.error()")}}
  - : Rend un message dans la console avec le niveau de journalisation d'erreur.
- `console.exception()` {{Non-standard_Inline}} {{Deprecated_Inline}}
  - : Un alias de `console.error()`.
- {{DOMxRef("console/group_static", "console.group()")}}
  - : Crée un nouveau [groupe](#utiliser_des_groupes_dans_la_console) en incise, en indentant d'un niveau supplémentaire toutes les sorties suivantes. Pour revenir au niveau précédent, appelez `console.groupEnd()`.
- {{DOMxRef("console/groupCollapsed_static", "console.groupCollapsed()")}}
  - : Crée un nouveau [groupe](#utiliser_des_groupes_dans_la_console) en incise, en indentant d'un niveau supplémentaire toutes les sorties suivantes. Toutefois, contrairement à `console.group()`, ce groupe commence replié et nécessite l'utilisation d'un bouton de divulgation pour être développé. Pour revenir au niveau précédent, appelez `console.groupEnd()`.
- {{DOMxRef("console/groupEnd_static", "console.groupEnd()")}}
  - : Quitte le [groupe](#utiliser_des_groupes_dans_la_console) en incise courant.
- {{DOMxRef("console/info_static", "console.info()")}}
  - : Rend un message dans la console avec le niveau de journalisation d'information.
- {{DOMxRef("console/log_static", "console.log()")}}
  - : Rend un message dans la console.
- {{DOMxRef("console/profile_static", "console.profile()")}} {{Non-standard_Inline}}
  - : Lance l'outil de profilage intégré au navigateur (par exemple, [l'outil de performance Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/performance/index.html)). Vous pouvez définir un nom facultatif pour le profil.
- {{DOMxRef("console/profileEnd_static", "console.profileEnd()")}} {{Non-standard_Inline}}
  - : Arrête l'outil de profilage. Vous pouvez consulter le profil obtenu dans l'outil de performance du navigateur (par exemple, [l'outil de performance Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/performance/index.html)).
- {{DOMxRef("console/table_static", "console.table()")}}
  - : Affiche des données tabulaires sous forme de tableau.
- {{DOMxRef("console/time_static", "console.time()")}}
  - : Lance un [chronomètre](#chronomètres) dont le nom est donné comme paramètre d'entrée. Jusqu'à 10 000 chronomètres simultanés peuvent être lancés sur une même page.
- {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}}
  - : Arrête le [chronomètre](#chronomètres) donné et journalise le temps écoulé en millisecondes depuis son lancement.
- {{DOMxRef("console/timeLog_static", "console.timeLog()")}}
  - : Journalise la valeur du [chronomètre](#chronomètres) donné dans la console.
- {{DOMxRef("console/timeStamp_static", "console.timeStamp()")}} {{Non-standard_Inline}}
  - : Ajoute un marqueur à un enregistrement de performance dans les outils de développement qui le prennent en charge. L'enregistrement et l'affichage dépendent du navigateur et de l'outil de profilage.
- {{DOMxRef("console/trace_static", "console.trace()")}}
  - : Rend une [trace de pile](#traces_de_piles_dappels).
- {{DOMxRef("console/warn_static", "console.warn()")}}
  - : Rend un message dans la console avec le niveau de journalisation d'avertissement.

## Exemples

### Rendre du texte dans la console

La fonctionnalité la plus couramment utilisée de la console est l'enregistrement de texte et d'autres données. Il existe plusieurs catégories de sorties que vous pouvez générer à l'aide des méthodes {{DOMxRef("console/log_static", "console.log()")}}, {{DOMxRef("console/info_static", "console.info()")}}, {{DOMxRef("console/warn_static", "console.warn()")}}, {{DOMxRef("console/error_static", "console.error()")}} ou {{DOMxRef("console/debug_static", "console.debug()")}}. Chacune d'entre elles génère un affichage différent dans le journal, et vous pouvez utiliser les commandes de filtrage fournies par votre navigateur pour n'afficher que les types d'informations qui vous intéressent.

Il existe deux façons d'utiliser chacune de ces méthodes d'affichage&nbsp;:

- Passer un nombre variable d'arguments dont les représentations sous forme de chaînes de caractères sont concaténées en une seule chaîne de caractères, puis affichées dans la console.
- Passer une chaîne de caractères contenant zéro ou plusieurs chaînes de caractère de substitution, suivies d'un nombre variable d'arguments destinés à les remplacer.

#### Rendre un objet simple

La manière la plus simple d'utiliser les méthodes de journalisation est d'afficher un seul objet&nbsp;:

```js
const unObjet = { str: "Du texte", id: 5 };
console.log(unObjet);
```

Le résultat dans la console ressemble à&nbsp;:

```plain
{str:"Du texte", id:5}
```

Le navigateur affiche autant d'informations sur l'objet qu'il le peut et qu'il le souhaite. Par exemple, l'état privé de l'objet peut également être affiché. Certains types d'objets, tels que les éléments DOM ou les fonctions, peuvent également être affichés de manière spéciale.

#### Créer un instantané d'objets

Les informations sur un objet sont récupérées de manière paresseuse. Cela signifie que le message de journal affiche le contenu d'un objet au moment où il est consulté pour la première fois, et non au moment où il a été enregistré. Par exemple&nbsp;:

```js
const obj = {};
console.log(obj);
obj.prop = 123;
```

Cela affiche `{}`. Cependant, si vous développez les détails de l'objet, vous voyez `prop: 123`.

Si vous mutez votre objet et souhaitez empêcher la mise à jour des informations enregistrées, vous pouvez [cloner profondément](/fr/docs/Glossary/Deep_copy) l'objet avant de l'enregistrer. Une méthode courante consiste à utiliser {{JSxRef("JSON.stringify()")}} puis {{JSxRef("JSON.parse()")}}&nbsp;:

```js
console.log(JSON.parse(JSON.stringify(obj)));
```

Il existe d'autres alternatives qui fonctionnent dans les navigateurs, telles que {{DOMxRef("Window.structuredClone", "structuredClone()")}}, qui sont plus efficaces pour cloner différents types d'objet.

#### Rendre plusieurs objets

Vous pouvez également afficher plusieurs objets en les indiquant lors de l'appel à la méthode de journalisation, comme ceci&nbsp;:

```js
const voiture = "Peugeot 404";
const unObjet = { str: "Du texte", id: 5 };
console.info(
  "Ma première voiture était une ",
  voiture,
  ". L'objet est :",
  unObjet,
);
```

Le résultat ressemble à ceci&nbsp;:

```plain
Ma première voiture était une Peugeot 404. L'objet est : {str:"Du texte", id:5}
```

#### Utiliser les substitutions de chaînes de caractères

Le premier paramètre des méthodes de journalisation peut être une chaîne de caractères contenant zéro substitution de chaîne de caractères ou plus. Chaque substitution de chaîne de caractères est remplacée par la valeur correspondante de l'argument.

- `%o`
  - : Rend un objet JavaScript dans le style de mise en forme «&nbsp;le plus utile possible&nbsp;», les éléments DOM pouvant par exemple être affichés de la même manière que dans l'inspecteur d'éléments.
- `%O`
  - : Rend un objet JavaScript dans le style de mise en forme «&nbsp;générique des objets JavaScript&nbsp;», généralement sous la forme d'une arborescence développable. Cela ressemble à {{DOMxRef("console/dir_static", "console.dir()")}}.
- `%d` ou `%i`
  - : Rend un entier.
- `%s`
  - : Rend une chaîne de caractères.
- `%f`
  - : Rend une valeur à virgule flottante.
- `%c`
  - : Applique des règles de mise en forme CSS à tout le texte suivant. Voir [Mettre en forme la sortie de la console](#mettre_en_forme_la_sortie_de_la_console).

Certains navigateurs peuvent implémenter des spécificateurs de format supplémentaires. Par exemple, Safari et Firefox prennent en charge la mise en forme de précision de style C `%.<precision>f`. Par exemple, `console.log("Foo %.2f", 1.1)` rend le nombre avec 2 décimales&nbsp;: `Foo 1.10`, tandis que `console.log("Foo %.2d", 1.1)` rend le nombre avec deux chiffres significatifs précédés d'un 0&nbsp;: `Foo 01`.

Chacune de ces méthodes prend l'argument suivant après la chaîne de caractères de format dans la liste des paramètres. Par exemple&nbsp;:

```js
for (let i = 0; i < 5; i++) {
  console.log("Bonjour, %s. Vous m'avez appelé %d fois.", "Olivier", i + 1);
}
```

Le résultat ressemble à ceci&nbsp;:

```plain
Bonjour, Olivier. Vous m'avez appelé 1 fois.
Bonjour, Olivier. Vous m'avez appelé 2 fois.
Bonjour, Olivier. Vous m'avez appelé 3 fois.
Bonjour, Olivier. Vous m'avez appelé 4 fois.
Bonjour, Olivier. Vous m'avez appelé 5 fois.
```

#### Mettre en forme la sortie de la console

Vous pouvez utiliser la directive `%c` pour appliquer une mise en forme CSS à la sortie de la console&nbsp;:

<!-- cSpell:ignore cmessage -->

```js
console.log(
  "Voici mon %cmessage super stylé.",
  "color: yellow; font-style: italic; background-color: blue;padding: 2px",
);
```

Le texte situé avant la directive n'est pas affecté, mais le texte situé après la directive est mis en forme à l'aide des déclarations CSS du paramètre.

![Texte mis en forme dans la console de Firefox](css-styling.png)

Vous pouvez utiliser `%c` plusieurs fois&nbsp;:

<!-- cSpell:ignore corange cred -->

```js
console.log(
  "Utilisation de plusieurs styles : %cred %corange",
  "color: red",
  "color: orange",
  "Un message non mis en forme",
);
```

Les propriétés utilisables avec la syntaxe `%c` sont les suivantes (au moins dans Firefox — elles peuvent différer dans d'autres navigateurs)&nbsp;:

- {{CSSxRef("background")}} et ses propriétés détaillées correspondantes
- {{CSSxRef("border")}} et ses propriétés détaillées correspondantes
- {{CSSxRef("border-radius")}}
- {{CSSxRef("box-decoration-break")}}
- {{CSSxRef("box-shadow")}}
- {{CSSxRef("clear")}} et {{CSSxRef("float")}}
- {{CSSxRef("color")}}
- {{CSSxRef("cursor")}}
- {{CSSxRef("display")}}
- {{CSSxRef("font")}} et ses propriétés détaillées correspondantes
- {{CSSxRef("line-height")}}
- {{CSSxRef("margin")}}
- {{CSSxRef("outline")}} et ses propriétés détaillées correspondantes
- {{CSSxRef("padding")}}
- Les propriétés `text-*` comme {{CSSxRef("text-transform")}}
- {{CSSxRef("white-space")}}
- {{CSSxRef("word-spacing")}} et {{CSSxRef("word-break")}}
- {{CSSxRef("writing-mode")}}

> [!NOTE]
> Chaque message de la console se comporte par défaut comme un élément en incise. Si vous voulez que des propriétés telles que `padding`, `margin`, etc. aient un effet, vous pouvez définir la propriété `display` sur `display: inline-block`.

> [!NOTE]
> Dans le but de prendre en charge à la fois les thèmes clairs et sombres, {{CSSxRef("color_value/light-dark")}} peut être utilisé lors de la spécification des couleurs&nbsp;; par exemple&nbsp;: `color: light-dark(#D00000, #FF4040);`

### Utiliser des groupes dans la console

Vous pouvez utiliser des groupes imbriqués pour aider à organiser votre résultat en combinant visuellement les éléments associés. Pour créer un nouveau bloc imbriqué, appelez `console.group()`. La méthode `console.groupCollapsed()` est similaire mais crée le nouveau bloc replié, nécessitant l'utilisation d'un bouton de divulgation pour l'ouvrir afin de le lire.

Pour quitter le groupe courant, appelez `console.groupEnd()`. Par exemple, avec ce code&nbsp;:

```js
console.log("Il s'agit du niveau extérieur");
console.group("Premier groupe");
console.log("Dans le premier groupe");
console.group("Second groupe");
console.log("Dans le second groupe");
console.warn("Toujours dans le second groupe");
console.groupEnd();
console.log("De retour au premier groupe");
console.groupEnd();
console.debug("De retour au niveau extérieur");
```

Le résultat ressemble à ceci&nbsp;:

![Démonstration des groupes imbriqués dans la console Firefox](console_groups_demo.png)

### Chronomètres

Vous pouvez lancer un chronomètre pour calculer la durée d'une opération donnée. Pour en lancer un, appelez la méthode `console.time()` et donnez-lui un nom comme seul paramètre. Pour arrêter le chronomètre et obtenir le temps écoulé en millisecondes, appelez simplement la méthode `console.timeEnd()` en passant une fois de plus le nom du chronomètre comme paramètre. Jusqu'à 10 000 chronomètres peuvent être lancés simultanément sur une même page.

Par exemple, avec ce code&nbsp;:

```js
console.time("temps de réponse");
alert("Cliquez pour continuer");
console.timeLog("temps de réponse");
alert("Faire un tas d'autres choses…");
console.timeEnd("temps de réponse");
```

Journalise le temps nécessaire à l'utilisateur·ice pour fermer la fenêtre bloquante, journalise ce temps dans la console, attend que l'utilisateur·ice ferme la seconde fenêtre bloquante, puis journalise le temps final dans la console&nbsp;:

![Chronométrage dans la console Firefox](console-timelog.png)

Le nom du chronomètre s'affiche aussi bien au démarrage qu'à l'arrêt de celui-ci.

### Traces de piles d'appels

L'objet console prend aussi en charge l'affichage d'une trace de pile&nbsp;; cela affiche le chemin d'appel suivi pour atteindre le point où vous appelez {{DOMxRef("console/trace_static", "console.trace()")}}. Avec du code comme ceci&nbsp;:

```js
function toto() {
  function truc() {
    console.trace();
  }
  truc();
}

toto();
```

Le résultat dans la console ressemble à ceci&nbsp;:

![Trace de pile dans la console Firefox](api-trace2.png)

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les outils de développement de Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/index.html)
- [La console Web <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html) — comment la console Web dans Firefox gère les appels à l'API console
- [about:debugging <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/index.html) — comment voir la sortie de la console lorsque la cible de débogage est un appareil mobile
- [Les outils de développement de Google Chrome <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/)
- [Les outils de développement de Microsoft Edge <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/archive/microsoft-edge/legacy/developer/)
- [L'inspecteur web de Safari <sup>(angl.)</sup>](https://developer.apple.com/library/archive/documentation/AppleApplications/Conceptual/Safari_Developer_Guide/Console/Console.html)
