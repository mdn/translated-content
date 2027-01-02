---
title: Navigation API
slug: Web/API/Navigation_API
page-type: web-api-overview
browser-compat:
  - api.Navigation
  - api.NavigationDestination
  - api.NavigationHistoryEntry
  - api.NavigationTransition
spec-urls: https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api
l10n:
  sourceCommit: 9c27111e8c096a18881d96d15d6fd41558acf6e5
---

{{DefaultAPISidebar("Navigation API")}}

A **Navigation API** fornece a capacidade de iniciar, interceptar e gerenciar ações de navegação do navegador. Ela também pode examinar as entradas do histórico de uma aplicação. É uma sucessora de recursos anteriores da plataforma web, como a {{domxref("History API", "", "", "nocode")}} e {{domxref("window.location")}}, que resolve as deficiências deles e é voltada especificamente para as necessidades das {{glossary("SPA", "aplicações de página única (SPAs)")}}.

## Conceitos e uso

Nas SPAs, o modelo da página tende a permanecer o mesmo durante o uso, e o conteúdo é reescrito dinamicamente conforme o usuário visita diferentes páginas ou recursos. Como resultado, apenas uma página distinta é carregada no navegador, o que quebra a experiência esperada de navegar para trás e para frente entre diferentes locais no histórico de navegação. Esse problema pode ser resolvido até certo ponto com a {{domxref("History API", "", "", "nocode")}}, mas ela não foi projetada para as necessidades das SPAs. A Navigation API pretende preencher essa lacuna.

A API é acessada por meio da propriedade {{domxref("Window.navigation")}}, que retorna uma referência a um objeto {{domxref("Navigation")}} global. Cada objeto `window` tem sua própria instância correspondente de `navigation`.

### Lidando com navegações

