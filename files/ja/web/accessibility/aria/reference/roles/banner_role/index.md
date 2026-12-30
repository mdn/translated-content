---
title: "ARIA: banner ロール"
short-title: banner
slug: Web/Accessibility/ARIA/Reference/Roles/banner_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

`banner` ロールは、サイト全体で共通のヘッダーを定義します。通常、ロゴ、会社名、検索機能、場合によってはグローバルナビゲーションやスローガンを含み、ページの最上部に配置されます。

デフォルトで、HTML の {{htmlelement("header")}} 要素は、{{htmlelement("aside")}}、{{htmlelement("article")}}、{{htmlelement("main")}}、{{htmlelement("nav")}}、{{htmlelement("section")}} の子孫でない限り、バナー `banner` ランドマークと同じ意味を持ちます。子孫である場合は {{htmlelement("header")}} 要素は [`sectionheader`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) ロールを公開し、サイト全体のバナーの相当品にはなりません。

## 解説

`banner` ランドマークロールは、適用されたコンテナー要素の暗黙の ARIA ロールを上書きします。これは、通常すべてのページの上部に繰り返し表示される、サイト共通のコンテンツに限って使用してください。

バナーには、通常ロゴやコーポレートアイデンティティ、おそらくサイト固有の検索ツールが含まれており、一般的にマーケティングチームがサイトの「ヘッダー」や「トップバナー」と呼ぶものです。[`header` 要素](/ja/docs/Web/HTML/Reference/Elements/header)の手法がそのバナーで使用されていない場合は、`role="banner"` の宣言を使用して支援技術にバナーランドマークを定義してください。

支援技術は、ページの `header` 要素が [`body` 要素](/ja/docs/Web/HTML/Reference/Elements/body) の子孫であり、かつ `article`、`aside`、`main`、`nav`、`section` のサブセクション内に含まれていない場合、`banner` として識別することができます。

各ページに `banner` ランドマークを持つことができますが、通常、`banner` ロールを持つ要素はページごとに 1 つだけにしてください。`document` ロールや `application` ロールを含むページでは、ネストされたそれぞれの `document` ロールや `application` ロールにも、`banner` ランドマークを 1 つ持たせることができます。ページに複数の `banner` ランドマークが含まれる場合は、それぞれに固有のアクセシブル名を付けてください。

### 関連する ARIA のロール、ステート、プロパティ

なし。

### キーボード操作

なし。

### 必要な JavaScript 機能

なし。

## ベストプラクティス

{{HTMLElement('header')}} 要素を使用すると、その要素のロールが `banner` であることが自動的に伝えられます。可能であれば、`banner` ロールではなく、意味を持つ `<header>` 要素の使用を優先してください。

`header` 要素を使用し、それがページ内のどのサブセクションにも含まれないようにするのが最善ですが、場合によっては、基盤となる HTML にアクセスできないこともあります。そのような場合は、JavaScript で `banner` として公開すべきページの要素に `banner` ロールを追加できます。このようにページのバナーを特定すると、サイトのアクセシビリティ向上に役立ちます。

## 例

ここでは、ナビゲーションへのスキップリンク、ロゴ、タイトル、サブタイトルを含む架空のバナーを示します。これがサイトのメインヘッダーであるため、コンテナー要素に `banner` ランドマークロールを追加しています。

```html-nolint
<div role="banner">
  <a href="#main" id="skipToMain" class="skiptocontent">メインコンテンツへスキップ</a>
  <img src="images/w3c.png" alt="W3C ロゴ" />
  <h1>ARIA ランドマーク</h1>
  <p>ページのサブセクションを特定して、移動しやすくする</p>
  <nav>…</nav>
</div>
```

上記の例は、HTML の `header` 要素を使って次のように記述することもできます。

```html-nolint
<header>
  <a href="#main" id="skipToMain" class="skiptocontent">メインコンテンツへスキップ</a>
  <img src="images/w3c.png" alt="W3C ロゴ" />
  <h1>ARIA ランドマーク</h1>
  <p>ページのサブセクションを特定して、移動しやすくする</p>
  <nav>…</nav>
</header>
```

## 仕様書

{{Specifications}}

## 関連情報

- [HTML `header` 要素](/ja/docs/Web/HTML/Reference/Elements/header)
- [W3C ランドマークの例](https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/examples/banner.html)<sup>(英語)</sup>
