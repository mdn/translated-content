---
title: "PerformanceScriptTiming: invoker プロパティ"
short-title: invoker
slug: Web/API/PerformanceScriptTiming/invoker
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`invoker`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、呼び出されたときにスクリプトを実行した機能の識別情報を示す文字列を返します。

## 値

文字列です。構造はスクリプトの {{domxref("PerformanceScriptTiming.invokerType")}} の値によって異なります。

| `invokerType`                                 | `invoker` 文字列の構造                                                                                                                                                                                                         | 例                                                                                                  |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `"user-callback"`                             | 所属する関数が定義されたオブジェクトクラスの後にピリオドと関数名を続けます。                                                                                                                                                   | `"Window.requestAnimationFrame"`、`"Window.setTimeout"`                                             |
| `"event-listener"`                            | 要素の {{domxref("Element.tagName", "tagName")}} の後にハッシュと `id` (`#id`) を続けます。`id` がない場合は角括弧内の `src=` と `src` の値 (`[src=url]`) を続け、その後にピリオドとイベントハンドラーのプロパティを続けます。 | `"IMG#hero.onload"`、`"IMG[src=https://example.com/img.jpg].onload"`、`"BUTTON#updateCart.onclick"` |
| `"resolve-promise"` または `"reject-promise"` | プロミスを呼び出したオブジェクトとメソッドの後にピリオドを続け、`"resolve-promise"` の場合は `"then"`、`"reject-promise"` の場合は `"catch"` を続けます。                                                                      | `"Response.json.then"`、`"Response.json.catch"`                                                     |
| `"classic-script"` または `"module-script"`   | 呼び出し元のスクリプトのソース URL です。                                                                                                                                                                                      | `"https://example.com/scripts/myscript.js"`                                                         |

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}
