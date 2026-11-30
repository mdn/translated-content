---
title: "Firefox 1.5 のキャッシュの使用"
slug: Mozilla/Firefox/Releases/1.5/Using_Firefox_1.5_caching
l10n:
  sourceCommit: c61fd478259d34aa4fd6ac4cbf9b7d64a78aff43
---

Firefox 1.5 は、ブラウザーセッション中、JavaScript の状態も含めてウェブページ全体をメモリー内にキャッシュします。訪問済みのページ間を戻ったり進んだりするときにページを読み込む必要はなく、JavaScript の状態も保持されます。この機能は **bfcache**（バック/フォワードキャッシュ）とも呼ばれ、ページ移動をとても速くします。このキャッシュはユーザーがブラウザーを閉じるまで保持されます。

Firefox がページをキャッシュしない場合があります。ページがキャッシュされない一般的なプログラム上の理由を以下に示します。

- ページに `unload` または `beforeunload` ハンドラーがある
- ページに "Cache-Control: no-store" が設定されている
- サイトが HTTPS で、ページに次のいずれかが設定されている
  - "Cache-Control: no-cache"
  - "Pragma: no-cache"
  - "Expires: 0"、または "Date" ヘッダーの値より過去の日付を指定する "Expires"（ただし、"Cache-Control: max-age=" も指定されている場合を除く）

- ユーザーがページを離れるときにページの読み込みが完了していない、または他の理由でネットワークリクエスト（例: `XMLHttpRequest`）が保留中である
- ページで IndexedDB トランザクションが実行中である
- トップレベルのページに、ここに挙げた理由でキャッシュできないフレーム（例: {{HTMLElement("iframe")}}）が含まれている
- ページがフレーム内にあり、ユーザーがそのフレーム内に新しいページを読み込む（この場合、ユーザーがそのページから離れると、フレームに最後に読み込まれたコンテンツがキャッシュされる）

この新しいキャッシュ機能によりページ読み込み時の挙動が変わるため、ウェブ開発者は次のようなことをしたい場合があります。

- ページに移動してきたことを知ること（ユーザーのキャッシュから読み込まれた場合）
- ユーザーがページを離れるときの挙動を定義すること（ページをキャッシュ可能な状態に保ちながら）

ブラウザーの 2 つの新しいイベントによって、これらの両方を実現できます。

## ブラウザーの新しいイベント

これらの新しいイベントを使用すると、ページは他のブラウザー（以前のバージョンの Firefox、Internet Explorer、Opera、Safari でテスト済み）でもこれまでどおり正しく表示され、Firefox 1.5 で読み込まれたときには新しいキャッシュ機能を利用できます。

