---
title: 権限要素
slug: Web/HTML/Guides/Permission_elements
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

**権限要素**（別名: **ページ埋め込み権限コントロール** (PEPC)）は、一貫性があり直感的な方法で、ユーザーが権限ゲート付きブラウザー機能と対話するためのコントロールを作成します。機能と対話するためのボタンを作成し、必要な権限を処理し、検証と制約によって使いやすさとアクセシビリティを保証します。また、データへのアクセスを提供する JavaScript インターフェイスを基盤としています。この記事では、権限要素に共通する機能について説明します。

## 権限要素の種類

- {{htmlelement("geolocation")}}
  - : 位置情報データへのアクセスする仕組みを提供します。{{domxref("HTMLGeolocationElement")}} インターフェイスも参照してください。
- {{htmlelement("install")}}
  - : [プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) をインストールするために使用できるページ内コントロールを作成します。{{domxref("HTMLInstallElement")}} インターフェイスも参照してください。

## 背景

ウェブプラットフォームがウェブサイトに公開する機能の一部は、強力な機能と見なされています。特定の用途にとって重要である一方、ウェブサイトに悪用される可能性があります。この悪用を軽減するため、ブラウザーは、ユーザーがサイトでその機能を使用する権限を付与した後に限り、ウェブサイトに機能の使用を許可します。通常、ウェブサイトはボタンを押すなどのユーザー操作への応答として JavaScript から権限リクエストを開始し、ユーザーにはブラウザーが生成した「許可」や「拒否」などの選択肢を持つダイアログボックスが表示されます。

これは問題を起こす可能性があります。ブラウザーが把握しているのは、ユーザー操作への応答としてウェブサイトが機能を使用しようとしたということだけで、ユーザーが実際にその機能を使用したいと考えたという信頼できる情報がないためです。そのため、文脈から外れた見落としやすい権限プロンプトがポップアップし、何を求められているのか分からずにユーザーが誤って拒否すると、回復が困難な状態になるなど、分かりにくい UX につながります。

このような機能を制御するユーザーインターフェイスは、ウェブサイトで実装される場合にはアクセシビリティが保証されず、一貫性のないものになり、ブラウザーの組み込みユーザーインターフェイスで実装される場合には発見しにくいものになっていました。

権限要素は、特定の強力な機能に固有のコンテンツを持つページ内ボタンを作成し、ユーザーがクリックしてリクエストを開始できるようにすることで、これらの問題を解決します。ブラウザーが要素のコンテンツを制御し、スタイルの設定方法を制限するため、クリックは明確な意図の信号となり、要素はサイト間で一貫性がありアクセシブルなものになります。要素を起動するとブラウザー所有の確認 UI が表示され、ブラウザーはユーザーが意図的にコントロールを操作したことを把握しているため、以前の拒否から回復するための簡単な方法を提供できます。

