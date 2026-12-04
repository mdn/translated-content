---
title: "ARIA: suggestion ロール"
short-title: suggestion
short-title: suggestion
slug: Web/Accessibility/ARIA/Reference/Roles/suggestion_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`suggestion` ロールは、編集可能な文書に対する単一の変更提案を意味的に表します。これは、`insertion` ロールを持つ要素と `deletion` ロールを持つ要素を囲む要素に使用してください。

## ベストプラクティス

### HTML を推奨

[`<ins>`](/ja/docs/Web/HTML/Reference/Elements/ins) 要素と [`<del>`](/ja/docs/Web/HTML/Reference/Elements/del) 要素を使用すると、そのセクションが `insertion` ロールまたは `deletion` ロールを持つことがブラウザーから自動的に伝えられます。可能な限り、HTML 要素を使用してください。

## 例

挿入*と*削除の両方を含むコンテンツの変更がある場合、スクリーンリーダーのユーザーには、この 2 つが関連しているかどうかを判断する方法がありません。これが `role="suggestion"` の役割であり、次のように両方をラップする要素に設定してください：

```html
<p>
  フリーダのペットは
  <span role="suggestion">
    <span role="deletion">ルナという名前の黒猫</span>
    <span role="insertion"
      >タイニーという名前の紫色のティラノサウルス</span
    ></span
  >です。
</p>
```

誰がいつ提案したかを示す情報ボックスを提供し、 [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) を介して提案と関連付けることもできます：

```html
<p>
  フリーダのペットは
  <span role="suggestion" aria-details="comment-source">
    <span role="deletion">ルナという名前の黒猫</span>
    <span role="insertion"
      >タイニーという名前の紫色のティラノサウルス</span
    ></span
  >です。
</p>

<div id="comment-source">
  Chris による提案、
  <time datetime="2019-03-30T19:29">2019 年 3 月 30 日 19:29</time>
</div>
```

ブラウザーは、これらのロールを暗黙的に公開する HTML 要素を使用する場合、削除には既定の黒い取り消し線を、挿入には黒い下線を表示する傾向があります。一方、div などの HTML 要素を変更するために明示的な ARIA ロールを使用する場合は、その削除や挿入の視覚的なスタイルをカスタマイズするために CSS を使用する必要があります。

## 仕様書

WAI-ARIA 1.3 の一部になる予定で、現在もドラフト作成中です。
