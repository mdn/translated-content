---
title: "ARIA: mark ロール"
short-title: mark
slug: Web/Accessibility/ARIA/Reference/Roles/mark_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`mark` ロールは、囲んでいるコンテキストにおいて関連性があるため、参照や注釈の目的でマークまたはハイライトされたコンテンツを示します。

## 解説

`mark` ロールは、参照目的でマーク/ハイライトされたテキストを含む HTML 要素を意味的に示します。これは、HTML の {{HTMLElement('mark')}} 要素と意味的に同等です。可能であれば、この要素を代わりに使用するべきです。

`mark` の使用例は `<mark>` 要素と全く同じです。これには、引用文内で特別な関心があるがオリジナルのソース資料ではマークされていないテキストのハイライト（印刷記事の文章をハイライトペンでマークするのと同等）、検索機能で見つかったテキストマッチのハイライトなど、ユーザーの現在の活動に関連するコンテンツの部分を示すことが含まれます。

構文ハイライトなどの純粋に装飾的なスタイリングには `mark` を使用しないでください。

`mark` 要素にはアクセシブル名を与えるべきではありません。[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) と [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) 属性の両方が `mark` では禁止されています。

## ベストプラクティス

### HTML を推奨

{{HTMLElement("mark")}} 要素を使用すると、ノードが `mark` ロールを持つことが自動的に伝わります。可能な限り、代わりにこの要素を使用してください。

## 例

以下の例では、コメントが付けられたドキュメントセクションがあります。コメントされたセクションは `<span role="mark">` を使ってマークアップされています。

```html-nolint
<p>
  曲の後半は徐々に盛り上がるクレッシェンドで、
  <span role="mark" aria-details="thread-1">ギターソロの終わり</span>に頂点を迎えてから、急激にフェードアウトします。
</p>

<div role="comment" id="thread-1" data-author="chris">
  <h3>Chris のコメント</h3>
  <p class="comment-text">この部分にはカウベルをもっと入れるべきだと思います。</p>
  <p><time datetime="2022-03-30T19:29">2022 年 3 月 30 日、19:29</time></p>
</div>
```

関連するコメントは、[`role="comment"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/comment_role) を含む {{HTMLElement('div')}} でラップされた HTML 構造を使ってマークアップされています。

コメントとコメントされているテキストを関連付けるには、コメントされているテキストを [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) 属性を含む要素でラップする必要があります。その値はコメントの ID である必要があります。

## 仕様書

まだ草案段階である [WAI-ARIA 1.3](https://w3c.github.io/aria/#mark) の一部になる予定です。

## 関連情報

- HTML {{HTMLElement('mark')}} 要素
