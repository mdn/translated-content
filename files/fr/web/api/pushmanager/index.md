---
title: PushManager
slug: Web/API/PushManager
l10n:
  sourceCommit: 7e06373508609bf607639a2c63b70c7cf215b186
---

{{APIRef("Push API")}}{{SecureContext_Header}}{{AvailableInWorkers}}

L'interface **`PushManager`** de [l'API Push](/fr/docs/Web/API/Push_API) permet de recevoir des notifications de serveurs tiers et de demander des URL pour les notifications poussées.

Cette interface est accessible par la propriété {{DOMxRef("ServiceWorkerRegistration.pushManager")}}.

## Propriétés statiques

- {{DOMxRef("PushManager.supportedContentEncodings_static", "PushManager.supportedContentEncodings")}} {{ReadOnlyInline}}
  - : Retourne un tableau des encodages de contenu pris en charge qui peuvent être utilisés pour chiffrer la charge utile d'un message poussé.

## Méthodes d'instance

- {{DOMxRef("PushManager.getSubscription()")}}
  - : Récupère un abonnement poussé existant. Elle retourne une promesse ({{JSxRef("Promise")}}) qui se résout en un objet {{DOMxRef("PushSubscription")}} contenant les détails d'un abonnement existant. Si aucun abonnement existant n'existe, cela se résout en une valeur `null`.
- {{DOMxRef("PushManager.permissionState()")}}
  - : Retourne une promesse ({{JSxRef("Promise")}}) qui se résout en l'état de la permission du `PushManager` courant, qui est l'un des éléments suivants&nbsp;: `'granted'`, `'denied'`, ou `'prompt'`.
- {{DOMxRef("PushManager.subscribe()")}}
  - : S'abonne à un service poussé. Elle retourne une promesse ({{JSxRef("Promise")}}) qui se résout en un objet {{DOMxRef("PushSubscription")}} contenant les détails d'un abonnement de contenu poussé. Un nouvel abonnement de contenu poussé est créé si le service worker actuel n'a pas d'abonnement existant.

## Exemples

```js
this.onpush = (event) => {
  console.log(event.data);
  // A partir de là, nous pouvons écrire les données dans IndexedDB, les envoyer
  // à n'importe quelle fenêtre ouverte, afficher une notification, etc.
};

navigator.serviceWorker
  .register("serviceworker.js")
  .then((serviceWorkerRegistration) => {
    serviceWorkerRegistration.pushManager.subscribe().then(
      (pushSubscription) => {
        console.log(pushSubscription.endpoint);
        // Les détails de l'abonnement push nécessaires au serveur d'application
        // sont maintenant disponibles et peuvent lui être envoyées en utilisant,
        // par exemple, un XMLHttpRequest.
      },
      (error) => {
        console.error(error);
      },
    );
  });
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Vois aussi

- [L'API Push](/fr/docs/Web/API/Push_API)
- [L'API Service Worker](/fr/docs/Web/API/Service_Worker_API)
