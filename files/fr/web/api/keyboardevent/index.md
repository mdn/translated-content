---
title: KeyboardEvent
slug: Web/API/KeyboardEvent
l10n:
  sourceCommit: 976891fb78ba24cb4ac6e58ae8a903b20eae4337
---

{{APIRef("UI Events")}}

Les objets **`KeyboardEvent`** décrivent l'interaction d'un·e utilisateur·ice avec le clavier&nbsp;; chaque évènement décrit une seule interaction entre l'utilisateur·ice et une touche (ou une combinaison d'une touche avec des touches modificateurs) sur le clavier. Le type d'évènement ({{DOMxRef("Element/keydown_event", "keydown")}}, {{DOMxRef("Element/keypress_event", "keypress")}}, ou {{DOMxRef("Element/keyup_event", "keyup")}}) identifie quel type d'activité clavier s'est produit.

> [!NOTE]
> Les évènements `KeyboardEvent` indiquent uniquement quelle interaction l'utilisateur·ice a eue avec une touche du clavier à un niveau bas, sans fournir de signification contextuelle à cette interaction. Lorsque vous devez gérer une saisie de texte, utilisez l'évènement {{DOMxRef("Element/input_event", "input")}} à la place. Les évènements clavier peuvent ne pas être déclenchés si l'utilisateur·ice utilise un autre moyen de saisie de texte, comme un système d'écriture manuscrite sur une tablette ou une tablette graphique.

{{InheritanceDiagram}}

## Constructeur

- {{DOMxRef("KeyboardEvent.KeyboardEvent", "KeyboardEvent()")}}
  - : Crée un nouvel objet `KeyboardEvent`.

## Constantes

L'interface `KeyboardEvent` définit les constantes suivantes.

### Dispositions du clavier

Les constantes suivantes identifient la partie du clavier d'où provient l'évènement de touche. Elles sont accessibles sous la forme `KeyboardEvent.DOM_KEY_LOCATION_STANDARD` et ainsi de suite.

<table class="standard-table">
  <caption>
    Identifiants de disposition du clavier
  </caption>
  <thead>
    <tr>
      <th scope="col">Constante</th>
      <th scope="col">Valeur</th>
      <th scope="col">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>DOM_KEY_LOCATION_STANDARD</code></td>
      <td>0x00</td>
      <td>
        <p>
          La touche décrite par l'évènement n'est pas identifiée comme étant située dans une zone particulière du clavier&nbsp;; elle n'est pas située sur le pavé numérique (sauf s'il s'agit de la touche <kbd>Verr Num</kbd>), et pour les touches qui sont dupliquées sur les côtés gauche et droit du clavier, la touche n'est, pour une raison quelconque, pas associée à cet emplacement.
        </p>
        <p>
          Par exemple, les touches alphanumériques sur le clavier standard PC 101 US, la touche <kbd>Verr Num</kbd> et la barre d'espace.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>DOM_KEY_LOCATION_LEFT</code></td>
      <td>0x01</td>
      <td>
        <p>
          La touche peut exister à plusieurs endroits sur le clavier et, dans ce cas, elle se trouve sur le côté gauche du clavier.
        </p>
        <p>
          Par exemple, la touche <kbd>Ctrl</kbd> gauche, la touche <kbd>Commande</kbd> gauche sur un clavier Macintosh, ou la touche <kbd>Maj</kbd> gauche.
        </p>
      </td>
    </tr>
    <tr>
      <td><code>DOM_KEY_LOCATION_RIGHT</code></td>
      <td>0x02</td>
      <td>
        <p>
          La touche peut exister à plusieurs endroits sur le clavier et, dans ce cas, elle se trouve sur le côté droit du clavier.
        </p>
        <p>
          Par exemple, la touche <kbd>Maj</kbd> droite et la touche <kbd>Alt</kbd> droite (Option sur un clavier Macintosh).
        </p>
      </td>
    </tr>
    <tr>
      <td><code>DOM_KEY_LOCATION_NUMPAD</code></td>
      <td>0x03</td>
      <td>
        <p>
          La touche est située sur le pavé numérique, ou est une touche virtuelle associée au pavé numérique s'il existe plusieurs endroits d'où la touche peut provenir. La touche <kbd>Verr Num</kbd> ne fait pas partie de ce groupe et est toujours codée avec la disposition <code>DOM_KEY_LOCATION_STANDARD</code>.
        </p>
        <p>
          Par exemple, les chiffres du pavé numérique, la touche <kbd>Entrée</kbd> du pavé numérique et le point décimal du pavé numérique.
        </p>
      </td>
    </tr>
  </tbody>
