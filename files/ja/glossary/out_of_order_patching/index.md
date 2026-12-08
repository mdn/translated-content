---
title: Out-of-order patching （順不同パッチ処理）
slug: Glossary/out_of_order_patching
l10n:
  sourceCommit: 96c0e251ee3d12f373fa1c4b3370a14b3a726db6
---

順不同パッチ処理とは、HTML コンテンツを、単一ドキュメントの上から下への順次フローとは異なる順序で配信することです。

これにより、生成や送信に時間がかかる可能性のある遅いコンポーネントを待つ間、初期コンテンツを保留しなくて済むため、体感パフォーマンスが向上します。これは、追加の処理を必要とする動的コンテンツ生成で典型的に見られ、[アイランドアーキテクチャパターン](https://jasonformat.com/islands-architecture/) によって広まりました。

順不同パッチ処理は従来、初期 HTML ドキュメントからコンテンツを完全に取り除き、JavaScript で DOM に追加する必要がありました。[`template for` による順不同パッチ処理](/ja/docs/Web/HTML/Reference/Elements/template#順不同パッチ処理) は、後から HTML にストリーミングされる `<template for>` 要素で更新されるマーカープレースホルダーを使うことで、初期 HTML に JavaScript なしでこれを可能にします。

## 関連情報

- [`template for` の順不同パッチ処理](/ja/docs/Web/HTML/Reference/Elements/template#順不同パッチ処理)
