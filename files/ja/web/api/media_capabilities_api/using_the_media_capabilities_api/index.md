---
title: メディア能力 API の使用
slug: Web/API/Media_Capabilities_API/Using_the_Media_Capabilities_API
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

{{DefaultAPISidebar("Media Capabilities API")}}

[メディア能力 API](/ja/docs/Web/API/Media_Capabilities_API) を使用すると、指定された一連のエンコード引数に基づき、ブラウザーにメディアをエンコードまたはデコードする能力があるかを問い合わせることができます。これらの引数には、コーデック、解像度、ビットレート、フレームレート、その他の詳細が含まれる場合があります。

メディア能力 API を使用すると、ブラウザーが指定された形式に対応しているかだけでなく、それを効率的かつスムーズに実行できるかも判断できます。つまり、この API は {{domxref("MediaSource")}} の {{domxref("MediaSource/isTypeSupported_static", "isTypeSupported()")}} メソッドや {{domxref("HTMLMediaElement")}} の {{domxref("HTMLMediaElement.canPlayType","canPlayType()")}} メソッドを置き換え、機能を改善したものです。

## MediaCapabilities インターフェイス

{{domxref("MediaCapabilities")}} は、{{domxref("Navigator.mediaCapabilities", "mediaCapabilities")}} プロパティから利用できます。このプロパティは、`navigator` オブジェクトと {{domxref("WorkerNavigator")}} オブジェクトの両方で提供されています。言い換えれば、メディア能力 API はメインスレッドとウェブワーカーの両方から利用できます。

このオブジェクトが存在する場合、メディア能力 API を利用できます。そのため、次のように API の存在をテストできます。

```js
if ("mediaCapabilities" in navigator) {
  // mediaCapabilities を利用できる
} else {
  // mediaCapabilities を利用できない
}
```

動画を例として、動画のデコード能力に関する情報を取得するには、動画のデコード構成を作成し、それを {{domxref("MediaCapabilities.decodingInfo()")}} メソッドの引数として渡します。このメソッドは、動画をデコードできるか、デコードがスムーズかつ電力効率が高いかなどのメディア能力に関する情報で履行されるプロミスを返します。音声のデコード、および動画と音声のエンコードもテストできます。

### 動画のデコード構成の作成

{{domxref("MediaCapabilities.decodingInfo()")}} メソッドは引数としてメディアのデコード構成を受け取ります。

この例では、動画構成のデコード能力をテストします。構成には、テスト対象のメディアの種類（例えば通常の `file` または {{domxref("MediaSource")}}）と、`contentType`、`width`、`height`、`bitrate`、`framerate` の値を含む動画構成オブジェクトが必要です。

- `contentType` は、有効な[動画の MIME タイプ](/ja/docs/Web/Media/Guides/Formats/Video_codecs)を指定する文字列でなければなりません。
- `width` と `height` は動画の水平・垂直方向の寸法です。これらは {{glossary("aspect ratio", "アスペクト比")}} の決定にも使用されます。
- `bitrate` は、動画の 1 秒をエンコードするために使用されるビット数です。
- `framerate` は、動画を再生するときに 1 秒間に再生されるフレーム数です。

```js
const videoConfiguration = {
  type: "file",
  video: {
    contentType: "video/webm;codecs=vp8",
    width: 800,
    height: 600,
    bitrate: 10000,
    framerate: 15,
  },
};
```

音声ファイルのデコード可能性を問い合わせる場合は、チャンネル数とサンプルレートを含む音声構成を作成し、動画にのみ適用されるプロパティ、つまり寸法とフレームレートは省略します。

```js
const audioConfiguration = {
  type: "file",
  audio: {
    contentType: "audio/ogg",
    channels: 2,
    bitrate: 132700,
    samplerate: 5200,
  },
};
```

エンコード能力をテストする場合は、少し異なる構成を作成します。
この場合、テスト対象のメディアの種類は、`record`（{{domxref("MediaRecorder")}} オブジェクトによるメディアの記録）または `transmission`（[`RTCPeerConnection`](/ja/docs/Web/API/RTCPeerConnection) などの電子的な手段で送信されるメディア）のいずれかです。また、上記の音声または動画構成も追加します。

### ブラウザーにデコード能力を問い合わせる

動画のデコード構成を作成できたので、これを {{domxref("MediaCapabilities.decodingInfo", "decodingInfo()")}} メソッドの引数として渡し、この構成に一致する動画をデコードできるか、再生がスムーズで電力効率が高いかを判断できます。

```js
let promise = navigator.mediaCapabilities.decodingInfo(videoConfiguration);
```

`decodingInfo()` と {{domxref("MediaCapabilities.encodingInfo", "encodingInfo()")}} メソッドはどちらもプロミスを返します。
プロミスが履行されると、返されたオブジェクトから `supported`、`smooth`、`powerEfficient` プロパティにアクセスできます。

