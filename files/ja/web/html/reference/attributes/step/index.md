---
title: "`step` 属性"
short-title: step
slug: Web/HTML/Reference/Attributes/step
l10n:
  sourceCommit: d16355b5ec024c990cff93dc36232c95d944bfce
---

**`step`** 属性は、値が従うべき刻み幅を指定する数値、またはキーワード `any` を指定します。数値の入力型、たとえば {{HTMLElement("input/date", "date")}}, {{HTMLElement("input/month", "month")}}, {{HTMLElement("input/week", "week")}}, {{HTMLElement("input/time", "time")}}, {{HTMLElement("input/datetime-local", "datetime-local")}}, {{HTMLElement("input/number", "number")}}, {{HTMLElement("input/range", "range")}} 型に有効です。

`step` は、スピナーボタンを上下にクリックしたり、範囲上でスライダーを左右に動かしたり、異なる日付タイプを検証したりする際の*刻み間隔*を設定します。明示的に指定されていない場合、 `step` のデフォルト値は、 `number` と `range` の場合は 1、日付/時刻入力型の場合は1単位 (分、週、月、日) になります。値は正の整数または浮動小数点数、または刻みが指定されておらず、 ([`min`](/ja/docs/Web/HTML/Reference/Attributes/min) や [`max`](/ja/docs/Web/HTML/Reference/Attributes/max) のような他の制約を除いて) すべての値が可能であることを意味する特別な値 `any` のいずれかでなければなりません。

刻みの基底値から `step` の整数倍だけ離れた値のみが有効です。基底値は、[`min`](/ja/docs/Web/HTML/Reference/Attributes/min) が指定されていればその値、そうでなければ [`value`](/ja/docs/Web/HTML/Reference/Elements/input#value) の値、どちらも指定されていなければ `0` です（ただし `week` は例外で、基底値のデフォルトは −259,200,000 です。これは週 `1970-W01` の開始点を表します）。

## 構文

<table class="no-markdown">
  <caption>
    step のデフォルト値
  </caption>
  <thead>
    <tr>
      <th>入力型</th>
      <th>構文</th>
      <th>例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>{{HTMLElement("input/date", "date")}}</td>
      <td>1 (日)</td>
      <td><code>&#x3C;input type="date" min="2019-12-25" step="1"></code></td>
    </tr>
    <tr>
      <td>{{HTMLElement("input/month", "month")}}</td>
      <td>1 (月)</td>
      <td><code>&#x3C;input type="month" min="2019-12" step="12"></code></td>
    </tr>
    <tr>
      <td>{{HTMLElement("input/week", "week")}}</td>
      <td>1 (週)</td>
      <td><code>&#x3C;input type="week" min="2019-W23" step="2"></code></td>
    </tr>
    <tr>
      <td>{{HTMLElement("input/time", "time")}}</td>
      <td>60 (秒)</td>
      <td><code>&#x3C;input type="time" min="09:00" step="900"></code></td>
    </tr>
    <tr>
      <td>
        {{HTMLElement("input/datetime-local", "datetime-local")}}
      </td>
      <td>60 (秒)</td>
      <td>
        <code
          >&#x3C;input type="datetime-local" min="2019-12-25T19:30"
          step="900"></code
        >
      </td>
    </tr>
    <tr>
      <td>{{HTMLElement("input/number", "number")}}</td>
      <td>1</td>
      <td>
        <code>&#x3C;input type="number" min="0" step="0.1" max="10"></code>
      </td>
    </tr>
    <tr>
      <td>{{HTMLElement("input/range", "range")}}</td>
      <td>1</td>
      <td><code>&#x3C;input type="range" min="0" step="2" max="10"></code></td>
    </tr>
  </tbody>
</table>

`any` が明示的に設定されていない場合、`number`、日付/時刻、`range` の各入力型では、刻みの基底値（[`min`](/ja/docs/Web/HTML/Reference/Attributes/min) が指定されていればその値）と、そこから `step` の値ずつ増加させた値が有効です。[`max`](/ja/docs/Web/HTML/Reference/Attributes/max) が指定されている場合、有効な値はその値までです。次の例では、10 以上の偶数がすべて有効です。

```html
<input type="number" min="10" step="2" />
```

`step` が省略された場合、任意の整数が有効ですが、`step` がデフォルトで 1 に設定されているため、4.2 のような実数は無効です。 4.2 が有効であるためには、

- `step` が `any`, 0.1, 0.2 のいずれかに設定されているか、
- `min` の値が .2 で終わる数値、例えば 0.2, 1.2, -5.2 などである必要があります。

## アクセシビリティの注意事項

ユーザーがフォームに記入し、個々のフォームコントロールを使用する方法を理解するための説明を提供してください。必須または任意の入力、データ形式、その他の関連情報を示してください。`min` 属性を使用する場合は、その最小値をユーザーが理解できるようにしてください。{{htmlelement('label')}} 内に説明を記載するだけで十分な場合もあります。ラベルの外に説明を記載すると、配置やデザインの自由度が高まります。その場合は、[`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) または [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) の使用を検討してください。

## 例

### `min` の step への影響

`min` の値は、 `step` 属性がなくても有効な値を定義します。これは `step` のデフォルト値が `number` 入力型では `1` であるからです。

無効な入力の周囲に太く赤い境界を追加します。

```css
input:invalid {
  border: solid red 3px;
}
```

それから入力欄の最小値を 1.2 と定義し、 step の値を 2 に定義します。

```html
<input id="myNumber" name="myNumber" type="number" step="2" min="1.2" />
```

有効な値は、1.2、3.2、5.2、7.2、9.2、11.2 などです。整数部が奇数で小数部が .2 の実数のみが有効です。数値スピナーがある場合は、1.2 以上で 2 ずつ増加する有効な実数値を生成します。

{{EmbedLiveSample("min_impact_on_step","100%",55)}}

> [!NOTE]
> ユーザーが入力したデータが刻みの設定に従っていない場合、制約検証では無効とみなされ、 {{cssxref(":invalid")}} と {{cssxref(":out-of-range")}} の擬似クラスに一致します。

詳しくは[クライアント側制約検証](/ja/docs/Web/HTML/Guides/Constraint_validation)と {{domxref("ValidityState.stepMismatch", "stepMismatch")}} を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`max`](/ja/docs/Web/HTML/Reference/Attributes/max)
- [`min`](/ja/docs/Web/HTML/Reference/Attributes/min)
- [制約検証](/ja/docs/Web/HTML/Guides/Constraint_validation)
- [フォーム検証](/ja/docs/Learn_web_development/Extensions/Forms/Form_validation)
- {{domxref('validityState.stepMismatch')}}
- {{cssxref(':out-of-range')}}
- {{htmlelement('input')}}
- {{HTMLElement("input/date", "date")}}, {{HTMLElement("input/month", "month")}}, {{HTMLElement("input/week", "week")}}, {{HTMLElement("input/time", "time")}}, {{HTMLElement("input/datetime-local", "datetime-local")}}, {{HTMLElement("input/number", "number")}}, {{HTMLElement("input/range", "range")}} 型と {{htmlelement('meter')}}