</table>

## Propriétés d'instance

_Cette interface hérite également des propriétés de ses ancêtres {{DOMxRef("UIEvent")}} et {{DOMxRef("Event")}}._

- {{DOMxRef("KeyboardEvent.altKey")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si la touche <kbd>Alt</kbd> (<kbd>Option</kbd> ou <kbd>⌥</kbd> sur macOS) était active lorsque l'évènement clavier a été généré.

- {{DOMxRef("KeyboardEvent.code")}} {{ReadOnlyInline}}
  - : Retourne une chaîne de caractères avec la valeur du code de la touche physique représentée par l'évènement.

    > [!WARNING]
    > Cela ignore la disposition du clavier de l'utilisateur·ice, donc si l'utilisateur·ice appuie sur la touche à la position «&nbsp;Y&nbsp;» dans une disposition de clavier QWERTY (près du milieu de la rangée au-dessus de la rangée de base), cela retourne toujours «&nbsp;KeyY&nbsp;», même si l'utilisateur·ice a un clavier QWERTZ (ce qui signifie que l'utilisateur·ice s'attend à un «&nbsp;Z&nbsp;» et toutes les autres propriétés indiquent un «&nbsp;Z&nbsp;») ou une disposition de clavier Dvorak (où l'utilisateur·ice s'attend à un «&nbsp;F&nbsp;»). Si vous voulez afficher les frappes correctes à l'utilisateur·ice, vous pouvez utiliser {{DOMxRef("Keyboard.getLayoutMap()")}}.

- {{DOMxRef("KeyboardEvent.ctrlKey")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si la touche <kbd>Ctrl</kbd> est active lorsque l'évènement clavier a été généré.

- {{DOMxRef("KeyboardEvent.isComposing")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si l'évènement est déclenché après `compositionstart` et avant `compositionend`.
- {{DOMxRef("KeyboardEvent.key")}} {{ReadOnlyInline}}
  - : Retourne une chaîne de caractères représentant la valeur de la touche représentée par l'évènement.
- {{DOMxRef("KeyboardEvent.location")}} {{ReadOnlyInline}}
  - : Retourne un nombre représentant l'emplacement de la touche sur le clavier ou un autre périphérique d'entrée. Une liste des constantes identifiant les emplacements est présentée ci-dessus dans [Dispositions du clavier](#dispositions_du_clavier).
- {{DOMxRef("KeyboardEvent.metaKey")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si la touche <kbd>Meta</kbd> (sur les claviers Mac, la touche <kbd>⌘ Command</kbd>&nbsp;; sur les claviers Windows, la touche Windows (<kbd>⊞</kbd>)) est active lorsque l'évènement clavier a été généré.

- {{DOMxRef("KeyboardEvent.repeat")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si la touche est maintenue enfoncée de telle sorte qu'elle se répète automatiquement.
- {{DOMxRef("KeyboardEvent.shiftKey")}} {{ReadOnlyInline}}
  - : Retourne une valeur booléenne qui est `true` si la touche <kbd>Maj</kbd> est active lorsque l'évènement clavier a été généré.

### Propriétés obsolètes

- {{DOMxRef("KeyboardEvent.charCode")}} {{Deprecated_Inline}} {{ReadOnlyInline}}
  - : Retourne un nombre représentant le numéro de référence Unicode de la touche&nbsp;; cette propriété n'est utilisée que par l'évènement `keypress`. Pour les touches dont la propriété `char` contient plusieurs caractères, il s'agit de la valeur Unicode du premier caractère de cette propriété. Dans Firefox 26, cela retourne les codes pour les caractères imprimables.

- {{DOMxRef("KeyboardEvent.keyCode")}} {{Deprecated_Inline}} {{ReadOnlyInline}}
  - : Retourne un nombre représentant un code numérique dépendant du système et de l'implémentation identifiant la valeur non modifiée de la touche enfoncée.

- {{DOMxRef("KeyboardEvent.keyIdentifier")}} {{Non-standard_Inline}} {{Deprecated_Inline}} {{ReadOnlyInline}}
  - : Cette propriété n'est pas standard et est obsolète au profit de {{DOMxRef("KeyboardEvent.key")}}. Elle faisait partie d'une ancienne version des évènements DOM de niveau 3.

## Méthodes d'instance

_Cette interface hérite également des méthodes de ses ancêtres {{DOMxRef("UIEvent")}} et {{DOMxRef("Event")}}._

- {{DOMxRef("KeyboardEvent.getModifierState()")}}
  - : Retourne une valeur booléenne qui indique si une touche de modification telle que <kbd>Alt</kbd>, <kbd>Maj</kbd>, <kbd>Ctrl</kbd> ou <kbd>Meta</kbd> est enfoncée lorsque l'évènement a été généré.

### Méthodes obsolètes

- {{DOMxRef("KeyboardEvent.initKeyboardEvent()")}} {{Deprecated_Inline}}
  - : Initialise un objet `KeyboardEvent`. Cette méthode est désormais obsolète. Vous devez plutôt utiliser le constructeur {{DOMxRef("KeyboardEvent.KeyboardEvent", "KeyboardEvent()")}}.

## Évènements

Les évènements suivants sont basés sur le type `KeyboardEvent`. Dans la liste ci-dessous, chaque évènement retourne à la documentation du gestionnaire `Element` pour l'évènement, ce qui s'applique généralement à tous les destinataires, y compris {{DOMxRef("Element")}}, {{DOMxRef("Document")}}, et {{DOMxRef("Window")}}.

- {{DOMxRef("Element.keydown_event", "keydown")}}
  - : Une touche a été enfoncée.
- {{DOMxRef("Element.keyup_event", "keyup")}}
  - : Une touche a été relâchée.

### Évènements obsolètes

- {{DOMxRef("Element.keypress_event", "keypress")}} {{Deprecated_Inline}}
  - : Une touche qui produit normalement une valeur de caractère a été enfoncée. Cet évènement dépend fortement du périphérique et est obsolète. Vous ne devez pas l'utiliser.

## Notes d'utilisation

Il existe trois types d'évènements clavier&nbsp;: {{DOMxRef("Element/keydown_event", "keydown")}}, {{DOMxRef("Element/keypress_event", "keypress")}}, et {{DOMxRef("Element/keyup_event", "keyup")}}. Pour la plupart des touches, Gecko envoie une séquence d'évènements clavier comme suit&nbsp;:

1. Lorsqu'une touche est enfoncée pour la première fois, l'évènement `keydown` est envoyé.
2. Si la touche n'est pas une touche de modification, l'évènement `keypress` est envoyé.
3. Lorsque l'utilisateur·ice relâche la touche, l'évènement `keyup` est envoyé.

### Cas particuliers

Certaines touches changent l'état d'un voyant indicateur&nbsp;: il s'agit notamment des touches <kbd>Verr Maj</kbd>, <kbd>Verr Num</kbd> et <kbd>Arrêt Défil</kbd>. Sous Windows et Linux, ces touches n'envoient que les évènements `keydown` et `keyup`.

> [!NOTE]
> Sur Linux, Firefox 12 et les versions antérieures envoyaient également l'évènement `keypress` pour ces touches.

Cependant, une limitation du modèle d'évènements de macOS fait que la touche <kbd>Verr Maj</kbd> n'envoie que l'évènement `keydown`. La touche <kbd>Verr Num</kbd> était prise en charge sur certains anciens modèles de portables (modèles de 2007 et antérieurs), mais depuis, macOS ne prend plus en charge la touche <kbd>Verr Num</kbd>, même sur les claviers externes. Sur les anciens MacBook avec une touche <kbd>Verr Num</kbd>, cette touche ne génère aucun évènement clavier. Gecko prend en charge la touche <kbd>Arrêt Défil</kbd> si un clavier externe disposant d'une touche F14 est connecté. Dans certaines anciennes versions de Firefox, cette touche générait un évènement `keypress`&nbsp;; ce comportement incohérent était signalé dans le [bogue 602812 de Firefox <sup>(angl.)</sup>](https://bugzil.la/602812).

### Gérer la répétition automatique

Lorsqu'une touche est enfoncée et maintenue enfoncée, elle commence à se répéter automatiquement. Cela entraîne l'envoi d'une séquence d'évènements similaire à celle-ci&nbsp;:

1. `keydown`
2. `keypress`
3. `keydown`
4. `keypress`
5. <\<répété jusqu'à ce que l'utilisateur·ice relâche la touche>>
6. `keyup`

C'est ce que la spécification DOM Level 3 indique comme devant se produire. Il existe toutefois certaines mises en garde, comme décrit ci-dessous.

#### Répétition automatique dans certains environnements GTK tels qu'Ubuntu 9.4

Dans certains environnements basés sur GTK, la répétition automatique envoie automatiquement un évènement `keyup` natif pendant la répétition automatique, et il n'y a aucun moyen pour Gecko de savoir si une série de pressions de touches répétées est due à une répétition automatique ou non. Sur ces plateformes, une touche en répétition automatique génère donc la séquence d'évènements suivante&nbsp;:

1. `keydown`
2. `keypress`
3. `keyup`
4. `keydown`
5. `keypress`
6. `keyup`
7. <\<répété jusqu'à ce que l'utilisateur·ice relâche la touche>>
8. `keyup`

Dans ces environnements, malheureusement, il n'existe aucun moyen pour le contenu web de distinguer les touches en répétition automatique des touches simplement pressées de manière répétée.

## Exemples

```js
document.addEventListener("keydown", (event) => {
  const keyName = event.key;

  if (keyName === "Control") {
    // n'alerte pas lorsque seule la touche Contrôle est pressée.
    return;
  }

  if (event.ctrlKey) {
    // Même si event.key n'est pas 'Control' (par ex., 'a' est pressée),
    // event.ctrlKey peut être true si la touche Ctrl est pressée dans le même temps.
    alert(`Combinaison de ctrlKey + ${keyName}`);
  } else {
    alert(`Touche pressée ${keyName}`);
  }
});

document.addEventListener("keyup", (event) => {
  const keyName = event.key;

  // Dès que l'utilisateur·ice relâche la touche Ctrl, la touche n'est plus active.
  // Aussi event.ctrlKey est false.
  if (keyName === "Control") {
    alert("Touche Contrôle relâchée");
  }
});
```

## Spécifications

{{Specifications}}

La spécification de l'interface `KeyboardEvent` a traversé de nombreuses versions préliminaires, d'abord sous DOM Events Level 2 où elle a été abandonnée faute de consensus, puis sous DOM Events Level 3. Cela a conduit à la mise en œuvre de méthodes d'initialisation non standard, la première version DOM Events Level 2, `KeyboardEvent.initKeyEvent()` par les navigateurs Gecko et la première version DOM Events Level 3, {{DOMxRef("KeyboardEvent.initKeyboardEvent()")}} par d'autres. Les deux ont été remplacées par l'utilisation moderne d'un constructeur&nbsp;: {{DOMxRef("KeyboardEvent.KeyboardEvent", "KeyboardEvent()")}}.

## Compatibilité des navigateurs

{{Compat}}

### Notes de compatibilité

- À partir de Firefox 65, l'évènement `keypress` n'est plus déclenché pour les [touches non imprimables](/fr/docs/Web/API/KeyboardEvent/keyCode#non-printable_keys_function_keys) ([bogue Firefox 968056 <sup>(angl.)</sup>](https://bugzil.la/968056)), sauf pour la touche <kbd>Entrée</kbd>, et les combinaisons de touches <kbd>Maj</kbd> + <kbd>Entrée</kbd> et <kbd>Ctrl</kbd> + <kbd>Entrée</kbd> (ces exceptions ont été conservées pour des raisons de compatibilité entre navigateurs).

## Voir aussi

- La propriété {{DOMxRef("KeyboardEvent.code")}}.
- La propriété {{DOMxRef("KeyboardEvent.key")}}.
- La méthode {{DOMxRef("KeyboardEvent.getModifierState()")}}
