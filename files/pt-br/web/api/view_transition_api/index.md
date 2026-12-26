---
title: View Transition API
slug: Web/API/View_Transition_API
page-type: web-api-overview
browser-compat:
  - api.Document.startViewTransition
  - css.at-rules.view-transition
spec-urls:
  - https://drafts.csswg.org/css-view-transitions-2/
  - https://drafts.csswg.org/css-view-transitions/
l10n:
  sourceCommit: 15e1155ab8a0587405601cc4753bb789cd6ac47c
---

{{DefaultAPISidebar("View Transition API")}}

A **View Transition API** fornece um mecanismo para criar facilmente transições animadas entre diferentes visualizações de um site e de elementos. Isso inclui animar entre estados do DOM em uma aplicação de página única (SPA) e animar a navegação entre documentos em uma aplicação de várias páginas (MPA).

## Conceitos e uso

Transições de visualização são uma escolha popular de design para reduzir a carga cognitiva dos usuários, ajudá-los a manter o contexto e reduzir a latência de carregamento percebida ao se moverem entre estados ou visualizações de uma aplicação.

No entanto, criar transições de visualização na web historicamente foi difícil:

- Transições entre estados em aplicações de página única (SPAs) tendem a envolver escrever bastante CSS e JavaScript para:
  - Lidar com o carregamento e o posicionamento do conteúdo antigo e do novo.
  - Animar os estados antigo e novo para criar a transição.
  - Impedir que interações acidentais do usuário com o conteúdo antigo causem problemas.
  - Remover o conteúdo antigo quando a transição termina.
    Problemas de acessibilidade, como perda da posição de leitura, confusão de foco e comportamento estranho de anúncios em regiões dinâmicas, também podem resultar de ter o conteúdo novo e o antigo presentes no DOM ao mesmo tempo.
- Transições de visualização entre documentos (ou seja, entre navegações de páginas diferentes em MPAs) historicamente eram impossíveis.

A View Transition API fornece uma maneira fácil de lidar com as mudanças de visualização e as animações de transição necessárias para os dois casos de uso acima.

Criar uma transição de visualização que usa as animações de transição padrão do navegador é muito rápido, e há recursos que permitem tanto personalizar a animação de transição quanto manipular a própria transição de visualização (por exemplo, especificar circunstâncias em que a animação é ignorada), tanto para transições em SPAs quanto em MPAs.

Para mais informações, veja:

- [Usando a View Transition API](/en-US/docs/Web/API/View_Transition_API/Using)
- [Usando tipos de transição de visualização](/en-US/docs/Web/API/View_Transition_API/Using_types)
- [Usando transições de visualização com escopo de elemento](/en-US/docs/Web/API/View_Transition_API/Using_element-scoped)

## Interfaces

- {{domxref("CSSViewTransitionRule")}}
  - : Representa uma [regra at](/pt-BR/docs/Web/CSS/Guides/Syntax/At-rules) {{cssxref("@view-transition")}}.
- {{domxref("ViewTransition")}}
  - : Representa uma transição de visualização e fornece funcionalidade para reagir à transição ao atingir diferentes estados (por exemplo, pronta para executar a animação, ou animação concluída) ou ignorar a transição por completo.
