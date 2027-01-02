---
title: "ARIA: sectionheader ロール"
short-title: sectionheader
slug: Web/Accessibility/ARIA/Reference/Roles/sectionheader_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

`sectionheader` ロールは、見出し、導入文、執筆者や発行日などのメタデータなど、ページ内のセクションの導入的な内容を定義します。

```html
<article>
  <div role="sectionheader">
    <h2>毎日パッタイ</h2>
    <p><time datetime="2026-09-23">9 月 23 日</time>に Dara が投稿。</p>
  </div>
  <!-- 記事の内容 -->
</article>
```

これは記事のヘッダーです。代わりに {{HTMLElement('header')}} 要素を使用することを推奨します。

```html
<article>
  <header>
    <h2>毎日パッタイ</h2>
    <p><time datetime="2026-09-23">9 月 23 日</time>に Dara が投稿。</p>
  </header>
  <!-- 記事の内容 -->
</article>
```

## 解説

`sectionheader` ロールは、それが入れ子になっているセクション、例えば {{HTMLElement('article')}}、{{HTMLElement('section')}}、または [`region`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role) ロールを持つ要素のヘッダーを識別します。これは、ランドマークロールである [`banner`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) に対応するセクションレベルのロールです。`banner` は、ロゴやグローバルナビゲーションなど、すべてのページで繰り返されるサイト向けのコンテンツを含みます。`sectionheader` は、そのセクション自体だけを紹介します。

`sectionheader` ロールは[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#ランドマークロール)ではないため、ページに含まれるセクションの数だけセクションヘッダーを置くことができます。

{{HTMLElement('header')}} 要素は、{{HTMLElement('article')}}、{{HTMLElement('aside')}}、{{HTMLElement('main')}}、{{HTMLElement('nav')}}、{{HTMLElement('section')}} 要素の内部に（どの深さであっても）入れ子になっている場合、`sectionheader` ロールを持ちます。それ以外の場合は `banner` ロールを持ちます。

### 関連する ARIA ロール、ステート、プロパティ

- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) および [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : セクションヘッダーにアクセス可能な名前を与えます。ブラウザーと支援技術では、アクセス可能な名前がなく、フォーカス可能でなく、ほかのグローバル ARIA 属性もない要素の `sectionheader` ロールを公開しない場合があります。

> [!NOTE]
> セクション内で {{HTMLElement('header')}} 要素を使用すると、その要素が `sectionheader` ロールを持つことが自動的に示されます。ARIA ロールより意味を持つ HTML 要素を優先してください。

## ベストプラクティス

### HTML を優先

{{HTMLElement('header')}} 要素を {{HTMLElement('article')}}、{{HTMLElement('aside')}}、{{HTMLElement('main')}}、{{HTMLElement('nav')}}、{{HTMLElement('section')}} 要素の内部で使用すると、その要素に `sectionheader` ロールが与えられます。可能であれば、`role="sectionheader"` よりも `<header>` を使用してください。

### サイトヘッダーには `banner` を使用

サイトのすべてのページで繰り返されるヘッダーコンテンツに `sectionheader` を使用しないでください。区分化要素内に入れ子になっていない `<header>` 要素、または [`banner`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) ロールを使用します。

## 例

### サイトヘッダーと記事ヘッダー

次の例では、ページに 2 つの {{HTMLElement("header")}} 要素があります。最初の要素は {{HTMLElement("body")}} の直接の子であるため、`banner` ロールを持ちます。2 番目の要素は {{HTMLElement("article")}} 内に入れ子になっているため、`sectionheader` ロールを持ちます。

```html
<body>
  <header>
    <a href="/">レシピ</a>
    <nav>
      <!-- サイトナビゲーション -->
    </nav>
  </header>
  <main>
    <article>
      <header>
        <h2>毎日パッタイ</h2>
        <p><time datetime="2026-09-23">9 月 23 日</time>に Dara が投稿。</p>
      </header>
      <!-- 記事の内容 -->
    </article>
  </main>
</body>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement("header")}} 要素
- [ARIA: `banner` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role)
- [ARIA: `sectionfooter` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role)
- [ARIA: `region` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role)
- [HTML セクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
