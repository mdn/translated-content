---
title: Usando cookies HTTP
slug: Web/HTTP/Guides/Cookies
original_slug: Web/HTTP/Cookies
page-type: guide
sidebar: http
l10n:
  sourceCommit: 0a0fab4b331a0bbe414933e9ca71568e5ff1dffa
---

Um **cookie** (também conhecido como cookie web ou cookie de navegador) é um pequeno fragmento de dados que um servidor envia para o navegador do usuário. O navegador pode armazenar cookies, criar novos, modificar os existentes e enviá-los de volta ao mesmo servidor nas requisições seguintes. Os cookies permitem que aplicações web armazenem uma quantidade limitada de dados e lembrem informações de estado; por padrão, o protocolo HTTP é [sem estado](/pt-BR/docs/Web/HTTP/Guides/Overview#http_não_tem_estado_mas_tem_sessões).

Neste artigo, vamos explorar os principais usos dos cookies, explicar boas práticas para utilizá-los e analisar suas implicações para a privacidade e a segurança.

## Para que os cookies são usados

Normalmente, o servidor usa o conteúdo dos cookies HTTP para determinar se requisições diferentes vêm do mesmo navegador/usuário e, então, envia uma resposta personalizada ou genérica, conforme apropriado. A seguir, a descrição de um sistema básico de login de usuário:

1. O usuário envia suas credenciais de login ao servidor, por exemplo, por meio do envio de um formulário.
2. Se as credenciais estiverem corretas, o servidor atualiza a interface para indicar que o usuário está logado e responde com um cookie contendo um ID de sessão, que registra no navegador o estado de login do usuário.
3. Algum tempo depois, o usuário navega para outra página do mesmo site. O navegador envia o cookie com o ID de sessão junto com a requisição correspondente, indicando que ainda considera o usuário logado.
4. O servidor verifica o ID de sessão e, se ele ainda for válido, envia ao usuário uma versão personalizada da nova página. Se não for válido, o ID de sessão é excluído e o usuário vê uma versão genérica da página (ou talvez uma mensagem de "acesso negado" pedindo que faça login novamente).

Os cookies são usados principalmente para três propósitos:

- **Gerenciamento de sessão**: estado de login do usuário, conteúdo do carrinho de compras, pontuações de jogos ou quaisquer outros detalhes relacionados à sessão do usuário que o servidor precise lembrar.
- **Personalização**: preferências do usuário, como idioma de exibição e tema da interface.
- **Rastreamento**: registro e análise do comportamento do usuário.

### Armazenamento de dados

No início da web, quando não havia outra opção, os cookies eram usados para armazenamento geral de dados no lado do cliente. Hoje, recomenda-se usar as APIs de armazenamento modernas, como a [API Web Storage](/pt-BR/docs/Web/API/Web_Storage_API) (`localStorage` e `sessionStorage`) e o [IndexedDB](/pt-BR/docs/Web/API/IndexedDB_API).

Elas foram projetadas pensando em armazenamento, nunca enviam dados ao servidor e não têm as outras desvantagens de usar cookies para essa finalidade:

- Os navegadores geralmente limitam o número máximo de cookies por domínio (varia conforme o navegador, geralmente na casa das centenas) e o tamanho máximo de cada cookie (normalmente 4 KB). As APIs de armazenamento podem guardar quantidades maiores de dados.
- Os cookies são enviados em todas as requisições, o que pode prejudicar o desempenho (por exemplo, em conexões de dados móveis lentas), principalmente se houver muitos cookies definidos.

> [!NOTE]
> Para ver os cookies armazenados (e outros dados de armazenamento usados por uma página web), você pode usar o [Inspetor de Armazenamento](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html) nas Ferramentas do Desenvolvedor do Firefox ou o [painel Application](https://developer.chrome.com/docs/devtools/progressive-web-apps) nas Ferramentas do Desenvolvedor do Chrome.

## Criando, removendo e atualizando cookies

Depois de receber uma requisição HTTP, o servidor pode enviar um ou mais cabeçalhos {{HTTPHeader("Set-Cookie")}} junto com a resposta, e cada um deles define um cookie separado. Um cookie é definido especificando um par nome-valor, assim:

```http
Set-Cookie: <nome-do-cookie>=<valor-do-cookie>
```

A resposta HTTP a seguir instrui o navegador que a recebe a armazenar dois cookies:

```http
HTTP/2.0 200 OK
Content-Type: text/html
Set-Cookie: yummy_cookie=chocolate
Set-Cookie: tasty_cookie=strawberry

[conteúdo da página]
```

> [!NOTE]
> Veja como usar o cabeçalho `Set-Cookie` em várias linguagens/frameworks de servidor: [PHP](https://www.php.net/manual/en/function.setcookie.php), [Node.js](https://nodejs.org/docs/latest-v19.x/api/http.html#responsesetheadername-value), [Python](https://docs.python.org/3/library/http.cookies.html), [Ruby on Rails](https://api.rubyonrails.org/classes/ActionDispatch/Cookies.html).

Quando uma nova requisição é feita, o navegador geralmente envia de volta ao servidor, dentro de um cabeçalho HTTP {{HTTPHeader("Cookie")}}, os cookies armazenados anteriormente para o domínio atual:

```http
GET /sample_page.html HTTP/2.0
Host: www.example.org
Cookie: yummy_cookie=chocolate; tasty_cookie=strawberry
```

### Remoção: definindo o tempo de vida de um cookie

Você pode especificar uma data de expiração ou um período após o qual o cookie deve ser excluído e deixar de ser enviado. Dependendo dos atributos definidos no cabeçalho {{HTTPHeader("Set-Cookie")}} quando os cookies são criados, eles podem ser cookies _permanentes_ ou _de sessão_:

- Cookies permanentes são excluídos após a data especificada no atributo `Expires`:

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 31 Oct 2021 07:28:00 GMT;
  ```

  ou após o período especificado no atributo `Max-Age`:

  ```http
  Set-Cookie: id=a3fWa; Max-Age=2592000
  ```

  > [!NOTE]
  > `Expires` está disponível há mais tempo que `Max-Age`; no entanto, `Max-Age` é menos propenso a erros e tem precedência quando ambos são definidos. A razão é que, quando você define uma data e hora em `Expires`, elas são relativas ao cliente em que o cookie está sendo definido. Se o servidor estiver configurado com um horário diferente, isso pode causar erros.

- Cookies _de sessão_ — cookies sem o atributo `Max-Age` nem `Expires` — são excluídos quando a sessão atual termina. O navegador define quando a "sessão atual" termina, e alguns navegadores usam a _restauração de sessão_ ao reiniciar. Isso pode fazer com que os cookies de sessão durem indefinidamente.

  > [!NOTE]
  > Se o seu site autentica usuários, ele deve regenerar e reenviar os cookies de sessão, mesmo os que já existem, sempre que um usuário se autenticar. Essa abordagem ajuda a evitar ataques de [fixação de sessão](https://community.owasp.org/attacks/Session_fixation), nos quais um terceiro pode reutilizar a sessão de um usuário.

Para remover um cookie imediatamente, defina o cookie novamente com o mesmo nome, caminho e domínio (se especificado) e coloque o atributo `Expires` em uma data no passado ou o atributo `Max-Age` em `0` ou em um valor negativo. Isso instrui o navegador a excluir o cookie imediatamente. Por exemplo:

```http
Set-Cookie: id=a3fWa; Max-Age=0
```

Você também pode apagar todos os cookies associados a um domínio registrável usando o cabeçalho de resposta {{httpheader("Clear-Site-Data")}}.
Por exemplo, o cabeçalho a seguir, enviado de `https://foo.example.com/`, apagaria todos os cookies enviados por `example.com` e por todos os seus subdomínios, como `all.bar.example.com`.

```http
Clear-Site-Data: "cookies"
```

Existem técnicas projetadas para recriar cookies depois que eles são excluídos. Elas são conhecidas como cookies "zumbi". Essas técnicas violam os princípios de [privacidade](#privacidade_e_rastreamento) e de controle do usuário, podem violar as [regulamentações de privacidade de dados](#regulamentações_relacionadas_a_cookies) e podem sujeitar a responsabilização legal o site que as utilizar.

### Atualizando valores de cookies

Para atualizar um cookie via HTTP, o servidor pode enviar um cabeçalho {{HTTPHeader("Set-Cookie")}} com o nome do cookie existente e um novo valor. Por exemplo:

```http
Set-Cookie: id=new-value
```

Há vários motivos para fazer isso, por exemplo, se o usuário atualizou suas preferências e a aplicação quer refletir as mudanças nos dados do lado do cliente (você também poderia fazer isso com um mecanismo de armazenamento no cliente, como o [Web Storage](/pt-BR/docs/Web/API/Web_Storage_API)).

#### Atualizando cookies via JavaScript

No navegador, você pode criar novos cookies via JavaScript usando a propriedade {{domxref("Document.cookie")}} ou a [API Cookie Store](/pt-BR/docs/Web/API/Cookie_Store_API), que é assíncrona. Note que todos os exemplos abaixo usam `Document.cookie`, por ser a opção mais amplamente suportada e estabelecida.

```js
document.cookie = "yummy_cookie=chocolate";
document.cookie = "tasty_cookie=strawberry";
```

Você também pode acessar os cookies existentes e definir novos valores para eles:

```js
console.log(document.cookie);
// exibe "yummy_cookie=chocolate; tasty_cookie=strawberry"

document.cookie = "yummy_cookie=blueberry";

console.log(document.cookie);
// exibe "tasty_cookie=strawberry; yummy_cookie=blueberry"
```

Por motivos de segurança, não é possível alterar valores de cookies enviando diretamente um cabeçalho `Cookie` atualizado ao iniciar uma requisição, por exemplo, via {{domxref("Window/fetch", "fetch()")}} ou {{domxref("XMLHttpRequest")}}.

Há bons motivos para não permitir que o JavaScript modifique cookies. Você pode impedir que o JavaScript acesse um cookie especificando o atributo `HttpOnly` (veja a referência de [`Set-Cookie`](/pt-BR/docs/Web/HTTP/Reference/Headers/Set-Cookie)) durante sua criação. Veja a seção [Segurança](#segurança) para mais detalhes.

## Segurança

Quando você armazena informações em cookies, por padrão todos os valores são visíveis para o usuário final e podem ser alterados por ele. Você certamente não quer que seus cookies sejam usados de forma indevida — por exemplo, acessados ou modificados por agentes mal-intencionados, ou enviados a domínios aos quais não deveriam ser enviados. As consequências possíveis variam de incômodas — aplicações que não funcionam ou que se comportam de maneira estranha — a catastróficas. Um criminoso pode, por exemplo, roubar um ID de sessão e usá-lo para definir um cookie que faça parecer que ele está logado como outra pessoa, assumindo o controle de sua conta bancária ou de e-commerce.

Você pode proteger seus cookies de várias maneiras, que são apresentadas nesta seção.

### Bloqueie o acesso aos seus cookies

Você pode garantir que os cookies sejam enviados com segurança e que não sejam acessados por partes ou scripts não pretendidos de duas formas: com o atributo `Secure` e com o atributo `HttpOnly`:

```http
Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly
```

- Um cookie com o atributo `Secure` só é enviado ao servidor em uma requisição criptografada pelo protocolo HTTPS. Ele nunca é enviado por HTTP sem proteção (exceto em localhost, embora essa exceção não seja suportada pelo Safari), o que significa que atacantes do tipo [_manipulator in the middle_ (MITM)](/pt-BR/docs/Web/Security/Attacks/MITM) não conseguem acessá-lo com facilidade. Sites inseguros (com `http:` na URL) não podem definir cookies com o atributo `Secure`. No entanto, não presuma que `Secure` impede todo acesso a informações sensíveis nos cookies. Por exemplo, alguém com acesso ao disco rígido do cliente (ou ao JavaScript, se o atributo `HttpOnly` não estiver definido) pode ler e modificar as informações.

- Um cookie com o atributo `HttpOnly` não pode ser acessado pelo JavaScript, por exemplo, usando {{domxref("Document.cookie")}}; ele só pode ser acessado quando chega ao servidor. Cookies que mantêm sessões de usuário, por exemplo, devem ter o atributo `HttpOnly` definido — seria realmente inseguro disponibilizá-los ao JavaScript. Essa precaução ajuda a mitigar ataques de _cross-site scripting_ ([XSS](/pt-BR/docs/Web/Security/Attacks/XSS)).

> [!NOTE]
> Dependendo da aplicação, você pode preferir usar um identificador opaco que o servidor consulta, em vez de armazenar informações sensíveis diretamente em cookies, ou investigar mecanismos alternativos de autenticação/confidencialidade, como [JSON Web Tokens](https://www.jwt.io/).

### Defina para onde os cookies são enviados

Os atributos `Domain` e `Path` definem o _escopo_ de um cookie: para quais URLs os cookies são enviados.

- O atributo `Domain` especifica qual servidor pode receber o cookie. Se especificado, os cookies ficam disponíveis no servidor indicado e em seus subdomínios. Por exemplo, se você definir `Domain=mozilla.org` a partir de `mozilla.org`, os cookies ficam disponíveis nesse domínio e em subdomínios como `developer.mozilla.org`.

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly; Domain=mozilla.org
  ```

  Se o cabeçalho `Set-Cookie` não especificar o atributo `Domain`, os cookies ficam disponíveis no servidor que os define, _mas não em seus subdomínios_. Portanto, especificar `Domain` é menos restritivo do que omiti-lo.
  Note que um servidor só pode definir o atributo `Domain` como o seu próprio domínio ou um domínio pai, nunca como um subdomínio ou outro domínio qualquer.
  Assim, por exemplo, um servidor com o domínio `foo.example.com` pode definir o atributo como `example.com` ou `foo.example.com`, mas não como `bar.foo.example.com` nem `elsewhere.com` (os cookies ainda seriam _enviados_ para subdomínios como `bar.foo.example.com`, porém).
  Veja [Domínios inválidos](/pt-BR/docs/Web/HTTP/Reference/Headers/Set-Cookie#domínios_inválidos) para mais detalhes.

- O atributo `Path` indica um caminho de URL que deve existir na URL requisitada para que o cabeçalho `Cookie` seja enviado. Por exemplo:

  ```http
  Set-Cookie: id=a3fWa; Expires=Thu, 21 Oct 2021 07:28:00 GMT; Secure; HttpOnly; Path=/docs
  ```

  O caractere `%x2F` ("/") é considerado um separador de diretórios, e os subdiretórios também correspondem. Por exemplo, se você definir `Path=/docs`, estes caminhos de requisição correspondem:
  - `/docs`
  - `/docs/`
  - `/docs/Web/`
  - `/docs/Web/HTTP`

  Mas estes caminhos de requisição não correspondem:
  - `/`
  - `/docsets`
  - `/fr/docs`

  > [!NOTE]
  > O atributo `path` permite controlar quais cookies o navegador envia com base nas diferentes partes de um site.
  > Ele não se destina a ser uma medida de segurança e [não protege](/pt-BR/docs/Web/API/Document/cookie#security) contra a leitura não autorizada do cookie a partir de outro caminho.

### Controlando cookies de terceiros com `SameSite`

O atributo `SameSite` (veja a referência de [`Set-Cookie`](/pt-BR/docs/Web/HTTP/Reference/Headers/Set-Cookie)) permite que os servidores especifiquem se/quando os cookies são enviados em requisições entre sites (_cross-site_), ou seja, [cookies de terceiros](/pt-BR/docs/Web/Privacy/Guides/Third-party_cookies). Requisições entre sites são aquelas em que o {{Glossary("Site", "site")}} (o domínio registrável) e/ou o esquema (http ou https) não correspondem ao site que o usuário está visitando no momento. Isso inclui requisições enviadas quando links em outros sites são clicados para navegar até o seu site, e qualquer requisição enviada por conteúdo de terceiros incorporado.

O `SameSite` ajuda a evitar o vazamento de informações, preservando a [privacidade](#privacidade_e_rastreamento) do usuário e oferecendo alguma proteção contra ataques de {{Glossary("CSRF", "falsificação de requisição entre sites")}}. Ele aceita três valores possíveis: `Strict`, `Lax` e `None`:

- `Strict` faz o navegador enviar o cookie apenas em resposta a requisições originadas do site de origem do cookie. Deve ser usado quando você tem cookies ligados a funcionalidades que sempre ficam atrás de uma navegação inicial, como autenticação ou armazenamento das informações do carrinho de compras.

  ```http
  Set-Cookie: cart=110045_77895_53420; SameSite=Strict
  ```

  > [!NOTE]
  > Cookies usados para informações sensíveis também devem ter um [tempo de vida](#remoção_definindo_o_tempo_de_vida_de_um_cookie) curto.

- `Lax` é semelhante, exceto que o navegador também envia o cookie quando o usuário _navega_ até o site de origem do cookie (mesmo que venha de outro site). Isso é útil para cookies que afetam a exibição de um site — por exemplo, você pode ter informações de produtos de um parceiro junto com um link de afiliado no seu site. Quando esse link é seguido até o site do parceiro, ele pode querer definir um cookie indicando que o link de afiliado foi seguido, o que exibe um banner de recompensa e dá um desconto se o produto for comprado.

  ```http
  Set-Cookie: affiliate=e4rt45dw; SameSite=Lax
  ```

- `None` especifica que os cookies são enviados tanto em requisições do próprio site quanto em requisições entre sites. Isso é útil se você quiser enviar cookies junto com requisições feitas a partir de conteúdo de terceiros incorporado em outros sites, por exemplo, provedores de publicidade ou de análise de dados. Note que, se `SameSite=None` for definido, o atributo `Secure` também deve ser definido — `SameSite=None` exige um _contexto seguro_.

  ```http
  Set-Cookie: widget_session=7yjgj57e4n3d; SameSite=None; Secure; HttpOnly
  ```

Se nenhum atributo `SameSite` for definido, alguns navegadores tratam o cookie como `Lax` por padrão.

### Prefixos de cookies

Pelo próprio design do mecanismo de cookies, um servidor não consegue confirmar que um cookie foi definido a partir de uma origem segura nem sequer saber _onde_ um cookie foi originalmente definido.

Uma aplicação em um subdomínio pode definir um cookie com o atributo `Domain`, o que dá acesso a esse cookie em todos os outros subdomínios. Esse mecanismo pode ser abusado em um ataque de [fixação de sessão](https://community.owasp.org/attacks/Session_fixation).

Como [medida de defesa em profundidade](<https://en.wikipedia.org/wiki/Defense_in_depth_(computing)>), você pode usar _prefixos de cookies_ para impor restrições específicas aos atributos de um cookie em agentes de usuário que os suportem. Todos os prefixos de cookies começam com um sublinhado duplo (`__`) e terminam com um hífen (`-`). Há quatro prefixos disponíveis:

- **`__Secure-`**: cookies com nomes que começam com `__Secure-` devem ser definidos com o atributo `Secure` por uma página segura (HTTPS).
- **`__Host-`**: cookies com nomes que começam com `__Host-` devem ser definidos com o atributo `Secure` por uma página segura (HTTPS). Além disso, não podem ter o atributo `Domain` especificado, e o atributo `Path` deve ser definido como `/`. Isso garante que esses cookies sejam enviados apenas ao host que os definiu, e não a qualquer outro host do domínio. Também garante que eles sejam definidos para o host inteiro e não possam ser sobrescritos em nenhum caminho desse host. Essa combinação resulta em um cookie que chega o mais perto possível de tratar a origem como um limite de segurança.
- **`__Http-`**: cookies com nomes que começam com `__Http-` devem ser definidos com a flag `Secure` por uma página segura (HTTPS) e, além disso, devem ter o atributo `HttpOnly` definido, para provar que foram definidos por meio do cabeçalho `Set-Cookie` (eles não podem ser definidos nem modificados por recursos do JavaScript como {{domxref("Document.cookie")}} ou a [API Cookie Store](/pt-BR/docs/Web/API/Cookie_Store_API)).
- **`__Host-Http-`**: cookies com nomes que começam com `__Host-Http-` devem ser definidos com a flag `Secure` por uma página segura (HTTPS) e devem ter o atributo `HttpOnly` definido, para provar que foram definidos por meio do cabeçalho `Set-Cookie`. Além disso, também têm as mesmas restrições dos cookies com prefixo `__Host-`. Essa combinação resulta em um cookie que chega o mais perto possível de tratar a origem como um limite de segurança e, ao mesmo tempo, garante que desenvolvedores e operadores de servidores saibam que seu escopo se limita a requisições HTTP.

O navegador rejeita cookies com esses prefixos que não cumpram suas restrições. Como o servidor da aplicação só verifica um nome de cookie específico ao determinar se o usuário está autenticado ou se um token CSRF está correto, isso funciona, na prática, como uma medida de defesa contra a [fixação de sessão](https://community.owasp.org/attacks/Session_fixation).

> [!NOTE]
> No servidor, a aplicação web _deve_ verificar o nome completo do cookie, incluindo o prefixo. Os agentes de usuário _não_ removem o prefixo do cookie antes de enviá-lo no cabeçalho {{HTTPHeader("Cookie")}} da requisição.

Para mais informações sobre os prefixos de cookies e o estado atual do suporte nos navegadores, veja a seção [Prefixo do cookie](/pt-BR/docs/Web/HTTP/Reference/Headers/Set-Cookie#prefixo_do_cookie) do artigo de referência do `Set-Cookie`.

## Privacidade e rastreamento

Mais acima, vimos como o atributo `SameSite` pode ser usado para controlar quando os cookies de terceiros são enviados e que isso pode ajudar a preservar a privacidade do usuário. A privacidade é uma consideração muito importante ao construir sites que, quando bem feita, pode gerar confiança nos usuários. Se for mal feita, pode destruir completamente essa confiança e causar todo tipo de problema.

Cookies de terceiros podem ser definidos por conteúdo de terceiros incorporado em sites por meio de {{htmlelement("iframe")}}s. Eles têm muitos usos legítimos, como compartilhar informações de perfil do usuário, contar impressões de anúncios ou coletar dados de análise em diferentes domínios relacionados.

No entanto, os cookies de terceiros também podem ser usados para criar experiências invasivas e incômodas para o usuário. Um servidor de terceiros pode criar um perfil do histórico e dos hábitos de navegação de um usuário com base nos cookies enviados a ele pelo mesmo navegador ao acessar vários sites. O exemplo clássico é quando você pesquisa informações sobre um produto em um site e depois é perseguido pela web por anúncios de produtos semelhantes, onde quer que vá.

Alguns navegadores bloqueiam cookies de terceiros por padrão. Cookies de terceiros (ou apenas cookies de rastreamento) também podem ser bloqueados por outras configurações ou extensões do navegador.

> [!NOTE]
> O bloqueio de cookies pode fazer com que alguns componentes de terceiros (como widgets de redes sociais) não funcionem como o esperado. À medida que os navegadores impõem mais restrições aos cookies de terceiros, os desenvolvedores devem começar a buscar formas de reduzir a dependência deles.

Veja nosso artigo [Cookies de terceiros](/pt-BR/docs/Web/Privacy/Guides/Third-party_cookies) para informações detalhadas sobre cookies de terceiros, os problemas associados a eles e as alternativas disponíveis. Veja nossa página inicial de [Privacidade](/pt-BR/docs/Web/Privacy) para mais informações sobre privacidade em geral.

## Regulamentações relacionadas a cookies

A legislação ou as regulamentações que abrangem o uso de cookies incluem:

- O [Regulamento Geral sobre a Proteção de Dados](https://gdpr.eu/) (GDPR) na União Europeia
- A Diretiva ePrivacy da UE
- A Lei de Privacidade do Consumidor da Califórnia (CCPA)

Essas regulamentações têm alcance global. Elas se aplicam a qualquer site da _World Wide_ Web que usuários dessas jurisdições acessem (a UE e a Califórnia, com a ressalva de que a lei da Califórnia se aplica apenas a entidades com receita bruta acima de 25 milhões de dólares, entre outras condições).

Essas regulamentações incluem requisitos como:

- Notificar os usuários de que o seu site usa cookies.
- Permitir que os usuários recusem o recebimento de alguns ou de todos os cookies.
- Permitir que os usuários utilizem a maior parte do seu serviço sem receber cookies.

Pode haver outras regulamentações que regem o uso de cookies na sua localidade. Cabe a você conhecê-las e cumpri-las. Existem empresas que oferecem código de "banner de cookies" para ajudar a cumprir essas regulamentações.

> [!NOTE]
> As empresas devem divulgar os tipos de cookies que usam em seus sites, por transparência e para cumprir as regulamentações. Por exemplo, veja o [aviso do Google sobre os tipos de cookies que ele usa](https://policies.google.com/technologies/cookies#types-of-cookies) e o [Aviso de Privacidade de Sites, Comunicações e Cookies](https://www.mozilla.org/en-US/privacy/websites/#cookies) da Mozilla.

## Veja também

- Cabeçalhos HTTP relacionados: {{HTTPHeader("Set-Cookie")}}, {{HTTPHeader("Cookie")}}
- APIs JavaScript relacionadas: {{domxref("Document.cookie")}}, {{domxref("Navigator.cookieEnabled")}}, [API Cookie Store](/pt-BR/docs/Web/API/Cookie_Store_API)
- [Cookies de terceiros](/pt-BR/docs/Web/Privacy/Guides/Third-party_cookies)
- [Especificação dos cookies: RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265)
- [Cookies, o GDPR e a Diretiva ePrivacy](https://gdpr.eu/cookies/)
