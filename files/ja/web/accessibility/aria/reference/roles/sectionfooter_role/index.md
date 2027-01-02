---
title: "ARIA: sectionfooter ロール"
short-title: sectionfooter
slug: Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

`sectionfooter` ロールは、執筆者、関連文書へのリンク、そのセクションだけに適用される著作権情報など、ページのセクションに関する情報を定義します。

```html
<article>
  <h2>毎日パッタイ</h2>
  <!-- 記事の内容 -->
  <div role="sectionfooter">
    <p>Dara による執筆。<a href="#">Dara のレシピをもっと見る</a>。</p>
  </div>
</article>
```

これは記事のフッターです。代わりに {{HTMLElement('footer')}} 要素を使用することを推奨します。

```html
<article>
  <h2>毎日パッタイ</h2>
  <!-- 記事の内容 -->
  <footer>
    <p>Dara による執筆。<a href="#">Dara のレシピをもっと見る</a>。</p>
  </footer>
</article>
```

## 解説

`sectionfooter` ロールは、それが入れ子になっているセクション、例えば {{HTMLElement('article')}}、{{HTMLElement('section')}}、または [`region`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role) ロールを持つ要素のフッターを識別します。これは、ランドマークロールである [`contentinfo`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) に対応するセクションレベルのロールです。`contentinfo` ランドマークには、すべてのページにある著作権情報やプライバシーに関する声明など、ページ全体またはサイト全体に関する情報が含まれます。`sectionfooter` には、そのセクション自体に関する情報だけが含まれます。

`sectionfooter` ロールは[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#ランドマークロール)ではないため、ページに含まれるセクションの数だけセクションフッターを置くことができます。

{{HTMLElement('footer')}} 要素は、{{HTMLElement('article')}}、{{HTMLElement('aside')}}、{{HTMLElement('main')}}、{{HTMLElement('nav')}}、{{HTMLElement('section')}} 要素の内部に（どの深さであっても）入れ子になっている場合、`sectionfooter` ロールを持ちます。それ以外の場合は `contentinfo` ロールを持ちます。

### 関連する ARIA ロール、ステート、プロパティ

- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) および [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : セクションフッターにアクセス可能な名前を与えます。ブラウザーと支援技術では、アクセス可能な名前がなく、フォーカス可能でなく、ほかのグローバル ARIA 属性もない要素の `sectionfooter` ロールを公開しない場合があります。

> [!NOTE]
> セクション内で {{HTMLElement('footer')}} 要素を使用すると、その要素が `sectionfooter` ロールを持つことが自動的に示されます。ARIA ロールより意味を持つ HTML 要素を優先してください。

## ベストプラクティス

### HTML を優先

{{HTMLElement('footer')}} 要素を {{HTMLElement('article')}}、{{HTMLElement('aside')}}、{{HTMLElement('main')}}、{{HTMLElement('nav')}}、{{HTMLElement('section')}} 要素の内部で使用すると、その要素に `sectionfooter` ロールが与えられます。可能であれば、`role="sectionfooter"` よりも `<footer>` を使用してください。

### サイトフッターには `contentinfo` を使用

サイトのすべてのページで繰り返されるコンテンツに `sectionfooter` を使用しないでください。その場合は [`contentinfo`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role) ロール、または区分化要素内に入れ子になっていない `<footer>` 要素を使用します。

## 例

### サイトフッターと記事フッター

次の例では、ページに 2 つの {{HTMLElement('footer')}} 要素があります。最初の要素は {{HTMLElement("article")}} 内に入れ子になっているため、`sectionfooter` ロールを持ちます。2 番目の要素は {{HTMLElement('body')}} の直接の子であるため、`contentinfo` ロールを持ちます。

```html
<body>
  <main>
    <article>
      <h2>毎日パッタイ</h2>
      <!-- 記事の内容 -->
      <footer>
        <p>
          カテゴリー: <a href="#">麺類</a>、<a href="#">タイ料理</a>。
          <a href="#">コメントを残す</a>。
        </p>
      </footer>
    </article>
  </main>
  <footer>
    <p>© 2026 レシピ。<a href="#">プライバシーポリシー</a>。</p>
  </footer>
</body>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('footer')}} 要素
- [ARIA: `contentinfo` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role)
- [ARIA: `sectionheader` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role)
- [ARIA: `region` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/region_role)
- [HTML セクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