権限要素には、スタイル制約とともに[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)などの悪用からユーザーを保護する[検証](#検証とブロック)システムがあります。例えば、要素が別の要素によって隠されたり、ビューポートの外に配置されたり、低コントラストの文字など理解しにくいスタイルにされたりした場合、要素は無効化されて機能しなくなります。

## ボタンの言語の設定

権限要素は、グローバルな [`lang`](/ja/docs/Web/HTML/Reference/Global_attributes/lang) 属性を使用して、要素内にレンダリングするテキストの言語を選択します。つまり、権限要素自体または祖先要素のいずれかに `lang` 属性を直接設定して、ボタンラベルに使用する言語をブラウザーに指定できます。適切な `lang` 属性が設定されていない場合は、ブラウザーの優先言語設定が使用されます。

例えば、ブラウザーの言語が英語に設定されている場合、利用可能な `lang` 属性を持たない `<geolocation>` 要素は、「位置情報を使用」のようなテキストラベルでレンダリングされます。

`lang` 属性を指定すると、次のようになります。

```html
<geolocation lang="de"></geolocation>
```

テキストラベルは、その言語で利用可能な言語パックがブラウザーにある場合、同等のテキスト（例えば "Standort verwenden"）に変わります。

## 代替コンテンツを含める

権限要素の開始タグと終了タグの間に代替コンテンツを記載できます。このコンテンツは、この要素に未対応の場合に表示されます。例えば、`<geolocation>` 要素内に「未対応です」というメッセージを表示したり、通常の {{htmlelement("button")}} 要素を表示し、[位置情報 API](/ja/docs/Web/API/Geolocation_API)を使用して位置情報データを取得できるようにしたりすることができます。

```html
<geolocation>
  <button id="fallback">位置情報を使用</button>
</geolocation>
```

`<install>` 要素の場合、ブラウザーの UI 機能を使用して、さまざまなブラウザーで自分のサイトをアプリとしてインストールする方法の説明を示すメッセージを記載できます。

```html-nolint
<install>
  <p>
    ブラウザーのインストールボタンを使用して、このサイトをアプリとしてインストールしてください
    （<a href="../install-instructions/">方法を表示</a>）。
  </p>
</install>
```

## 検証とブロック

権限要素の設計における重要な考え方の一つは、関連する機能を使用するというユーザーの意識的な選択を反映し、悪意のある攻撃者が[クリックジャッキング](/ja/docs/Web/Security/Attacks/Clickjacking)などを通じてユーザーを騙して要素を有効化させることを防ぐことです。このため、ブラウザーはレンダリングされたそれぞれの要素について、いわゆる**ブロッカー**の理由を記録します。

- 権限要素にブロッカーがない場合は、要素は**有効**であり、期待通りに機能します。
- 権限要素にブロッカーがある場合は、要素は**無効**となり、機能することをブロックされます。

権限要素の DOM オブジェクトの `isValid` プロパティを確認することで、有効か無効かを調べることができます。無効である場合、DOM オブジェクトの `invalidReason` プロパティからブロッカーを確認できます。[無効な理由](#無効な理由)を参照してください。

DOM オブジェクトには `validationstatuschange` イベントもあります。このイベントは、権限要素の検証ステータスが変更されるたびに発生します。この変更は `invalidReason` プロパティの変更として反映され、要素が有効または無効になった場合は `isValid` プロパティの変更にも反映されます。

### 無効な理由

この節では、要素が無効になる可能性のある理由を詳しく説明します。それぞれの理由には、次のいずれかの「ブロッカーの有効期間」があります。

- **永続的**
  - : 開発者がブロッカーが発生しないようコードを更新するまで、要素は永続的に無効になります。
- **一時的**
  - : ブロック条件がなくなるまで要素は無効です。その後、一時的なブロッカーは期限付きブロッカーになります。
- **期限付き**
  - : 要素は短期間無効になり、その後再び有効になります。

無効な理由は次のとおりです。

| 理由                                    | 説明                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| illegal_subframe                        | 要素が {{htmlelement("iframe")}} または {{htmlelement("fencedframe")}} 要素の中に含まれている（永続的、`<install>` のみ）。                                                                                                                                                                                                                              |
| illegal_sandbox                         | 要素の文書に有効なサンドボックス制限があります。`<install>` 要素は `<iframe>` 要素内で使用できないため、これは {{httpheader("Content-Security-Policy")}} の `sandbox` ディレクティブにより課される制限である可能性が最も高いです。現在、どの機能が制限されるかに関係なく、サンドボックス制限があるとインストールできません（永続的、`<install>` のみ）。 |
| intersection_changed                    | 要素が移動されている（期限付き）。                                                                                                                                                                                                                                                                                                                       |
| intersection_occluded_or_distorted      | 要素がビューポート内に完全にレンダリングされていますが、他のコンテンツの後ろにレンダリングされるなど、何らかの方法で隠されています（一時的）。                                                                                                                                                                                                           |
| intersection_out_of_viewport_or_clipped | 要素がビューポートの外、または部分的にビューポート内にレンダリングされています（一時的）。                                                                                                                                                                                                                                                               |
| recently_attached                       | 要素が DOM に最近追加されたばかりです（期限付き）。                                                                                                                                                                                                                                                                                                      |
| style_invalid                           | 要素に制限されたスタイルが適用されています（[スタイルの制約](#スタイルの制約)を参照）（一時的）。                                                                                                                                                                                                                                                        |
| unsuccessful_registration               | 同じ文書に挿入されている要素が多すぎます。許可される要素数は要素と実装によって異なります。例えば Chromiumでは、`<install>` 要素は 24 個、`<geolocation>` 要素は 3 個です（一時的）。                                                                                                                                                                     |

## スタイルの制約

権限要素には、適用できる CSS スタイルに関するいくつかの制約があります。制約は次のカテゴリーに分類できます。

- [**要素を無効化するスタイル**](#要素を無効化するスタイル)
  - : 基本的なアクセシビリティを確保するため、これらの制約が満たされない場合、要素は `style_invalid` の理由で無効化されます。
- [**特定の値または範囲に制約されるスタイル**](#特定の値または範囲に制約されるスタイル)
  - : アクセシビリティを支援し、一定の外観を強制するため、特定のプロパティにこれらの制約が自動的に適用されます。
- [**自由に適用できるスタイル**](#自由に適用できるスタイル)
  - : この節に記載したプロパティには制約が適用されません。
- **無視されるスタイル**
  - : 後続のサブセクションに記載されていないプロパティ、または後続のサブセクションに記載された物理プロパティと論理的に同等なプロパティは、権限要素に設定されても無視されます。

### 要素を無効化するスタイル

レンダリングされた権限要素ボタンは、アクセシビリティ上の理由から、次の制約に従わない場合は無効化されます。

- {{cssxref("color")}} と {{cssxref("background-color")}} の間の[色のコントラスト](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable/Color_contrast)比は、少なくとも 3:1 でなければなりません。
- {{cssxref("font-size")}} が[相対的なサイズキーワード](/ja/docs/Web/CSS/Reference/Properties/font-size#larger)で指定される場合、`small` から `xx-large` の間の値に解決される必要があります。それ以外の場合、計算値は `small` の計算値以上かつ `xx-large` の計算値以下でなければなりません。

### 特定の値または範囲に制約されるスタイル

以下の CSS プロパティ値の制約が権限要素に適用されます。これらのプロパティを一覧外の値に設定しようとすると、値は制約に等しく調整されます（完全一致制約の場合）、または計算値の上限または下限に最も近い値に調整されます（範囲制約の場合）。

| プロパティ                    | 制約                                      |
| ----------------------------- | ----------------------------------------- |
| {{cssxref("appearance")}}     | `auto !important`                         |
| {{cssxref("border-width")}}   | `1em` 以下                                |
| {{cssxref("box-sizing")}}     | `content-box !important`                  |
| {{cssxref("cursor")}}         | `not-allowed` は `pointer` として扱われる |
| {{cssxref("display")}}        | `none` は `inline-block` として扱われる   |
| {{cssxref("font-style")}}     | `italic` は `normal` として扱われる       |
| {{cssxref("font-weight")}}    | `200` 以上                                |
| {{cssxref("letter-spacing")}} | `-0.05em` と `0.2em` の間（境界を含む）   |
| {{cssxref("line-height")}}    | `normal !important`                       |
| {{cssxref("max-height")}}     | `3em` 以下                                |
| {{cssxref("min-height")}}     | `1em` 以上                                |
| {{cssxref("min-width")}}      | `fit-content` の計算値以下                |
| {{cssxref("opacity")}}        | `1.0`                                     |
| {{cssxref("outline-offset")}} | `0` 以上                                  |
| {{cssxref("text-emphasis")}}  | `initial !important`                      |
| {{cssxref("text-shadow")}}    | `initial !important`                      |
| {{cssxref("user-select")}}    | `none !important`                         |
| {{cssxref("vertical-align")}} | `middle !important`                       |
| {{cssxref("white-space")}}    | `nowrap !important`                       |
| {{cssxref("word-spacing")}}   | `0` と `0.5em` の間（境界を含む）         |

#### 複合制約

次の複合値制約も権限要素に適用されます。

- **ブロック方向のパディング**
  - : {{cssxref("block-size")}} が `auto` に設定されている場合、{{cssxref("padding-block-start")}} と {{cssxref("padding-block-end")}}（および現在の[書字方向](/ja/docs/Web/CSS/Reference/Properties/writing-mode)に対応する物理的プロパティ）は、最大 `1em` に制約され、互いに等しくなければなりません。
- **インライン方向のパディング**
  - : {{cssxref("inline-size")}} が `auto` に設定されている場合、{{cssxref("padding-inline-start")}} と {{cssxref("padding-inline-end")}}（および現在の[書字方向](/ja/docs/Web/CSS/Reference/Properties/writing-mode)に対応する物理的プロパティ）は、最大 `5em` に制約され、互いに等しくなければなりません。
- **最大幅の制約**
  - : 要素の `border-width` が `1` 未満である場合、`color` と `background-color` の色コントラスト比が 3:1 未満である場合、またはアルファチャンネルの値が `1` 未満である場合、`max-width` はコンテンツの幅の 3 倍以下に制約されます。

### 自由に適用できるスタイル

次の CSS プロパティは通常通り使用できます。

- {{cssxref("font-kerning")}}
- {{cssxref("font-optical-sizing")}}
- {{cssxref("font-stretch")}}
- {{cssxref("font-synthesis-weight")}}
- {{cssxref("font-synthesis-style")}}
- {{cssxref("font-synthesis-small-caps")}}
- {{cssxref("font-feature-settings")}}
- {{cssxref("forced-color-adjust")}}
- {{cssxref("text-rendering")}}
- {{cssxref("align-self")}}
- {{cssxref("anchor-name")}}
- {{cssxref("aspect-ratio")}}
- {{cssxref("border")}}、{{cssxref("border-top")}}、{{cssxref("border-right")}}、{{cssxref("border-bottom")}}、{{cssxref("border-left")}}
- {{cssxref("clear")}}
- {{cssxref("color-scheme")}}
- {{cssxref("contain-intrinsic-width")}}
- {{cssxref("contain-intrinsic-height")}}
- {{cssxref("container-name")}}
- {{cssxref("container-type")}}
- {{cssxref("counter-reset")}}、{{cssxref("counter-increment")}}、{{cssxref("counter-set")}}
- {{cssxref("flex")}}、{{cssxref("flex-grow")}}、{{cssxref("flex-shrink")}}、{{cssxref("flex-basis")}}
- {{cssxref("float")}}
- {{cssxref("height")}}
- {{cssxref("isolation")}}
- {{cssxref("justify-self")}}
- {{cssxref("left")}}
- {{cssxref("order")}}
- {{cssxref("orphans")}}
- {{cssxref("outline")}}、{{cssxref("outline-color")}}、{{cssxref("outline-style")}}
- {{cssxref("overflow-anchor")}}
- {{cssxref("overscroll-behavior")}}、{{cssxref("overscroll-behavior-inline")}}、{{cssxref("overscroll-behavior-block")}}、{{cssxref("overscroll-behavior-x")}}、{{cssxref("overscroll-behavior-y")}}
- {{cssxref("page")}}
- {{cssxref("position")}}
- {{cssxref("position-anchor")}}
- {{cssxref("right")}}
- {{cssxref("scroll-margin")}}、{{cssxref("scroll-margin-top")}}、{{cssxref("scroll-margin-right")}}、{{cssxref("scroll-margin-bottom")}}、{{cssxref("scroll-margin-left")}}
- {{cssxref("scroll-padding")}}、{{cssxref("scroll-padding-top")}}、{{cssxref("scroll-padding-right")}}、{{cssxref("scroll-padding-bottom")}}、{{cssxref("scroll-padding-left")}}、{{cssxref("scroll-padding-inline-start")}}、{{cssxref("scroll-padding-block-start")}}、{{cssxref("scroll-padding-block-start")}}、{{cssxref("scroll-padding-inline-end")}}、{{cssxref("scroll-padding-block-end")}}
- {{cssxref("text-spacing-trim")}}
- {{cssxref("text-transform")}}
- {{cssxref("top")}}
- {{cssxref("visibility")}}
- {{cssxref("x")}}
- {{cssxref("y")}}
- {{cssxref("ruby-position")}}
- {{cssxref("user-select")}}
- {{cssxref("width")}}
- {{cssxref("will-change")}}
- {{cssxref("z-index")}}

## アクセシビリティ

権限要素には、[設定された言語](#ボタンの言語の設定)で表記されるアクセシブル名があります。また、スクリーンリーダーによってボタンとして認識されるよう、[`role`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles) が [`button`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/button_role) になります。

さらに、権限要素のデフォルトの [`tabindex`](/ja/docs/Web/HTML/Reference/Global_attributes/tabindex) 値は `0`であるため、キーボードフォーカスについては実際の `<button>` 要素と同様に動作します。

最後に、基本的なアクセシビリティ要件を確保するため、一部の CSS スタイル制約に従わない場合、権限要素は無効化されます。[要素を無効化するスタイル](#要素を無効化するスタイル)を参照してください。
