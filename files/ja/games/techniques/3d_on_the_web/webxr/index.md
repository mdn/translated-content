---
title: WebXR — ウェブのためのバーチャルリアリティと拡張現実
slug: Games/Techniques/3D_on_the_web/WebXR
l10n:
  sourceCommit: 21addd31954b2629ab3e186dacdf7edca813dc7d
---

バーチャルリアリティ (VR) と拡張現実 (AR) の概念自体は新しいものではありませんが、技術はかつてないほど身近になっています。ウェブアプリケーションでこの技術を活用するための JavaScript API も利用できます。この記事では、ゲームでの使用に着目して WebXR を紹介します。

> [!NOTE]
> 標準外の WebVR API のリファレンスを見かける場合があるかもしれません。WebVR は標準として承認されず、ごく少数のブラウザーでしかデフォルトで実装および有効化されず、対応機器も限られていました。**WebVR** API は [**WebXR** 機器 API](/ja/docs/Web/API/WebXR_Device_API) に置き換えられました。

## VR 機器

Meta Quest、Valve Index、PlayStation VR など、既存の VR ヘッドセットの人気から、将来は明るいと言えます。すでに有意義な VR ゲーム体験を作成できる十分な技術があります。

![3 種類の VR 機器: Meta Quest 3、Valve Index、Sony PSVR2。](hmds.jpg)

## WebXR API

WebXR エクスペリエンスの中核は、次の 2 つの基本概念を基盤としています。

1. アプリケーションは、ヘッドセットやコントローラーの三次元空間における位置に関するリアルタイムのデータを受け取る必要があります。
2. アプリケーションは、その位置データに従って、ヘッドセットのディスプレイにリアルタイムの立体視映像をレンダリングする必要があります。

[WebXR API](/ja/docs/Web/API/WebXR_Device_API) は、コンピューターに接続された XR 機器に関する情報を取得するための中核となる API です。この API は、ヘッドセットやコントローラーの位置、向き、速度、加速度などの情報を取得でき、ゲームで使用できます。

XR 以外のコントローラー入力には[ゲームパッド API](/ja/docs/Web/API/Gamepad_API)、ディスプレイの向きを処理するには[Device Orientation API](/ja/docs/Web/API/Device_orientation_events/Detecting_device_orientation)など、ゲーム作成に役立つほかの API もあります。

### WebXR API の使用

WebXR API を始めるのに最適な場所は、[WebXR の基礎](/ja/docs/Web/API/WebXR_Device_API/Fundamentals)ガイドです。その後に、[WebXR セッションの開始と終了](/ja/docs/Web/API/WebXR_Device_API/Startup_and_shutdown)を参照してください。

## ツールと技術

[A-Frame](https://aframe.io/) は、WebXR 用のシンプルな構成要素を提供するウェブフレームワークです。VR ウェブサイトやゲームを迅速に構築して実験できます。詳細については、MDN の[A-Frame を使った基本的なデモの作成](/ja/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_A-Frame)チュートリアルを参照してください。

また、Three.js はウェブで最も人気のある三次元エンジンの一つであり、WebXR ゲームに使用できます。Three.js で WebXR ゲームを作成する方法については、Three.js の [VR コンテンツの作成方法](https://threejs.org/docs/#manual/en/introduction/How-to-create-VR-content) のドキュメントを参照してください。

![風景を表した三次元モデル。ピンクがかった夕日、鏡のような海に囲まれた青い山岳地帯の奥、手前に暗い青色の島があります。](sechelt.jpg)

没入感は、ゲームプレイやグラフィックより優先されます。体験の「一部」であると感じる必要があります。実現は容易ではありませんが、現実的な画像は必要ありません。むしろ、高フレームレートで基本的な形状が飛び交うだけでも、没入感があれば十分に刺激的です。実験が鍵となります。プロジェクトにうまく適合するものを自由に選んでください。

## WebXR の将来

消費者向けデバイスは市場に出回っており、ウェブ上でそれらを対応する JavaScript API がすでにあります。ハードウェアの価格が下がり、エコシステムが成熟するにつれて、開発者は優れた UX と UI を通じてエクスペリエンスの構築に集中できます。WebXR に飛び込んで実験する絶好の時期です。

## 関連情報

- [WebVR 機器 API](/ja/docs/Web/API/WebXR_Device_API)
- [WebXR の基礎](/ja/docs/Web/API/WebXR_Device_API/Fundamentals)
- [A-Frame を使った基本的なデモの作成](/ja/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_A-Frame)
