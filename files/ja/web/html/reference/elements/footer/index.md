---
title: "`<footer>` フッター要素"
short-title: <footer>
slug: Web/HTML/Reference/Elements/footer
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

**`<footer>`** は [HTML](/ja/docs/Web/HTML) の要素で、直近の[区分コンテンツ](/ja/docs/Web/HTML/Guides/Content_categories#区分コンテンツ)または[区分化ルート](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements#区分コンテンツのラベル付け)要素のフッターを表します。 `<footer>` には通常、そのセクションの著者に関する情報、関連文書へのリンク、著作権情報等を含めます。

{{InteractiveExample("HTML デモ: &lt;footer&gt;", "tabbed-standard")}}

```html interactive-example
<article>
  <h1>魔法使いになる方法</h1>
  <ol>
    <li>長く立派なひげを蓄えよう。</li>
    <li>背の高い、先のとがった帽子をかぶる。</li>
    <li>ひげのことは話したっけ？</li>
  </ol>
  <footer>
    <p>© 2018 ガンダルフ</p>
  </footer>
</article>
```

```css interactive-example
article {
  min-height: 100%;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

footer {
  display: flex;
  justify-content: center;
  padding: 5px;
  background-color: #45a1ff;
  color: white;
}
```

## 属性

この要素には[グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)のみがあります。

## 使用上のメモ

- セクションの著者や編集者の連絡先情報は、多くの場合 `<footer>` 要素内に {{HTMLElement("address")}} 要素として配置します。
- 区分コンテンツや区分化ルート要素の最も近い祖先が本体要素の場合、フッターはページ全体に適用されます。
- `<footer>` 要素は区分コンテンツではありません。つまり、この要素が新たな[アウトライン](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)を生成することはありません。

## アクセシビリティ

`<footer>` 要素は、そのコンテキストが {{HTMLElement("body")}} 要素の場合、[`contentinfo`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) ランドマークを定義します。

{{HTMLElement("main")}} 要素、{{HTMLElement("article")}}、{{HTMLElement("section")}}、{{HTMLElement("nav")}}、{{HTMLElement("aside")}} などの区分要素、またはこれらの要素と同じ暗黙の ARIA ロールを持つ要素の内部に配置された場合、`<footer>` 要素は代わりに [`sectionfooter`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) ロールを持ち、ランドマークとはみなされなくなります。この場合、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) を使用してラベルを付けることができます。

ブラウザーと支援技術では、アクセス可能な名前がなく、フォーカス可能でなく、ほかのグローバル ARIA 属性もない `<footer>` の `sectionfooter` ロールを公開しない場合があります。

Safari 13 のリリース以前は、 `contentinfo` の[ランドマークロール](/ja/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics#道しるべランドマーク_signpostlandmark)が [VoiceOver](https://help.apple.com/voiceover/info/guide/) によって適切に公開されていませんでした。古い Safari ブラウザーに対応する必要がある場合は、 `role="contentinfo"` を `footer` 要素に追加して、ランドマークが適切に表示されるようにしてください。

- 関連記事: [WebKit Bugzilla: 146930 – AX: HTML native elements (header, footer, main, aside, nav) should work the same as ARIA landmarks, sometimes they don't](https://webkit.org/b/146930)

## 例

```html
<body>
  <h3>FIFA World Cup top goalscorers</h3>
  <ol>
    <li>Miroslav Klose, 16</li>
    <li>Ronaldo Nazário, 15</li>
    <li>Gerd Müller, 14</li>
  </ol>

  <footer>
    <small>
      Copyright © 2023 Football History Archives. All Rights Reserved.
    </small>
  </footer>
</body>
```

```css
footer {
  text-align: center;
  padding: 5px;
  background-color: #abbaba;
  color: black;
}
```

{{EmbedLiveSample('Examples')}}

## 技術的概要

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/ja/docs/Web/HTML/Guides/Content_categories">コンテンツカテゴリー</a>
      </th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ">フローコンテンツ</a>, 知覚可能コンテンツ
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている内容</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ">フローコンテンツ</a>。ただし、子孫に他の <code>&#x3C;footer></code> や
        {{HTMLElement("header")}} がないもの。
      </td>
    </tr>
    <tr>
      <th scope="row">タグの省略</th>
      <td>なし。開始および終了タグは両方とも必須です。</td>
    </tr>
    <tr>
      <th scope="row">許可されている親要素</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ">フローコンテンツ</a>を受け入れるすべての要素。ただし、
        {{HTMLElement("address")}}, {{HTMLElement("header")}},
        他の <code>&#x3C;footer></code> の子孫要素として配置してはならない。
      </td>
    </tr>
    <tr>
      <th scope="row">暗黙の ARIA ロール</th>
      <td>
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role">contentinfo</a>、または
        <a href="/ja/docs/Web/HTML/Reference/Elements/article">article</a>,
        <a href="/ja/docs/Web/HTML/Reference/Elements/aside">aside</a>,
        <a href="/ja/docs/Web/HTML/Reference/Elements/main">main</a>,
        <a href="/ja/docs/Web/HTML/Reference/Elements/nav">nav</a>,
        <a href="/ja/docs/Web/HTML/Reference/Elements/section">section</a>
        のいずれかの要素、または
        <code><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role">article</a></code>,
        <code><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/complementary_role">complementary</a></code>,
        <code><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/main_role">main</a></code>,
        <code><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/navigation_role">navigation</a></code>,
        <code><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role">region</a></code> ロールがある要素の子である場合は
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role">sectionfooter</a>
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている ARIA ロール</th>
      <td>
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/group_role"><code>group</code></a>, <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role"><code>presentation</code></a>,
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/none_role"><code>none</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM インターフェイス</th>
      <td>{{domxref("HTMLElement")}}</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 他のセクション関連要素: {{HTMLElement("body")}}, {{HTMLElement("nav")}}, {{HTMLElement("article")}}, {{HTMLElement("aside")}}, {{HTMLElement("Heading_Elements", "h1")}}, {{HTMLElement("Heading_Elements", "h2")}}, {{HTMLElement("Heading_Elements", "h3")}}, {{HTMLElement("Heading_Elements", "h4")}}, {{HTMLElement("Heading_Elements", "h5")}}, {{HTMLElement("Heading_Elements", "h6")}}, {{HTMLElement("hgroup")}}, {{HTMLElement("header")}}, {{HTMLElement("section")}}, {{HTMLElement("address")}}
- [HTML のセクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [ARIA: Contentinfo ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role)
