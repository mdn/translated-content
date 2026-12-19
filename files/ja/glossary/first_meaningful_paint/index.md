---
title: First Meaningful Paint (FMP)
slug: Glossary/First_meaningful_paint
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**First Meaningful Paint** (FMP) は、スクロールせずに見える範囲で最大のレイアウト変更が起こり、ウェブフォントの読み込みが完了した後のペイントです。最初の意味のあるペイントが完了したとき、「役に立つのか」という問いへの答えが「はい」になります。

FMP は、ページの読み込みのわずかな違いにもとても敏感です。そのため、一貫性のない（二峰性の）結果になることがあります。この指標の定義はブラウザー固有の実装詳細に依存するため、標準化できず、すべてのウェブブラウザーに実装されているわけでもありません。

> [!WARNING]
> First Meaningful Paint (FMP) は Lighthouse 6.0 で非推奨になりました。今後は、代わりに [LargestContentfulPaint API](https://wicg.github.io/largest-contentful-paint/)<sup>(英語)</sup> を使うことを検討してください。

## 関連情報

- 関連する用語:
  - {{Glossary("First Contentful Paint")}}
  - {{Glossary("Largest Contentful Paint")}}
