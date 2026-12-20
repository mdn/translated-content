---
title: "`<header>` ヘッダー要素"
short-title: <header>
slug: Web/HTML/Reference/Elements/header
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

**`<header>`** は [HTML](/ja/docs/Web/HTML) の要素で、導入的なコンテンツ、ふつうは導入部やナビゲーション補助のグループを表します。見出し要素だけでなく、ロゴ、検索フォーム、著者名、その他の要素を含むこともできます。

{{InteractiveExample("HTML デモ: &lt;header&gt;", "tabbed-standard")}}

```html interactive-example
<header>
  <a class="logo" href="#">かわいい子犬急便！</a>
</header>

<article>
  <header>
    <h1>ビーグル犬</h1>
    <time>2014 年 12 月 8 日</time>
  </header>
  <p>
    ビーグル犬が<em>本当に</em>大好き！本当に、大好きなの。かわいいし、耳は本当にふわふわで柔らかいんだ！
  </p>
</article>
```

```css interactive-example
.logo {
  background: left / cover
    url("/shared-assets/images/examples/puppy-header.jpg");
  display: flex;
  height: 120px;
  align-items: center;
  justify-content: center;
  font:
    bold calc(1em + 2 * (100vw - 120px) / 100) "Dancing Script",
    fantasy;
  color: #ff0083;
  text-shadow: black 2px 2px 0.2rem;
}

header > h1 {
  margin-bottom: 0;
}

header > time {
  font: italic 0.7rem sans-serif;
}
```

## 属性

この要素には[グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)のみがあります。

## 使用上のメモ

[区分コンテンツ](/ja/docs/Web/HTML/Guides/Content_categories#区分コンテンツ)、{{htmlelement("main")}}、またはこれらの要素の暗黙的な ARIA ロールとして同じ ARIA ロールのある要素の中に含まれていない限り、`<header>` 要素は、ウェブサイト全体の [`banner`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) ランドマークロールと同じ意味を持ちます。これはグローバルサイトヘッダーを定義します。通常、ロゴ、会社名、検索機能、場合によってはグローバルナビゲーションやスローガンを含むことがあります。一般的にページの上部に配置されます。

そうでない場合、これらの要素内に含まれていると、そのランドマークとしての地位を失い、周囲のセクションに対する導入部またはナビゲーション補助のグループを表します。通常、周囲のセクションの見出し（`h1`～`h6` 要素）とオプションのサブ見出しが含まれていますが、これは必須では**ありません**。

### 歴史的な使用法

`<header>` 要素は、もともと HTML の初期に見出しのために存在していました。これは [the very first website](https://info.cern.ch/) に見られます。ある時点で見出しは [`<h1>` ～ `<h6>`](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements) となり、`<header>` が自由に別なロールを担うことができるようになりました。

## アクセシビリティ

`<header>` 要素が [`banner`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) ランドマークを定義するのは、そのコンテキストが {{HTMLElement('body')}} 要素のときです。

{{HTMLElement("main")}} 要素、{{HTMLElement("article")}}、{{HTMLElement("section")}}、{{HTMLElement("nav")}}、{{HTMLElement("aside")}} などの区分要素、またはこれらの要素と同じ暗黙の ARIA ロールを持つ要素の内部に配置された場合、`<header>` 要素は代わりに [`sectionheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) ロールを持ち、ランドマークとはみなされなくなります。この場合、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) を使用してラベルを付けることができます。

ブラウザーと支援技術では、アクセス可能な名前がなく、フォーカス可能でなく、ほかのグローバル ARIA 属性もない `<header>` の `sectionheader` ロールを公開しない場合があります。

## 例

### ページのヘッダー

```html
<header>
  <h1>メインページのタイトル</h1>
  <img src="mdn-logo-sm.png" alt="MDN ロゴ" />
</header>
```

#### 結果

{{EmbedLiveSample('Page Header')}}

### 記事のヘッダー

```html-nolint
<article>
  <header>
    <h2>プラネットアース</h2>
    <p>
      <time datetime="2017-10-04">2017 年 10 月 4 日</time>に Jane Smith が投稿
    </p>
  </header>
  <p>
    青緑の惑星に住む私たちは、まだ見ぬことが数多くあります。
  </p>
  <p><a href="https://example.com/the-planet-earth/">続きを読む…</a></p>
</article>
```

#### 結果

{{EmbedLiveSample('Article Header')}}

## 技術的概要

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/ja/docs/Web/HTML/Guides/Content_categories"
          >コンテンツカテゴリー</a
        >
      </th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ"
          >フローコンテンツ</a
        >,
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#知覚可能コンテンツ"
          >知覚可能コンテンツ</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている内容</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ"
          >フローコンテンツ</a
        >。但し、子孫に他の <code>&#x3C;header></code> や
        {{HTMLElement("footer")}} がないこと。
      </td>
    </tr>
    <tr>
      <th scope="row">タグの省略</th>
      <td>なし。開始タグと終了タグの両方が必須です。</td>
    </tr>
    <tr>
      <th scope="row">許可されている親要素</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ"
          >フローコンテンツ</a
        >を受け入れるすべての要素。ただし、{{HTMLElement("address")}}、{{HTMLElement("footer")}}、他の
        <code>&lt;header&gt;</code> 要素の子孫になることはできません。
      </td>
    </tr>
    <tr>
      <th scope="row">暗黙の ARIA ロール</th>
      <td>
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role">banner</a>,
        または
        <code><a href="/ja/docs/Web/HTML/Reference/Elements/article">article</a></code
        >, <code><a href="/ja/docs/Web/HTML/Reference/Elements/aside">aside</a></code
        >, <code><a href="/ja/docs/Web/HTML/Reference/Elements/main">main</a></code
        >, <code><a href="/ja/docs/Web/HTML/Reference/Elements/nav">nav</a></code>,
        <code><a href="/ja/docs/Web/HTML/Reference/Elements/section">section</a></code>
        の各要素、または
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role"
            >article</a
          ></code
        >,
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/complementary_role"
            >complementary</a
          ></code
        >,
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/main_role"
            >main</a
          ></code
        >,
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/navigation_role"
            >navigation</a
          ></code
        >,
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role"
            >region</a
          ></code
        > ロールの要素の子孫である場合は
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role"
          >sectionheader</a
        >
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

- 他の区分化関連要素: {{HTMLElement("body")}}、{{HTMLElement("nav")}}、{{HTMLElement("article")}}、{{HTMLElement("aside")}}、{{HTMLElement("Heading_Elements", "h1")}}、{{HTMLElement("Heading_Elements", "h2")}}、{{HTMLElement("Heading_Elements", "h3")}}、{{HTMLElement("Heading_Elements", "h4")}}、{{HTMLElement("Heading_Elements", "h5")}}、{{HTMLElement("Heading_Elements", "h6")}}、{{HTMLElement("footer")}}、{{HTMLElement("section")}}、{{HTMLElement("address")}}
