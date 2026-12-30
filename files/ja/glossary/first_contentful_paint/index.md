---
title: First Contentful Paint (FCP)
slug: Glossary/First_contentful_paint
l10n:
  sourceCommit: 3f058f207a00078456c19b9de46218af3f084420
---

**First Contentful Paint** (FCP) は、ブラウザーが DOM のコンテンツを初めて描画した時点を測る指標です。この描画によって、ページが読み込み中であることがユーザーに伝わります。最初の {{Glossary("Contentful paint", "コンテンツフルペイント")}} が完了すると、「何かが起きているのか」という問いに答えられます。

_First Contentful Paint_ のタイムスタンプは、ブラウザーがテキスト、画像（背景画像を含む）、動画、描画済みの canvas、または空ではない SVG を初めて描画した時点を示します。iframe 内のコンテンツは含みませんが、読み込み待ちのウェブフォントを使ったテキストは含みます。これは、ユーザーがページのコンテンツを利用し始められる最初の時点です。

## 関連情報

- [`PerformancePaintTiming`](/ja/docs/Web/API/PerformancePaintTiming)
- 関連する用語:
  - {{Glossary("Contentful paint", "コンテンツフルペイント")}}
  - {{Glossary("First Paint")}}
  - {{Glossary("Largest Contentful Paint")}}
  - {{Glossary("First Meaningful Paint")}}
- [First Contentful Paint](https://web.dev/articles/fcp)<sup>(英語)</sup>（web.dev、2023年）
