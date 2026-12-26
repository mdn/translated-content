---
title: Лучшие практики и советы по веб-производительности
short-title: Лучшие практики и советы
slug: Learn_web_development/Extensions/Performance/Best_practices
l10n:
  sourceCommit: b7f0930346223bb7a1b2e425e7dfdc8be3a4af5d
---

{{PreviousMenu("Learn_web_development/Extensions/Performance/business_case_for_performance", "Learn_web_development/Extensions/Performance")}}

Есть много [причин](https://web.dev/learn/performance/why-speed-matters), по которым ваш веб-сайт должен работать как можно лучше.
Ниже приведён краткий обзор лучших практик, инструментов и API со ссылками на более подробную информацию по каждой теме.

## Лучшие практики

- Начните с изучения [критического пути рендеринга](/ru/docs/Web/Performance/Guides/Critical_rendering_path) браузера. Это знание поможет вам понять, как улучшить производительность сайта.
- Используйте _подсказки о ресурсах_, такие как [`rel=preconnect`](/ru/docs/Web/HTML/Reference/Attributes/rel/preconnect), [`rel=dns-prefetch`](/ru/docs/Web/HTML/Reference/Attributes/rel/dns-prefetch), [`rel=prefetch`](/ru/docs/Web/HTML/Reference/Attributes/rel/prefetch), [`rel=preload`](/ru/docs/Web/HTML/Reference/Attributes/rel/preload).
- Сведите размер JavaScript к [минимуму](https://medium.com/@addyosmani/the-cost-of-javascript-in-2018-7d8950fbb5d4). Используйте только столько JavaScript, сколько нужно для текущей страницы.
- Факторы производительности [CSS](/ru/docs/Learn_web_development/Extensions/Performance/CSS)
- Используйте {{Glossary("HTTP_2", "HTTP/2")}} на своём сервере (или CDN).
- Используйте CDN для ресурсов, что может значительно сократить время загрузки.
- Сжимайте ресурсы с помощью [gzip](https://www.gnu.org/software/gzip/), [Brotli](https://github.com/google/brotli) и [Zopfli](https://github.com/google/zopfli).
- Оптимизация изображений (по возможности используйте CSS-анимацию или SVG).
- Ленивая загрузка частей приложения, находящихся за пределами области просмотра. Если вы её используете, предусмотрите запасной вариант для SEO (например, отрисовку полной страницы для трафика ботов), скажем, с помощью атрибута [`loading`](/ru/docs/Web/HTML/Reference/Elements/img#loading) элемента {{HTMLElement("img")}} или аналогично для элементов {{HTMLElement("iframe")}}, {{HTMLElement("video")}}, {{HTMLElement("audio")}}.
- Также крайне важно понимать, что действительно важно для ваших пользователей. Это может быть не абсолютное время загрузки, а [восприятие пользователями](/ru/docs/Learn_web_development/Extensions/Performance/Perceived_performance).

## Быстрые улучшения

### CSS

Веб-производительность — это прежде всего пользовательский опыт и воспринимаемая производительность. Как мы узнали из документа о [критическом пути рендеринга](/ru/docs/Web/Performance/Guides/Critical_rendering_path), подключение CSS с помощью традиционного тега link с `rel="stylesheet"` выполняется синхронно и блокирует отрисовку. Оптимизируйте отрисовку страницы, устранив блокирующий CSS.

Чтобы загружать CSS асинхронно, можно установить тип медиа `print`, а после загрузки изменить его на `all`. Для этого нужен JavaScript, поэтому важно включить тег `<noscript>` с традиционным запасным вариантом.

```html
<link
  id="my-stylesheet"
  rel="stylesheet"
  href="/path/to/my.css"
  media="print" />
<noscript><link rel="stylesheet" href="/path/to/my.css" /></noscript>
```

```js
const stylesheet = document.getElementById("my-stylesheet");
stylesheet.addEventListener("load", () => {
  stylesheet.media = "all";
});
```

Недостаток этого подхода — кратковременное отображение нестилизованного текста (FOUT). Самый простой способ решить эту проблему — встроить CSS, необходимый для содержимого, которое отрисовывается в верхней части страницы, то есть того, что видно в области просмотра браузера до прокрутки. Эти стили улучшат воспринимаемую производительность, поскольку для CSS не требуется запрос файла.

```html
<style>
  /* Вставьте сюда свой CSS */
</style>
```

### JavaScript

Избегайте блокировки со стороны JavaScript, используя атрибуты [`async`](/ru/docs/Web/HTML/Reference/Elements/script) или [`defer`](/ru/docs/Web/HTML/Reference/Elements/script), либо подключайте ресурсы JavaScript после DOM-элементов страницы. JavaScript блокирует отрисовку только тех элементов, которые расположены в дереве DOM после тега script.

### Веб-шрифты

Форматы EOT и TTF по умолчанию не сжаты. Применяйте к этим типам файлов сжатие, например GZIP или Brotli. Используйте WOFF и WOFF2: в эти форматы сжатие уже встроено.

Внутри @font-face используйте font-display: swap. При использовании font-display: swap браузер не будет блокировать отрисовку и будет использовать заданные резервные системные шрифты. Подберите [насыщенность шрифта](/ru/docs/Web/CSS/Reference/Properties/font-weight) так, чтобы она как можно точнее соответствовала веб-шрифту.

#### Веб-шрифты значков

По возможности избегайте веб-шрифтов значков и используйте сжатые SVG. Для дальнейшей оптимизации встраивайте данные SVG в HTML-разметку, чтобы избежать HTTP-запросов.

## Инструменты

- Научитесь использовать [инструменты разработчика Firefox](https://firefox-source-docs.mozilla.org/devtools-user/performance/index.html) для профилирования своего сайта.
- [PageSpeed Insights](https://pagespeed.web.dev/) может проанализировать вашу страницу и дать общие рекомендации по улучшению производительности.
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) может дать подробную разбивку по многим аспектам вашего сайта, включая производительность, SEO и доступность.
- Проверьте скорость своей страницы с помощью [WebPageTest.org](https://www.webpagetest.org/), где можно использовать разные типы реальных устройств и разные местоположения.
- Попробуйте [Chrome User Experience Report](https://developer.chrome.com/docs/crux/), который количественно оценивает метрики реальных пользователей.
- Определите [бюджет производительности](/ru/docs/Web/Performance/Guides/Performance_budgets).

### API

- Собирайте метрики пользователей с помощью библиотеки [boomerang](https://github.com/akamai/boomerang).
- Или собирайте их напрямую с помощью [window.performance.timing](/ru/docs/Web/API/Performance/timing)

### Чего не следует делать (плохие практики)

- Загружать всё
- Использовать несжатые медиафайлы

## Смотрите также

- <https://github.com/filamentgroup/loadCSS>
