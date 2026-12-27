---
title: "ARIA: log ロール"
short-title: log
slug: Web/Accessibility/ARIA/Reference/Roles/log_role
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

`log` ロールは、新しい情報が意味のある順序で追加され、古い情報が消える場合がある[ライブリージョン](/ja/docs/Web/Accessibility/ARIA/Guides/Live_regions)である要素を識別するために使用します。

## 解説

ログはライブリージョンの一種で、新しい情報が意味のある順序で追加され、古い情報が消える場合があります。例として、チャットログ、メッセージ履歴、ゲームログ、エラーログがあります。ほかのライブリージョンとは対照的に、このロールではログに新しい項目が追加されるタイミングと読み上げ順序の関係があります。ログには意味のある連続した内容があり、新しい情報は任意の位置ではなくログの末尾だけに追加されます。

ほかの種類のライブリージョンとは対照的に、ログは順序立てられており、新しい情報はログの末尾だけに追加されます。このロールが要素に追加されると、ブラウザーは支援技術製品へアクセシブルなログイベントを送信し、ユーザーに通知できます。

デフォルトでは、更新にはライブリージョンの変更部分だけが含まれ、ユーザーがアイドル状態のときに通知します。ロール `log` を持つ要素には、暗黙の `aria-live` 値として `polite` が設定されています。変更時にライブリージョン全体を読み上げる必要がある場合は、`aria-atomic="true"` を設定してください。できるだけすぐに通知し、ユーザーを中断させる可能性がある場合は、より積極的な更新のために `aria-live="assertive"` を設定できます。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-atomic`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-atomic)
  - : 支援技術が変更されたリージョンの全部または一部のどちらを提示すべきかを定義します。ロール `log` を持つ要素には、暗黙の `aria-atomic` 値として `false` が設定されています。

- [`aria-live`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live)
  - : 支援技術がコンテンツの更新をユーザーに通知するタイミングを定義します。ロール `log` を持つ要素には、暗黙の `aria-live` 値として `polite` が設定されています。つまり、スクリーンリーダーはユーザーがアイドル状態のときにログ内の変更を通知します。

- `aria-label` および `aria-labelledby`
  - : `log` にはアクセシブル名が必要です。目に見えるラベルがある場合は `aria-labelledby` を使用し、そうでない場合は `aria-label` を使用してください。

## ベストプラクティス

株価表示機のようにスクロールするテキストがある領域では、代わりに [`marquee`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/marquee_role) ロールを使用してください。

## 仕様書

{{Specifications}}

## 関連情報

- [ARIA: `alert` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/alert_role)
- [ARIA: `marquee` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/marquee_role)
- [ARIA: `status` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/status_role)
- [ARIA: `timer` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/timer_role)
- [ARIA ライブリージョン](/ja/docs/Web/Accessibility/ARIA/Guides/Live_regions)
