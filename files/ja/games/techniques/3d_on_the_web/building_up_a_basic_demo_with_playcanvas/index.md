---
title: PlayCanvas を使った基本的なデモの作成
slug: Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas
l10n:
  sourceCommit: 400b4d3d81d0ab35f3cc035234b754ead18faad9
---

**PlayCanvas** は、[WebGL 2](/ja/docs/Web/API/WebGL_API) と [WebGPU](/ja/docs/Web/API/WebGPU_API) を使用してプロジェクトをレンダリングできる、ウェブ向けの人気のある三次元ゲームエンジンです。MIT ライセンスの下、[GitHub でオープンソースとして公開](https://github.com/playcanvas/engine)されており、ブラウザーベースの[エディター](https://developer.playcanvas.com/user-manual/editor/)と充実した[ドキュメント](https://developer.playcanvas.com/)があります。エディターはパブリックプロジェクトであれば無料で使用でき、有償プランではプライベートプロジェクト、より多くのストレージ、チーム管理機能を利用できます。

![PlayCanvas のウェブサイト。](playcanvas-cover.png)

## ゲームやデモ

PlayCanvas の可能性を紹介する、有名なデモがいくつか公開されています。

- [Tanx](https://tanx.io/) は、タンクを操作してほかのプレイヤーを攻撃するマルチプレイヤーのタンクゲームです。
- [Swooop](https://playcanv.as/p/JtL2iqIH) は、飛行機を操縦して魔法の島を飛び回り、宝石や燃料を集めるゲームです。
- [Star-Lord](https://playcanv.as/p/SA7hVBLt/) や [BMW i8](https://playcanv.as/p/RqJJ9oU9) のようなビジュアリゼーションも、エンジンを活用して実現可能なことを紹介しています。

![PlayCanvas のデモのリスト。Tanx、Swooop、Star Lord、BMW i8。](playcanvas-demos.png)

> [!NOTE]
> その他の例を探すには、[注目のプロジェクト](https://playcanvas.com/explore)を確認するか、[エンジンの例](https://playcanvas.com/examples/)を参照して個々の機能が動作するところを確認してください。

## PlayCanvas エンジン

モダンブラウザー向けに構築された [PlayCanvas エンジン](https://github.com/playcanvas/engine)は、リソースの読み込み、エンティティおよびコンポーネントシステム、高度なグラフィック機能、物理エンジン（[ammo.js](https://github.com/kripken/ammo.js/) を使用）、オーディオ、ゲームパッドなどさまざまなデバイスからの入力処理などを備えた、全機能を備える三次元ゲームエンジンです。

エンジン自体は CDN からインポートするか npm にインストールすることで標準ライブラリーとして使用でき、すぐにコーディングを始められます。また、宣言的にシーンを構築したい場合に備えて、エンジンの周囲には [React](https://developer.playcanvas.com/user-manual/react/) ラッパーと[ウェブコンポーネント](https://developer.playcanvas.com/user-manual/web-components/)ラッパーがあります。

いくつかの機能が動作するところを確認するには、[PlayCanvas エンジンで基本的なデモを作成する](/ja/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/engine)を参照してください。

## PlayCanvas エディター

すべてをゼロからコーディングする代わりに、[オンライン PlayCanvas エディター](https://developer.playcanvas.com/user-manual/editor/)を使用できます。シーンにコンポーネントをドラッグ & ドロップし、ほかの人とリアルタイムで共同編集できます。コーダーよりもデザイナー寄りの場合、快適な作業環境となります。

詳細については、[PlayCanvas エディターで基本的なデモを作成する](/ja/docs/Games/Techniques/3D_on_the_web/Building_up_a_basic_demo_with_PlayCanvas/editor)を参照してください。
