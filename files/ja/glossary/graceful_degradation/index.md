---
title: Graceful degradation (グレースフルデグラデーション)
slug: Glossary/Graceful_degradation
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**グレースフルデグラデーション** (上品な劣化) とは、最新のブラウザーで動作する新しいウェブサイトやアプリケーションを構築しつつ、それほど良くはなくても古いブラウザーでも基本的なコンテンツや機能を提供できる代替環境を用意することを中心とした設計思想です。

{{Glossary("Polyfill","ポリフィル")}}を使用して JavaScript で不足している機能を構築することは可能ですが、 CSS のカスケードや HTML の代替の振る舞いなど、可能な限りスタイル設定やレイアウトなどの機能の代替案を用意する必要があります。

これは、複数の未知のユーザーエージェントからウェブサイトへアクセスされる状況下で、ウェブ開発者が最良のウェブサイトの開発に集中できるようにする有用なテクニックです。{{Glossary("Progressive enhancement","プログレッシブエンハンスメント")}}は関連するものの異なる考え方で、グレースフルデグラデーションとは反対方向のものだと見られることがよくあります。実際には、どちらのアプローチも有効であり、互いに補完し合うことがあります。

## 関連情報

- [Graceful degradation](https://en.wikipedia.org/wiki/Graceful_degradation) - Wikipedia<sup>(英語)</sup>
- [機能検出の実装](/ja/docs/Learn_web_development/Extensions/Testing/Feature_detection)
- 関連用語:
  - {{Glossary("Polyfill", "ポリフィル")}}
  - {{Glossary("Progressive enhancement", "プログレッシブエンハンスメント")}}
