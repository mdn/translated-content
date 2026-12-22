---
title: "課題: コミュニティスクールのホームページの組版"
short-title: "課題: コミュニティスクールのホームページ"
slug: Learn_web_development/Core/Text_styling/Typesetting_a_homepage
l10n:
  sourceCommit: 3064cbe8212ea919874fb21120a89657afccba25
---

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Web_fonts", "Learn_web_development/Core/CSS_layout", "Learn_web_development/Core/Text_styling")}}

この課題では、このモジュール全体で扱ってきたテキスト装飾のテクニックの理解を、コミュニティスクールのホームページの組版を通してテストします。その過程は楽しくなるかもしれません。

## 出発点

この課題はローカルの開発環境で解いてください。理想的には、正しい方向に進んでいるか確認できるよう、例をブラウザーの全画面で表示して作業しましょう。

1. コンピューター上に `typesetting-challenge` というフォルダーを作成してください。
2. フォルダー内に `index.html` ファイルを作成し、次の内容を貼り付けてください。

   ```html-nolint
   <!doctype html>
   <html lang="ja">
     <head>
       <meta charset="utf-8" />
       <meta name="viewport" content="width=device-width" />
       <title>セント・ハックスリー コミュニティカレッジ</title>
       <link href="style.css" type="text/css" rel="stylesheet" />
     </head>
     <body>
       <header>
         <h1>セント・ハックスリー コミュニティカレッジ</h1>
       </header>

       <main>
         <section>
           <h2>新しい世界へ</h2>

           <p>
             外の世界は新しい世界です。
             子どもたちは、人生のさまざまな段階で<a href="https://ja.wikipedia.org/wiki/試験">試験</a>、<a href="https://ja.wikipedia.org/wiki/職業">職業</a>、<a href="https://ja.wikipedia.org/wiki/経歴">キャリア</a>、その他の人生の選択肢に直面し、ますます競争が激しくなります。
             誤った考え方や選択をすると、どの段階でも問題に発展する可能性があります。
           </p>

           <p>
             悩んでいる親、後見人、養育者であれば、子どもに人生の最良の出発を用意したいと思うのは当然でしょう。
             ここはそのための適切な場所です。
           </p>

           <h2>人生の最高のスタート</h2>

           <p>
             セント・ハックスリーでは、学生に一流の教育を提供するだけではなく、将来大きく成功するために必要な<a href="https://ja.wikipedia.org/wiki/社会">社会的</a>知性と<a href="https://ja.wikipedia.org/wiki/感情">感情的</a>知性を身につけさせることを誇りとしています。
             遺伝学、データマイニング、化学などの科目で優秀であるだけでなく、次の必須授業も行っています。
           </p>

           <ul>
             <li>感情の回復力</li>
             <li>批判的思考</li>
             <li>判断力</li>
             <li>主張力</li>
             <li>集中力と決意</li>
           </ul>

           <p>
             興味がある場合は、ためらわずに連絡してください。ご連絡をお待ちしています。
           </p>

           <ol>
             <li>
               詳細は、<a href="#">電話</a>または<a href="#">メール</a>でお問い合わせください。
             </li>
             <li>
               <a href="#">パンフレットを請求してください</a>。
               パンフレットには申込書が入っています。
             </li>
             <li><a href="#">見学を予約してください</a>。</li>
           </ol>
         </section>

         <aside>
           <h2>人気のコース</h2>

           <ul>
             <li><a href="#">遺伝子工学</a></li>
             <li><a href="#">有機化学</a></li>
             <li><a href="#">薬学</a></li>
             <li><a href="#">行動科学</a></li>
             <li><a href="#">生化学</a></li>
             <li><a href="#">データマイニング</a></li>
             <li><a href="#">コンピューターセキュリティ</a></li>
             <li><a href="#">バイオインフォマティクス</a></li>
             <li><a href="#">サイバネティックス</a></li>
           </ul>

           <p><a href="#">すべて表示</a></p>
         </aside>

         <nav>
           <ul>
             <li><a href="#">ホーム</a></li>
             <li><a href="#">アクセス</a></li>
             <li><a href="#">コース</a></li>
             <li><a href="#">スタッフ</a></li>
             <li><a href="#">メディア</a></li>
             <li><a href="#">学校案内</a></li>
           </ul>
         </nav>
       </main>

       <footer>
         <p>&copy; 2025 セント・ハックスリー コミュニティカレッジ</p>
       </footer>
     </body>
   </html>
   ```

