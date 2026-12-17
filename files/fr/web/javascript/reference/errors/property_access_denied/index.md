---
title: 'Error: Permission denied to access property "x"'
slug: Web/JavaScript/Reference/Errors/Property_access_denied
l10n:
  sourceCommit: ca26363fcc6fc861103d40ac0205e5c5b79eb2fa
---

L'exception JavaScript «&nbsp;Permission denied to access property&nbsp;» se produit lorsqu'il y a eu une tentative d'accès à un objet pour lequel vous n'avez pas de permission.

## Message

```plain
DOMException: Blocked a frame with origin "x" from accessing a cross-origin frame. (basé sur le moteur Chromium)
DOMException: Permission denied to access property "x" on cross-origin object (Firefox)
SecurityError: Blocked a frame with origin "x" from accessing a cross-origin frame. Protocols, domains, and ports must match. (Safari)
```

## Type d'erreur

{{DOMxRef("DOMException")}}.

## Quel est le problème ?

Il y a eu une tentative d'accès à un objet pour lequel vous n'avez pas de permission. Il s'agit probablement d'un élément HTML {{HTMLElement("iframe")}} chargé depuis un domaine différent pour lequel vous avez enfreint la [condition de même origine](/fr/docs/Web/Security/Defenses/Same-origin_policy).

## Exemples

### Aucune permission pour accéder au document

```html
<iframe id="moncadre" src="http://www1.w3c-test.org/common/blank.html"></iframe>
```

```js
console.log(frames[0].document);
// Error: Permission denied to access property "document"
```

## Voir aussi

- L'élément HTML {{HTMLElement("iframe")}}
- [Politique de même origine](/fr/docs/Web/Security/Defenses/Same-origin_policy)
