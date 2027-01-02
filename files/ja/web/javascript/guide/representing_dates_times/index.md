---
title: 日付と時刻の表現
slug: Web/JavaScript/Guide/Representing_dates_times
l10n:
  sourceCommit: c44f591049bc129b356acb0a9ce281974c035113
---

{{PreviousNext("Web/JavaScript/Guide/Numbers_and_strings", "Web/JavaScript/Guide/Regular_expressions")}}

日付と時刻はウェブアプリケーションのいたるところで使われています。前回の支払いからどれくらい経過したかを計算したいですか？「次の火曜日の午後 1 時」や「友人の誕生日」にリマインダーを設定したいですか？ファイルが作成された時刻を表示したいですか？このガイドでは、JavaScript で日付と時刻を扱う方法を詳しく説明し、巨大な {{jsxref("Temporal")}} API の概要を紹介します。

このガイドでは API のメソッドとプロパティを紹介し、特に暦とタイムゾーンといった日付の仕組みについて説明します。よくある用途のコード例だけを知りたい場合は、[Temporal クックブック](/ja/docs/Web/JavaScript/Guide/Representing_dates_times/Cookbook)を参照してください。

## 瞬間

多くの日時は、過去、現在、未来の一意な時点を示します。次の例を考えてみましょう。

- [mdn/content への最初のコミット](https://github.com/mdn/content/commit/13e249a7051d637deb3c8fd3a25c397c401edf13)は、**2020 年 9 月 15 日 11:43:01 EDT** に行われました（コミットの作成者は米国東部タイムゾーンにいました）。
- [バスティーユ襲撃](https://ja.wikipedia.org/wiki/バスティーユ襲撃)は、パリで **1789 年 7 月 14 日**に起きました。
- アプリケーションのメンテナンスが必要になり、**2026 年 11 月 13 日 05:00 UTC から 07:00 UTC まで**利用できなくなるとユーザーに伝えることがあるでしょう（この文書の執筆時点では未来の日付ですが、読む時点では未来ではなくなっているかもしれません）。

すぐに問題が見つかります。実際に起きたことの正確な時刻が分かることはほとんどありません。Git のコミット時刻は秒までしか記録されないため、そのイベントが起きた時刻のナノ秒もミリ秒も分かりません。同様に、1789 年 7 月 14 日のような歴史上の日付には、具体的な時刻がほとんどありません（やがて「最初の守備兵が出ていったときと最後の守備兵が出ていったときのどちらに、バスティーユは陥落したのか」といった意味のない問いをすることになります）。妥当なデフォルトを設けることで、この問題に対処できます。例えば、ミリ秒とナノ秒をすべて 0 にし、バスティーユが 17:00:00 UTC に陥落したと仮定できます。

> [!NOTE]
> このような近似は、国の人口を最も近い 100 万人単位に丸めたり、人の年齢を満年齢で表したりすることに似ています。ユーザーが気にする動作や意味（例えば「日付順に並べ替える」が正しく機能することや、「x 日前」に正しい日数が表示されること）が保たれていれば、問題にはなりません。

このようなデフォルトを使えば、歴史上の正確な**瞬間** (instant) をナノ秒単位で定義できます（時計でこれより細かく計測できることはほとんどありません）。瞬間は、合意された基準時点からのオフセットという単一の数値で表せます。この基準時点を「元期」 (epoch) と呼びます。JavaScript は多くのソフトウェアと同じ Unix の規約に従い、元期を **1970 年 1 月 1 日 00:00:00 UTC** としています。例えば、元期から `1600184581000000000` ナノ秒後（18520 日と 15 時間 43 分 1 秒に相当）の瞬間を {{jsxref("Temporal.Instant")}} オブジェクトで作り、米国東部タイムゾーンで表示できます（日時の書式について詳しくは[国際化](/ja/docs/Web/JavaScript/Guide/Internationalization#日付と時刻の書式化)を参照してください）。

```js
const specialInstant = new Temporal.Instant(1600184581000000000n);

console.log(
  specialInstant.toLocaleString("en-US", { timeZone: "America/New_York" }),
);
// 9/15/2020, 11:43:01 AM
```

このように、`specialInstant` は前述の **2020 年 9 月 15 日 11:43:01 EDT** の瞬間を表します。

同様に、負の数値を使えば、元期より `5694908400000000000` ナノ秒前（65913 日と 7 時間に相当）の瞬間を作れます。パリのタイムゾーンで表示すると、**1789 年 7 月 14 日**の通常とは異なる時刻になります（時刻が 9 分 21 秒ずれている理由は[タイムゾーンを理解する](#タイムゾーンを理解する)を参照してください）。

```js
const specialInstant = new Temporal.Instant(-5694908400000000000n);

console.log(
  specialInstant.toLocaleString("en-US", { timeZone: "Europe/Paris" }),
);
// 7/14/1789, 5:09:21 PM
```

{{jsxref("Temporal.Instant")}} オブジェクトはナノ秒単位のオフセットを格納しており、{{jsxref("Temporal/Instant/epochNanoseconds", "epochNanoseconds")}} で取得できます。{{jsxref("Temporal/Instant/epochMilliseconds", "epochMilliseconds")}} を使うと、同じオフセットをミリ秒単位で取得できます（ナノ秒を 100 万で割り、整数に切り捨てた値です）。瞬間を単一の数値で表現することはコンピューターにとってとても便利です。保存、差の計算、比較がすべて簡単になります。Git、データベース、JavaScript の {{jsxref("Date")}} オブジェクト、ほとんどのソフトウェアは同様の方法を使っています。

瞬間は加算、減算、比較、シリアライズ、表示ができます（[新しい時刻の導出](#新しい時刻の導出)を参照）。ただし、重要なこととして、「何時か」「何日か」といった情報は含まれません。このような情報を計算するには追加のメタデータが必要です。次にそれを見ていきましょう。

## タイムゾーン付きの日時

日時の表記体系を一から設計するなら、「元期から 18520 日と 15 時間 43 分 1 秒」を `18520 15:43:01` と表せます。しかし、この形式は人間にとって便利ではありません。`18520` のような大きな数を扱うのが得意ではなく、`15:43:01` という時刻は特定の場所（ニューヨークなど）での太陽の位置に対応しないからです。私たちは 00:00 を真夜中、12:00 を正午として扱うことに慣れています。こうした問題を解決するため、「暦」と「タイムゾーン」という 2 つの仕組みが作られました。

以降の例では、2 つの瞬間の例を、タイムゾーン名を受け取る {{jsxref("Temporal/Instant/toZonedDateTimeISO", "toZonedDateTimeISO()")}} メソッドを使って {{jsxref("Temporal.ZonedDateTime")}} (ZDT) オブジェクトに変換します。これで、先ほど `Instant` で行ったようにタイムゾーンを指定せずに、{{jsxref("Temporal/ZonedDateTime/toLocaleString", "toLocaleString()")}} メソッドでユーザーに分かりやすい文字列を直接表示できます。

```js
const mdnCreationInst = new Temporal.Instant(1600184581000000000n);
const bastilleFallInst = new Temporal.Instant(-5694908400000000000n);

const mdnCreation = mdnCreationInst.toZonedDateTimeISO("America/New_York");
const bastilleFall = bastilleFallInst.toZonedDateTimeISO("Europe/Paris");

console.log(mdnCreation.toLocaleString("en-US")); // 9/15/2020, 11:43:01 AM EDT
console.log(bastilleFall.toLocaleString("en-US")); // 7/14/1789, 5:09:21 PM GMT+0:09:21
```

> [!NOTE]
> `Instant` にはタイムゾーンがありませんが、`ZonedDateTime` には必須です。そのため、`toZonedDateTimeISO()` で変換するときに指定する必要があります。ただし、このメソッドは暦の名前を受け取りません。メソッド名の "ISO" が、ISO 暦を使うことを示しているためです。

ZDT は `Instant` オブジェクトをラップしているため、`Instant` でできることはすべて ZDT でもできます。{{jsxref("Temporal/ZonedDateTime/epochMilliseconds", "epochMilliseconds")}}、{{jsxref("Temporal/ZonedDateTime/epochNanoseconds", "epochNanoseconds")}}、{{jsxref("Temporal/ZonedDateTime/compare", "compare()")}}、{{jsxref("Temporal/ZonedDateTime/add", "add()")}} / {{jsxref("Temporal/ZonedDateTime/subtract", "subtract()")}}、{{jsxref("Temporal/ZonedDateTime/since", "since()")}} / {{jsxref("Temporal/ZonedDateTime/until", "until()")}} が使えます。`Instant` を `ZonedDateTime` から {{jsxref("Temporal/ZonedDateTime/toInstant", "toInstant()")}} を使って取り戻すこともできます。

> [!NOTE]
> ZDT は暦を考慮するため、算術演算の動作が少し異なります（例えば、`Instant` が秒単位の結果しか出せないのに対し、年や月単位の結果を出せます）。ここではこの違いについては扱いません。

### 暦を理解する

大きな日数を扱いやすくするため、週、月、年、場合によっては紀元といった「暦の単位」を作りました。「暦法」は、特定の月に何日あるか、特定の年に何か月あるかといった問いに答えます。グレゴリオ暦の仕組み（1 年は 12 か月、各月は 28〜31 日、約 4 年ごとにうるう年があり、うるう年には 2 月に 1 日追加されるなど）はよく知っているでしょう。しかし、他の暦法ではこれらの前提が成り立たない場合があるため、月や年を解釈するときは注意が必要です。現在、グレゴリオ暦は広く普及しており、文化を越えたコミュニケーションで広く使われています。一方で、文化、宗教、政治などの目的で伝統的な暦を使う文化もあります。さまざまな暦法については、[`Temporal` リファレンス](/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal#暦)で詳しく説明しています。

ISO 8601 暦はグレゴリオ暦に基づいています。月と年の数え方は同じですが、ISO 8601 は紀元を使わず、週番号の規則があります。`toZonedDateTimeISO()` メソッドはこの暦の `ZonedDateTime` オブジェクトを生成します。{{jsxref("Temporal/ZonedDateTime/calendarId", "calendarId")}} で確認できます。

```js
console.log(mdnCreation.calendarId); // "iso8601"
```

ISO 8601 では、{{jsxref("Temporal/ZonedDateTime/year", "year")}}、{{jsxref("Temporal/ZonedDateTime/month", "month")}}、{{jsxref("Temporal/ZonedDateTime/day", "day")}} プロパティはグレゴリオ暦の表記と同じで、期待どおりの値を返します。

```js
console.log(mdnCreation.year, mdnCreation.month, mdnCreation.day);
// 2020 9 15
```

> [!NOTE]
> 年は単調に変化します。例えば `1`（西暦 1 年）の前年は `0`（紀元前 1 年）、その前年は `-1`（紀元前 2 年）です。

年月日だけが日付の数え方ではありません。ISO 8601 では、年・週・曜日でも表せます。{{jsxref("Temporal/ZonedDateTime/yearOfWeek", "yearOfWeek")}}、{{jsxref("Temporal/ZonedDateTime/weekOfYear", "weekOfYear")}}、{{jsxref("Temporal/ZonedDateTime/dayOfWeek", "dayOfWeek")}} を使います。例えば、mdn/content は 2020 年の第 38 週の火曜日に作成されました。

```js
console.log(
  mdnCreation.yearOfWeek,
  mdnCreation.weekOfYear,
  mdnCreation.dayOfWeek,
);
// 2020 38 2
```

> [!NOTE]
> この例では `yearOfWeek` と `year` は同じですが、常にそうとは限りません。週が年をまたぐ場合、その週が前の年と次の年のどちらに属するかを決める規則があります。その結果、月で数えると前年に属する日が、週で数えると翌年に属することがあります（その逆もあります）。

3 つ目の数え方は年内通算日です。`year` と {{jsxref("Temporal/ZonedDateTime/dayOfYear", "dayOfYear")}} を使います。例えば、mdn/content は 2020 年の 259 日目に作成されました。

```js
console.log(mdnCreation.year, mdnCreation.dayOfYear); // 2020 259
```

年を単調に数える代わりに、多くの暦法は年を紀元ごとに分けます。ISO 8601 は紀元を使いませんが、グレゴリオ暦は使います。紀元には西暦 (CE) と紀元前 (BCE) の 2 つがあり、紀元前 3 年、紀元前 2 年、紀元前 1 年、西暦 1 年、西暦 2 年……の順に数えます。そのため、年の数値は常に正です。{{jsxref("Temporal/ZonedDateTime/era", "era")}} と {{jsxref("Temporal/ZonedDateTime/eraYear", "eraYear")}} でこの情報を取得できます。この 2 つは、`year` と同じ用途に組み合わせて使えます。

```js
const mdnCreationGreg = mdnCreation.withCalendar("gregory");
console.log(mdnCreationGreg.era, mdnCreationGreg.eraYear); // ce 2020
```

多くの言語や暦法では、月を数値ではなく "January", "February" などの名前で表します（訳注：日本語は例外です）。しかし、一部の暦法では、うるう日（1 日追加）ではなく、うるう月（1 か月追加）を使います。さらに、その月は年の途中に追加される場合があります。例えば `chinese` 暦では、通常、月を数字で表し、最初の月は文字どおり「一月」と呼びます。うるう月が必要な年には、特定の月を繰り返します。例えば 2020 年は中国暦のうるう年です（{{jsxref("Temporal/ZonedDateTime/inLeapYear", "inLeapYear")}} で確認できます）。この年は「四月」が「閏四月」として繰り返されるため、その年の月は「三月」（インデックス 3）、「四月」（インデックス 4）、「閏四月」（インデックス 5）、「五月」（インデックス 6）などとなります。mdn/content の作成日は「七月」にあたり、インデックスは 8 です。同じ名前の月でも年によってインデックスが 7 または 8 になると、多くの用途で問題になります。そこで、{{jsxref("Temporal/ZonedDateTime/monthCode", "monthCode")}} プロパティを使うと、暦法の規約に従って月を識別できます。異なる年の 2 つの月が同じコードを持つ場合、それぞれの年でインデックスが違っていても同じ月です。`month` と同じ用途に `monthCode` を使えます。

```js
const mdnCreationChi = mdnCreation.withCalendar("chinese");
console.log(mdnCreationChi.inLeapYear); // true
console.log(mdnCreationChi.month); // 8
console.log(mdnCreationChi.monthCode); // "M07"
```

> [!NOTE]
> この `monthCode` は人が読むためのものではなく（形式は暦法間で標準化されています）、計算のためのプロパティです。対象言語で読みやすい名前を表示するには {{jsxref("Intl.DateTimeFormat")}} を使ってください。

{{jsxref("Temporal/ZonedDateTime/daysInMonth", "daysInMonth")}}、{{jsxref("Temporal/ZonedDateTime/daysInWeek", "daysInWeek")}}、{{jsxref("Temporal/ZonedDateTime/daysInYear", "daysInYear")}}、{{jsxref("Temporal/ZonedDateTime/monthsInYear", "monthsInYear")}} プロパティを使うと、特定の日付におけるその暦法の数え方を取得できます。

### タイムゾーンを理解する

時刻 `15:43:01` は、UTC の真夜中を表す元期に基づいています。UTC の時刻は、おおよそロンドンのグリニッジの平均太陽時に沿っています。経度ごとに現地時刻は異なります。太陽の見かけの動きは一定ではありませんが、24 時間で地球を 360° 回るため、平均すると経度が 1° 異なる 2 つの時計には 4 分の差が生じます。太陽の動きが一定だと仮定し、現地の太陽の位置に時計を合わせた時刻を「地方平均時」と呼びます。通常、地域全体で、重要な場所にある時計の現地時刻を使います（近隣の町どうしで時計が数分ずれているととても不便です）。この地域を「タイムゾーン」と呼び、そのタイムゾーンの時刻と UTC との差を「タイムゾーンオフセット」と呼びます。

各 ZDT はタイムゾーンと関連付けられており、{{jsxref("Temporal/ZonedDateTime/timeZoneId", "timeZoneId")}} で識別します（タイムゾーン ID には、そのタイムゾーン内の都市名が使われます）。オフセットは、数値を返す {{jsxref("Temporal/ZonedDateTime/offsetNanoseconds", "offsetNanoseconds")}} プロパティ、または文字列を返す {{jsxref("Temporal/ZonedDateTime/offset", "offset")}} プロパティで取得できます。

```js
console.log(bastilleFall.timeZoneId); // "Europe/Paris"
console.log(bastilleFall.offsetNanoseconds); // 561000000000
console.log(bastilleFall.offset); // "+00:09:21"
```

太陽が最も高い位置に達するのは、ロンドンよりパリのほうが約 **9 分**早くなります。そのため、パリの地方平均時を示す時計は、太陽の位置に合うよう、グリニッジ平均時を示す時計より約 9 分進みます。これが、UTC で `17:00:00` の「バスティーユ陥落」の瞬間が、タイムゾーンデータベースでパリに使われる地方平均時では `17:09:21` になる理由です。つまり 9 分 21 秒進んでいます。

タイムゾーンオフセットは一定ではありません。同じタイムゾーンでも、歴史上何度も変化したり、交互に切り替わったりすることがあります。そのため、同じタイムゾーンに属する異なる瞬間を表す 2 つの ZDT が、異なるオフセットを返すことがあります。オフセットに影響する要因は複数あります。

- 前述の `+00:09:21` はパリの地方平均時で、バスティーユ陥落のような昔の時代に、パリとフランス本土で使われていました。同様に、ニューヨークでは当初 `-04:56:02` が使われていました。
- 19 世紀後半から 20 世紀初頭にかけて、国際旅行が普及すると、こうした不規則なオフセットは、特に時刻表を読んだり時計を調整したりする際に大きな不便となりました。各国では、グリニッジ標準時 (GMT) との差を多くの場合 1 時間単位にした**標準化されたタイムゾーン**が採用されるようになりました。例えば、[フランス本土は 1911 年に GMT に切り替えました](https://ja.wikipedia.org/wiki/フランス時間#歴史)。旧オフセットであれば 3 月 11 日の真夜中だった時点に、時計を 9 分 21 秒戻し、3 月 10 日の 23:50:39 にしました。

  | UTC 時刻            | 現地時刻            | オフセット |
  | ------------------- | ------------------- | ---------- |
  | 1911-03-10 23:41:18 | 1911-03-10 23:50:39 | +00:09:21  |
  | 1911-03-10 23:41:19 | 1911-03-10 23:50:40 | +00:09:21  |
  | 1911-03-10 23:50:38 | 1911-03-10 23:59:59 | +00:09:21  |
  | 1911-03-10 23:50:39 | 1911-03-10 23:50:39 | +00:00:00  |
  | 1911-03-10 23:50:40 | 1911-03-10 23:50:40 | +00:00:00  |

  同様に、[1883 年に米国の 5 つのタイムゾーンが標準化された](https://en.wikipedia.org/wiki/History_of_time_in_the_United_States#Railway_time)<sup>(英語)</sup>とき、東部タイムゾーンでは `-04:56:02` に最も近い `-05:00` が使われました。

  この標準化されたタイムゾーンは、基準となる都市での太陽の位置をおおむね反映していることから、「自然な」タイムゾーンと呼ばれることがあります（地域が広がるほど誤差が大きくなる場合があります）。

- 頻繁に連絡を取り合う地域どうしは、タイムゾーンオフセットを揃えることがあります。例えば、第二次世界大戦中、ドイツ占領下のフランスではベルリンのオフセット `+01:00` が採用され、現在も使われています。同様に、太平洋の島国サモアはオーストラリアと同じ日付を保つため、オフセットを `-11:00` から `+13:00` に変え、2011 年 12 月 30 日を丸ごと飛ばしました。
- [夏時間](https://ja.wikipedia.org/wiki/夏時間)はタイムゾーンオフセットの一部として記録されるため、オフセットは毎年切り替わる場合もあります。例えば、パリでは毎年夏にオフセットが `+01:00` から `+02:00` に変わります。mdn/content の作成時刻も東部タイムゾーンの夏時間期間にあたるため、`-05:00` ではなく `-04:00` を返します。

  ```js
  console.log(mdnCreation.offsetNanoseconds); // -14400000000000
  console.log(mdnCreation.offset); // "-04:00"
  ```

  > [!NOTE]
  > "spring forward, fall back" という覚え方があります。春には時計を 1 時間進め、秋には 1 時間戻します。

**タイムゾーンデータベース**は、ある瞬間と地域（`Europe/Paris` のような都市名で識別）を受け取り、その瞬間にその地域の時計で使われていたオフセットを示します。{{jsxref("Temporal.Now.timeZoneId()")}} メソッドは、現在の JavaScript 環境のタイムゾーン ID を返します（通常はシステム設定に従います）。

```js
console.log(Temporal.Now.timeZoneId()); // 例: "Europe/Paris"
```

[`Temporal.ZonedDateTime` リファレンス](/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime#タイムゾーンとオフセット)では、JavaScript が使う IANA タイムゾーンデータベースを詳しく説明しています。タイムゾーンの移行に関する注意点も含まれます。こうしたケースを常に考慮することを強くおすすめします。`ZonedDateTime` オブジェクトには、{{jsxref("Temporal/ZonedDateTime/hoursInDay", "hoursInDay")}}（常に 24 とは限りません）、{{jsxref("Temporal/ZonedDateTime/startOfDay", "startOfDay()")}}（常に 00:00 とは限りません）、{{jsxref("Temporal/ZonedDateTime/getTimeZoneTransition", "getTimeZoneTransition()")}} など、不規則な動作に対処するためのメソッドやプロパティがあります。

タイムゾーンが決まったら、`hour`、`minute`、`second`、`millisecond`、`microsecond`、`nanosecond` を使って現地時刻を取得できます。

```js
console.log(mdnCreation.hour, mdnCreation.minute, mdnCreation.second);
// 11 43 1
```

### 3 つの要素を組み合わせる

ここまでで、元期からのナノ秒単位のオフセット（{{jsxref("Temporal.Instant")}} オブジェクトで表現）、日付部分を計算する {{jsxref("Temporal/ZonedDateTime/calendarId", "calendarId")}}、時刻部分を計算する {{jsxref("Temporal/ZonedDateTime/timeZoneId", "timeZoneId")}} が分かりました（タイムゾーンによっては、日付が前後 1 日ずれる場合もあります）。この 3 つを組み合わせたものが {{jsxref("Temporal.ZonedDateTime")}} (ZDT) オブジェクトです。{{jsxref("Temporal/ZonedDateTime/ZonedDateTime", "Temporal.ZonedDateTime()")}} コンストラクターも、これらの情報を使ってオブジェクトを作成します。

```js
const mdnCreation = new Temporal.ZonedDateTime(
  1600184581000000000n,
  "America/New_York",
  "gregory", // デフォルトは "iso8601"
);
```

### 現地の日時から ZonedDateTime を構築する

元期からのナノ秒オフセットという形式で、既存のタイムスタンプを持っていることはほとんどありません。先ほどは `-5694908400000000000n` のような数値を自分で計算しましたが、通常は現地時刻から ZDT を直接構築します。そのためには {{jsxref("Temporal.ZonedDateTime.from()")}} を使います。

```js
const mdnCreation = Temporal.ZonedDateTime.from({
  timeZone: "America/New_York", // 必須
  year: 2020, // 必須
  month: 9, // 必須
  day: 15, // 必須
  hour: 11, // デフォルトは 0
  minute: 43, // デフォルトは 0
  second: 1, // デフォルトは 0
  // 残り（millisecond、microsecond、nanosecond）のデフォルトは 0
  // calendar のデフォルトは "iso8601"
});

console.log(mdnCreation.epochNanoseconds); // 1600184581000000000n
```

暦法が対応していれば、ほかの暦の日付表現も使えます。例えば、`year` の代わりに `era` と `eraYear` を、`month` の代わりに `monthCode` を渡せます。

## プレーンな日時、日付、時刻

タイムゾーン付きの日時は高機能ですが、場合によっては機能が多すぎます。正確な瞬間ではなく、日時だけが必要な場面もあります。例えば、次のような場合です。

- 世界のどこにいても変わらないよう、**2026 年 12 月 31 日 23:59** に新年を祝うリマインダーを設定する。
- チェックインとチェックアウトの時刻を指定せず、旅行先のタイムゾーンで **2026 年 12 月 22 日**から **2026 年 12 月 27 日**までホテルを予約する。
- 世界のどこにいても変わらないよう、毎日 **8:00** に起きるアラームを設定する。

このように情報を限定した状況を表すには、次を使います。

- {{jsxref("Temporal.PlainDateTime")}} = `timeZoneId` を除いた `ZonedDateTime`
- {{jsxref("Temporal.PlainDate")}} = `timeZoneId` と時刻部分（`hour`、`minute` など）を除いた `ZonedDateTime`
- {{jsxref("Temporal.PlainTime")}} = `timeZoneId` と日付部分（`calendarId`、`year`、`month` など）を除いた `ZonedDateTime`

すでに `ZonedDateTime` オブジェクトがある場合は、{{jsxref("Temporal/ZonedDateTime/toPlainDateTime", "toPlainDateTime()")}}、{{jsxref("Temporal/ZonedDateTime/toPlainDate", "toPlainDate()")}}、{{jsxref("Temporal/ZonedDateTime/toPlainTime", "toPlainTime()")}} メソッドで、これら 3 種類の形式に変換できます。

```js
const mdnCreationDateTime = mdnCreation.toPlainDateTime();
const mdnCreationDate = mdnCreation.toPlainDate();
const mdnCreationTime = mdnCreation.toPlainTime();

console.log(mdnCreationDateTime.toLocaleString("en-US")); // "9/15/2020, 11:43:01 AM"
console.log(mdnCreationDate.toLocaleString("en-US")); // "9/15/2020"
console.log(mdnCreationTime.toLocaleString("en-US")); // "11:43:01 AM"
```

または、各要素のプロパティを渡して、{{jsxref("Temporal.PlainDateTime.from()")}}、{{jsxref("Temporal.PlainDate.from()")}}、{{jsxref("Temporal.PlainTime.from()")}} メソッドを使うこともできます。

```js
const mdnCreationDate = Temporal.PlainDate.from({
  year: 2020,
  month: 9,
  day: 15,
});
```

「情報を限定するだけなのに、なぜ別のインターフェイスが必要なのか。`ZonedDateTime` を使って、不要なプロパティを使わないようにすればよいのでは」と思うかもしれません。専用のインターフェイスを使うべき理由はいくつかあります。

まず、日時が同じでも、`ZonedDateTime` と `PlainDateTime` では時刻の計算にわずかな違いがあります。夏時間への切り替えを考えてみましょう。米国では 2024 年 11 月 3 日、時計が戻されたため、その日は 1 時間長くなりました。つまり、2024 年 11 月 3 日の 00:00 を表す時刻に対し、「12 時間後は何時か」と尋ねても、答えは 12:00 ではありません。

```js
const time1 = Temporal.ZonedDateTime.from({
  timeZone: "America/New_York",
  year: 2024,
  month: 11,
  day: 3,
});
const time2 = time1.add({ hours: 12 });
console.log(time2.toLocaleString("en-US")); // 11/3/2024, 11:00:00 AM EST
```

一方、プレーンな日時で計算すると、答えが異なります。

```js
const time1 = Temporal.ZonedDateTime.from({
  timeZone: "America/New_York",
  year: 2024,
  month: 11,
  day: 3,
});
const plainTime1 = time1.toPlainDateTime();
const plainTime2 = plainTime1.add({ hours: 12 });
const time2 = plainTime2.toZonedDateTime("America/New_York");
console.log(time2.toLocaleString("en-US")); // 11/3/2024, 12:00:00 PM EST
```

どちらの答えが適切かは、用途において結果の時刻と経過時間のどちらが重要かによって変わります。例えば、スープを 12 時間煮込むなら、時計が示す時刻に関係なく、正確に 12 時間後にタイマーが鳴るべきです。一方、12 時間勤務なら、退勤前にもう 1 時間働く必要があるかもしれません。こうした用途を異なるクラスで表すことで、選択を明確にできます。

次の問題は、使わない日付や時刻のフィールドが任意の値となり、算術演算に悪影響を与える場合があることです。ZDT で 1 日全体を表すとします。1 秒引いたり足したりした結果はどうなるでしょうか。時間の区間が 2 つの日付にまたがり、どの日付を使うべきか分からなくなります。例えば、基準となる時刻を真夜中にすると、1 秒引いたときは日付が変わりますが、1 秒足したときは変わりません。これは抽象化の漏れです。

```js
const fakeDate = Temporal.ZonedDateTime.from({
  timeZone: "America/New_York",
  year: 2020,
  month: 9,
  day: 15,
  // 時刻フィールドのデフォルトは 0
});
console.log(fakeDate.subtract({ seconds: 1 }).day); // 14
console.log(fakeDate.add({ seconds: 1 }).day); // 15
```

無関係な情報を省くと、抽象化が意図せず漏れることを避けられます。

```js
const realDate = Temporal.PlainDate.from({
  year: 2020,
  month: 9,
  day: 15,
});
// 1 日未満の期間の加算・減算は常に無視される
console.log(realDate.subtract({ seconds: 1 }).day); // 15
console.log(realDate.add({ seconds: 1 }).day); // 15
```

残りの情報は、同じインターフェイスから取得できます。

<table>
<thead>
<tr>
<td></td>
<th><code>ZonedDateTime</code></th>
<th><code>PlainDateTime</code></th>
<th><code>PlainDate</code></th>
<th><code>PlainTime</code></th>
</tr>
</thead>
<tbody>
<tr>
<th>暦</th>
<td>{{jsxref("Temporal/ZonedDateTime/calendarId", "calendarId")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/calendarId", "calendarId")}}</td>
<td>{{jsxref("Temporal/PlainDate/calendarId", "calendarId")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>年に関するもの</th>
<td>{{jsxref("Temporal/ZonedDateTime/era", "era")}}<br>{{jsxref("Temporal/ZonedDateTime/eraYear", "eraYear")}}<br>{{jsxref("Temporal/ZonedDateTime/year", "year")}}<br>{{jsxref("Temporal/ZonedDateTime/inLeapYear", "inLeapYear")}}<br>{{jsxref("Temporal/ZonedDateTime/monthsInYear", "monthsInYear")}}<br>{{jsxref("Temporal/ZonedDateTime/daysInYear", "daysInYear")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/era", "era")}}<br>{{jsxref("Temporal/PlainDateTime/eraYear", "eraYear")}}<br>{{jsxref("Temporal/PlainDateTime/year", "year")}}<br>{{jsxref("Temporal/PlainDateTime/inLeapYear", "inLeapYear")}}<br>{{jsxref("Temporal/PlainDateTime/monthsInYear", "monthsInYear")}}<br>{{jsxref("Temporal/PlainDateTime/daysInYear", "daysInYear")}}</td>
<td>{{jsxref("Temporal/PlainDate/era", "era")}}<br>{{jsxref("Temporal/PlainDate/eraYear", "eraYear")}}<br>{{jsxref("Temporal/PlainDate/year", "year")}}<br>{{jsxref("Temporal/PlainDate/inLeapYear", "inLeapYear")}}<br>{{jsxref("Temporal/PlainDate/monthsInYear", "monthsInYear")}}<br>{{jsxref("Temporal/PlainDate/daysInYear", "daysInYear")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>月に関するもの</th>
<td>{{jsxref("Temporal/ZonedDateTime/month", "month")}}<br>{{jsxref("Temporal/ZonedDateTime/monthCode", "monthCode")}}<br>{{jsxref("Temporal/ZonedDateTime/daysInMonth", "daysInMonth")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/month", "month")}}<br>{{jsxref("Temporal/PlainDateTime/monthCode", "monthCode")}}<br>{{jsxref("Temporal/PlainDateTime/daysInMonth", "daysInMonth")}}</td>
<td>{{jsxref("Temporal/PlainDate/month", "month")}}<br>{{jsxref("Temporal/PlainDate/monthCode", "monthCode")}}<br>{{jsxref("Temporal/PlainDate/daysInMonth", "daysInMonth")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>週に関するもの</th>
<td>{{jsxref("Temporal/ZonedDateTime/weekOfYear", "weekOfYear")}}<br>{{jsxref("Temporal/ZonedDateTime/yearOfWeek", "yearOfWeek")}}<br>{{jsxref("Temporal/ZonedDateTime/daysInWeek", "daysInWeek")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/weekOfYear", "weekOfYear")}}<br>{{jsxref("Temporal/PlainDateTime/yearOfWeek", "yearOfWeek")}}<br>{{jsxref("Temporal/PlainDateTime/daysInWeek", "daysInWeek")}}</td>
<td>{{jsxref("Temporal/PlainDate/weekOfYear", "weekOfYear")}}<br>{{jsxref("Temporal/PlainDate/yearOfWeek", "yearOfWeek")}}<br>{{jsxref("Temporal/PlainDate/daysInWeek", "daysInWeek")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>日に関するもの</th>
<td>{{jsxref("Temporal/ZonedDateTime/day", "day")}}<br>{{jsxref("Temporal/ZonedDateTime/dayOfWeek", "dayOfWeek")}}<br>{{jsxref("Temporal/ZonedDateTime/dayOfYear", "dayOfYear")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/day", "day")}}<br>{{jsxref("Temporal/PlainDateTime/dayOfWeek", "dayOfWeek")}}<br>{{jsxref("Temporal/PlainDateTime/dayOfYear", "dayOfYear")}}</td>
<td>{{jsxref("Temporal/PlainDate/day", "day")}}<br>{{jsxref("Temporal/PlainDate/dayOfWeek", "dayOfWeek")}}<br>{{jsxref("Temporal/PlainDate/dayOfYear", "dayOfYear")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>時刻の要素</th>
<td>{{jsxref("Temporal/ZonedDateTime/hour", "hour")}}<br>{{jsxref("Temporal/ZonedDateTime/minute", "minute")}}<br>{{jsxref("Temporal/ZonedDateTime/second", "second")}}<br>{{jsxref("Temporal/ZonedDateTime/millisecond", "millisecond")}}<br>{{jsxref("Temporal/ZonedDateTime/microsecond", "microsecond")}}<br>{{jsxref("Temporal/ZonedDateTime/nanosecond", "nanosecond")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/hour", "hour")}}<br>{{jsxref("Temporal/PlainDateTime/minute", "minute")}}<br>{{jsxref("Temporal/PlainDateTime/second", "second")}}<br>{{jsxref("Temporal/PlainDateTime/millisecond", "millisecond")}}<br>{{jsxref("Temporal/PlainDateTime/microsecond", "microsecond")}}<br>{{jsxref("Temporal/PlainDateTime/nanosecond", "nanosecond")}}</td>
<td>該当なし</td>
<td>{{jsxref("Temporal/PlainTime/hour", "hour")}}<br>{{jsxref("Temporal/PlainTime/minute", "minute")}}<br>{{jsxref("Temporal/PlainTime/second", "second")}}<br>{{jsxref("Temporal/PlainTime/millisecond", "millisecond")}}<br>{{jsxref("Temporal/PlainTime/microsecond", "microsecond")}}<br>{{jsxref("Temporal/PlainTime/nanosecond", "nanosecond")}}</td>
</tr>
</tbody>
</table>

必要な追加情報が分かったら、プレーンな日時を現地の日時に変換したい場合があります。例えば、新年のリマインダーには、いつ発生させるかという瞬間が必要です。`PlainDateTime` と `PlainDate` オブジェクトは、{{jsxref("Temporal/PlainDateTime/toZonedDateTime", "toZonedDateTime()")}} を呼び出し、不足している情報（`timeZoneId` と、`PlainDate` の場合は `PlainTime`）を渡すことで `ZonedDateTime` に変換できます。

```js
const newYear = Temporal.PlainDate.from({
  year: 2026,
  month: 12,
  day: 31,
});
const reminder = newYear.toZonedDateTime({
  plainTime: { hour: 23, minute: 59 },
  timeZone: Temporal.Now.timeZoneId(),
});
```

## プレーンな年月と月日

プレーンな日付から、さらに情報を取り除くこともできます。年月日の組全体が必要とは限らず、特定の年の月全体や、毎年繰り返される日付だけが必要な場合があります。{{jsxref("Temporal.PlainYearMonth")}} オブジェクトと {{jsxref("Temporal.PlainMonthDay")}} オブジェクトは、そのような用途に使えます。

```js
// 特定の年の月
const prideMonth2026 = Temporal.PlainYearMonth.from({ year: 2026, month: 6 });
// 毎年繰り返す特定の日付
const remembranceDay = Temporal.PlainMonthDay.from({ month: 11, day: 11 });
```

年月と月日は、内部では完全なプレーン日付を保持しています。これは主に ISO 以外の暦法を扱うために使われます。基準日とその役割について詳しくは、{{jsxref("Temporal.PlainYearMonth.from()")}} と {{jsxref("Temporal.PlainMonthDay.from()")}} を中心に、それぞれのクラスのリファレンスを参照してください。

年月や月日と日付を相互に変換することもできます。

```js
const juneteenth2026 = prideMonth2026.toPlainDate({ day: 19 }); // 2026-06-19
const remembranceDay2026 = remembranceDay.toPlainDate({ year: 2026 }); // 2026-11-11
const mdnCreationMonth = mdnCreationDate.toPlainYearMonth(); // 2020-09
const bastilleDay = bastilleFall.toPlainDate().toPlainMonthDay(); // 07-14
```

## RFC 9557 形式

日付は、[IndexedDB](/ja/docs/Web/API/IndexedDB_API) などのブラウザー内ストレージに保存したり、バックエンドに送信したりするなど、異なるシステム間で受け渡されることがよくあります。そのため、共通のシリアライズ形式が必要です。すべての `Temporal` オブジェクトは、[ISO 8601 / RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339) に基づく [RFC 9557](https://datatracker.ietf.org/doc/html/rfc9557) 形式に対応しています。オブジェクトを RFC 9557 形式の文字列に変換するには、`toString()` メソッドを呼び出します。

```js
const bastilleFallStr = bastilleFall.toString();
console.log(bastilleFallStr); // 1789-07-14T17:09:21+00:09[Europe/Paris]
```

日付と時刻は、大きなオブジェクトのデータフィールドとして使われることがよくあります。すべての `Temporal` オブジェクトには `toJSON()` メソッドが含まれているため、大きなオブジェクトを {{jsxref("JSON.stringify()")}} でシリアライズすると、同じ形式に自動でシリアライズされます。

```js
const mdnRepoHistory = JSON.stringify({ creation: mdnCreation });
console.log(mdnRepoHistory); // {"creation":"2020-09-15T11:43:01-04:00[America/New_York]"}
```

RFC 9557 形式の文字列を `from()` メソッドに渡すと、それぞれに対応するオブジェクトに戻せます。

```js
const bastilleFall2 = Temporal.ZonedDateTime.from(bastilleFallStr); // 別の ZDT オブジェクト
```

{{jsxref("JSON.parse()")}} を使う場合は、`reviver` を使って日付のフィールドを解釈できます。

```js
const mdnRepoHistoryParsed = JSON.parse(mdnRepoHistory, (key, value) => {
  if (key === "creation") return Temporal.ZonedDateTime.from(value);
  return value;
});
// { creation: ZonedDateTime {...} }
```

各クラスが対応する RFC 9557 形式は異なります（例えば、プレーンな日時ではオフセットやタイムゾーン ID は出力されません）。それぞれのクラスのリファレンスにある「RFC 9557 形式」の節で、そのクラスが使う形式を説明しています。

## 新しい時刻の導出

ここまで、さまざまな精度で瞬間やプレーンな日時を作成し、変数に格納してユーザーに表示する方法を見てきました。`Temporal` API では、算術演算によって新しい瞬間やプレーンな日時を導出することもできます。これまでに `compare()`、`add()` / `subtract()`、`since()` / `until()` などを紹介しました。ここでは、各 `Temporal` オブジェクトの算術演算メソッドを詳しく見ていきます。

<table>
<thead>
<tr>
<td></td>
<th><code>Instant</code></th>
<th><code>ZonedDateTime</code></th>
<th><code>PlainDateTime</code></th>
<th><code>PlainDate</code></th>
<th><code>PlainTime</code></th>
<th><code>PlainYearMonth</code></th>
<th><code>PlainMonthDay</code></th>
</tr>
</thead>
<tbody>
<tr>
<th>算術演算</th>
<td>{{jsxref("Temporal/Instant/add", "add()")}}<br>{{jsxref("Temporal/Instant/subtract", "subtract()")}}<br>{{jsxref("Temporal/Instant/since", "since()")}}<br>{{jsxref("Temporal/Instant/until", "until()")}}</td>
<td>{{jsxref("Temporal/ZonedDateTime/add", "add()")}}<br>{{jsxref("Temporal/ZonedDateTime/subtract", "subtract()")}}<br>{{jsxref("Temporal/ZonedDateTime/since", "since()")}}<br>{{jsxref("Temporal/ZonedDateTime/until", "until()")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/add", "add()")}}<br>{{jsxref("Temporal/PlainDateTime/subtract", "subtract()")}}<br>{{jsxref("Temporal/PlainDateTime/since", "since()")}}<br>{{jsxref("Temporal/PlainDateTime/until", "until()")}}</td>
<td>{{jsxref("Temporal/PlainDate/add", "add()")}}<br>{{jsxref("Temporal/PlainDate/subtract", "subtract()")}}<br>{{jsxref("Temporal/PlainDate/since", "since()")}}<br>{{jsxref("Temporal/PlainDate/until", "until()")}}</td>
<td>{{jsxref("Temporal/PlainTime/add", "add()")}}<br>{{jsxref("Temporal/PlainTime/subtract", "subtract()")}}<br>{{jsxref("Temporal/PlainTime/since", "since()")}}<br>{{jsxref("Temporal/PlainTime/until", "until()")}}</td>
<td>{{jsxref("Temporal/PlainYearMonth/add", "add()")}}<br>{{jsxref("Temporal/PlainYearMonth/subtract", "subtract()")}}<br>{{jsxref("Temporal/PlainYearMonth/since", "since()")}}<br>{{jsxref("Temporal/PlainYearMonth/until", "until()")}}</td>
<td>該当なし</td>
</tr>
<tr>
<th>丸め</th>
<td>{{jsxref("Temporal/Instant/round", "round()")}}</td>
<td>{{jsxref("Temporal/ZonedDateTime/round", "round()")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/round", "round()")}}</td>
<td>該当なし</td>
<td>{{jsxref("Temporal/PlainTime/round", "round()")}}</td>
<td>該当なし</td>
<td>該当なし</td>
</tr>
<tr>
<th>比較</th>
<td>{{jsxref("Temporal/Instant/equals", "equals()")}}<br>{{jsxref("Temporal/Instant/compare", "Instant.compare()")}}</td>
<td>{{jsxref("Temporal/ZonedDateTime/equals", "equals()")}}<br>{{jsxref("Temporal/ZonedDateTime/compare", "ZonedDateTime.compare()")}}</td>
<td>{{jsxref("Temporal/PlainDateTime/equals", "equals()")}}<br>{{jsxref("Temporal/PlainDateTime/compare", "PlainDateTime.compare()")}}</td>
<td>{{jsxref("Temporal/PlainDate/equals", "equals()")}}<br>{{jsxref("Temporal/PlainDate/compare", "PlainDate.compare()")}}</td>
<td>{{jsxref("Temporal/PlainTime/equals", "equals()")}}<br>{{jsxref("Temporal/PlainTime/compare", "PlainTime.compare()")}}</td>
<td>{{jsxref("Temporal/PlainYearMonth/equals", "equals()")}}<br>{{jsxref("Temporal/PlainYearMonth/compare", "PlainYearMonth.compare()")}}</td>
<td>{{jsxref("Temporal/PlainMonthDay/equals", "equals()")}}</td>
</tr>
</tbody>
</table>

加算と減算では、2 つの時刻の差を表す {{jsxref("Temporal.Duration")}} オブジェクトを使います。このオブジェクトは比較的単純なインターフェイスを持ち、{{jsxref("Temporal/Duration/years", "years")}}、{{jsxref("Temporal/Duration/months", "months")}}、{{jsxref("Temporal/Duration/days", "days")}} などから {{jsxref("Temporal/Duration/nanoseconds", "nanoseconds")}} までの数値を保持します。値は正にも負にもなります。ほかの時刻や期間と組み合わせることができます。

- <code>duration1.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/Duration/add">add</a>(duration2)</code>、<code>duration1.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/Duration/subtract">subtract</a>(duration2)</code>: 新しい期間を計算します。
- <code>time.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/add">add</a>(duration)</code>、<code>time.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/subtract">subtract</a>(duration)</code>: 新しい時刻を計算します（ここでは `ZonedDateTime` の例を示しますが、`PlainDateTime` などの時刻クラスも同様に動作します）。
- <code>time1.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/since">since</a>(time2)</code>、<code>time1.<a href="/ja/docs/Web/JavaScript/Reference/Global_Objects/Temporal/ZonedDateTime/until">until</a>(time2)</code>: 新しい期間を計算します（ここでは `ZonedDateTime` の例を示しますが、`PlainDateTime` などの時刻クラスも同様に動作します）。

> [!NOTE]
> `PlainMonthDay` オブジェクトは、特定の日時ではなく繰り返す日付を表すため、算術演算はできません。

例えば、{{jsxref("Temporal/ZonedDateTime/since", "since()")}} と {{jsxref("Temporal/ZonedDateTime/until", "until()")}} を使うと、タイムゾーン付きの日時 2 つの差を計算できます。どちらも {{jsxref("Temporal.Duration")}} オブジェクトを返します。デフォルトでは、期間は時間以下の単位だけを使います。

```js
const mdnCreation = Temporal.ZonedDateTime.from(
  "2020-09-15T11:43:01-04:00[America/New_York]",
);
const bastilleFall = Temporal.ZonedDateTime.from(
  "1789-07-14T17:00:00Z[Europe/Paris]",
);

const timeDiff = mdnCreation.since(bastilleFall);
console.log(
  `mdn/content was created ${timeDiff.toLocaleString("en-US")} after the fall of the Bastille!`,
);
// mdn/content was created 2,026,414 hr, 43 min, 1 sec after the fall of the Bastille!

const timeDiff2 = bastilleFall.until(mdnCreation);
console.log(Temporal.Duration.compare(timeDiff, timeDiff2)); // 0 (equal)
```

異なる `Temporal` クラスは、処理できる期間にそれぞれ異なる制限があります。例えば、`Instant` には暦がないため、月などの暦上の期間単位を処理できません。また、タイムゾーンがないため、日単位も処理できません（オフセットの移行時には 1 日が 24 時間とは限らないためです）。`PlainYearMonth` は月単位までしか正確ではなく、1 か月未満の期間は丸められます。

静的な `compare()` メソッドを使って 2 つの時刻を比較できます。例えば {{jsxref("Temporal/ZonedDateTime/compare", "Temporal.ZonedDateTime.compare(a, b)")}} は、`a.epochNanoseconds - b.epochNanoseconds` と同じ符号の数値を返します。

```js
if (Temporal.ZonedDateTime.compare(mdnCreation, bastilleFall) > 0) {
  console.log("mdn/content was created after the fall of the Bastille!");
} else {
  console.log(
    "What...? mdn/content is at least as old as the fall of the Bastille!",
  );
}
```

> [!NOTE]
> `PlainMonthDay` オブジェクトも順序付けできません。

また、`equals()` メソッドを使って、2 つのオブジェクトが同じ基礎データを格納しているか調べることもできます（同じ日時を表すかだけを調べるより厳密です）。`ZonedDateTime` の場合は、タイムゾーンと暦が一致している必要があります。瞬間だけを比較するには、`Temporal.ZonedDateTime.compare(a, b) === 0` を使います。

```js
if (mdnCreation.equals(bastilleFall)) {
  // どちらの ZDT も異なる瞬間とタイムゾーン ID を表すため、ここは実行されない
  console.log(
    "mdn/content was created at the exact same instant as the fall of the Bastille!",
  );
}
```

最後に、時刻要素を持つオブジェクト (`Instant`、`ZonedDateTime`、`PlainDateTime`、`PlainTime`) では、`round()` メソッドで時刻の単位を丸めることができます。

```js
const mdnCreationHour = mdnCreation.round({ smallestUnit: "hours" });
console.log(
  `mdn/content was created at approximately ${mdnCreationHour.toLocaleString("en-US")}`,
);
// mdn/content was created at approximately 9/15/2020, 12:00:00 PM EDT
```

すべての `Temporal` オブジェクトは変更不可で、同じオブジェクトの基礎データは常に変わりません。単一の要素を置き換えたり、暦やタイムゾーンを変更したりするには、各クラスの `with` 系メソッドで新しいオブジェクトを作成します。

```js
const mdnCreationNoon = mdnCreation.with({ hour: 12, minute: 0, second: 0 });
const mdnCreationChi = mdnCreation.withCalendar("chinese");
const mdnCreationParis = mdnCreation.withTimeZone("Europe/Paris");
```

> [!NOTE]
> 可能であれば、要素を手動で設定するより、`add()` / `subtract()` などの算術演算メソッドを使ってください。オーバーフローやタイムゾーンの移行などを扱わずに済みます。

### Temporal.Now オブジェクト

すでに {{jsxref("Temporal.Now.timeZoneId()")}} を紹介しました。これは現在の環境のタイムゾーン ID を返します。さまざまな形式で現在時刻を取得することもできます。

| メソッド                                      | 型                                   |
| --------------------------------------------- | ------------------------------------ |
| {{jsxref("Temporal.Now.instant()")}}          | {{jsxref("Temporal.Instant")}}       |
| {{jsxref("Temporal.Now.zonedDateTimeISO()")}} | {{jsxref("Temporal.ZonedDateTime")}} |
| {{jsxref("Temporal.Now.plainDateTimeISO()")}} | {{jsxref("Temporal.PlainDateTime")}} |
| {{jsxref("Temporal.Now.plainDateISO()")}}     | {{jsxref("Temporal.PlainDate")}}     |
| {{jsxref("Temporal.Now.plainTimeISO()")}}     | {{jsxref("Temporal.PlainTime")}}     |

例えば、システムのタイムゾーンに関係なく、パリの現在時刻を取得できます。

```js
const parisNow = Temporal.Now.zonedDateTimeISO("Europe/Paris");
```

## レガシーの Date オブジェクト

> [!NOTE]
> `Date` オブジェクトはレガシーと見なされており、新しいコードでは使わないでください。この節はレガシーコードを扱う人向けです。

`Date` オブジェクトを作成するには、次のようにします。

```js
const dateObjectName = new Date();
```

さまざまな型の引数を渡せます。

- 引数なし: 現在の日付と時刻を生成します。例えば `today = new Date();` です。
- 日付を表す文字列。さまざまな形式があり、正確にどの形式に対応するかはエンジンによって異なります。ただし、`YYYY-MM-DDTHH:mm:ss.sssZ` 形式には必ず対応します。例えば `xmas95 = new Date("1995-12-25")` です。時、分、秒を省略すると、その値は 0 になります。
- 年、月、日に対応する整数の組。例えば `xmas95 = new Date(1995, 11, 25)` です。
- 年、月、日、時、分、秒に対応する整数の組。例えば `xmas95 = new Date(1995, 11, 25, 9, 30, 0);` です。

`Date` オブジェクトは `Temporal.ZonedDateTime` オブジェクトに似ており、ISO 8601 暦を前提として、元期からのミリ秒単位のオフセットを格納します。UTC と現地タイムゾーンで同じ瞬間を表します。日付や時刻を扱うメソッドは、次のような種類に分けられます。

- `Date` オブジェクトの日付や時刻を設定する「set」メソッド
- `Date` オブジェクトから日付や時刻を取得する「get」メソッド
- `Date` オブジェクトから文字列を返す「to」メソッド
- `Date` 文字列を構文解析する `parse` および UTC メソッド

例えば、次の日付を定義したとします。

```js
const xmas95 = new Date("1995-12-25");
```

すると `xmas95.getMonth()` は 11 を、`xmas95.getFullYear()` は 1995 を返します。

`getTime` と `setTime` メソッドは日付の比較に便利です。`getTime` メソッドは、`Date` オブジェクトについて元期からのミリ秒数を返します。

例えば、次のコードは今年の残り日数を表示します。

```js
const today = new Date();
const endYear = new Date(today.getFullYear(), 11, 31, 23, 59, 59, 999);
const msPerDay = 24 * 60 * 60 * 1000; // 1 日あたりのミリ秒数
let daysLeft = (endYear.getTime() - today.getTime()) / msPerDay;
daysLeft = Math.round(daysLeft); // 今年の残り日数を返す
```

この例では、今日の日付を持つ `today` という `Date` オブジェクトを作成します。続いて、今年の年末を表す `endYear` という `Date` オブジェクトを作成します。1 日あたりのミリ秒数を使い、`getTime` で `today` と `endYear` の間の日数を計算して、日数を整数に丸めます。

`parse` メソッドは、日付文字列の値を既存の `Date` オブジェクトに代入する場合に便利です。例えば、次のコードでは `parse` と `setTime` を使って、日付の値を `ipoDate` オブジェクトに代入します。

```js
const ipoDate = new Date();
ipoDate.setTime(Date.parse("Aug 9, 1995"));
```

`Date` には望ましくない点が多く、使われなくなりました。例えば、`Date` オブジェクトは変更可能です。コンストラクターと `Date.parse()` が受け付ける文字列形式は標準化できず、ほかの固定タイムゾーンにも対応していません。`Temporal` オブジェクトは一から設計され、日付を扱うための業界標準の慣行を反映しています。`Temporal` を使い、実行環境が対応していない場合はポリフィルをインストールしてください。

## クックブック

よくある用途の日付と時刻の扱い方は、[Temporal クックブック](/ja/docs/Web/JavaScript/Guide/Representing_dates_times/Cookbook)にあるコード例を参照してください。

{{PreviousNext("Web/JavaScript/Guide/Numbers_and_strings", "Web/JavaScript/Guide/Regular_expressions")}}
