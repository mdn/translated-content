---
title: DocumentType
slug: Web/API/DocumentType
l10n:
  sourceCommit: 20bf311572eeb3dfaaec345144b81120bd9eda03
---

{{APIRef("DOM")}}

L'interface **`DocumentType`** représente un nœud ({{DOMxRef("Node")}}) contenant un doctype.

{{InheritanceDiagram}}

## Propriétés d'instance

_Hérite des propriétés de son parent, {{DOMxRef("Node")}}._

- {{DOMxRef("DocumentType.name")}} {{ReadOnlyInline}}
  - : Le type du document. Il est toujours `"html"` pour les documents HTML, mais peut varier pour les documents XML.
- {{DOMxRef("DocumentType.publicId")}} {{ReadOnlyInline}}
  - : Une chaîne de caractères avec un identifiant du type de document. Vide si le doctype donné ne définit pas d'ID public.
- {{DOMxRef("DocumentType.systemId")}} {{ReadOnlyInline}}
  - : Une chaîne de caractères contenant l'URL vers le DTD associé. Vide si le doctype donné ne définit pas d'ID système.

## Méthodes d'instance

_Hérite des méthodes de son parent, {{DOMxRef("Node")}}._

- {{DOMxRef("DocumentType.after()")}}
  - : Insère un ensemble d'objets {{DOMxRef("Node")}} ou de chaînes de caractères dans la liste des enfants du parent de l'objet, juste après ce nœud.
- {{DOMxRef("DocumentType.before()")}}
  - : Insère un ensemble d'objets {{DOMxRef("Node")}} ou de chaînes de caractères dans la liste des enfants du parent de l'objet, juste avant ce nœud.
- {{DOMxRef("DocumentType.remove()")}}
  - : Supprime cet objet de la liste des enfants de son parent.
- {{DOMxRef("DocumentType.replaceWith()")}}
  - : Remplace le type de document par un ensemble de nœuds donnés.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'index des interfaces DOM](/fr/docs/Web/API/Document_Object_Model)
- La méthode {{DOMxRef("DOMImplementation.createDocumentType()")}} pour créer un nouveau nœud `DocumentType`.