### 応答の処理

プロミスを変数に代入する代わりに、プロミスから返される値をコンソールに出力できます。

```js
navigator.mediaCapabilities.decodingInfo(videoConfiguration).then((result) => {
  console.log(
    `この構成は${result.supported ? "対応しています" : "対応していません"}。`,
  );
  console.log(`${result.smooth ? "スムーズです" : "スムーズではありません"}。`);
  console.log(
    `電力効率が${result.powerEfficient ? "高いです" : "高くありません"}。`,
  );
});
```

## エラーの処理

動画のデコードの例で、{{domxref("MediaCapabilities.decodingInfo", "decodingInfo()")}} メソッドに渡されたメディア構成が無効な場合、{{jsxref("TypeError")}} が発生します。エラーが発生する理由はいくつかあります。

- 指定された `type` が許可された 2 つの値 `file` または `media-source` のいずれでもない。
- 指定された `contentType` が有効なコーデックの MIME タイプではない。

エラーは、`type` が 2 つの有効値のどちらでもないこと、`contentType` が有効なコーデックの MIME タイプではないこと、または動画構成オブジェクト内の定義が無効もしくは省略されていることが原因で発生する場合があります。

```js
navigator.mediaCapabilities
  .decodingInfo(videoConfiguration)
  .then(() => console.log("成功しました"))
  .catch((error) => console.error(`失敗しました: ${error}`));
```

## メディア能力 API のライブ例

### HTML

```html
<form>
  <p>
    動画の構成を選択し、このブラウザーがコーデックに対応しているか、
    デコードがスムーズで電力効率が高いかを確認してください。
  </p>
  <ul>
    <li>
      <label for="codec">コーデックを選択</label>
      <select id="codec">
        <option>video/webm; codecs=vp8</option>
        <option>video/webm; codecs=vp9</option>
        <option>video/mp4; codecs=avc1</option>
        <option>video/mp4; codecs=avc1.420034</option>
        <option>無効</option>
      </select>
    </li>
    <li>
      <label for="size">サイズを選択</label>
      <select id="size">
        <option>7680x4320</option>
        <option>3840x2160</option>
        <option>2560x1440</option>
        <option>1920x1080</option>
        <option>1280x720</option>
        <option selected>800x600</option>
        <option>640x480</option>
        <option>320x240</option>
        <option value=" x ">なし</option>
      </select>
    </li>
    <li>
      <label for="framerate">フレームレートを選択</label>
      <select id="framerate">
        <option>60</option>
        <option>50</option>
        <option>30</option>
        <option>24</option>
        <option selected>15</option>
      </select>
    </li>
    <li>
      <label for="bitrate">ビットレートを選択</label>
      <select id="bitrate">
        <option>4000</option>
        <option>2500</option>
        <option>800</option>
      </select>
    </li>
  </ul>
  <p>
    <input type="button" value="この動画構成をテスト" id="try-it" />
  </p>
</form>

<ul id="results"></ul>
```

### CSS

```css
li {
  margin: 1em;
}
```

### JavaScript

```js
let mc = {
  videoConfiguration: {},

  tryIt() {
    mc.createConfiguration();
    mc.testIt();
  },

  createConfiguration() {
    const size = document.getElementById("size").value.split("x");
    mc.videoConfiguration = {
      type: "file",
      video: {
        contentType: document.getElementById("codec").value,
        width: size[0],
        height: size[1],
        bitrate: document.getElementById("bitrate").value,
        framerate: document.getElementById("framerate").value,
      },
    };
  },

  testIt() {
    let content = "";
    navigator.mediaCapabilities
      .decodingInfo(mc.videoConfiguration)
      .then((result) => {
        const li = document.createElement("li"),
          mcv = mc.videoConfiguration.video;
        content = `${mcv.width}x${mcv.height}、${mcv.contentType}、${
          mcv.framerate
        }fps、${mcv.bitrate}bps の動画は${
          result.supported ? "対応しており" : "対応しておらず"
        }、`;
        content += `${result.smooth ? "スムーズで" : "スムーズではなく"}、`;
        content += `${
          result.powerEfficient ? "電力効率が高い。" : "電力効率が高くない。"
        }`;
        const ul = document.getElementById("results");
        li.textContent = content;
        ul.appendChild(li);
      })
      .catch((error) => {
        const li = document.createElement("li"),
          ul = document.getElementById("results");
        li.textContent = `コーデック ${mc.videoConfiguration.video.contentType} がエラーを発生させました: ${error}`;
        ul.appendChild(li);
      });
  },
};

document.getElementById("try-it").addEventListener("click", mc.tryIt);
```

### ライブ結果

{{EmbedLiveSample('メディア能力 API のライブ例', '100%', '400')}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("navigator.mediaCapabilities")}}
