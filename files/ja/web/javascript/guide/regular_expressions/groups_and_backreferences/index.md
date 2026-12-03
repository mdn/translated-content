---
title: グループと後方参照
slug: Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences
l10n:
  sourceCommit: d6269fe413cf1c8c16db981afb9ad2d97f64f226
---

グループは複数のパターンを全体としてグループ化し、グループをキャプチャすることで、正規表現パターンを使用して文字列と一致した場合に、追加で部分一致した情報を提供します。後方参照は、同じ正規表現で以前に捕捉したグループを参照します。

{{InteractiveExample("JavaScript デモ: 正規表現のグループと後方参照")}}

```js interactive-example
// グループ
const imageDescription = "この画像の解像度は 1440×900 ピクセルです。";
const regexpSize = /(\d+)×(\d+)/;
const match = imageDescription.match(regexpSize);
console.log(`Width: ${match[1]} / Height: ${match[2]}.`);
// 予想される結果: "Width: 1440 / Height: 900."

// 後方参照
const findDuplicates = "foo foo bar";
const regex = /\b(\w+)\s+\1\b/g;
console.log(findDuplicates.match(regex));
// 予想される結果: Array ["foo foo"]
```

## 種類

<table class="standard-table">
  <thead>
    <tr>
      <th scope="col">文字</th>
      <th scope="col">意味</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>(<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group"><strong>キャプチャグループ:</strong></a>
          <code><em>x</em></code> と照合し、一致したものを記憶します。例えば <code>/(foo)/</code> は "foo bar" の "foo" に一致し、記憶します。
        </p>
        <p>
          正規表現は複数のキャプチャグループを持つことができます。キャプチャグループに一致した内容は通常、配列として返されます。配列の要素は、キャプチャグループ内の左括弧と同じ順序で並びます。これはキャプチャグループがネストしている場合に重要です。一致した内容には、結果の要素の添字 (<code>[1], …, [n]</code>) や、あらかじめ定義されている <code>RegExp</code> オブジェクトのプロパティ (<code>$1, …, $9</code>) を使ってアクセスできます。
        </p>
        <p>
          キャプチャグループはパフォーマンス上の損失があります。一致した部分文字列を使わない場合はキャプチャなし括弧（後述）を使ったほうがいいでしょう。
        </p>
        <p>
          <code
            ><a
              href="/ja/docs/Web/JavaScript/Reference/Global_Objects/String/match"
              >String.prototype.match()</a
            ></code
          > は、<code>/.../g</code> フラグが設定されている場合、グループを返しません。しかし、
          <code
            ><a
              href="/ja/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll"
              >String.prototype.matchAll()</a
            ></code
          > を使用して、すべての一致したものを取得することができます。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?&#x3C;Name>x)</code></td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group"><strong>名前付きキャプチャグループ:</strong></a>
          "x" と照合し、返される一致結果の <code>groups</code> プロパティに、<code>&#x3C;Name></code> で指定された名前で記憶します。グループ名には山括弧 (<code>&#x3C;</code> と <code>></code>) が必要です。
        </p>
        <p>
          例えば、電話番号からアメリカのエリアコードを取り出す際、 <code>/\((?&#x3C;area>\d\d\d)\)/</code> を使うことができます。 結果の番号は <code>matches.groups.area</code> に現れます。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group"><strong>キャプチャなしグループ:</strong></a>
          "x" と照合しますが、一致した内容は記憶しません。一致した部分文字列は、結果の配列の要素 (<code>[1], …, [n]</code>) や、あらかじめ定義されている <code>RegExp</code> オブジェクトのプロパティ (<code>$1, …, $9</code>) から呼び出すことはできません。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>(?<em>flags</em>:<em>x</em>)</code>, <code>(?<em>flags</em>-<em>flags</em>:<em>x</em>)</code></td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Modifier"><strong>修飾子:</strong></a>
          囲まれたパターン内でのみ、指定したフラグを有効または無効にします。修飾子では、<code>i</code>、<code>m</code>、<code>s</code> フラグのみ使用できます。
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <code>\<em>n</em></code>
      </td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Backreference"><strong>後方参照:</strong></a>
          "n" に正の整数が入ります。正規表現内の n 番目のキャプチャグループ（左括弧を数えます）に一致したものと同じ部分文字列に一致します。例えば、
          <code>/apple(,)\sorange\1/</code> は "apple, orange, cherry, peach" の
          "apple, orange," に一致します。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>\k&#x3C;Name></code></td>
      <td>
        <p>
          <a href="/ja/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference"><strong>名前付き後方参照:</strong></a>
          <code>&#x3C;Name></code> で指定された<strong>名前付きキャプチャグループ</strong>に一致する最後の部分文字列の後方参照です。
        </p>
        <p>
          例えば、
          <code>/(?&#x3C;title>\w+), yes \k&#x3C;title>/</code> は、 "Do you copy? Sir, yes Sir!" の中の "Sir, yes Sir" に一致します。
        </p>
        <div class="notecard note">
          <p>
            <strong>メモ:</strong> <code>\k</code> は、ここでは、名前付きキャプチャグループの後方参照を開始することを示すために使用されています。
          </p>
        </div>
      </td>
    </tr>
  </tbody>
</table>

## 例

### グループの使用

この例では、キャプチャグループを使用して単語を記憶し、構造化された形式で 2 つの単語に一致させます。`\w+` は 1 つ以上の単語構成文字に一致し、括弧 `()` はキャプチャグループを作成します。`g` フラグはすべての一致を取得するために使用します。

```js
const personList = `First_Name: John, Last_Name: Doe
First_Name: Jane, Last_Name: Smith`;

const regexpNames = /First_Name: (\w+), Last_Name: (\w+)/g;
for (const match of personList.matchAll(regexpNames)) {
  console.log(`Hello ${match[1]} ${match[2]}`);
}
```

それ以外の例は[キャプチャグループ](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)リファレンスを参照してください。

### 名前付きグループの使用

この例も上と同じですが、代わりに名前付きキャプチャグループを使用して、一致した単語を記憶しています。この方法では、一致した単語をその意味によってアクセスすることができます。

```js
const personList = `First_Name: John, Last_Name: Doe
First_Name: Jane, Last_Name: Smith`;

const regexpNames =
  /First_Name: (?<firstName>\w+), Last_Name: (?<lastName>\w+)/g;
for (const match of personList.matchAll(regexpNames)) {
  console.log(`Hello ${match.groups.firstName} ${match.groups.lastName}`);
}
```

それ以外の例は[名前付きキャプチャグループ](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)リファレンスを参照してください。

### グループと後方参照の使用

この例では、まず `['"]` で単一引用符または二重引用符に一致させて記憶し、次に `.*?` で任意の数の文字に一致させます（`*?` は[貪欲ではない数量子](/ja/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)です）。その後、`\1` で記憶した引用符に再び一致させます。`\1` は最初のキャプチャグループへの後方参照で、最初に一致したものと同じ種類の引用符に一致します。そのため、結果は `"'"` と `'"'` の 2 つの文字列になります。

```js
const quote = `単一引用符 "'" と二重引用符 '"'`;
const regexpQuotes = /(['"]).*?\1/g;
for (const match of quote.matchAll(regexpQuotes)) {
  console.log(match[0]);
}
```

それ以外の例は[後方参照](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Backreference)のリファレンスを参照してください。

### グループと一致位置のインデックスの使用

`d` フラグを指定すると、結果に各キャプチャグループのインデックスが含まれます。これは、一致した各グループを元のテキストと対応付ける場合、例えばコンパイラーの診断を提供する場合に特に役立ちます。

```js
const code = `function add(x, y) {
  return x + y;
}`;
const functionRegexp =
  /(function\s+)(?<name>[$_\p{ID_Start}][$\p{ID_Continue}]*)/du;
const match = functionRegexp.exec(code);
const lines = code.split("\n");
lines.splice(
  1,
  0,
  " ".repeat(match.indices[1][1] - match.indices[1][0]) +
    "^".repeat(match.indices.groups.name[1] - match.indices.groups.name[0]),
);
console.log(lines.join("\n"));
// function add(x, y) {
//          ^^^
//   return x + y;
// }
```

## 関連情報

- [正規表現](/ja/docs/Web/JavaScript/Guide/Regular_expressions)ガイド
- [文字クラス](/ja/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)ガイド
- [アサーション](/ja/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)ガイド
- [数量子](/ja/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)ガイド
- [`RegExp`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
- [正規表現](/ja/docs/Web/JavaScript/Reference/Regular_expressions)リファレンス
- [後方参照: `\1`, `\2`](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Backreference)
- [キャプチャグループ: `(...)`](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)
- [名前付き後方参照: `\k<name>`](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference)
- [名前付きキャプチャグループ: `(?<name>...)`](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
- [キャプチャなしグループ: `(?:...)`](/ja/docs/Web/JavaScript/Reference/Regular_expressions/Non-capturing_group)
