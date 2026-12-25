---
title: Date.prototype.setSeconds()
short-title: setSeconds()
slug: Web/JavaScript/Reference/Global_Objects/Date/setSeconds
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

**`setSeconds()`** は {{jsxref("Date")}} インスタンスのメソッドで、現地時間に基づき、指定された日時の「秒」や「ミリ秒」を変更します。

{{InteractiveExample("JavaScript デモ: Date.prototype.setSeconds()")}}

```js interactive-example
const event = new Date("August 19, 1975 23:15:30");

event.setSeconds(42);

console.log(event.getSeconds());
// 予想される結果: 42

console.log(event);
// 予想される結果: Tue Aug 19 1975 23:15:42 GMT+0100 (CET)
// メモ: タイムゾーンは変わる可能性があります
```

## 構文

```js-nolint
setSeconds(secondsValue)
setSeconds(secondsValue, msValue)
```

### 引数

- `secondsValue`
  - : 日付の「秒」を表す 0 から 59 までの間の整数値。
- `msValue` {{optional_inline}}
  - : 日付の「ミリ秒」を表す 0 から 999 までの間の整数。

### 返値

その場で {{jsxref("Date")}} オブジェクトを変更し、新しい[タイムスタンプ](/ja/docs/Web/JavaScript/Reference/Global_Objects/Date#元期、タイムスタンプ、無効な日時)を返します。引数が `NaN` （または `undefined` など、 `NaN` に[強制変換](/ja/docs/Web/JavaScript/Reference/Global_Objects/Number#数値への強制変換)されるその他の値）の場合、日付は[無効な日時](/ja/docs/Web/JavaScript/Reference/Global_Objects/Date#元期、タイムスタンプ、無効な日時)に設定され、 `NaN` が返されます。

## 解説

`msValue` 引数を指定しなかった場合、{{jsxref("Date/getMilliseconds", "getMilliseconds()")}} メソッドから返される値が使われます。

指定した値が期待される日付の範囲外の場合、それに応じて `setSeconds()` が {{jsxref("Date")}} オブジェクトの日時情報の更新を試みます。
例えば、 `secondsValue` に 100 を指定した場合、 {{jsxref("Date")}} オブジェクトに格納された「分」に 1 が加算され、秒が 40 になります。

`setSeconds()` は現地時間を基に動作するため、夏時間 (DST) の境界を越えると、予想外の経過時間が算出されることがあります。例えば、秒を設定する際に春の時間変更（時計を 1 時間進める）を跨ぐ場合、新しい日時と古い日時のタイムスタンプの差は、名目上の時刻の差より 1 時間短くなります。逆に、秋の時間変更（時計を 1 時間戻す）を跨ぐ場合は、1 時間多くなります。日付を一定の時間分調整する必要がある場合は、{{jsxref("Date/setUTCSeconds", "setUTCSeconds()")}} または {{jsxref("Date/setTime", "setTime()")}} を使用することを検討してください。

新しい現地時刻がオフセットの移行期間内に該当する場合、正確な時刻は `Temporal` の [`disambiguation: "compatible"`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#現地時間から協定世界時_utc_への変換に伴う曖昧さや不一致) オプションと同じ動作を使用して算出されます。つまり、現地時刻が 2 つの瞬間に該当する場合は、より早い方が選択されます。現地時刻が存在しない場合（ギャップがある場合）、ギャップの期間分だけ先へ進みます。

## 例

### setSeconds() の使用

```js
const theBigDay = new Date();
theBigDay.setSeconds(30);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{jsxref("Date.prototype.getSeconds()")}}
- {{jsxref("Date.prototype.setUTCSeconds()")}}