- {{domxref("ViewTransitionTypeSet")}}
  - : Um [objeto semelhante a conjunto](/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Set#set-like_browser_apis) que representa os tipos de uma transição de visualização ativa, o que permite consultar ou modificar os tipos dinamicamente durante uma transição.

## Extensões a outras interfaces

- {{domxref("Document.startViewTransition()")}}
  - : Inicia uma nova transição de visualização no mesmo documento (SPA) e retorna um objeto {{domxref("ViewTransition")}} para representá-la.
- {{domxref("PageRevealEvent")}}
  - : O objeto de evento do evento {{domxref("Window.pagereveal_event", "pagereveal")}}. Durante uma navegação entre documentos, ele permite manipular a transição de visualização relacionada (fornecendo acesso ao objeto {{domxref("ViewTransition")}} relevante) a partir do documento para o qual se está navegando, se uma transição de visualização foi disparada pela navegação.
- {{domxref("PageSwapEvent")}}
  - : O objeto de evento do evento {{domxref("Window.pageswap_event", "pageswap")}}. Durante uma navegação entre documentos, ele permite manipular a transição de visualização relacionada (fornecendo acesso ao objeto {{domxref("ViewTransition")}} relevante) a partir do documento do qual se está navegando, se uma transição de visualização foi disparada pela navegação. Ele também fornece acesso a informações sobre o tipo de navegação e as entradas de histórico dos documentos atual e de destino.
- O evento {{domxref("Window.pagereveal_event", "pagereveal")}} de {{domxref("Window")}}
  - : Disparado quando um documento é renderizado pela primeira vez, seja ao carregar um documento novo da rede ou ao ativar um documento (seja do [cache de voltar/avançar](/pt-BR/docs/Glossary/bfcache) (bfcache) ou de [pré-renderização](/pt-BR/docs/Glossary/Prerender)).
- O evento {{domxref("Window.pageswap_event", "pageswap")}} de {{domxref("Window")}}
  - : Disparado quando um documento está prestes a ser descarregado por causa de uma navegação.

## Adições ao HTML

- [`<link rel="expect">`](/en-US/docs/Web/HTML/Reference/Attributes/rel#expect)
  - : Identifica o conteúdo mais crítico no documento associado para a visualização inicial da página pelo usuário. A renderização do documento será bloqueada até que o conteúdo crítico seja analisado, garantindo uma primeira pintura consistente — e, portanto, uma transição de visualização consistente — em todos os navegadores compatíveis.

## Adições ao CSS

### Regras at

- {{cssxref("@view-transition")}}
  - : No caso de uma navegação entre documentos, `@view-transition` é usada para incluir os documentos atual e de destino em uma transição de visualização.

### Propriedades

- {{cssxref("view-transition-name")}}
  - : Especifica a captura de transição de visualização da qual os elementos selecionados participarão, o que permite animar um elemento separadamente do resto da página durante uma transição de visualização.
- {{cssxref("view-transition-class")}}
  - : Fornece um método adicional de estilizar elementos selecionados que têm um `view-transition-name`.
- {{cssxref("view-transition-scope")}}
  - : Permite que a descoberta de elementos com valores de `view-transition-name` definidos neles (e, portanto, a criação de [capturas](/en-US/docs/Web/API/View_Transition_API/Using#an_aside_on_snapshots) de transição de visualização) seja isolada em uma subárvore de elemento específica.

### Pseudoclasses

- {{cssxref(":active-view-transition")}}
  - : Corresponde a elementos quando uma transição de visualização está em andamento.
- {{cssxref(":active-view-transition-type()")}}
  - : Corresponde a elementos quando uma transição de visualização com um ou mais tipos específicos está em andamento.

### Pseudoelementos

- {{cssxref("::view-transition")}}
  - : A raiz da camada de sobreposição das transições de visualização, que contém todas as transições de visualização e fica sobre todo o restante do conteúdo da página.
- {{cssxref("::view-transition-group()")}}
  - : A raiz de uma única transição de visualização.
- {{cssxref("::view-transition-image-pair()")}}
  - : O contêiner das visualizações antiga e nova de uma transição de visualização — antes e depois da transição.
- {{cssxref("::view-transition-old()")}}
  - : Uma captura estática da visualização antiga, antes da transição.
- {{cssxref("::view-transition-new()")}}
  - : Uma representação dinâmica da nova visualização, depois da transição.

## Exemplos

- [Demonstração básica de transições de visualização em SPA](https://mdn.github.io/dom-examples/view-transitions/spa/): Uma demonstração básica de galeria de imagens com transições de visualização, apresentando animações separadas entre imagens antigas e novas, e legendas antigas e novas.
- [Demonstração básica de transições de visualização em MPA](https://mdn.github.io/dom-examples/view-transitions/mpa/): Um site de exemplo com duas páginas que demonstra o uso de transições de visualização entre documentos (MPA), fornecendo uma transição personalizada de "deslizar para cima" ao navegar entre as duas páginas.
- [Demonstração de transições de visualização `match-element`](/en-US/docs/Web/CSS/Reference/Properties/view-transition-name#using_the_match-element_value): Uma SPA com itens de lista animados, demonstrando o uso do valor `match-element` da propriedade `view-transition-name` para animar elementos individuais.
- [Playlist HTTP 203](https://http203-playlist.netlify.app/): Um aplicativo de demonstração de reprodutor de vídeo que apresenta várias transições de visualização diferentes em SPA, muitas das quais são explicadas em [Transições suaves com a View Transition API](https://developer.chrome.com/docs/web-platform/view-transitions/).
- [Demonstrações de transições de visualização do Chrome DevRel](https://view-transitions.chrome.dev/): Uma série de demonstrações da View Transition API.

## Especificações

{{Specifications}}

## Compatibilidade com navegadores

{{Compat}}

## Veja também

- [Transições suaves com a View Transition API](https://developer.chrome.com/docs/web-platform/view-transitions/) em developer.chrome.com (2024)
- [View Transitions API: Single Page Apps Without a Framework](https://www.debugbear.com/blog/view-transitions-spa-without-framework) em DebugBear (2024)
- [Execute transições de visualização simultâneas e aninhadas com transições com escopo de elemento](https://developer.chrome.com/docs/css-ui/view-transitions/element-scoped-view-transitions) em developer.chrome.com
