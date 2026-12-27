---
title: Phaser を使用した二次元ブロック崩しゲーム
slug: Games/Tutorials/2D_breakout_game_Phaser
l10n:
  sourceCommit: 69937a446786abf5a58d4214b4192597d0b3cdc6
---

{{Next("Games/Tutorials/2D_breakout_game_Phaser/Initialize_the_framework")}}

このステップバイステップのチュートリアルでは、JavaScript と [Phaser](https://phaser.io/) フレームワークを使用して、シンプルなモバイル版 **MDN ブロック崩し**ゲームを作成します。

各ステップには、編集可能なライブサンプルがあるので、中間ステージがどのように見えるかを確認しながら遊ぶことができます。 Phaser フレームワークを使用して、画像のレンダリングと移動、衝突の検出、コントロールメカニズム、フレームワーク固有のヘルパー関数、アニメーションと調整、勝利と敗北状態などの基本的なゲームメカニズムを使用するための基本を学びます。

この連載記事を最大限に活用するには、基本から中級レベルの [JavaScript](/ja/docs/Learn_web_development/Getting_started/Your_first_website/Adding_interactivity) の知識が必要です。このチュートリアルを終えると、Phaser を使用して基本的なウェブゲームを作成できます。

![Phaser で作成したゲーム MDN ブロック崩しのゲーム画面。パドルを使用してボールを跳ね返し、ポイントとライフを維持しながら、レンガのフィールドを破壊することができます。](mdn-breakout-phaser.png)

> [!NOTE]
> このガイドには姉妹ガイドがあります。[Phaser を使用しない二次元ブロック崩しゲーム](/ja/docs/Games/Tutorials/2D_breakout_game_pure_JavaScript)です。基本的に同じ手順に従い、視覚的には同じ結果になります。

このプロジェクトには Phaser を選びました。ブラウザーへの対応、活発なコミュニティ、充実したプラグイン群を備えているためです。フレームワークを使用すると開発時間を短縮し、面倒な処理を引き受けてくれるため、楽しい部分に集中できます。しかし、フレームワークが常に完璧とは限りません。予期しないことが起きたり、フレームワークが提供しない機能を作成したい場合は、ピュア JavaScript の知識が必要になります。

## レッスンの詳細

1. [フレームワークの初期化](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Initialize_the_framework)
2. [ボールを移動させる](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Move_the_ball)
3. [物理演算](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Physics)
4. [壁で跳ね返す](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Bounce_off_the_walls)
5. [プレイヤーのパドルと操作](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Player_paddle_and_controls)
6. [ゲームオーバー](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Game_over)
7. [レンガ場を作成する](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Build_the_brick_field)
8. [得点の記録とゲームの勝利](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Track_the_score_and_win)
9. [ライフの追加](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Extra_lives)
10. [アニメーションとトゥイーン](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Animations_and_tweens)
11. [ボタン](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Buttons)
12. [ゲームプレイのランダム化](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Randomizing_gameplay)

## 次のステップ

さあ、始めましょう。シリーズの最初のパート、[フレームワークの初期化](/ja/docs/Games/Tutorials/2D_breakout_game_Phaser/Initialize_the_framework)に進んでください。

{{Next("Games/Tutorials/2D_breakout_game_Phaser/Initialize_the_framework")}}
