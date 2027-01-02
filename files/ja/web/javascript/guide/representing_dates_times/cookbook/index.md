---
title: Temporal クックブック
slug: Web/JavaScript/Guide/Representing_dates_times/Cookbook
l10n:
  sourceCommit: e976b4bf6b9e0c68b4321904560df47804d8cc48
---

> [!NOTE]
> この記事は TC39 の提案文書にある[クックブック](https://tc39.es/proposal-temporal/docs/cookbook.html)<sup>(英語)</sup>に基づいています。

このガイドでは、{{jsxref("Temporal")}} の一般的なユースケースのコード例を紹介します。必要に応じて、まず[日付と時刻の表現](/ja/docs/Web/JavaScript/Guide/Representing_dates_times)のガイドを読み、`Temporal` の基本概念と API の概要を理解してください。

## 現在の日付と時刻

```js
const date = Temporal.Now.plainDateISO(); // 現在の日付を取得
date.toString(); // 日付を ISO 8601 形式で返す

// 時刻も必要な場合:
Temporal.Now.plainDateTimeISO().toString(); // 日付と時刻を ISO 8601 形式で返す
```

時刻ではなく日付だけが必要な場合は、{{jsxref("Temporal.PlainDate")}} を使用してください。日付と時刻の両方が必要な場合は、{{jsxref("Temporal.PlainDateTime")}} を使用してください。

## Unix タイムスタンプ

```js
const timeStamp = Temporal.Now.instant();

// ミリ秒単位のタイムスタンプ
timeStamp.epochMilliseconds;

// 秒単位のタイムスタンプ
Math.floor(timeStamp.epochMilliseconds / 1000);
```

## Temporal 型と古い Date の間の変換

### 古い Date から Temporal.Instant または Temporal.ZonedDateTime への変換

古い {{jsxref("Date")}} を {{jsxref("Temporal.Instant")}} または {{jsxref("Temporal.ZonedDateTime")}} のインスタンスに変換し、同じ瞬間を表す方法を示します。

`ZonedDateTime` が必要な場合は、変換後の `Instant` の {{jsxref("Temporal/Instant/toZonedDateTimeISO", "toZonedDateTimeISO()")}} メソッドを使用してください。古い `Date` は瞬間だけを保持し、タイムゾーンは保持しないため、タイムゾーンを指定する必要があります。

古い `Date` インスタンスのメソッドを呼び出すときは、その瞬間を UTC 値として解釈するのか（名前に `"UTC"` を含むメソッドを使用）、システムの現在のタイムゾーンで解釈するのか（その他のメソッドを使用）を決める必要があります。これは分かりにくいため、`Temporal` ではより明示的に指定できます。

古い `Date` の {{jsxref("Date/getFullYear", "getFullYear()")}}、{{jsxref("Date/getMonth", "getMonth()")}} などのメソッドを使う場合に相当する、システムのローカルタイムゾーンを使用するには、{{jsxref("Temporal.Now.timeZoneId()")}} をタイムゾーンとして渡します。ブラウザーではユーザーのタイムゾーンになりますが、サーバーでは期待どおりの値にならない可能性があるため、サーバー環境では避けてください。

```js
const legacyDate = new Date("1970-01-01T00:00:01Z");
const instant = legacyDate.toTemporalInstant();

console.log(instant.epochMilliseconds === legacyDate.getTime()); // true
console.log(instant.toString()); // '1970-01-01T00:00:01Z'

const zoned = instant.toZonedDateTimeISO(Temporal.Now.timeZoneId());

console.log(zoned.epochMilliseconds === legacyDate.getTime()); // true
```

特定のタイムゾーンを使用する例を示します。特にサーバー環境では、処理中のデータの別の場所からタイムゾーンを取得することになります。古い `Date` インスタンスに {{jsxref("Date/getUTCFullYear", "getUTCFullYear()")}}、{{jsxref("Date/getUTCMonth", "getUTCMonth()")}} などのメソッドを使ってアクセスしていた場合は、`Instant` だけを使用することを検討してください。`ZonedDateTime` が必要な場合、指定するタイムゾーンは `"UTC"` になることがあります。

```js
const zoned2 = instant.toZonedDateTimeISO("Asia/Shanghai");

console.log(zoned2.epochMilliseconds === legacyDate.getTime()); // true
console.log(zoned2.timeZoneId); // 'Asia/Shanghai'
```

### 日付のみの値: 古い Date から Temporal.PlainDate への変換

よくあるバグは、単純な疑問から生じます。この `Date` はどの日付（年、月、日）を表しているのでしょうか。問題は、その答えがタイムゾーンによって変わることです。同じ `Date` が、サンフランシスコでは 12 月 31 日、ロンドンや東京では 1 月 1 日になることがあります。

そのため、年、月、日を取り出したり、「これは昨日起きたか」のように日付単位を使った計算をしたりする_前に_、正しいタイムゾーンに基づいて `Date` を解釈することが重要です。このため、`Date` に相当する `Temporal` の型である `Temporal.Instant` には、`year`、`month`、`day` プロパティがありません。上のコード例のように、`Temporal` で日付または時刻の単位にアクセスするにはタイムゾーンを指定する必要があります。

もう 1 つバグが起きやすいのは、ユーザーの生年月日のような日付のみの値を格納するために `Date` を（誤用して）使う場合です。`Date` では通常、これらの値を午前 0 時の時刻とともに格納しますが、日付を正しく読み取るには、どのタイムゾーンの午前 0 時を使って `Date` を作成したかを知る必要があります。例えば、`new Date(2000, 0, 1)` は呼び出し元のタイムゾーンを使いますが、`new Date("2000-01-01")` は UTC を使います。

日付が 1 日ずれるバグを避けて、日付のみの `Date` を `Temporal.PlainDate` に正しく変換するには、その `Date` の構築時にどのタイムゾーンの午前 0 時が使われたかを特定し、`Temporal.Instant` から `Temporal.PlainDate` に変換するときにも同じタイムゾーンを使う必要があります。

```js
// 年/月/日の `Date` を `Temporal.PlainDate` に変換。呼び出し元のタイムゾーンを使用
let date = new Date(2000, 0, 1);
// Sat Jan 01 2000 00:00:00 GMT-0800 (Pacific Standard Time)
let plainDate = date
  .toTemporalInstant() // 2000-01-01T08:00:00Z
  .toZonedDateTimeISO(Temporal.Now.timeZoneId()) // 2000-01-01T00:00:00-08:00[America/Los_Angeles]
  .toPlainDate(); // 2000-01-01

console.log(plainDate.toString()); // '2000-01-01'

// 年/月/日の `Date` を `Temporal.PlainDate` に変換。UTC を使用
date = new Date(Date.UTC(2000, 0, 1));
// Fri Dec 31 1999 16:00:00 GMT-0800 (Pacific Standard Time)
date = new Date("2000-01-01T00:00Z");
// Fri Dec 31 1999 16:00:00 GMT-0800 (Pacific Standard Time)
plainDate = date
  .toTemporalInstant() // 2000-01-01T00:00:00Z
  .toZonedDateTimeISO("UTC") // 2000-01-01T00:00:00+00:00[UTC]
  .toPlainDate(); // 2000-01-01

console.log(plainDate.toString()); // '2000-01-01'
```

### Temporal 型から古い Date への変換

古い `Date` は瞬間を表すため、`Temporal.Instant` または `Temporal.ZonedDateTime` のインスタンスを、それに対応する古い `Date` インスタンスに簡単に変換できます。`Instant` を古い `Date` に変換するには、{{jsxref("Temporal/Instant/epochMilliseconds", "epochMilliseconds")}} プロパティを使用します。

```js
const instant = Temporal.Instant.from("2020-01-01T00:00:01.000999Z");
const result = new Date(instant.epochMilliseconds);

console.log(result.getTime()); // 1577836801000 // Unix エポックからのミリ秒
console.log(result.toISOString()); // '2020-01-01T00:00:01.000Z'
```

`ZonedDateTime` も同様です。古い `Date` は `ZonedDateTime` のタイムゾーンを保持しないことに注意してください。

```js
const zoned = Temporal.ZonedDateTime.from(
  "2020-01-01T00:00:01.001[Asia/Tokyo]",
);
const result2 = new Date(zoned.epochMilliseconds);

console.log(result2.getTime()); // 1577804401001 // 時刻が異なることに注意
console.log(result2.toISOString()); // '2019-12-31T15:00:01.001Z'
```

ほとんどの場合、`new Date(x.epochMilliseconds)` で十分です。切り捨て以外の丸め方が必要な場合は、{{jsxref("Temporal/Instant/round", "round()")}} による追加の処理が必要になることがあります。例えば、ここでは 999 マイクロ秒が 1 ミリ秒に丸められます。

```js
const result3 = new Date(
  instant.round({ smallestUnit: "millisecond" }).epochMilliseconds,
);

console.log(result3.getTime()); // 1577836801001
console.log(result3.toISOString()); // '2020-01-01T00:00:01.001Z'
```

## 構築

### カレンダー入力要素

`Temporal` オブジェクトを使って、カレンダーコントロールのプロパティを設定できます。HTML の `<input type="date">` 要素を使い、「今日」より後の日付をすべて無効にして選択できないようにする例を示します。

（カレンダーコントロールから `Temporal` オブジェクトを取得する方法は、[未来の日付](#未来の日付までの日数)の例を参照してください。）

```html
<input type="date" id="calendar-input" />
```

```js
const datePicker = document.getElementById("calendar-input");
const today = Temporal.Now.plainDateISO();
datePicker.max = today;
datePicker.value = today;
```

{{EmbedLiveSample("Calendar input element", "100%", 100)}}

## 型の変換

### 特定の日付の正午

暦上の日付（`Temporal.PlainDate`）と壁時計の時刻（{{jsxref("Temporal.PlainTime")}}）を組み合わせて、`Temporal.PlainDateTime` にする例です。

```js
const date = Temporal.PlainDate.from("2020-05-14");

const noonOnDate = date.toPlainDateTime(Temporal.PlainTime.from({ hour: 12 }));

console.log(noonOnDate.toString()); // '2020-05-14T12:00:00'
```

### 2030 年の誕生日

暦上の月日（{{jsxref("Temporal.PlainMonthDay")}}）と年を組み合わせて、`Temporal.PlainDate` にする例です。

```js
const birthday = Temporal.PlainMonthDay.from("12-15");

const birthdayIn2030 = birthday.toPlainDate({ year: 2030 });
birthdayIn2030.dayOfWeek; // 7

console.log(birthdayIn2030.toString()); // '2030-12-15'
```

## シリアライズ

### 瞬間とタイムゾーンから ZonedDateTime を作成

瞬間を表す `Temporal.Instant` を文字列にシリアライズするには、{{jsxref("Temporal/Instant/toString", "toString()")}} を使用します。引数を指定しない場合、UTC 時刻の文字列が返されます。

```js
const instant = Temporal.Instant.from("2020-01-03T10:41:51Z");

const result = instant.toString();

console.log(result); // '2020-01-03T10:41:51Z'
console.log(instant.equals(Temporal.Instant.from(result))); // true
```

文字列に UTC オフセットを含める必要がある場合は、`Temporal.Instant.prototype.toString()` の `timeZone` オプションを使用します。これにより、その瞬間に対応するタイムゾーンの壁時計時刻が文字列としてシリアライズされます。

```js
const result2 = instant.toString({ timeZone: "America/Yellowknife" });

console.log(result2); // '2020-01-03T03:41:51-07:00'
console.log(instant.equals(Temporal.Instant.from(result2))); // true
```

この方法では、文字列がどのタイムゾーンのものだったかという情報が失われます。特定の瞬間におけるタイムゾーンの UTC オフセットだけが保持されるためです。文字列にタイムゾーン名も含める必要がある場合は、代わりにこの情報を保持する `Temporal.ZonedDateTime` を使用してください。

```js
const zoned = instant.toZonedDateTimeISO("Asia/Seoul");
const result3 = zoned.toString();

console.log(result3); // '2020-01-03T19:41:51+09:00[Asia/Seoul]'
console.log(instant.equals(Temporal.Instant.from(result3))); // true
console.log(zoned.equals(Temporal.ZonedDateTime.from(result3))); // true
```

## 並べ替え

`Temporal.PlainMonthDay` 以外の `Temporal` 型には、静的な {{jsxref("Temporal/PlainDateTime/compare", "compare()")}} メソッドがあります。このメソッドを {{jsxref("Array.prototype.sort()")}} に比較関数として渡すと、`Temporal` 型の配列を並べ替えることができます。

### PlainDateTime 値の並べ替え

例えば、カンファレンスの予定を正しい順序で並べるために、`Temporal.PlainDateTime` のリストを並べ替えます。ほかの `Temporal` 型もまったく同じ方法で並べ替えられます。次の関数は配列を並べ替えたコピーを返し、`reverse` 引数を指定すると降順になります。

```js
function getSortedLocalDateTimes(dateTimes, reverse = false) {
  let newDateTimes = Array.from(dateTimes).sort(Temporal.PlainDateTime.compare);

  return reverse ? newDateTimes.reverse() : newDateTimes;
}

// タイムゾーンのないカンファレンス（例: Vue.js Amsterdam 2020）を並べ替え
const a = Temporal.PlainDateTime.from({
  year: 2020,
  day: 20,
  month: 2,
  hour: 8,
  minute: 45,
}); // 導入
const b = Temporal.PlainDateTime.from({
  year: 2020,
  day: 21,
  month: 2,
  hour: 13,
  minute: 10,
}); // 昼休み
const c = Temporal.PlainDateTime.from({
  year: 2020,
  day: 20,
  month: 2,
  hour: 15,
  minute: 30,
}); // コーヒーブレイク
const results = getSortedLocalDateTimes([a, b, c]);
console.log(results.map((x) => x.toString()));
// ['2020-02-20T08:45:00', '2020-02-20T15:30:00', '2020-02-21T13:10:00']
```

### ISO 日時文字列の並べ替え

ログエントリーを順番に並べるなどのために、ISO 8601 または RFC 9557 の日時文字列のリストを並べ替えます。次の関数は、`Temporal.Instant` 値として構文解析できる文字列の配列を受け取り、瞬間順に並べ替えたコピーを返します。`reverse` 引数を指定すると降順になります。

```js
function sortInstantStrings(strings, reverse = false) {
  const sortedInstants = strings
    .map((v) => [v, Temporal.Instant.from(v)])
    .sort(([, i1], [, i2]) => Temporal.Instant.compare(i1, i2))
    .map(([str]) => str);

  return reverse ? sortedInstants.reverse() : sortedInstants;
}

// ここでは単純な文字列比較では正しい順序にならない:
const a = "2020-01-23T17:04:36.491865121-08:00";
const b = "2020-02-10T17:04:36.491865121-08:00";
const c = "2020-04-01T05:01:00-04:00[America/New_York]";
const d = "2020-04-01T10:00:00+01:00[Europe/London]";
const e = "2020-04-01T11:02:00+02:00[Europe/Berlin]";

const results = sortInstantStrings([a, b, c, d, e]);

// results は正しい順序になる
console.log(results);
// [
//   '2020-01-23T17:04:36.491865121-08:00',
//   '2020-02-10T17:04:36.491865121-08:00',
//   '2020-04-01T10:00:00+01:00[Europe/London]',
//   '2020-04-01T05:01:00-04:00[America/New_York]',
//   '2020-04-01T11:02:00+02:00[Europe/Berlin]'
// ]
```

## 丸め

### 時刻を時間単位で切り捨てる

時刻フィールドを丸めるには、各 `Temporal` 型の {{jsxref("Temporal/PlainTime/round", "round()")}} メソッドを使用します。次の例では、時刻を直前の時間単位まで_切り捨て_ます。

```js
const time = Temporal.PlainTime.from("12:38:28.138818731");

const wholeHour = time.round({ smallestUnit: "hour", roundingMode: "floor" });

console.log(wholeHour.toString()); // '12:00:00'
```

### 日付を最も近い月初に丸める

丸めが定義されているのは時刻フィールドだけです。日付フィールドの丸め方は曖昧になることがあるため、`Temporal.PlainDate` などの日付のみを扱う型には `round()` メソッドがありません。例えば、日付を最も近い月に丸める必要がある場合は、どのように丸めるかを明示的に選ぶ必要があります。次の例では、最も近い月初に丸め、ちょうど中間の場合は次の月初に切り上げます。

```js
const date = Temporal.PlainDate.from("2018-09-16");

const firstOfCurrentMonth = date.with({ day: 1 });
const firstOfNextMonth = firstOfCurrentMonth.add({ months: 1 });

const sinceCurrent = date.since(firstOfCurrentMonth);
const untilNext = date.until(firstOfNextMonth);

const isCloserToNextMonth =
  Temporal.Duration.compare(sinceCurrent, untilNext) >= 0;
const nearestMonth = isCloserToNextMonth
  ? firstOfNextMonth
  : firstOfCurrentMonth;

console.log(nearestMonth.toString()); // '2018-10-01'
```

月初を無条件に_次の_月初へ切り上げる簡単な方法については、[ローンチ日を後ろ倒しにする](#ローンチ日を後ろ倒しにする)も参照してください。

## タイムゾーンの変換

### ローカル時刻の維持

タイムゾーンのない日付と時刻を、指定したタイムゾーンのローカルな日付と時刻が一致する `Temporal.Instant` インスタンスに対応付けます。これは <code>dateTime.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/PlainDateTime/toZonedDateTime">toZonedDateTime</a>(timeZone).<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/toInstant">toInstant</a>()</code> で簡単に行えますが、ここでは `Temporal` に組み込まれている `"compatible"`、`"earlier"`、`"later"`、`"reject"` とは異なる曖昧さの解消方法を実装する例を示します。次の関数は `Temporal.PlainDateTime`、タイムゾーン識別子、曖昧さの解消モード（デフォルトは `"earlier"`）を受け取ります。`Temporal.Instant` を返し、さらに 2 つのモードに対応します。

- `"clipEarlier"`: 時計が戻る場合は早い方の瞬間を使い、時計が進む場合は遷移の直前の瞬間を使います。
- `"clipLater"`: 時計が戻る場合は遅い方の瞬間を使い、時計が進む場合は遷移した瞬間を使います。

```js
function getInstantWithLocalTimeInZone(
  dateTime,
  timeZone,
  disambiguation = "earlier",
) {
  // 組み込みモードを先に処理
  if (["compatible", "earlier", "later", "reject"].includes(disambiguation)) {
    return dateTime.toZonedDateTime(timeZone, { disambiguation }).toInstant();
  }

  const possibilities = ["earlier", "later"].map((disambiguation) =>
    dateTime.toZonedDateTime(timeZone, { disambiguation }),
  );
  const instants = possibilities
    .map((zdt) => zdt.toInstant())
    .reduce((a, b) => (a.equals(b) ? [a] : [a, b]));

  // 曖昧さの解消が不要なら候補だけを返す
  if (instants.length === 1) return instants[0];

  switch (disambiguation) {
    case "clipEarlier":
      if (possibilities[0].toPlainDateTime().equals(dateTime)) {
        return instants[0];
      }
      return possibilities[0]
        .getTimeZoneTransition("next")
        .subtract({ nanoseconds: 1 })
        .toInstant();
    case "clipLater":
      if (possibilities[1].toPlainDateTime().equals(dateTime)) {
        return instants[1];
      }
      return possibilities[0].getTimeZoneTransition("next").toInstant();
  }
  throw new RangeError(`invalid disambiguation ${disambiguation}`);
}

const nonexistentGermanWallTime =
  Temporal.PlainDateTime.from("2019-03-31T02:45");

const germanResults = {
  earlier: "2019-03-31T01:45:00+01:00",
  later: "2019-03-31T03:45:00+02:00",
  compatible: "2019-03-31T03:45:00+02:00",
  clipEarlier: "2019-03-31T01:59:59.999999999+01:00",
  clipLater: "2019-03-31T03:00:00+02:00",
};
for (const [disambiguation, result] of Object.entries(germanResults)) {
  console.log(
    getInstantWithLocalTimeInZone(
      nonexistentGermanWallTime,
      "Europe/Berlin",
      disambiguation,
    ).toString({
      timeZone: "Europe/Berlin",
    }) === result,
  ); // true
}

const doubleEasternBrazilianWallTime =
  Temporal.PlainDateTime.from("2019-02-16T23:45");

const brazilianResults = {
  earlier: "2019-02-16T23:45:00-02:00",
  later: "2019-02-16T23:45:00-03:00",
  compatible: "2019-02-16T23:45:00-02:00",
  clipEarlier: "2019-02-16T23:45:00-02:00",
  clipLater: "2019-02-16T23:45:00-03:00",
};
for (const [disambiguation, result] of Object.entries(brazilianResults)) {
  console.log(
    getInstantWithLocalTimeInZone(
      doubleEasternBrazilianWallTime,
      "America/Sao_Paulo",
      disambiguation,
    ).toString({
      timeZone: "America/Sao_Paulo",
    }) === result,
  ); // true
}
```

### 瞬間の維持

タイムゾーン付きの日付と時刻を、対応する瞬間を保ったまま別のタイムゾーンの日付と時刻に対応付けます。ユーザーが入力した日時をタイムゾーン間で変換するときなどに使えます。

```js
const source = Temporal.ZonedDateTime.from("2020-01-09T00:00[America/Chicago]");

const result = source.withTimeZone("America/Los_Angeles");

// この日、シカゴが午前 0 時のとき、LA では前日の午後 10 時
console.log(result.toString());
// '2020-01-08T22:00:00-08:00[America/Los_Angeles]'
```

未来のイベントにタイムゾーンを使う、前の例と似た例を示します。一連の将来の会議の時刻と場所は、暦上の日付と壁時計の時刻を表す文字列と、タイムゾーンを表す文字列の組として保存します。イベント開催までの間にタイムゾーンの夏時間ルールが変わる可能性があるため、瞬間としては保存できません。例えば、ブラジルは 2019 年に夏時間を廃止しましたが、会議はその日付の同じ壁時計時刻に開催されます。したがって、タイムゾーンのルールが変わると、イベントの瞬間も変わります。

この例では、2019 年に開催された Ecma TC39 のすべての会議について、東京のローカル時刻での開始時刻を計算します。

```js
// 2019 年の TC39 会議の日付:
const tc39meetings = [
  {
    dateTime: "2019-01-28T10:00",
    timeZone: "America/Phoenix",
  },
  {
    dateTime: "2019-03-26T10:00",
    timeZone: "America/New_York",
  },
  {
    dateTime: "2019-06-04T10:00",
    timeZone: "Europe/Berlin",
  },
  {
    dateTime: "2019-07-23T10:00",
    timeZone: "America/Los_Angeles",
  },
  {
    dateTime: "2019-10-01T10:00",
    timeZone: "America/New_York",
  },
  {
    dateTime: "2019-12-03T10:00",
    timeZone: "America/Los_Angeles",
  },
];

// 東京からリモートで会議に参加する場合に必要な時刻を計算:
const localTimeZone = "Asia/Tokyo";
const localTimes = tc39meetings.map(({ dateTime, timeZone }) =>
  Temporal.PlainDateTime.from(dateTime)
    .toZonedDateTime(timeZone, { disambiguation: "reject" })
    .withTimeZone(localTimeZone)
    .toPlainDateTime(),
);

console.log(localTimes.map((dt) => dt.toString()));
// [
//   "2019-01-29T02:00:00",
//   "2019-03-26T23:00:00",
//   "2019-06-04T17:00:00",
//   "2019-07-24T02:00:00",
//   "2019-10-01T23:00:00",
//   "2019-12-04T03:00:00",
// ]
```

### ローカル時刻で毎日起こるイベント

前の例と同様に、特定のタイムゾーンで特定のローカル時刻に毎日起こるイベントの瞬間を計算します。次のジェネレーターは開始日を表す `Temporal.PlainDate`、`Temporal.PlainTime`、タイムゾーン識別子を受け取り、各回の発生を `Temporal.Instant` として生成します。

```js
function* calculateDailyOccurrence(startDate, plainTime, timeZone) {
  for (let date = startDate; ; date = date.add({ days: 1 })) {
    yield date.toZonedDateTime({ plainTime, timeZone }).toInstant();
  }
}

// カリフォルニア時間の毎日午前 8 時の会議
const startDate = Temporal.PlainDate.from("2017-03-10");
const time = Temporal.PlainTime.from("08:00");
const timeZone = "America/Los_Angeles";
const iter = calculateDailyOccurrence(startDate, time, timeZone);

console.log(iter.next().value.toString()); // '2017-03-10T16:00:00Z'
console.log(iter.next().value.toString()); // '2017-03-11T16:00:00Z'
// 夏時間への切り替え:
console.log(iter.next().value.toString()); // '2017-03-12T15:00:00Z'
console.log(iter.next().value.toString()); // '2017-03-13T15:00:00Z'
```

### タイムゾーン付きイベントの UTC オフセットを文字列で取得

`Temporal.Instant.prototype.toZonedDateTimeISO()` と {{jsxref("Temporal/ZonedDateTime/offset", "offset")}} を使い、`Temporal.Instant` インスタンスとタイムゾーンから、その瞬間におけるタイムゾーンの UTC オフセットを文字列として取得します。

```js
const instant = Temporal.Instant.from("2020-01-09T00:00Z");

const source = instant.toZonedDateTimeISO("America/New_York");
source.offset; // '-05:00'
```

### タイムゾーン付きイベントの UTC オフセットを秒数で取得

同様に、`Temporal.Instant.prototype.toZonedDateTimeISO()` と {{jsxref("Temporal/ZonedDateTime/offsetNanoseconds", "offsetNanoseconds")}} を使うと、オフセットを秒数として取得できます。ナノ秒を秒に変換するには 10<sup>9</sup> で割ることを忘れないでください。

```js
const instant = Temporal.Instant.from("2020-01-09T00:00Z");

instant.toZonedDateTimeISO("America/New_York").offsetNanoseconds / 1e9;
// -18000
```

### ある瞬間における 2 つのタイムゾーン間のオフセット

`Temporal.Instant.prototype.toZonedDateTimeISO()` と `Temporal.ZonedDateTime.offsetNanoseconds` を使い、`Temporal.Instant` インスタンスと 2 つのタイムゾーンから、その瞬間における両タイムゾーンの UTC オフセットの符号付き差を秒数で求めることもできます。

```js
function getUtcOffsetDifferenceSecondsAtInstant(
  instant,
  sourceTimeZone,
  targetTimeZone,
) {
  const sourceOffsetNs =
    instant.toZonedDateTimeISO(sourceTimeZone).offsetNanoseconds;
  const targetOffsetNs =
    instant.toZonedDateTimeISO(targetTimeZone).offsetNanoseconds;
  return (targetOffsetNs - sourceOffsetNs) / 1e9;
}

const instant = Temporal.Instant.from("2020-01-09T00:00Z");

// この瞬間、シカゴの時刻はニューヨークより 3600 秒早い
console.log(
  getUtcOffsetDifferenceSecondsAtInstant(
    instant,
    "America/New_York",
    "America/Chicago",
  ),
); // -3600
```

### 固定の場所における日付と時刻の処理

固定の場所（スウェーデンのストックホルム）にある貯水タンクの架空の稼働状況を示すグラフで、`Temporal` を使う例です。グラフは常にタンク所在地の午前 0 時から始まりますが、グラフのラベルは閲覧者のタイムゾーンで表示されます。

```html hidden
<script src="https://cdn.jsdelivr.net/npm/chart.js@2.9.3/dist/Chart.min.js"></script>
<canvas id="storage-tank" width="600" height="400"></canvas>
```

```js
// 架空のデータを生成
const start = Temporal.Now.instant().subtract({ hours: 24 });
const blank = Array(24 * 12);
const tankDataX = Array.from(blank, (_, ix) => start.add({ minutes: ix * 5 }));
const tankDataY = Array.from(blank);
tankDataY[0] = 25;
for (let ix = 1; ix < tankDataY.length; ix++) {
  tankDataY[ix] = Math.max(0, tankDataY[ix - 1] + 3 * (Math.random() - 0.5));
}

// tankDataX と tankDataY は、過去 24 時間の X 軸と Y 軸のデータ。
// 例えば、const [tankDataX, tankDataY] = fetchData(); のように別の場所から取得。
// tankDataX は Temporal.Instant の配列、tankDataY は数値の配列。

// タンクの所在地（ストックホルム）における直近の午前 0 時からデータを表示
const tankTimeZone = "Europe/Stockholm";
const labelFormatter = new Intl.DateTimeFormat(undefined, {
  weekday: "short",
  hour: "numeric",
  minute: "numeric",
  timeZone: Temporal.Now.timeZoneId(),
});
const browserCalendar = labelFormatter.resolvedOptions().calendar;
const tankMidnight = Temporal.Now.zonedDateTimeISO()
  .withCalendar(browserCalendar)
  .withTimeZone(tankTimeZone)
  .startOfDay()
  .toInstant();
const atOrAfterMidnight = (x) => Temporal.Instant.compare(x, tankMidnight) >= 0;
const dataStartIndex = tankDataX.findIndex(atOrAfterMidnight);
const graphLabels = tankDataX
  .slice(dataStartIndex)
  .map((x) => labelFormatter.format(x));
const graphPoints = tankDataY.slice(dataStartIndex);

const ctx = document.getElementById("storage-tank").getContext("2d");
// The graph is made with Chart.js (https://www.chartjs.org/)
new Chart(ctx, {
  type: "line",
  data: {
    labels: graphLabels,
    datasets: [
      {
        label: "液面",
        data: graphPoints,
      },
    ],
  },
  options: {
    title: {
      display: true,
      text: "ストックホルムの貯水タンク",
    },
    scales: {
      yAxes: [
        {
          ticks: {
            beginAtZero: true,
          },
        },
      ],
    },
  },
});
```

{{EmbedLiveSample("Dealing with dates and times in a fixed location", "100%", 500)}}

### タイムゾーンをまたいだ会議の予約

ウェブ上には、参加者全員のタイムゾーンに適した会議時刻を見つけるツールがいくつかあります。例えば、[World Time Buddy](https://www.worldtimebuddy.com/)<sup>(英語)</sup>、[World Clock Meeting Planner](https://www.timeanddate.com/worldclock/meeting.html)<sup>(英語)</sup>や、さまざまなカレンダーソフトウェアに組み込まれた機能があります。

```css hidden
#meeting-planner {
  border-collapse: separate;
  border-spacing: 0 10px;
  font-size: 0.6rem;
  text-align: center;
}

/* https://materializecss.com/color.html */
.time-0,
.time-1,
.time-2,
.time-3,
.time-4,
.time-5,
.time-22,
.time-23 {
  background-color: #ef9a9a; /* red lighten-3 */
  border-color: #e57373; /* red lighten-2 */
  border-style: solid;
  border-width: 0 1px;
}
.time-6,
.time-7,
.time-18,
.time-19,
.time-20,
.time-21 {
  background-color: #fff59d; /* yellow lighten-3 */
  border-color: #ffd54f; /* amber lighten-2 */
  border-style: solid;
  border-width: 0 1px;
}
.time-8,
.time-9,
.time-10,
.time-11,
.time-12,
.time-13,
.time-14,
.time-15,
.time-16,
.time-17 {
  background-color: #a5d6a7; /* green lighten-3 */
  border-color: #81c784; /* green lighten-2 */
  border-style: solid;
  border-width: 0 1px;
}

.time-0 {
  border-bottom-left-radius: 12px;
  border-left-color: white;
  border-left-width: 2px;
  border-top-left-radius: 12px;
  font-weight: bold;
}
.time-23 {
  border-bottom-right-radius: 12px;
  border-right-color: white;
  border-right-width: 2px;
  border-top-right-radius: 12px;
}

.time-current {
  border: 2px solid black;
}
```

```html hidden
<table id="meeting-planner"></table>
```

```js
// ローカルタイムゾーンと 3 つの別のタイムゾーンを表示
const browserCalendar = new Intl.DateTimeFormat().resolvedOptions().calendar;
const now = Temporal.Now.zonedDateTimeISO().withCalendar(browserCalendar);
const timeZones = [
  { name: "現在地", tz: now.timeZoneId },
  { name: "New York", tz: "America/New_York" },
  { name: "London", tz: "Europe/London" },
  { name: "Tokyo", tz: "Asia/Tokyo" },
];

// ローカル時刻の午前 0 時から表を開始
const startTime = now.startOfDay();

// 表を作成
const table = document.getElementById("meeting-planner");
timeZones.forEach(({ name, tz }) => {
  const row = document.createElement("tr");

  const title = document.createElement("td");
  const startTimeHere = startTime.withTimeZone(tz);
  title.textContent = `${name} (UTC${startTimeHere.offset})`;
  row.appendChild(title);

  for (let hours = 0; hours < 24; hours++) {
    const cell = document.createElement("td");

    const columnTime = startTimeHere.add({ hours });
    cell.className = `time-${columnTime.hour}`;

    // 各行で現在の時刻を強調表示
    if (hours === now.hour) cell.className += " time-current";

    // 午前 0 時のセルに日付を表示
    let formatOptions;
    if (columnTime.hour === columnTime.startOfDay().hour) {
      formatOptions = { month: "short", day: "numeric" };
    } else {
      formatOptions = { hour: "numeric" };
    }
    cell.textContent = columnTime.toLocaleString(undefined, formatOptions);
    row.appendChild(cell);
  }

  table.appendChild(row);
});
```

{{EmbedLiveSample("Book a meeting across time zones", "100%", 200)}}

## 算術演算

### 未来の日付までの日数

timeanddate.com の [日数計算ツール](https://www.timeanddate.com/date/durationresult.html)<sup>(英語)</sup>に着想を得た HTML フォームの例です。

```html
<form>
  <label>
    未来の日付を入力:
    <input type="date" name="future-date" />
  </label>
  <button>Submit</button>
</form>

<div id="future-date-results"></div>
```

```js
// 入力を初期化。上の「カレンダー入力要素」を参照。
const futureDatePicker = document.querySelector('input[name="future-date"]');
const today = Temporal.Now.plainDateISO();
futureDatePicker.min = today;
futureDatePicker.value = today.add({ months: 1 });

document.querySelector("form").addEventListener("submit", (event) => {
  event.preventDefault();
  const futureDateParam = futureDatePicker.value;
  if (!futureDateParam) return;

  const browserCalendar = new Intl.DateTimeFormat().resolvedOptions().calendar;
  const futureDate =
    Temporal.PlainDate.from(futureDateParam).withCalendar(browserCalendar);
  const today = Temporal.Now.plainDateISO().withCalendar(browserCalendar);
  const until = today.until(futureDate, { largestUnit: "day" });
  const untilMonths = until.round({ largestUnit: "month", relativeTo: today });

  const dayString = until.toLocaleString();
  const results = document.getElementById("future-date-results");
  results.innerHTML = `
    <p>開始日を含む: <strong>${today.toLocaleString()}</strong></p>
    <p>終了日は含まない: <strong>${futureDate.toLocaleString()}</strong></p>
    <h4>結果: ${dayString}</h4>
    <p>開始日から終了日まで ${dayString} です。ただし、終了日は含みません。</p>
    <p>または、終了日を含まず ${untilMonths.toLocaleString()} です。</p>
  `;
});
```

{{EmbedLiveSample("How many days until a future date", "100%", 350)}}

### 現在と過去または未来のタイムゾーン付きイベント間の期間を指定単位で求める

2 つの `Temporal.Instant` インスタンスの差を、{{jsxref("Temporal.Duration")}} インスタンス（正または負）として求めます。指定した単位より大きな単位を使わずに 2 つの瞬間の間隔を表せるため、例えば月や日を使う場合と使わない場合で、分かりやすいカウントダウンを表示できます。

```js
const result = Temporal.Instant.from("2020-01-09T04:00Z").since(
  Temporal.Instant.from("2020-01-09T00:00Z"),
  {
    largestUnit: "hour",
  },
);
console.log(`${result}`); // 'PT4H'

const result2 = Temporal.Instant.from("2020-01-09T00:00Z").until(
  Temporal.Instant.from("2020-01-09T04:00Z"),
  {
    largestUnit: "minute",
  },
);
console.log(`${result2}`); // 'PT240M'

// カウントダウンでの使用例:

const duration = Temporal.Now.instant().until(
  Temporal.Instant.from("2020-04-01T13:00-07:00[America/Los_Angeles]"),
);
`It's ${duration.abs().toLocaleString()} ${duration.sign < 0 ? "since" : "until"} the TC39 Temporal presentation`;
```

### タイムゾーンで次に発生するオフセット遷移

`Temporal.ZonedDateTime` インスタンスを、タイムゾーンで次にオフセット遷移が起きる瞬間を表す別の `Temporal.ZonedDateTime` インスタンスに対応付けます（リマインダーの設定などに使えます）。次の関数は `inclusive` フラグも受け取り、開始時点での遷移を含めるかどうかを指定できます。遷移が分からない場合は `null` を返します。

```js
function getNextOffsetTransitionFromExactTime(zonedDateTime, inclusive) {
  let nearest;
  if (inclusive) {
    // 瞬間自体が遷移時刻である場合:
    nearest = zonedDateTime
      .subtract({ nanoseconds: 1 })
      .getTimeZoneTransition("next");
  } else {
    nearest = zonedDateTime.getTimeZoneTransition("next");
  }
  return nearest;
}

const nycTime = Temporal.ZonedDateTime.from(
  "2019-04-16T21:01Z[America/New_York]",
);

const nextTransition = getNextOffsetTransitionFromExactTime(nycTime, false);
console.log(nextTransition.toString());
// '2019-11-03T01:00:00-05:00[America/New_York]'

// 開始時点を含める
const sameTransition = getNextOffsetTransitionFromExactTime(
  nextTransition,
  true,
);
console.log(sameTransition.toString() === nextTransition.toString()); // true

// タイムゾーンで今後の DST 遷移が知られていない場合
const reginaTime = Temporal.ZonedDateTime.from(
  "2019-04-16T21:01Z[America/Regina]",
);
console.log(getNextOffsetTransitionFromExactTime(reginaTime)); // null
```

### 瞬間と営業時間の比較

次の関数は `Temporal.ZonedDateTime`、週間スケジュール、「まもなく」とみなす時間を定義する `Temporal.Duration` を受け取ります。"opening soon"、"open"、"closing soon"、"closed" のいずれかを返します。スケジュールは日曜日から始まる 7 つの要素を持つ配列です。各要素は休業日を表す `null`、または `Temporal.PlainTime` 値を持つ `open` と `close` プロパティを含むオブジェクトです。

```js
function getBusinessOpenStateText(now, businessHours, soonWindow) {
  const compare = Temporal.ZonedDateTime.compare;
  function inRange(zdt, start, end) {
    return compare(zdt, start) >= 0 && compare(zdt, end) < 0;
  }

  // 時刻が午前 0 時をまたぐ場合があるため、前日と翌日の営業時間も考慮する必要がある
  for (const delta of [-1, 0]) {
    const openDate = now.toPlainDate().add({ days: delta });
    // 曜日 (1～7) を配列用の 0 始まりのインデックスに変換:
    const index = (openDate.dayOfWeek + 7) % 7;
    if (!businessHours[index]) continue;

    const timeZone = now.timeZoneId;
    const { open: openTime, close: closeTime } = businessHours[index];
    const open = openDate.toZonedDateTime({ plainTime: openTime, timeZone });
    const isWrap = Temporal.PlainTime.compare(closeTime, openTime) < 0;
    const closeDate = isWrap ? openDate.add({ days: 1 }) : openDate;
    const close = closeDate.toZonedDateTime({ plainTime: closeTime, timeZone });

    if (inRange(now, open, close)) {
      return compare(now, close.subtract(soonWindow)) >= 0
        ? "closing soon"
        : "open";
    }
    if (inRange(now.add(soonWindow), open, close)) return "opening soon";
  }
  return "closed";
}

// 例えばレストランやバーの営業時間が午前 0 時を過ぎる場合もあるため、
// 正しく処理されることを確認
const businessHours = [
  /* 日 */ {
    open: Temporal.PlainTime.from("13:00"),
    close: Temporal.PlainTime.from("20:30"),
  },
  /* 月 */ null, // 月曜日は休業
  /* 火 */ {
    open: Temporal.PlainTime.from("11:00"),
    close: Temporal.PlainTime.from("20:30"),
  },
  /* 水 */ {
    open: Temporal.PlainTime.from("11:00"),
    close: Temporal.PlainTime.from("20:30"),
  },
  /* 木 */ {
    open: Temporal.PlainTime.from("11:00"),
    close: Temporal.PlainTime.from("22:00"),
  },
  /* 金 */ {
    open: Temporal.PlainTime.from("11:00"),
    close: Temporal.PlainTime.from("00:00"),
  },
  /* 土 */ {
    open: Temporal.PlainTime.from("11:00"),
    close: Temporal.PlainTime.from("02:00"),
  },
];

const now = Temporal.ZonedDateTime.from(
  "2019-04-07T00:00+02:00[Europe/Berlin]",
);
const soonWindow = Temporal.Duration.from({ minutes: 30 });
const saturdayNightState = getBusinessOpenStateText(
  now,
  businessHours,
  soonWindow,
);
console.log(saturdayNightState); // 'open'

const lastCall = now.add({ hours: 1, minutes: 50 });
console.log(lastCall.toString()); // '2019-04-07T01:50:00+02:00[Europe/Berlin]'
const lastCallState = getBusinessOpenStateText(
  lastCall,
  businessHours,
  soonWindow,
);
console.log(lastCallState); // 'closing soon'

const tuesdayEarly = now.add({ days: 2, hours: 6 });
const tuesdayEarlyState = getBusinessOpenStateText(
  tuesdayEarly,
  businessHours,
  soonWindow,
);
console.log(tuesdayEarlyState); // 'closed'
```

### 飛行機の出発時刻、到着時刻、所要時間

ローカルな出発時刻と到着時刻から、時間以下の単位で所要時間を求めます（デフォルトでは、`ZonedDateTime` インスタンス間の差は時間単位での正確な差になります）。

```js
const departure = Temporal.ZonedDateTime.from(
  "2020-03-08T11:55:00+08:00[Asia/Hong_Kong]",
);
const arrival = Temporal.ZonedDateTime.from(
  "2020-03-08T09:50:00-07:00[America/Los_Angeles]",
);

const flightTime = departure.until(arrival);

console.log(flightTime.toString()); // 'PT12H55M'
```

タイムゾーン付きの出発時刻と飛行時間から、タイムゾーンを考慮した計算で目的地のタイムゾーンにおける到着時刻を求めます。

```js
const departure = Temporal.ZonedDateTime.from(
  "2020-03-08T11:55:00+08:00[Asia/Hong_Kong]",
);
const flightTime = Temporal.Duration.from({ minutes: 775 });

const arrival = departure.add(flightTime).withTimeZone("America/Los_Angeles");

console.log(arrival.toString());
// '2020-03-08T09:50:00-07:00[America/Los_Angeles]'
```

### ローンチ日を後ろ倒しにする

次の関数は `Temporal.PlainDate` と遅延日数（例えば、承認を得るまでにかかった日数）を受け取り、遅延後の日付の翌月初日を表す `Temporal.PlainDate` を返します。

```js
function plusAndRoundToMonthStart(date, delayDays) {
  return (
    date
      .add({ days: delayDays })
      .add({ months: 1 })
      // 必要に応じて月末に制約。例: 1 月 31 日 → 2 月 28 日
      .with({ day: 1 })
  );
}

const oldLaunchDate = Temporal.PlainDate.from("2019-06-01");

const fifteenDaysDelay = plusAndRoundToMonthStart(oldLaunchDate, 15);
console.log(fifteenDaysDelay.toString()); // '2019-07-01'

const sixtyDaysDelay = plusAndRoundToMonthStart(oldLaunchDate, 60);
console.log(sixtyDaysDelay.toString()); // '2019-08-01'
```

### 記録を更新する前にリマインダーをスケジュールする

記録（スポーツでの自己ベストなど）を考えるとき、記録が更新される直前に通知を受け取りたい場合があります。この例では、記録を `Temporal.Duration`、現在の挑戦の開始時刻を `Temporal.Instant`、記録更新の可能性がある時刻のどれくらい前に通知を受け取るかを別の `Temporal.Duration` として受け取ります。通知を送信できる時刻を返します。例えば、「頑張って！あと 5 分で自己ベストを更新できます！」と通知できます。

これは、ワークアウトの記録やレース（Bullrun Rally、Iditarod、Self-Transcendence 3100、Clipper Round The World など、長距離でタイムゾーンをまたぐ可能性のあるレースを含む）、さらには毎日イベントを続ける「連続記録」のような終わりのない類似の用途にも使えます。

```js
function getInstantBeforeOldRecord(start, previousRecord, noticeWindow) {
  return start.add(previousRecord).subtract(noticeWindow);
}

// 2016 年リオデジャネイロオリンピック、男子 10000 メートルの開始時刻
const raceStart = Temporal.Instant.from(
  "2016-08-13T21:27-03:00[America/Sao_Paulo]",
);
// 2005 年にケネニサ・ベケレが樹立した世界記録
const record = Temporal.Duration.from({
  minutes: 26,
  seconds: 17,
  milliseconds: 530,
});
const noticeWindow = Temporal.Duration.from({ minutes: 1 });
// 全選手に「急いでください。あと 1 分でレースを終えられますか？」という
// プッシュ通知を送る時刻
const reminderAt = getInstantBeforeOldRecord(raceStart, record, noticeWindow);

console.log(reminderAt.toString()); // '2016-08-14T00:52:17.53Z'
```

### 月の第 N 曜日

次の関数は {{jsxref("Temporal.PlainYearMonth")}} を受け取り、その月の最初の火曜日を表す `Temporal.PlainDate` を返します。ほかの曜日にも応用できます。

```js
function getFirstTuesday(queriedMonth) {
  // まず日付に変換
  const firstOfMonth = queriedMonth.toPlainDate({ day: 1 });

  // 月曜日を 1、日曜日を 7 とし、最初の火曜日まで進むために
  // 7 未満の正の数を加算する。
  // すでに火曜日 (2) の場合は 0 を加算する。
  // 月初が月曜日から日曜日の場合の加算値は次のとおり:
  //    1, 0, 6, 5, 4, 3, 2。これは次の式で求められる。
  // この参照テーブルで例を読みやすくしているが、次の式でも計算できる:
  // (7 + desiredWeekday - firstOfMonth.dayOfWeek) % 7
  return firstOfMonth.add({
    days: [1, 0, 6, 5, 4, 3, 2][firstOfMonth.dayOfWeek - 1],
  });
}

const myMonth = Temporal.PlainYearMonth.from("2020-02");
const firstTuesdayOfMonth = getFirstTuesday(myMonth);
console.log(firstTuesdayOfMonth.toString()); // '2020-02-04'
console.log(firstTuesdayOfMonth.dayOfWeek); // 2

// 同様に、2 回目の火曜日を取得:
const secondWeek = myMonth.toPlainDate({ day: 8 });
const secondTuesday = secondWeek.add({
  days: [1, 0, 6, 5, 4, 3, 2][secondWeek.dayOfWeek - 1],
});
console.log(secondTuesday.day === firstTuesdayOfMonth.day + 7); // true

// 最後の火曜日:
const lastOfMonth = myMonth.toPlainDate({ day: myMonth.daysInMonth });
const lastTuesday = lastOfMonth.subtract({
  days: [6, 0, 1, 2, 3, 4, 5][lastOfMonth.dayOfWeek - 1],
});
console.log(lastTuesday.toString()); // '2020-02-25'
console.log(lastTuesday.dayOfWeek); // 2
// または:
const lastTuesday2 = lastOfMonth.subtract({
  days: (7 + lastOfMonth.dayOfWeek - 2) % 7,
});
console.log(Temporal.PlainDate.compare(lastTuesday, lastTuesday2)); // 0
```

次の関数は `Temporal.PlainYearMonth` と、1（月曜日）から 7（日曜日）までの曜日を受け取り、その月で該当するすべての日を表す `Temporal.PlainDate` インスタンスの配列を時系列順に返します。

```js
function getWeeklyDaysInMonth(yearMonth, dayNumberOfTheWeek) {
  const firstOfMonth = yearMonth.toPlainDate({ day: 1 });
  let nextWeekday = firstOfMonth.add({
    days: (7 + dayNumberOfTheWeek - firstOfMonth.dayOfWeek) % 7,
  });
  const result = [];
  while (nextWeekday.month === yearMonth.month) {
    result.push(nextWeekday);
    nextWeekday = nextWeekday.add({ days: 7 });
  }
  return result;
}

console.log(
  getWeeklyDaysInMonth(Temporal.PlainYearMonth.from("2020-02"), 1).join(" "),
); // '2020-02-03 2020-02-10 2020-02-17 2020-02-24'
console.log(
  getWeeklyDaysInMonth(Temporal.PlainYearMonth.from("2020-02"), 6).join(" "),
); // '2020-02-01 2020-02-08 2020-02-15 2020-02-22 2020-02-29'
```

次の関数は `Temporal.PlainDate` を受け取り、その月のうち同じ曜日でそれより前にある日数を返します。

```js
function countPrecedingWeeklyDaysInMonth(date) {
  // 実際には Temporal は不要
  return Math.floor((date.day - 1) / 7);
}

console.log(
  countPrecedingWeeklyDaysInMonth(Temporal.PlainDate.from("2020-02-28")),
); // 3
console.log(
  countPrecedingWeeklyDaysInMonth(Temporal.PlainDate.from("2020-02-29")),
); // 4
```

### 月内の日の操作

既存の日付を取得して、月内の日を調整する例を示します。

```js
const date = Temporal.PlainDate.from("2020-04-14");

// 来月の 3 日:

const thirdOfNextMonth = date.add({ months: 1 }).with({ day: 3 });

console.log(thirdOfNextMonth.toString()); // '2020-05-03'

// 今月の最終日:

const lastOfThisMonth = date.with({ day: date.daysInMonth });

console.log(lastOfThisMonth.toString()); // '2020-04-30'

// 今月 18 日の午後 8 時:

const thisMonth18thAt8PM = date
  .with({ day: 18 })
  .toPlainDateTime(Temporal.PlainTime.from("20:00"));

console.log(thisMonth18thAt8PM.toString()); // '2020-04-18T20:00:00'
```

### 別の月の同じ日付

同様に、既存の日付の月を調整し、日と年はそのままにする例を示します。

必要な動作に応じて適切な `overflow` オプションを選ぶ必要がありますが、デフォルトの `"constrain"` はほとんどの場合に適しています。

```js
const date = Temporal.PlainDate.from("2020-05-31");

// 同じ日付と時刻を 2 月に指定
// (2 月にその日付がない場合は最終日を使用):

const feb = date.with({ month: 2 });

console.log(feb.toString()); // '2020-02-29'

// 同じ日付と時刻を 4 月に指定
// (4 月にその日付がない場合は例外が発生):

date.with({ month: 4 }, { overflow: "reject" }); // RangeError が発生
```

### 次の週次イベント

次の関数は開始時点の `Temporal.ZonedDateTime`、1（月曜日）から 7（日曜日）までの曜日、`Temporal.PlainTime`、タイムゾーン識別子を受け取ります。週次イベントの次回の発生を表す `Temporal.ZonedDateTime` を返します（例えば、「カリフォルニア時間の毎週木曜日 08:45」）。

```js
function nextWeeklyOccurrence(now, weekday, eventTime, eventTimeZone) {
  const nowInEventTimeZone = now.withTimeZone(eventTimeZone);
  const nextDate = nowInEventTimeZone
    .toPlainDate()
    .add({ days: (weekday + 7 - nowInEventTimeZone.dayOfWeek) % 7 });
  let nextOccurrence = nextDate.toZonedDateTime({
    plainTime: eventTime,
    timeZone: eventTimeZone,
  });

  // イベントが今日だが、すでに発生している場合を処理
  if (Temporal.ZonedDateTime.compare(now, nextOccurrence) > 0) {
    nextOccurrence = nextOccurrence.add({ weeks: 1 });
  }

  return nextOccurrence.withTimeZone(now.timeZoneId);
}

// 「カリフォルニア時間の毎週木曜日 08:45」:
const weekday = 4;
const eventTime = Temporal.PlainTime.from("08:45");
const eventTimeZone = "America/Los_Angeles";

const rightBefore = Temporal.ZonedDateTime.from(
  "2020-03-26T15:30+00:00[Europe/London]",
);
let next = nextWeeklyOccurrence(rightBefore, weekday, eventTime, eventTimeZone);
console.log(next.toString()); // '2020-03-26T15:45:00+00:00[Europe/London]'

const rightAfter = Temporal.ZonedDateTime.from(
  "2020-03-26T16:00+00:00[Europe/London]",
);
next = nextWeeklyOccurrence(rightAfter, weekday, eventTime, eventTimeZone);
console.log(next.toString()); // '2020-04-02T16:45:00+01:00[Europe/London]'
```

### 年ごとのイベントの曜日

国によっては、祝日が火曜日または木曜日にあたる場合、連休にするために月曜日または金曜日を追加の「ブリッジ祝日」とすることがあります。次の関数は `Temporal.PlainMonthDay` と年を受け取り、祝日とブリッジ祝日があればその日付を表す `Temporal.PlainDate` の配列を返します。祝日が週末にあたる場合は空の配列を返します。

```js
function bridgePublicHolidays(holiday, year) {
  const date = holiday.toPlainDate({ year });
  switch (date.dayOfWeek) {
    case 1: // 月
    case 3: // 水
    case 5: // 金
      return [date];
    case 2: // 火; 月曜日を休みにする
      return [date.subtract({ days: 1 }), date];
    case 4: // 木; 金曜日を休みにする
      return [date, date.add({ days: 1 })];
    case 6: // 土
    case 7: // 日
      return [];
  }
}

const laborDay = Temporal.PlainMonthDay.from("05-01");

// ブリッジ祝日なし
console.log(bridgePublicHolidays(laborDay, 2020).map((d) => d.toString()));
// ['2020-05-01']

// ブリッジ祝日あり
console.log(bridgePublicHolidays(laborDay, 2018).map((d) => d.toString()));
// ['2018-04-30', '2018-05-01']

// 残念ながら、祝日はすでに週末
console.log(bridgePublicHolidays(laborDay, 2021).map((d) => d.toString()));
// []
```