A interface `navigation` tem vários eventos associados, sendo o mais notável o evento {{domxref("Navigation/navigate_event", "navigate")}}. Ele é disparado quando [qualquer tipo de navegação](https://github.com/WICG/navigation-api#appendix-types-of-navigations) é iniciado, o que significa que você pode controlar todas as navegações da página a partir de um único lugar central, ideal para a funcionalidade de roteamento em frameworks de SPA. (Esse não é o caso da {{domxref("History API", "", "", "nocode")}}, em que às vezes é difícil detectar e responder a todas as navegações.) O manipulador do evento `navigate` recebe um objeto {{domxref("NavigateEvent")}}, que contém informações detalhadas, incluindo detalhes sobre o destino da navegação, o tipo, se ela contém dados de formulário `POST` ou uma solicitação de download, e muito mais.

O objeto `NavigateEvent` também fornece dois métodos:

- {{domxref("NavigateEvent.intercept", "intercept()")}} permite especificar um comportamento personalizado para as navegações e pode receber como argumentos:
  - Funções manipuladoras de retorno de chamada (callback) que permitem especificar o que acontece tanto _quando_ a navegação é confirmada quanto _logo antes_ de a navegação ser confirmada. Por exemplo, você poderia carregar um novo conteúdo relevante na interface com base no caminho da URL acessada, ou redirecionar o navegador para uma página de login se a URL apontar para uma página restrita e o usuário não estiver conectado.
  - Propriedades que permitem ativar ou desativar o comportamento padrão de foco e rolagem do navegador após a navegação ocorrer.
- {{domxref("NavigateEvent.scroll", "scroll()")}} permite iniciar manualmente o comportamento de rolagem do navegador (por exemplo, para um identificador de fragmento na URL), se isso fizer sentido para o seu código, em vez de esperar o navegador lidar com isso automaticamente.

Assim que uma navegação é iniciada e o seu manipulador `intercept()` é chamado, uma instância do objeto {{domxref("NavigationTransition")}} é criada (acessível por meio de {{domxref("Navigation.transition")}}), que pode ser usada para acompanhar o processo da navegação em andamento.

> [!NOTE]
> Neste contexto, "transição" refere-se à transição entre uma entrada do histórico e outra. Não está relacionada a transições CSS.

> [!NOTE]
> Você também pode chamar {{domxref("Event.preventDefault", "preventDefault()")}} para interromper a navegação por completo na maioria dos [tipos de navegação](/pt-BR/docs/Web/API/NavigateEvent/navigationType#value); o cancelamento de navegações de travessia (traverse) ainda não está implementado.

Quando as promessas retornadas pelas funções manipuladoras de `intercept()` são cumpridas, o evento {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} do objeto `Navigation` é disparado, permitindo executar um código de limpeza após a conclusão de uma navegação bem-sucedida. Se elas forem rejeitadas, o que significa que a navegação falhou, o evento {{domxref("Navigation/navigateerror_event", "navigateerror")}} é disparado em vez disso, permitindo lidar com o caso de falha de forma elegante. Também existe uma propriedade `finished` no valor de retorno dos métodos de navegação (como {{domxref("Navigation.navigate()")}}), que é cumprida ou rejeitada ao mesmo tempo em que os eventos mencionados acima são disparados, fornecendo outro caminho para lidar com os casos de sucesso e de falha.

> [!NOTE]
> Antes de a Navigation API estar disponível, para fazer algo parecido você teria que escutar todos os eventos de clique em links, executar `e.preventDefault()`, fazer a chamada apropriada a {{domxref("History.pushState()")}} e então configurar a visualização da página com base na nova URL. E isso não lidaria com todas as navegações — apenas com cliques em links iniciados pelo usuário.

### Atualizando e percorrendo o histórico de navegação programaticamente

Conforme o usuário navega pela sua aplicação, cada novo local acessado resulta na criação de uma entrada no histórico de navegação. Cada entrada do histórico é representada por uma instância distinta do objeto {{domxref("NavigationHistoryEntry")}}. Elas contêm várias propriedades, como a chave, a URL e as informações de estado da entrada. Você pode obter a entrada na qual o usuário está no momento usando {{domxref("Navigation.currentEntry")}}, e um array de todas as entradas do histórico existentes usando {{domxref("Navigation.entries()")}}. Cada objeto `NavigationHistoryEntry` tem um evento {{domxref("NavigationHistoryEntry/dispose_event", "dispose")}}, que é disparado quando a entrada não faz mais parte do histórico do navegador. Por exemplo, se o usuário voltar três vezes e depois avançar para outro lugar, essas três entradas do histórico serão descartadas.

> [!NOTE]
> A Navigation API expõe apenas as entradas do histórico criadas no contexto de navegação atual que têm a mesma origem da página atual (por exemplo, não navegações dentro de {{htmlelement("iframe")}}s incorporados, nem navegações entre origens diferentes), fornecendo uma lista precisa de todas as entradas anteriores do histórico apenas para o seu aplicativo. Isso torna percorrer o histórico uma proposta muito menos frágil do que com a antiga {{domxref("History API", "", "", "nocode")}}.

O objeto `Navigation` contém todos os métodos de que você precisará para atualizar e percorrer o histórico de navegação:

- {{domxref("Navigation.navigate", "navigate()")}}
  - : Navega para uma nova URL, criando uma nova entrada no histórico de navegação.
- {{domxref("Navigation.reload", "reload()")}}
  - : Recarrega a entrada atual do histórico de navegação.
- {{domxref("Navigation.back", "back()")}}
  - : Navega para a entrada anterior do histórico de navegação, se isso for possível.
- {{domxref("Navigation.forward", "forward()")}}
  - : Navega para a próxima entrada do histórico de navegação, se isso for possível.
- {{domxref("Navigation.traverseTo", "traverseTo()")}}
  - : Navega para uma entrada específica do histórico de navegação identificada pelo valor da sua chave, que é obtido por meio da propriedade {{domxref("NavigationHistoryEntry.key")}} da entrada relevante.

Cada um dos métodos acima retorna um objeto contendo duas promessas — `{ committed, finished }`. Isso permite que a função chamadora espere para executar ações adicionais até que:

- `committed` seja cumprida, o que significa que a URL visível mudou e uma nova {{domxref("NavigationHistoryEntry")}} foi criada.
- `finished` seja cumprida, o que significa que todas as promessas retornadas pelo seu manipulador `intercept()` foram cumpridas. Isso equivale ao cumprimento da promessa {{domxref("NavigationTransition.finished")}}, quando o evento {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} é disparado, como mencionado anteriormente.
- qualquer uma das promessas acima seja rejeitada, o que significa que a navegação falhou por algum motivo.

### Estado

A Navigation API permite armazenar estado em cada entrada do histórico. São informações definidas pelo desenvolvedor — pode ser o que você quiser. Por exemplo, você pode querer armazenar uma propriedade `visitCount` que registra o número de vezes que uma visualização foi visitada, ou um objeto contendo várias propriedades relacionadas ao estado da interface, para que o estado possa ser restaurado quando o usuário retornar àquela visualização.

Para obter o estado de uma {{domxref("NavigationHistoryEntry")}}, você chama o método {{domxref("NavigationHistoryEntry.getState", "getState()")}} dela. Inicialmente ele é `undefined`, mas quando as informações de estado são definidas na entrada, ele retornará as informações de estado definidas anteriormente.

Definir o estado é um pouco mais sutil. Você não pode recuperar o valor do estado e depois atualizá-lo diretamente — a cópia armazenada na entrada não mudará. Em vez disso, você o atualiza ao realizar uma {{domxref("Navigation.navigate", "navigate()")}} ou uma {{domxref("Navigation.reload", "reload()")}} — cada uma delas recebe opcionalmente um parâmetro de objeto de opções, que inclui uma propriedade `state` contendo o novo estado a ser definido na entrada do histórico. Quando essas navegações são confirmadas, a alteração de estado será aplicada automaticamente.

Em alguns casos, porém, uma alteração de estado será independente de uma navegação ou recarregamento — por exemplo, quando uma página contém um elemento {{htmlelement("details")}} expansível/recolhível. Nesse caso, você pode querer armazenar o estado expandido/recolhido na sua entrada do histórico, para poder restaurá-lo quando o usuário retornar à página ou reiniciar o navegador. Casos como esse são tratados usando {{domxref("Navigation.updateCurrentEntry()")}}. O evento {{domxref("Navigation/currententrychange_event", "currententrychange")}} será disparado quando a alteração da entrada atual estiver completa.

### Limitações

Existem algumas limitações percebidas na Navigation API:

1. A especificação atual não dispara um evento {{domxref("Navigation.navigate_event", "navigate")}} no primeiro carregamento de uma página. Isso pode ser bom para sites que usam renderização no servidor (SSR) — o seu servidor poderia retornar o estado inicial correto, que é a maneira mais rápida de entregar conteúdo aos seus usuários. Mas sites que dependem de código no cliente para criar suas páginas podem precisar de uma função adicional para inicializar a página.
2. A Navigation API opera apenas dentro de um único quadro (frame) — a página de nível superior, ou um único {{htmlelement("iframe")}} específico. Isso tem algumas implicações interessantes que são [documentadas mais detalhadamente na especificação](https://github.com/WICG/navigation-api#warning-backforward-are-not-always-opposites), mas, na prática, reduzirá a confusão dos desenvolvedores. A antiga {{domxref("History API", "", "", "nocode")}} tem vários casos extremos confusos, como o suporte a quadros, que a Navigation API trata desde o início.
3. Atualmente, você não pode usar a Navigation API para modificar ou reorganizar programaticamente a lista do histórico. Pode ser útil ter um estado temporário, por exemplo, navegar o usuário para um modal temporário que pede algumas informações e depois voltar para a URL anterior. Nesse caso, você gostaria de excluir a entrada de navegação do modal temporário para que o usuário não possa bagunçar o fluxo da aplicação pressionando o botão avançar e abrindo-o novamente.

## Interfaces

- {{domxref("NavigateEvent")}} {{Experimental_Inline}}
  - : Objeto de evento para o evento {{domxref("Navigation/navigate_event", "navigate")}}, que é disparado quando [qualquer tipo de navegação](https://github.com/WICG/navigation-api#appendix-types-of-navigations) é iniciado. Ele fornece acesso a informações sobre essa navegação e, mais notavelmente, o {{domxref("NavigateEvent.intercept", "intercept()")}}, que permite controlar o que acontece quando a navegação é iniciada.
- {{domxref("Navigation")}} {{Experimental_Inline}}
  - : Permite controlar todas as ações de navegação da `window` atual em um único lugar central, incluindo iniciar navegações programaticamente, examinar as entradas do histórico de navegação e gerenciar as navegações conforme elas acontecem.
- {{domxref("NavigationActivation")}} {{Experimental_Inline}}
  - : Representa uma navegação recente entre documentos. Contém o tipo de navegação e as entradas do histórico do documento atual e de destino.
- {{domxref("NavigationCurrentEntryChangeEvent")}} {{Experimental_Inline}}
  - : Objeto de evento para o evento {{domxref("Navigation/currententrychange_event", "currententrychange")}}, que é disparado quando a {{domxref("Navigation.currentEntry")}} muda. Ele fornece acesso ao tipo de navegação e à entrada do histórico anterior a partir da qual a navegação ocorreu.
- {{domxref("NavigationDestination")}} {{Experimental_Inline}}
  - : Representa o destino para o qual a navegação está sendo feita na navegação atual.
- {{domxref("NavigationHistoryEntry")}} {{Experimental_Inline}}
  - : Representa uma única entrada do histórico de navegação.
- {{domxref("NavigationPrecommitController")}} {{Experimental_Inline}}
  - : Define o comportamento de redirecionamento para um manipulador de pré-confirmação (precommit) de navegação, quando passado para o retorno de chamada [`precommitHandler`](/pt-BR/docs/Web/API/NavigateEvent/intercept#precommithandler) de uma chamada ao método {{domxref("NavigateEvent.intercept()")}}.
- {{domxref("NavigationTransition")}} {{Experimental_Inline}}
  - : Representa uma navegação em andamento.

## Extensões para outras interfaces

- {{domxref("Window.navigation")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : Retorna o objeto {{domxref("Navigation")}} associado à `window` atual. Este é o ponto de entrada para a Navigation API.

## Exemplos

> [!NOTE]
> Confira a [demonstração ao vivo da Navigation API](https://mdn.github.io/dom-examples/navigation-api/) ([veja o código-fonte da demonstração](https://github.com/mdn/dom-examples/tree/main/navigation-api)).

### Lidando com uma navegação usando `intercept()`

```js
navigation.addEventListener("navigate", (event) => {
  // Não podemos interceptar algumas navegações, por exemplo, navegações entre origens diferentes.
  // Retorne cedo e deixe o navegador lidar com elas normalmente.
  if (!event.canIntercept) {
    return;
  }

  // Não devemos interceptar navegações de fragmento ou downloads.
  if (event.hashChange || event.downloadRequest !== null) {
    return;
  }

  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // A URL já mudou, então mostre um espaço reservado enquanto
        // busca o novo conteúdo, como um indicador de carregamento
        renderArticlePagePlaceholder();

        // Busque o novo conteúdo e exiba quando estiver pronto
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }
});
```

### Lidando com a rolagem usando `scroll()`

Neste exemplo de interceptação de uma navegação, a função `handler()` começa buscando e renderizando algum conteúdo de artigo, mas depois busca e renderiza algum conteúdo secundário em seguida. Faz sentido rolar a página até o conteúdo principal do artigo assim que ele estiver disponível, para que o usuário possa interagir com ele, em vez de esperar até que o conteúdo secundário também seja renderizado. Para conseguir isso, adicionamos uma chamada a {{domxref("NavigateEvent.scroll", "scroll()")}} entre as duas.

```js
navigation.addEventListener("navigate", (event) => {
  // Retorne cedo se não pudermos/não devamos interceptar
  if (
    !event.canIntercept ||
    event.hashChange ||
    event.downloadRequest !== null
  ) {
    return;
  }

  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);

        event.scroll();

        const secondaryContent = await getSecondaryContent(url.pathname);
        addSecondaryContent(secondaryContent);
      },
    });
  }
});
```

### Percorrendo até uma entrada específica do histórico

```js
// Na inicialização do JS, obtenha a chave da primeira página carregada
// para que o usuário sempre possa voltar para lá.
const { key } = navigation.currentEntry;
backToHomeButton.onclick = () => navigation.traverseTo(key);

// Navegue para outro lugar, mas o botão continuará funcionando.
await navigation.navigate("/another_url").finished;
```

### Atualizando o estado

```js
navigation.navigate(url, { state: newState });
```

Ou

```js
navigation.reload({ state: newState });
```

Ou, se o estado for independente de uma navegação ou recarregamento:

```js
navigation.updateCurrentEntry({ state: newState });
```

## Especificações

{{Specifications}}

## Compatibilidade com navegadores

{{Compat}}

## Veja também

- [Roteamento moderno no cliente: a Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/) (em inglês)
- [Explicação da Navigation API](https://github.com/WICG/navigation-api/blob/main/README.md) (em inglês)