3. フォルダー内に `style.css` ファイルを作成し、次の内容を貼り付けてください。

   ```css
   /* 全般的な設定 */

   * {
     box-sizing: border-box;
   }

   body {
     margin: 0 auto;
     padding: 0 20px;
     min-width: 980px;
     max-width: 1400px;
   }

   /* レイアウト */

   main {
     display: grid;
     grid-template-columns: 5fr 2fr 2fr;
     gap: 40px;
     padding: 20px 0;
   }

   /* ヘッダーとフッター */

   header {
     border-bottom: 5px solid #aa6666;
   }

   footer {
     border-top: 5px solid #aa6666;
   }

   footer p {
     text-align: center;
   }
   ```

4. [`external-link-52.png`](https://mdn.github.io/shared-assets/images/examples/external-link-52.png) アイコンをダウンロードし、コードファイルと同じ階層のフォルダーに保存してください。

5. ファイルを保存し、テストできるようにブラウザーで `index.html` を読み込んでください。

## プロジェクト概要

架空のコミュニティカレッジのホームページ用の HTML と、コンテンツを 3 列にレイアウトしてその他の基本的な装飾を行う CSS が提供されています。続く各節で説明する課題を解決するために、CSS ファイルの末尾にルールを追加してください。

### ページへのフォントの適用

1. ページに適用する見出し用と本文用のフォントを選択してください。
   - カレッジのページなので、フォントはそれなりに真面目で信頼できる雰囲気を持たせる必要があります。一般的な本文にはセリフのサイト全体フォント、見出しには太字またはスラブセリフを組み合わせるとよいでしょう。
   - フォントへのアクセスに Google Fonts のようなオンラインフォントサービスを使用するか、フォントファイルをローカルにダウンロードするかは自由です。どちらを選ぶ場合でも、ページからフォントを利用できるようにしてください。ローカルのフォントファイルを使用する場合は、適切なサービスで、再利用性の高い `@font-face` コードを生成してください。
2. 本文フォントをページ全体に、見出しフォントを見出しに適用してください。

### 一般的なテキスト装飾

1. 適切な相対単位を使用して、見出しやその他の要素型に適切な `font-size` を指定してください。
2. 本文に適切な `line-height` を指定してください。
3. ページの最上位の見出しを中央揃えにしてください。
4. 第 2 レベルの見出しの下マージンを削除してください。
5. 見出しと本文に `letter-spacing` を指定し、文字が詰まりすぎないように少し字間を空けてください。
6. `<section>` 内の各見出しに続く最初の段落に、例えば `2rem` の小さな字下げを指定してください。

### リンクの装飾

1. リンク、訪問済み、フォーカス、ホバーの各状態に、ページの上下の水平バーの色に合う色を指定してください。
2. リンクにはデフォルトで下線を引き、ホバーまたはフォーカス時には下線を消してください。
3. ページ上のすべてのリンクから、ブラウザー既定のフォーカスアウトラインを削除してください。
4. _外部_リンクには、適切な大きさで外部リンクアイコンを右側に挿入してください。

### リストの装飾

1. リストとリスト項目の間隔が、ページ全体のスタイルに合うようにしてください。各リストの `line-height` と上下マージンは段落と同じにしてください。
2. ページのデザインに適したリスト項目の行頭記号を指定してください。独自の行頭記号画像を使用するか、それ以外の方法を選ぶかは自由です。

### ナビゲーションメニューの装飾

ナビゲーションメニューをページに調和するように装飾してください。この点はおおむね自由ですが、以下のヒントと提案があります。

1. リンクをボタンのように見せ、ボタンの幅は配置されている列いっぱいにし、ナビゲーション項目が十分な空間を占めるほどの高さにしてください。
2. ナビゲーションリンクのテキストには、見出しに適用したフォントと同じものを適用してください。
3. 各リンクの当たり判定が親のリスト項目全体を埋めるようにしてください。
4. リンク内のテキストを中央揃えにしてください。
5. テキストを大文字にしてください（HTML を編集せず、CSS を使用してください）。

## ヒントとコツ

- ページにフォントを適用する必要がある場合を除き、この演習で HTML を編集する必要はありません。

## 例

次のスクリーンショットは、ページの開始時の表示例です。

![ページの開始時の状態のスクリーンショット。最上位の見出しは「St Huxley's Community College」、フッターには著作権表示があります。ヘッダーとフッターと本文の間には赤い線が引かれています。メインコンテンツは 3 列あり、本文と 2 組のリンクリストが表示されています。テキストはブラウザー既定のスタイルで表示されています。](example-start.png)

一方、次のスクリーンショットは、完成したデザインの例を示しています。

![完成した課題デザインのスクリーンショット。最上位の見出しは「St Huxley's Community College」です。ヘッダーと本文の間には赤い線があります。メインコンテンツは 3 列あり、本文、リンクリスト、縦方向のナビゲーションバーがあります。テキストには適切なスタイルが適用されています。](example-finished.png)

<details>
<summary>クリックすると、考えられる解答を表示します。</summary>

完成した CSS は次のようになります。

```css
/* 解答: ページへのフォントの適用 */

@import "https://fonts.googleapis.com/css2?family=Bevan:ital@0;1&family=IBM+Plex+Serif:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;1,100;1,200;1,300;1,400;1,500;1,600;1,700&display=swap";

html {
  font-family: "IBM Plex Serif", serif;
}

h1,
h2 {
  font-family: "Bevan", serif;
}

/* 全般的な設定 */

* {
  box-sizing: border-box;
}

body {
  margin: 0 auto;
  padding: 0 20px;
  min-width: 980px;
  max-width: 1400px;
}

/* レイアウト */

main {
  display: grid;
  grid-template-columns: 5fr 2fr 2fr;
  gap: 40px;
  padding: 20px 0;
}

/* ヘッダーとフッター */

header {
  border-bottom: 5px solid #aa6666;
}

footer {
  border-top: 5px solid #aa6666;
}

footer p {
  text-align: center;
}

/* 解答: 一般的なテキスト装飾 */

h1 {
  font-size: 3rem;
  text-align: center;
  letter-spacing: 3px;
}

h2 {
  font-size: 2rem;
  margin-bottom: 0;
  letter-spacing: 1px;
}

section h2 + p {
  text-indent: 2rem;
}

p,
li {
  line-height: 1.6;
  letter-spacing: 0.5px;
}

/* 解答: リンクの装飾 */

a {
  outline: none;
}

a[href*="http"] {
  padding-right: 16px;
  background: url("external-link-52.png") no-repeat right center;
  background-size: 14px 14px;
}

a:link,
a:visited {
  color: #aa6666;
}

a:focus,
a:hover {
  text-decoration: none;
  color: #773333;
}

/* 解答: リストの装飾 */

ul,
ol {
  margin: 1rem 0;
}

ul {
  list-style-type: square;
}

ol {
  list-style-type: lower-roman;
}

/* 解答: ナビゲーションメニューの装飾 */

nav ul {
  padding-left: 0;
}

nav li {
  list-style-type: none;
  margin-bottom: 1rem;
}

nav li a {
  font-family: "Bevan", serif;
  text-decoration: none;
  display: inline-block;
  width: 100%;
  line-height: 3.5;
  text-transform: uppercase;
  text-align: center;
  letter-spacing: 1px;
  font-size: 1.3rem;
  font-weight: bold;
  border: 1px solid #aa6666;
}

nav li a:focus,
nav li a:hover {
  color: white;
  background: #aa6666;
}

nav li a:active {
  color: white;
  background: black;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Web_fonts", "Learn_web_development/Core/CSS_layout", "Learn_web_development/Core/Text_styling")}}
