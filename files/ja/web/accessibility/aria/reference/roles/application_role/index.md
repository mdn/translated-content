---
title: "ARIA: application ロール"
short-title: application
slug: Web/Accessibility/ARIA/Reference/Roles/application_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`application` ロールは、支援技術に対し、要素とそのすべての子要素をデスクトップアプリケーションと同様に扱い、従来の HTML 解釈手法は使わないことを指示します。このロールは、とても動的でデスクトップのようなウェブアプリケーションを定義する場合にのみ使ってください。ほとんどのモバイルおよびデスクトップウェブアプリは、この目的においてはアプリケーションとはみなされません。

```html
<div role="application" aria-label="…">…</div>
```

`application` ロールを指定すると、この `<div>` 要素とすべての子孫要素をデスクトップアプリケーションの一部として扱うよう、支援技術に示します。

## 解説

`application` [文書構造ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#1._文書構造ロール) は、支援技術に対し、このウェブコンテンツの部分に、他の既知の HTML 要素や WAI-ARIA ウィジェットに準拠しない要素が含まれていることを示します。HTML 構造やウィジェットの特別な解釈は一切行わず、マウス、キーボード、タッチ操作の処理はブラウザーとウェブアプリケーションに全て委ねるべきです。

このモードでは、ウェブ作成者は、キーボード入力、フォーカス管理、その他のインタラクションを全て処理する責任があり、支援技術が最終的に何らかの処理を行うとは想定できません。

`application` ロールが適用されたウェブアプリケーションに、通常のウェブコンテンツとして扱うべき部分が含まれている場合は、その部分を [`document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/document_role) ロールまたは [`article`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role) ロールで囲むべきです。

### 背景

特に Windows 環境では、歴史的経緯から、スクリーンリーダーやその他の支援技術 (AT) は、ブラウザーの読み込みが終わった後、ウェブコンテンツ全体を一度に取得するのが一般的でした。支援技術は、視覚障碍のあるユーザーがコンテンツを利用しやすいように、独自の表示形式を作成します。これは、しばしば「仮想文書」、「ブラウズモード」などと呼ばれます。文書は、単一列表示に最適化されます。キーボード操作モデルは、ワープロソフトにとてもよく似ており、ユーザーは行ごと、文ごと、段落ごとに読み上げることができます。支援技術 (AT) は、リンク、見出し、フォームコントロール、表、リスト、画像など、あらゆる意味情報を読み上げます。

さらに、視覚障碍のあるユーザーが特定の種類の要素を使ってページをざっと閲覧できるように、いわゆる「クイックナビゲーションキー」が長年にわたって確立されています。こうした要素には通常、見出し、フォームフィールド、リスト、表、リンク、グラフィック、ランドマーク領域などが含まれます。

この全てがうまくいくためには、支援技術はほぼすべてのキーボード入力を受け取って処理し、ブラウザーや他のユーザーエージェントには何も渡しません。ウェブページと対話できるように、標準的なウィジェットセットが認識され、特定のキー（通常は Enter キー）を押すとこのモードがオフになります。スクリーンリーダーモード（「フォームモード」または「フォーカスモード」とも呼ばれます）では、すべてのキーボード入力が再びブラウザーに渡されます。<kbd>Escape</kbd> は、_browse_ モードに戻る最も一般的な方法ですが、特定の `application` セクション内では、スクリーンリーダーによっては、このモードを終了するために別のキーが必要になる場合があります。例えば、JAWS では <kbd>NUMPAD PLUS</kbd> キーが必要です。

`application` ロールは、標準セットに含まれないウィジェットを、ウェブコンテンツとの対話に _browse_ モードと _focus_ モードの両方を使う支援技術で直接操作できるようにする手段を提供します。一般的なウィジェットには、通常想定されるキーボード操作があります。そのため、ウェブ制作者が独自のキーボード操作を作ると、混乱を招く可能性があります。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`document`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/document_role)、[`article`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/article_role)
  - : アプリケーションの特定の部分を通常のウェブコンテンツとして扱うために用います。
- [`aria-activedescendant`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-activedescendant)
  - : アプリケーション内のフォーカスを管理するために用います。
- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : アプリケーション名、または公開されているウィジェットの目的を示すために用います。
- [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)
  - : この要素のナビゲーションまたは操作に関する追加の指示を含む要素の ID を参照するために使われます。
- [`aria-roledescription`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-roledescription)
  - : スクリーンリーダーが読み上げる、より細かい役割テキストをアプリケーションに提供するために使われます。これはローカライズするべきです。
- [`aria-disabled`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled)
  - : 要素は表示されているが無効になっていることを示します。
- [`aria-errormessage`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-errormessage)
  - : 設定されている要素のエラーメッセージを提供する要素への参照です。
- [`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded)
  - : `true` に設定すると、この要素が所有または制御するグループ化要素が展開され、`false` に設定すると折りたたまれていることを示します。
- [`aria-haspopup`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup)
  - : メニューやダイアログなど、要素によってトリガーされるポップアップが存在することを示します。

### キーボード操作

キーボード操作はウェブ開発者が全てコントロールでき、実装するウィジェットの種類に応じて自由に決められます。例えば、スライドアプリケーションでは、矢印キーを使ってスライド上の要素を配置し、ARIA ライブリージョンを介した音声フィードバックで位置や他のオブジェクトとの重なり状態を伝えるウィジェットを作れます。フォーカスは _aria-activedescendant_ によって管理されます。

<kbd>Tab</kbd>、<kbd>Space</kbd>、<kbd>Enter</kbd> キー、および <kbd>Escape</kbd> キーは、アプリケーション側で処理するべきです。ただし、ブラウザーのキーボードナビゲーションに対応する、アプリケーション内の標準ウィジェット（例えば [input](/ja/docs/Web/HTML/Reference/Elements/input) 要素）にフォーカスが設定されている場合は例外です。

### 必要な JavaScript 機能

- キー操作
  - : キーボード入力の処理とフォーカスの制御に用います。
- クリック、タッチ
  - : ウィジェットに応じて適切に処理してください。
- 属性値の変更
  - : [`aria-activedescendant`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-activedescendant) は、アプリケーションコンテナ内のフォーカスを管理するために使われます。キーボード操作やその他のアプリケーションイベントによってフォーカスや操作ポイントが変更された場合に設定されます。

> [!NOTE]
> アプリケーション (`application`) ロールには、関連する HTML ウィジェットがないため、全て自由形式です。アプリケーションの作成者は、ユーザーが抜け出せないフォーカストラップに陥らないよう、全ての責任を負わなければなりません。ページの他の部分にある通常のウェブコンテンツに戻ることを含む、インタラクションの全ての側面を処理するべきです。賢く慎重に使い、テストすることも忘れないでください！

## 優先順位

アプリケーション (`application`) ロールを適用すると、この要素の全ての子孫要素がウェブコンテンツではなくアプリケーションコンテンツのように扱われます。ウェブコンテンツに対する支援技術の読み上げ機能は、一切適用されません。

## アクセシビリティの注意事項

`application` ロールを不適切に使うと、ウェブページの情報にアクセスできなくなる可能性があるため、使用には十分注意してください。本当に必要なのか、既知の他のウィジェットで同じタスクを実現できないのかをよく考えてください。

使う場合は、例えば `<body>` 要素ではなく、可能な限り最下位の共通コンテナーに設定してください。また、作成したコードが意図どおりに動くことを確かめるため、支援技術を使ってテストしてください。

## 例

アプリケーション (`application`) ロールを適切に使う有名なウェブアプリケーションには、次のものがあります。

- Google Docs、Sheets、Slides
- Mozilla Developer Network で使われているような CKEditor や TinyMCE などの WYSIWYG ウェブエディター
- Gmail の一部

## 仕様書

{{Specifications}}

## 関連情報

- [If you use the WAI-ARIA role `application`, please do so wisely](https://www.marcozehe.de/2012/02/06/if-you-use-the-wai-aria-role-application-please-do-so-wisely/)<sup>(英語)</sup> — Marco Zehe のブログ記事
- [Using the ARIA `application` role](https://tink.uk/using-the-aria-application-role/)<sup>(英語)</sup> — Léonie Watson の記事