注: 2009 年 10 月時点で、Safari の開発版もこれらの新しいイベントに対応しました（[WebKit のバグ](https://webkit.org/b/28758)を参照）。

ウェブページの標準的な挙動は次のとおりです。

1. ユーザーがページに移動する。
2. ページの読み込み中にインラインスクリプトが実行される。
3. ページが読み込まれると `onload` ハンドラーが実行される。

4 ステップ目があるページもあります。ページに `unload` または `beforeunload` ハンドラーがある場合、ユーザーがそのページから離れるときにそのハンドラーが実行されます。`unload` ハンドラーがあるページはキャッシュされません。

ユーザーがキャッシュされたページに移動すると、インラインスクリプトと `onload` ハンドラーは実行されません（ステップ 2 および 3）。ほとんどの場合、これらのスクリプトの効果が保存されているためです。

ユーザーがページに移動するたびに実行したいスクリプトや動作がページに含まれている場合、またはユーザーがキャッシュされたページに移動したことを知りたい場合は、新しい `pageshow` イベントを使用します。

ユーザーがそのページから離れるときに実行したい動作があるものの、この新しいキャッシュ機能を利用するために `unload` ハンドラーを使いたくない場合は、新しい `pagehide` イベントを使用します。

### pageshow イベント

このイベントは `load` イベントと同じように動作しますが、ページが読み込まれるたびに発生する点が異なります（Firefox 1.5 では、ページがキャッシュから読み込まれたときに `load` イベントは発生しません）。ページが初めて読み込まれるとき、`load` イベントの直後に `pageshow` イベントが発生します。`pageshow` イベントには `persisted` という論理値のプロパティがあり、初回読み込み時には `false`、それ以外の場合は `true` が設定されます（つまり、ページがキャッシュされているときは `true` です）。

ページが読み込まれるたびに実行したい JavaScript は、`pageshow` イベントが発生したときに実行されるように設定します。

この記事の後半に示すサンプルのように、`pageshow` イベント内で JavaScript 関数を呼び出す場合は、`load` イベント内でも `pageshow` イベントを呼び出すことで、Firefox 1.5 以外のブラウザーでページが読み込まれたときにもその関数を呼び出せます。

### pagehide イベント

ユーザーがそのページから離れるときに実行する動作を定義したいものの、ページがキャッシュされなくなる `unload` イベントを使いたくない場合は、新しい `pagehide` イベントを使用できます。`pageshow` と同様に、`pagehide` イベントには `persisted` という論理値のプロパティがあります。ブラウザーがページをキャッシュしない場合は `false`、キャッシュする場合は `true` が設定されます。このプロパティが `false` のとき、`unload` ハンドラーがあれば `pagehide` イベントの直後に実行されます。

Firefox 1.5 は、ページの初回読み込み時と同じ順序で読み込みイベントをシミュレートします。フレームはトップレベルの文書と同じように扱われます。ページにフレームがある場合、キャッシュされたページが読み込まれるときに次のことが起こります。

- メイン文書で `pageshow` イベントが発生する前に、各フレームで `pageshow` イベントが発生する。
- ユーザーがキャッシュされたページから離れるとき、メイン文書で `pagehide` イベントが発生する前に、各フレームで `pagehide` イベントが発生する。
- 単一のフレーム内でナビゲーションが発生した場合、影響を受けるフレームでのみイベントが発生する。

## サンプルコード

次のサンプルは `load` イベントと `pageshow` イベントの両方を使用するページです。このページは次のように動作します。

- Firefox 1.5 以外のブラウザーでは、ページが読み込まれるたびに `load` イベントが `onLoad` 関数を呼び出します。この関数は `onPageShow` 関数と、ほかの関数も呼び出します。
- Firefox 1.5 では、ページの初回読み込み時に他のブラウザーと同様に `load` イベントが発生します。さらに `pageshow` イベントも発生しますが、`persisted` は `false` なので、追加の動作はありません。
- Firefox 1.5 では、ページがキャッシュから読み込まれると `pageshow` イベントだけが発生します。`persisted` は `true` なので、`onPageShow` 関数内の JavaScript の処理だけが実行されます。

この例では次のことが起こります。

- ページが読み込まれるたびに現在の日付と時刻を計算して表示します。秒とミリ秒も含めるため、この機能を簡単にテストできます。
- ページを初めて読み込むと、フォームの `Name` フィールドにカーソルが移動します。Firefox 1.5 では、ユーザーがページに戻ると、ページを離れたときにカーソルがあったフィールドに残ります。他のブラウザーでは、カーソルは `Name` フィールドに戻ります。

```html
<!doctype html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
  <head>
    <title>Order query Firefox 1.5 Example</title>
    <style type="text/css">
      body,
      p {
        font-family: "Verdana", sans-serif;
        font-size: 12px;
      }
    </style>
    <script>
      function onLoad() {
        loadOnlyFirst();
        onPageShow();
      }

      function onPageShow() {
        // 現在時刻の算出
        var currentTime = new Date();
        var year = currentTime.getFullYear();
        var month = currentTime.getMonth() + 1;
        var day = currentTime.getDate();
        var hour = currentTime.getHours();
        var min = currentTime.getMinutes();
        var sec = currentTime.getSeconds();
        var mil = currentTime.getMilliseconds();
        var displayTime =
          month +
          "/" +
          day +
          "/" +
          year +
          " " +
          hour +
          ":" +
          min +
          ":" +
          sec +
          ":" +
          mil;
        document.getElementById("time-field").value = displayTime;
      }

      function loadOnlyFirst() {
        document.zipForm.name.focus();
      }
    </script>
  </head>
  <body onload="onLoad();" onpageshow="if (event.persisted) onPageShow();">
    <h2>Order query</h2>

    <form
      name="zipForm"
      action="http://www.example.com/formresult.html"
      method="get">
      <label for="time-field">Date and time:</label>
      <input type="text" id="time-field" /><br />
      <label for="name">Name:</label>
      <input type="text" id="name" /><br />
      <label for="address">Email address:</label>
      <input type="text" id="address" /><br />
      <label for="order">Order number:</label>
      <input type="text" id="order" /><br />
      <input type="submit" name="submit" value="Submit Query" />
    </form>
  </body>
</html>
```

対照的に、上記のページで `pageshow` イベントを待ち受けせず、すべての計算を `load` イベント内で行う（下のコード片のように実装する）場合、ユーザーがページを離れると、Firefox 1.5 はカーソル位置と日時の両方をキャッシュします。ユーザーがページに戻ると、キャッシュされた日時が表示されます。

```html
<head>
  <script>
    function onLoad() {
      loadOnlyFirst();

      // 現在時刻を計算
      var currentTime = new Date();
      var year = currentTime.getFullYear();
      var month = currentTime.getMonth() + 1;
      var day = currentTime.getDate();
      var hour = currentTime.getHours();
      var min = currentTime.getMinutes();
      var sec = currentTime.getSeconds();
      var mil = currentTime.getMilliseconds();
      var displayTime =
        month +
        "/" +
        day +
        "/" +
        year +
        " " +
        hour +
        ":" +
        min +
        ":" +
        sec +
        ":" +
        mil;
      document.getElementById("time-field").value = displayTime;
    }

    function loadOnlyFirst() {
      document.zipForm.name.focus();
    }
  </script>
</head>

<body onload="onLoad();"></body>
```

## Firefox 用拡張機能の開発

Firefox 1.5 の[拡張機能](/ja/docs/Mozilla/Add-ons)は、このキャッシュ機能に対応する必要があります。Firefox 1.5 以前のバージョンと互換性のある拡張機能を開発する場合、キャッシュ可能な動作については `load` イベントを、キャッシュすべきでない動作については `pageshow` イベントを待ち受けしてください。

たとえば、Firefox 用 Google ツールバーを Firefox 1.5 以前のバージョンとも互換にするには、autolink 関数では `load` イベントを、PageRank 関数では `pageshow` イベントを待ち受けする必要があります。
