---
title: "URL: método estático parse()"
short-title: parse()
slug: Web/API/URL/parse_static
page-type: web-api-static-method
browser-compat: api.URL.parse_static
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

{{APIRef("URL API")}} {{AvailableInWorkers}}

O método estático **`URL.parse()`** da interface {{domxref("URL")}} retorna um objeto {{domxref("URL")}} recém-criado que representa a URL definida pelos parâmetros.

Se a URL base fornecida ou a URL resultante não forem analisáveis e válidas, `null` é retornado.
Esta é uma alternativa ao uso do construtor {{domxref("URL.URL", "URL()")}} para construir uma `URL` dentro de um bloco [try...catch](/pt-BR/docs/Web/JavaScript/Reference/Statements/try...catch), ou ao uso de {{domxref("URL.canParse_static", "canParse()")}} para verificar os parâmetros e retornar `null` caso o método retorne `false`.

## Sintaxe

```js-nolint
URL.parse(url)
URL.parse(url, base)
```

### Parâmetros

- `url`
  - : Uma string ou qualquer outro objeto com um {{Glossary("stringifier")}} que representa uma URL absoluta ou uma referência relativa a uma URL.
    Se `url` for uma referência relativa, `base` é obrigatório e é usado para resolver a URL final.
    Se `url` for uma URL absoluta, um `base` fornecido não será usado para criar a URL resultante.
- `base` {{optional_inline}}
  - : Uma string representando a URL base a ser usada nos casos em que `url` é uma URL relativa.
    Se não for especificado, o valor padrão é `undefined`.

    Quando você especifica uma URL `base`, a URL resolvida não é simplesmente uma concatenação de `url` e `base`.
    Referências relativas ao diretório pai e ao diretório atual são resolvidas em relação ao diretório atual da URL `base`, que inclui apenas os segmentos de caminho até a última barra, mas não os que vêm depois dela.
    Referências relativas à raiz são resolvidas em relação à origem da base.
    Para mais informações, consulte [Resolvendo referências relativas a uma URL](/pt-BR/docs/Web/API/URL_API/Resolving_relative_references).

> [!NOTE]
> Os argumentos `url` e `base` serão convertidos para string a partir de qualquer valor que você passar, como um elemento {{domxref("HTMLAnchorElement")}} ou {{domxref("HTMLAreaElement")}}, assim como acontece com outras APIs Web que aceitam uma string.
> Em particular, você pode usar um objeto {{domxref("URL")}} existente para qualquer um dos argumentos, e ele será convertido para string a partir da propriedade {{domxref("URL.href", "href")}} do objeto.

### Valor de retorno

Uma `URL` se os parâmetros puderem ser resolvidos para uma URL válida; `null` caso contrário.

## Exemplos

[Resolvendo referências relativas a uma URL](/pt-BR/docs/Web/API/URL_API/Resolving_relative_references) e [construtor `URL()`](/pt-BR/docs/Web/API/URL/URL#examples) fornecem exemplos adicionais que demonstram como diferentes valores de `url` e `base` são resolvidos para uma URL absoluta final (embora usando principalmente `URL()`).

### Usando URL.parse()

Este exemplo ao vivo demonstra como usar o método estático `URL.parse()` para alguns valores diferentes de URL absoluta e de referência relativa.

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 100px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.getElementById("log");
function log(text) {
  logElement.innerText += `${text}\n`;
}
```

Primeiro, verificamos se o método `URL.parse()` é suportado usando a condição `"parse" in URL`.
Se o método for suportado, registramos o resultado da verificação de uma URL absoluta, de uma referência relativa e uma URL base, de uma referência relativa com uma [URL base mais complicada](/pt-BR/docs/Web/API/URL_API/Resolving_relative_references), de uma URL absoluta válida com uma URL base válida (que não é usada), e de uma URL base inválida que faz com que o método retorne `null`.

Também registramos o caso em que `URL.parse()` não é suportado.

```js
if ("parse" in URL) {
  // URL absoluta
  let result = URL.parse("https://developer.mozilla.org/en-US/docs");
  log(`[1]: ${result.href}`);

  // Referência relativa a uma URL base válida
  result = URL.parse("en-US/docs", "https://developer.mozilla.org");
  log(`[2]: ${result.href}`);

  // Referência relativa a uma URL base "complicada" válida
  // (apenas o esquema e o domínio são usados para resolver url)
  result = URL.parse(
    "/different/place",
    "https://developer.mozilla.org:443/some/path?id=4",
  );
  log(`[3]: ${result.href}`);

  // Argumento url absoluto (URL base ignorada)
  result = URL.parse(
    "https://example.org/some/docs",
    "https://developer.mozilla.org",
  );
  log(`[4]: ${result.href}`);

  // URL base inválida (sem dois-pontos)
  result = URL.parse("en-US/docs", "https//developer.mozilla.org");
  log(`[5]: ${result}`);
} else {
  log("URL.parse() não suportado");
}
```

Por fim, o código abaixo demonstra que os argumentos não precisam ser strings, passando um objeto `URL` como parâmetro `base`.

```js
if ("parse" in URL) {
  // Referência relativa com URL base fornecida como um objeto URL
  result = URL.parse("/en-US/docs", new URL("https://developer.mozilla.org/"));
  log(`[6]: ${result.href}`);
}
```

Os resultados de cada uma das verificações são mostrados abaixo.

{{EmbedLiveSample('usando_url.parse', '100%')}}

## Especificações

{{Specifications}}

## Compatibilidade de browser

{{Compat}}

## Veja também

- [Construtor `URL()`](/pt-BR/docs/Web/API/URL/URL), que lança um erro se os parâmetros passados definirem uma URL inválida
- Um [polyfill de `URL.parse()`](https://core-js.io/docs/features/web-standards/url) está disponível em [`core-js`](https://core-js.io/)
