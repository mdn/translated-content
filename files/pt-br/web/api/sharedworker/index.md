---
title: SharedWorker
slug: Web/API/SharedWorker
l10n.sourceCommit: f74ea09f0510e670be74f76dc86d6e17e063d063
---

{{APIRef("Web Workers API")}}

A interface **`SharedWorker`** representa um tipo específico de worker que pode ser _acessado_ a partir de vários contextos de navegação, como várias janelas ou iframes.
Os shared workers implementam uma interface diferente da dos dedicated workers, têm um escopo global diferente ({{domxref("SharedWorkerGlobalScope")}}) e seu construtor não é exposto em {{domxref("DedicatedWorkerGlobalScope")}}, portanto eles não podem ser instanciados a partir de dedicated workers.

> [!NOTE]
> Se um `SharedWorker` pode ser acessado a partir de vários contextos de navegação, todos esses contextos devem compartilhar exatamente a mesma origem (mesmo protocolo, host e porta).

{{InheritanceDiagram}}

## Construtores

- {{domxref("SharedWorker.SharedWorker", "SharedWorker()")}}
  - : Cria um shared web worker que executa o script na URL especificada.

## Propriedades da instância

_Herda as propriedades de seu pai, {{domxref("EventTarget")}}._

- {{domxref("SharedWorker.port")}} {{ReadOnlyInline}}
  - : Retorna um objeto {{domxref("MessagePort")}} usado para se comunicar com o shared worker e controlá-lo.

## Métodos da instância

_Herda os métodos de seu pai, {{domxref("EventTarget")}}._

## Eventos

- {{domxref("SharedWorker.error_event", "error")}}
  - : É disparado quando ocorre um erro no shared worker.

## Exemplo

### Uso básico

Em nosso [exemplo básico de shared worker](https://github.com/mdn/dom-examples/tree/main/web-workers/simple-shared-worker) ([executar o shared worker](https://mdn.github.io/dom-examples/web-workers/simple-shared-worker/)), temos duas páginas HTML, cada uma usando um pouco de JavaScript para realizar um cálculo simples. Os diferentes scripts usam o mesmo arquivo de worker para realizar o cálculo — ambos podem acessá-lo, mesmo que suas páginas estejam em execução dentro de janelas diferentes.

O trecho de código a seguir mostra a criação de um objeto `SharedWorker` usando o construtor {{domxref("SharedWorker.SharedWorker", "SharedWorker()")}}.
Ambos os scripts contêm o seguinte:

```js
const myWorker = new SharedWorker("worker.js");
```

> [!NOTE]
> Depois que um shared worker é criado, qualquer script em execução na mesma origem pode obter uma referência a esse worker e se comunicar com ele.
>
> Um shared worker permanecerá ativo enquanto qualquer página aberta mantiver uma referência a ele.
> A opção `extendedLifetime` do [construtor](/pt-BR/docs/Web/API/SharedWorker/SharedWorker#extendedlifetime) pode ser definida para manter um shared worker ativo por um curto período depois que todas as referências forem fechadas.
> Isso permite que o worker execute tarefas de limpeza, como gravar informações de estado no armazenamento ou enviar dados de análise de volta aos servidores.
> Para mais informações, consulte [Tempo de vida do shared worker](/pt-BR/docs/Web/API/Web_Workers_API/Using_web_workers#shared_worker_lifetime) em _Usando web workers_.

Ambos os scripts então acessam o worker por meio de um objeto {{domxref("MessagePort")}} criado usando a propriedade {{domxref("SharedWorker.port")}}.
Se o evento `onmessage` for anexado usando `addEventListener`, a porta será iniciada manualmente usando seu método `start()`:

```js
myWorker.port.start();
```

Quando a porta é iniciada, ambos os scripts enviam mensagens ao worker e tratam as mensagens enviadas por ele usando `port.postMessage()` e `port.onmessage`, respectivamente:

> [!NOTE]
> Você pode usar as ferramentas de desenvolvedor do navegador para depurar seu `SharedWorker`, inserindo uma URL na barra de endereços do navegador para acessar o inspetor de workers das ferramentas de desenvolvedor; por exemplo, no Chrome, a URL `chrome://inspect/#workers` e, no Firefox, a URL `about:debugging#workers`.

```js
[first, second].forEach((input) => {
  input.onchange = () => {
    myWorker.port.postMessage([first.value, second.value]);
    console.log("Mensagem enviada ao worker");
  };
});

myWorker.port.onmessage = (e) => {
  result1.textContent = e.data;
  console.log("Mensagem recebida do worker");
};
```

Dentro do worker, usamos o manipulador {{domxref("SharedWorkerGlobalScope.connect_event", "onconnect")}} para nos conectarmos à mesma porta discutida acima. As portas associadas a esse worker são acessíveis na propriedade `ports` do evento {{domxref("SharedWorkerGlobalScope/connect_event", "connect")}} — então usamos o método `start()` de {{domxref("MessagePort")}} para iniciar a porta e o manipulador `onmessage` para lidar com as mensagens enviadas pelas threads principais.

```js
onconnect = (e) => {
  const port = e.ports[0];

  port.addEventListener("message", (e) => {
    const workerResult = `Resultado: ${e.data[0] * e.data[1]}`;
    port.postMessage(workerResult);
  });

  port.start(); // Necessário ao usar addEventListener. Caso contrário, é chamado implicitamente pelo setter de onmessage.
};
```

## Especificações

{{Specifications}}

## Compatibilidade com navegadores

{{Compat}}

## Veja também

- {{domxref("Worker")}}
