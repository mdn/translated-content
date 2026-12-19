---
title: Rendre les PWA installables
slug: Web/Progressive_web_apps/Guides/Making_PWAs_installable
page-type: guide
sidebar: pwasidebar
---

L'un des aspects caractéristiques d'une PWA est que le navigateur peut proposer son installation et qu'elle peut être traitée comme une application propre à la plateforme. Une fois installée, une PWA apparaît sur l'appareil avec sa propre icône sur l'écran d'accueil. Il est possible de la lancer directement depuis le système d'exploitation, dans une fenêtre distincte (plutôt que dans un onglet du navigateur), comme n'importe quelle application autonome. Pour rendre une application web [installable](#installabilité), il faut suivre quelques étapes. Elle pourra ensuite être [installée depuis l'interface du site](#installation-depuis-linterface-du-site) et [depuis celle du navigateur](#installation-depuis-linterface-du-navigateur), ou empaquetée et [proposée dans une boutique d'applications](#installation-depuis-une-boutique-dapplications).

Ce guide présente les principaux aspects de l'installation des PWA et résume les différentes options d'installation.

## Installabilité

Pour qu'un navigateur compatible propose l'installation d'une application web, celle-ci doit satisfaire à certaines exigences techniques. On peut considérer ces exigences comme le minimum requis pour qu'une application web soit une PWA.

> [!NOTE]
> Bien que les service workers ne soient pas indispensables à l'installabilité d'une PWA, de nombreuses PWA les utilisent pour proposer une expérience hors ligne.
> Consultez le tutoriel [CycleTracker : les service workers](/fr/docs/Web/Progressive_web_apps/Tutorials/CycleTracker/Service_workers) pour en savoir plus.

### Le manifeste d'application web

Un manifeste d'application web est un fichier JSON qui indique au navigateur comment la PWA doit apparaître sur l'appareil et comment elle doit se comporter. Pour être une PWA, une application web doit être installable ; pour être installable, elle doit inclure un manifeste.

Le manifeste est inclus dans le code HTML de l'application à l'aide d'un élément {{HTMLElement("link")}} :

```html
<!doctype html>
<html lang="fr">
  <head>
    <link rel="manifest" href="manifest.json" />
    <!-- ... -->
  </head>
  <body></body>
</html>
```

Si la PWA comporte plusieurs pages, chacune d'elles doit référencer le manifeste de cette manière.

Le manifeste contient un unique objet JSON composé de plusieurs membres, chacun définissant un aspect de l'apparence ou du comportement de la PWA. Voici un manifeste minimal qui ne contient que deux membres : `"name"` et `"icons"`.

```json
{
  "name": "My PWA",
  "icons": [
    {
      "src": "icons/512.png",
      "type": "image/png",
      "sizes": "512x512"
    }
  ]
}
```

> [!NOTE]
> Chrome sur ordinateur et Android, Safari sur ordinateur et Edge sur ordinateur permettent aussi d'installer n'importe quel site web en tant qu'application, qu'il possède ou non un fichier manifeste. Toutefois, les sites sans manifeste ne sont pas considérés comme des PWA et présentent plusieurs inconvénients. Il est préférable d'inclure un manifeste : davantage de navigateurs pourront installer l'application, l'interface du navigateur et celle du site pourront proposer des mécanismes d'installation plus intuitifs, et les développeurs pourront personnaliser le comportement de l'installation.

#### Membres obligatoires du manifeste

Les navigateurs basés sur Chromium, dont Google Chrome, Samsung Internet et Microsoft Edge, exigent que le manifeste contienne les membres suivants :

- [`name`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/name) ou [`short_name`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/short_name)
- [`icons`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/icons) doit contenir une icône de 192 px et une icône de 512 px
- [`start_url`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)
- [`display`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/display) et/ou [`display_override`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/display_override)
- [`prefer_related_applications`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/prefer_related_applications) doit être défini à `false` ou être absent

Même si ce n'est pas obligatoire, il est recommandé d'indiquer un membre [`id`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/id) dans le manifeste. Consultez la page [Toujours inclure un `id`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/id#always_include_an_id).

Pour une description complète de chaque membre, consultez la référence du [manifeste d'application web](/fr/docs/Web/Progressive_web_apps/Manifest).

### HTTPS, localhost ou une adresse de bouclage sont nécessaires

Pour être installable, une PWA doit être servie via le protocole `https`, ou depuis un environnement de développement local utilisant `localhost` ou `127.0.0.1`, avec ou sans numéro de port.

Cette exigence est plus stricte que celle d'un [contexte sécurisé](/fr/docs/Web/Security/Defenses/Secure_Contexts), qui considère comme sécurisées les ressources chargées depuis des URL `file://`.

## Installation depuis le Web

Lorsqu'une application web satisfait aux critères d'installabilité décrits précédemment, les utilisateurs peuvent cliquer sur un bouton d'installation pour ouvrir l'invite d'installation et installer le site consulté comme PWA. C'est pratique et cela permet aussi de découvrir la PWA via une recherche sur le Web. De plus, si une personne consulte votre PWA dans un navigateur qui ne permet pas de l'installer, elle peut tout de même l'utiliser comme un site web ordinaire.

Il est possible d'ajouter un bouton d'installation directement dans l'interface de votre site web. La plupart des navigateurs proposent aussi un mécanisme d'installation dans leur propre interface.

### Installation depuis l'interface du site

Ajouter un bouton d'installation à l'interface du site est de loin la façon la plus intuitive de proposer cette fonctionnalité. Cela permet à la PWA de donner un contexte et une raison de l'installer, et facilite la découverte du parcours d'installation, qui peut ainsi être plus cohérent d'un navigateur à l'autre.

Plusieurs approches sont possibles :

- L'élément {{htmlelement("install")}} fournit un mécanisme déclaratif pour créer vos propres boutons d'installation de PWA. Ceux-ci peuvent installer le site actuel en tant que PWA ou installer d'autres applications, par exemple dans une suite d'applications ou une boutique créée par vos soins. L'élément `<install>` est la méthode la plus simple et ne nécessite pas de JavaScript pour une installation de base.
- La méthode {{domxref("Navigator.install()")}} fournit un mécanisme programmatique pour créer des commandes d'installation de PWA. Elle fonctionne de façon similaire à l'élément `<install>`. Elle nécessite du JavaScript, mais permet de personnaliser l'interface d'installation comme vous le souhaitez.
- L'évènement [`beforeinstallprompt`](/fr/docs/Web/API/Window/beforeinstallprompt_event) est déclenché sur l'objet global [`Window`](/fr/docs/Web/API/Window) dès que le navigateur a déterminé que la PWA est installable. Cet évènement possède une méthode [`prompt()`](/fr/docs/Web/API/BeforeInstallPromptEvent/prompt) qui affiche l'invite d'installation. Vous pouvez appeler `prompt()` depuis votre propre bouton d'installation pour déclencher l'installation du site comme PWA. L'évènement `beforeinstallprompt` est une ancienne méthode, moins intuitive que `install()` ou `<install>` ; utilisez-le uniquement comme solution de repli dans les navigateurs qui ne prennent pas ces mécanismes en charge.

Pour en savoir plus sur ces fonctionnalités, consultez le guide pratique [Déclencher l'installation depuis votre PWA](/fr/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).

### Installation depuis l'interface du navigateur

Les applications web installables sont également proposées à l'installation dans l'interface du navigateur. Cette option est moins visible et moins intuitive qu'un bouton d'installation dans l'interface du site, mais elle constitue une solution par défaut utile, même si le développeur n'ajoute pas de bouton d'installation.

L'interface d'installation varie selon le navigateur et la plateforme. Par exemple, un navigateur peut afficher une icône « Installer » dans la barre d'adresse lorsque l'utilisateur consulte la page :

![Barre d'adresse de Chrome avec l'icône d'installation d'une PWA](pwa-install.png)

Lorsque l'utilisateur sélectionne l'icône, le navigateur affiche une invite lui demandant s'il souhaite installer la PWA. S'il accepte, la PWA est installée.

L'invite affiche le nom et l'icône de la PWA, définis par les membres `name` et `icons` de son manifeste.

La prise en charge de l'installation depuis le navigateur varie selon le navigateur et la plateforme.

- Sur ordinateur :
  - Les navigateurs Chromium prennent en charge l'installation des PWA disposant d'un fichier manifeste sur tous les systèmes d'exploitation de bureau pris en charge.
  - Safari prend en charge l'option « Ajouter au Dock » (_Fichier_ > _Ajouter au Dock…_) depuis macOS Sonoma (Safari 17), pour toute application web, avec ou sans fichier manifeste.
  - Firefox ne prend pas en charge l'installation des PWA à partir d'un fichier manifeste.
- Sur appareil mobile :
  - Sur Android :
    - Seuls Chrome sur les appareils dotés des services Google Mobile Services (GMS) et Samsung Internet sur les appareils Samsung [installent les PWA sous forme de WebAPK](https://web.dev/learn/pwa/installation#webapks). Ces PWA apparaissent comme de véritables applications dans le lanceur et le sélecteur d'applications, ainsi que dans les paramètres du système.
    - Firefox, Edge, Opera, ainsi que Chrome et Samsung Internet sur les appareils sans GMS ajoutent plutôt un raccourci à l'écran d'accueil, marqué par l'icône du navigateur, qui ouvre le site dans le navigateur.
  - Sous iOS 16.3 et les versions antérieures, seules les PWA installées avec Safari sont prises en charge.
  - À partir d'iOS 16.4, les PWA peuvent être installées depuis le menu de partage de Safari, Chrome, Edge, Firefox et Orion.

## Installation depuis une boutique d'applications

Les utilisateurs s'attendent à trouver des applications dans la boutique de leur plateforme, comme Google Play Store ou l'App Store d'Apple. Il est donc judicieux d'y proposer vos PWA pour les rendre plus visibles.

Votre application doit satisfaire aux prérequis d'installabilité. La procédure d'empaquetage et de distribution varie selon la boutique :

- [Publier une PWA sur Google Play Store](https://chromeos.dev/en/publish/pwa-in-play)
- [Publier une PWA sur Microsoft Store](https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/how-to/microsoft-store)
- [Publier une PWA sur Meta Quest Store](https://developers.meta.com/vr/resources/publish-submit/)

L'outil [PWABuilder](https://docs.pwabuilder.com/#/builder/quick-start) simplifie l'empaquetage et la publication d'une PWA dans différentes boutiques. Il prend en charge Google Play Store, Microsoft Store, Meta Quest Store et l'App Store d'iOS.

Si vous avez ajouté votre application à une boutique, les utilisateurs peuvent l'installer depuis celle-ci, comme n'importe quelle application propre à une plateforme.

## Personnaliser l'invite d'installation

Par défaut, l'invite d'installation contient le nom et l'icône de la PWA. Si vous renseignez les membres `description` et `screenshots` du manifeste, ces valeurs s'afficheront dans l'invite sous Android uniquement. Elles fourniront alors à l'utilisateur davantage de contexte et de raisons d'installer la PWA.

La capture d'écran ci-dessous montre l'apparence de l'invite d'installation de la [démo PWAmp](https://github.com/MicrosoftEdge/Demos/tree/main/pwamp) dans Google Chrome sur Android :

![Invite d'installation de PWAmp sur Android](pwamp-install-prompt-android.png)

## Lancer l'application

Une fois installée, l'icône de la PWA apparaît sur l'appareil avec celles des autres applications. Un clic sur cette icône lance l'application.

Vous pouvez utiliser le membre `display` du manifeste pour contrôler le _mode d'affichage_, c'est-à-dire la façon dont la PWA apparaît au lancement. En particulier :

- `"standalone"` indique que la PWA doit ressembler à une application propre à la plateforme et se comporter comme telle, sans éléments d'interface du navigateur.
- `"browser"` indique que la PWA doit s'ouvrir dans un nouvel onglet ou une nouvelle fenêtre du navigateur, comme un site web ordinaire.

Si le navigateur ne prend pas en charge un mode d'affichage donné, `display` utilise le prochain mode pris en charge selon une séquence prédéfinie. Le membre [`display_override`](/fr/docs/Web/Progressive_web_apps/Manifest/Reference/display_override) permet de redéfinir cette séquence de repli.
