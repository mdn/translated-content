---
title: WebGL の定数
slug: Web/API/WebGL_API/Constants
l10n:
  sourceCommit: de12ce0f1fd85781d0d1045aeae85750ae6dc78a
---

{{DefaultAPISidebar("WebGL")}}

[WebGL API](/ja/docs/Web/API/WebGL_API) は、関数に渡したり関数から返されたりする複数の定数を提供します。すべての定数は {{domxref("WebGL_API/Types", "GLenum")}} 型です。

標準の WebGL 定数は {{domxref("WebGLRenderingContext")}} オブジェクトと {{domxref("WebGL2RenderingContext")}} オブジェクトに定義されており、`gl.CONSTANT_NAME` のように使用します:

```js
const canvas = document.getElementById("myCanvas");
const gl = canvas.getContext("webgl");

gl.getParameter(gl.LINE_WIDTH);
```

一部の定数は [WebGL 拡張機能](/ja/docs/Web/API/WebGL_API/Using_Extensions)からも提供されます。以下に[一覧](#webgl_拡張機能で定義されている定数)を示します。

```js
const debugInfo = gl.getExtension("WEBGL_debug_renderer_info");
const vendor = gl.getParameter(debugInfo.UNMASKED_VENDOR_WEBGL);
```

[WebGL チュートリアル](/ja/docs/Web/API/WebGL_API/Tutorial)には、WebGL を始めるための情報、例、リソースがさらに掲載されています。

## 目次

- [WebGL 1 の標準定数](#webgl_1_の標準定数)
- [WebGL 2 で定義される追加の定数](#webgl_2_で定義される追加の定数)
- [WebGL 拡張機能の定数](#webgl_拡張機能で定義されている定数)

## WebGL 1 の標準定数

これらの定数は {{domxref("WebGLRenderingContext")}} インターフェイスで定義されています。

### バッファーのクリア

バッファーマスクをクリアするために {{domxref("WebGLRenderingContext.clear()")}} に渡す定数です。

| 定数名               | 値         | 説明                                                         |
| -------------------- | ---------- | ------------------------------------------------------------ |
| `DEPTH_BUFFER_BIT`   | 0x00000100 | `clear` に渡して、現在の深度バッファーをクリアします。       |
| `STENCIL_BUFFER_BIT` | 0x00000400 | `clear` に渡して、現在のステンシルバッファーをクリアします。 |
| `COLOR_BUFFER_BIT`   | 0x00004000 | `clear` に渡して、現在のカラーバッファーをクリアします。     |

### プリミティブの描画

描画するプリミティブの種類を指定するために {{domxref("WebGLRenderingContext.drawElements()")}} または {{domxref("WebGLRenderingContext.drawArrays()")}} に渡す定数です。

| 定数名           | 値     | 説明                                                                                                                                         |
| ---------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `POINTS`         | 0x0000 | 単一の点を描画するために `drawElements` または `drawArrays` に渡します。                                                                     |
| `LINES`          | 0x0001 | 線を描画するために `drawElements` または `drawArrays` に渡します。各頂点は次の頂点とつながります。                                           |
| `LINE_LOOP`      | 0x0002 | 線を描画するために `drawElements` または `drawArrays` に渡します。2 つの頂点の組をそれぞれ独立した線分として扱います。                       |
| `LINE_STRIP`     | 0x0003 | 最初の頂点から最後の頂点までつながった線分の集合を描画するために `drawElements` または `drawArrays` に渡します。                             |
| `TRIANGLES`      | 0x0004 | 三角形を描画するために `drawElements` または `drawArrays` に渡します。3 つの頂点の組ごとに、独立した三角形を作成します。                     |
| `TRIANGLE_STRIP` | 0x0005 | つながった三角形の集合を描画するために `drawElements` または `drawArrays` に渡します。                                                       |
| `TRIANGLE_FAN`   | 0x0006 | つながった三角形の集合を描画するために `drawElements` または `drawArrays` に渡します。各頂点は直前の頂点とファンの最初の頂点につながります。 |

### ブレンドモード

RGB とアルファの両方または個別のブレンドモードを指定するために {{domxref("WebGLRenderingContext.blendFunc()")}} または {{domxref("WebGLRenderingContext.blendFuncSeparate()")}} に渡す定数です。

| 定数名                     | 値     | 説明                                                                                                                                            |
| -------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `ZERO`                     | 0      | 成分を無効にするために `blendFunc` または `blendFuncSeparate` に渡します。                                                                      |
| `ONE`                      | 1      | 成分を有効にするために `blendFunc` または `blendFuncSeparate` に渡します。                                                                      |
| `SRC_COLOR`                | 0x0300 | 成分に送信元要素の色を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                                        |
| `ONE_MINUS_SRC_COLOR`      | 0x0301 | 成分に送信元要素の色を 1 から引いた値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                       |
| `SRC_ALPHA`                | 0x0302 | 成分に送信元のアルファ値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                                    |
| `ONE_MINUS_SRC_ALPHA`      | 0x0303 | 成分に送信元のアルファ値を 1 から引いた値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                   |
| `DST_ALPHA`                | 0x0304 | 成分に宛先のアルファ値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                                      |
| `ONE_MINUS_DST_ALPHA`      | 0x0305 | 成分に宛先のアルファ値を 1 から引いた値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                     |
| `DST_COLOR`                | 0x0306 | 成分に宛先の色を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                                              |
| `ONE_MINUS_DST_COLOR`      | 0x0307 | 成分に宛先の色を 1 から引いた値を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。                                             |
| `SRC_ALPHA_SATURATE`       | 0x0308 | 成分に、送信元のアルファ値と宛先のアルファ値を 1 から引いた値のうち小さい方を乗算するために `blendFunc` または `blendFuncSeparate` に渡します。 |
| `CONSTANT_COLOR`           | 0x8001 | 定数色のブレンド関数を指定するために `blendFunc` または `blendFuncSeparate` に渡します。                                                        |
| `ONE_MINUS_CONSTANT_COLOR` | 0x8002 | 定数色を 1 から引いた値を指定するために `blendFunc` または `blendFuncSeparate` に渡します。                                                     |
| `CONSTANT_ALPHA`           | 0x8003 | 定数アルファのブレンド関数を指定するために `blendFunc` または `blendFuncSeparate` に渡します。                                                  |
| `ONE_MINUS_CONSTANT_ALPHA` | 0x8004 | 定数アルファ値を 1 から引いた値を指定するために `blendFunc` または `blendFuncSeparate` に渡します。                                             |

### ブレンド方程式

ブレンドの計算方法を制御するために（RGB とアルファの両方または個別に）、{{domxref("WebGLRenderingContext.blendEquation()")}} または {{domxref("WebGLRenderingContext.blendEquationSeparate()")}} に渡す定数です。

| 定数名                  | 値     | 説明                                                                                                            |
| ----------------------- | ------ | --------------------------------------------------------------------------------------------------------------- |
| `FUNC_ADD`              | 0x8006 | 加算ブレンド関数を設定するために `blendEquation` または `blendEquationSeparate` に渡します。                    |
| `FUNC_SUBTRACT`         | 0x800A | 減算ブレンド関数（送信元 - 宛先）を指定するために `blendEquation` または `blendEquationSeparate` に渡します。   |
| `FUNC_REVERSE_SUBTRACT` | 0x800B | 逆減算ブレンド関数（宛先 - 送信元）を指定するために `blendEquation` または `blendEquationSeparate` に渡します。 |

### GL パラメーター情報の取得

返す情報を指定するために {{domxref("WebGLRenderingContext.getParameter()")}} に渡す定数です。

| 定数名                             | 値     | 説明                                                                                                                                                                                                           |
| ---------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BLEND_EQUATION`                   | 0x8009 | 現在の RGB ブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                            |
| `BLEND_EQUATION_RGB`               | 0x8009 | 現在の RGB ブレンド関数を取得するために `getParameter` に渡します。`BLEND_EQUATION` と同じです。                                                                                                               |
| `BLEND_EQUATION_ALPHA`             | 0x883D | 現在のアルファブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                         |
| `BLEND_DST_RGB`                    | 0x80C8 | 現在の宛先 RGB ブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                        |
| `BLEND_SRC_RGB`                    | 0x80C9 | 現在の送信元 RGB ブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                      |
| `BLEND_DST_ALPHA`                  | 0x80CA | 現在の宛先アルファブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                     |
| `BLEND_SRC_ALPHA`                  | 0x80CB | 現在の送信元アルファブレンド関数を取得するために `getParameter` に渡します。                                                                                                                                   |
| `BLEND_COLOR`                      | 0x8005 | 現在のブレンド色を返すために `getParameter` に渡します。                                                                                                                                                       |
| `ARRAY_BUFFER_BINDING`             | 0x8894 | 配列バッファーのバインド状態を取得するために `getParameter` に渡します。                                                                                                                                       |
| `ELEMENT_ARRAY_BUFFER_BINDING`     | 0x8895 | 現在の要素配列バッファーを取得するために `getParameter` に渡します。                                                                                                                                           |
| `LINE_WIDTH`                       | 0x0B21 | 現在の `lineWidth`（`lineWidth` メソッドで設定した値）を取得するために `getParameter` に渡します。                                                                                                             |
| `ALIASED_POINT_SIZE_RANGE`         | 0x846D | `gl.POINTS` で描画した点の現在のサイズを取得するために `getParameter` に渡します。                                                                                                                             |
| `ALIASED_LINE_WIDTH_RANGE`         | 0x846E | 利用可能な線幅の範囲を取得するために `getParameter` に渡します。この `getParameter` メソッドは 2 つの要素を持つ配列を返します。第一要素は最小幅、第二要素は最大幅です。                                        |
| `CULL_FACE_MODE`                   | 0x0B45 | 現在の `cullFace` の値を取得するために `getParameter` に渡します。`FRONT`、`BACK`、`FRONT_AND_BACK` のいずれかを返します。                                                                                     |
| `FRONT_FACE`                       | 0x0B46 | 現在の `frontFace` の値を取得するために `getParameter` に渡します。`CW` または `CCW` を返します。                                                                                                              |
| `DEPTH_RANGE`                      | 0x0B70 | 現在の深度範囲を示す 2 要素の浮動小数点数配列を返すために `getParameter` に渡します。                                                                                                                          |
| `DEPTH_WRITEMASK`                  | 0x0B72 | 深度書き込みマスクが有効かどうかを調べるために `getParameter` に渡します。                                                                                                                                     |
| `DEPTH_CLEAR_VALUE`                | 0x0B73 | 現在の深度クリア値を調べるために `getParameter` に渡します。                                                                                                                                                   |
| `DEPTH_FUNC`                       | 0x0B74 | 現在の深度関数を取得するために `getParameter` に渡します。`NEVER`、`ALWAYS`、`LESS`、`EQUAL`、`LEQUAL`、`GREATER`、`GEQUAL`、`NOTEQUAL` のいずれかを返します。                                                 |
| `STENCIL_CLEAR_VALUE`              | 0x0B91 | ステンシルがクリアされるときの値を取得するために `getParameter` に渡します。                                                                                                                                   |
| `STENCIL_FUNC`                     | 0x0B92 | 現在のステンシル関数を取得するために `getParameter` に渡します。`NEVER`、`ALWAYS`、`LESS`、`EQUAL`、`LEQUAL`、`GREATER`、`GEQUAL`、`NOTEQUAL` のいずれかを返します。                                           |
| `STENCIL_FAIL`                     | 0x0B94 | 現在のステンシル失敗関数を取得するために `getParameter` に渡します。`KEEP`、`REPLACE`、`INCR`、`DECR`、`INVERT`、`INCR_WRAP`、`DECR_WRAP` のいずれかを返します。                                               |
| `STENCIL_PASS_DEPTH_FAIL`          | 0x0B95 | 深度バッファーテストが失敗した場合に適用される現在のステンシル失敗関数を取得するために `getParameter` に渡します。`KEEP`、`REPLACE`、`INCR`、`DECR`、`INVERT`、`INCR_WRAP`、`DECR_WRAP` のいずれかを返します。 |
| `STENCIL_PASS_DEPTH_PASS`          | 0x0B96 | 深度バッファーテストが成功した場合に適用される現在のステンシル失敗関数を取得するために `getParameter` に渡します。`KEEP`、`REPLACE`、`INCR`、`DECR`、`INVERT`、`INCR_WRAP`、`DECR_WRAP` のいずれかを返します。 |
| `STENCIL_REF`                      | 0x0B97 | ステンシルテストに使用する参照値を取得するために `getParameter` に渡します。                                                                                                                                   |
| `STENCIL_VALUE_MASK`               | 0x0B93 |                                                                                                                                                                                                                |
| `STENCIL_WRITEMASK`                | 0x0B98 |                                                                                                                                                                                                                |
| `STENCIL_BACK_FUNC`                | 0x8800 |                                                                                                                                                                                                                |
| `STENCIL_BACK_FAIL`                | 0x8801 |                                                                                                                                                                                                                |
| `STENCIL_BACK_PASS_DEPTH_FAIL`     | 0x8802 |                                                                                                                                                                                                                |
| `STENCIL_BACK_PASS_DEPTH_PASS`     | 0x8803 |                                                                                                                                                                                                                |
| `STENCIL_BACK_REF`                 | 0x8CA3 |                                                                                                                                                                                                                |
| `STENCIL_BACK_VALUE_MASK`          | 0x8CA4 |                                                                                                                                                                                                                |
| `STENCIL_BACK_WRITEMASK`           | 0x8CA5 |                                                                                                                                                                                                                |
| `VIEWPORT`                         | 0x0BA2 | 現在のビューポートの寸法を表す 4 要素の {{jsxref("Int32Array")}} を返します。                                                                                                                                  |
| `SCISSOR_BOX`                      | 0x0C10 | 現在のシザー領域の寸法を表す 4 要素の {{jsxref("Int32Array")}} を返します。                                                                                                                                    |
| `COLOR_CLEAR_VALUE`                | 0x0C22 |                                                                                                                                                                                                                |
| `COLOR_WRITEMASK`                  | 0x0C23 |                                                                                                                                                                                                                |
| `UNPACK_ALIGNMENT`                 | 0x0CF5 |                                                                                                                                                                                                                |
| `PACK_ALIGNMENT`                   | 0x0D05 |                                                                                                                                                                                                                |
| `MAX_TEXTURE_SIZE`                 | 0x0D33 |                                                                                                                                                                                                                |
| `MAX_VIEWPORT_DIMS`                | 0x0D3A |                                                                                                                                                                                                                |
| `SUBPIXEL_BITS`                    | 0x0D50 |                                                                                                                                                                                                                |
| `RED_BITS`                         | 0x0D52 |                                                                                                                                                                                                                |
| `GREEN_BITS`                       | 0x0D53 |                                                                                                                                                                                                                |
| `BLUE_BITS`                        | 0x0D54 |                                                                                                                                                                                                                |
| `ALPHA_BITS`                       | 0x0D55 |                                                                                                                                                                                                                |
| `DEPTH_BITS`                       | 0x0D56 |                                                                                                                                                                                                                |
| `STENCIL_BITS`                     | 0x0D57 |                                                                                                                                                                                                                |
| `POLYGON_OFFSET_UNITS`             | 0x2A00 |                                                                                                                                                                                                                |
| `POLYGON_OFFSET_FACTOR`            | 0x8038 |                                                                                                                                                                                                                |
| `TEXTURE_BINDING_2D`               | 0x8069 |                                                                                                                                                                                                                |
| `SAMPLE_BUFFERS`                   | 0x80A8 |                                                                                                                                                                                                                |
| `SAMPLES`                          | 0x80A9 |                                                                                                                                                                                                                |
| `SAMPLE_COVERAGE_VALUE`            | 0x80AA |                                                                                                                                                                                                                |
| `SAMPLE_COVERAGE_INVERT`           | 0x80AB |                                                                                                                                                                                                                |
| `COMPRESSED_TEXTURE_FORMATS`       | 0x86A3 |                                                                                                                                                                                                                |
| `VENDOR`                           | 0x1F00 |                                                                                                                                                                                                                |
| `RENDERER`                         | 0x1F01 |                                                                                                                                                                                                                |
| `VERSION`                          | 0x1F02 |                                                                                                                                                                                                                |
| `IMPLEMENTATION_COLOR_READ_TYPE`   | 0x8B9A |                                                                                                                                                                                                                |
| `IMPLEMENTATION_COLOR_READ_FORMAT` | 0x8B9B |                                                                                                                                                                                                                |
| `BROWSER_DEFAULT_WEBGL`            | 0x9244 |                                                                                                                                                                                                                |

### バッファー

{{domxref("WebGLRenderingContext.bufferData()")}}、{{domxref("WebGLRenderingContext.bufferSubData()")}}、{{domxref("WebGLRenderingContext.bindBuffer()")}}、{{domxref("WebGLRenderingContext.getBufferParameter()")}} に渡す定数です。

| 定数名                 | 値     | 説明                                                                                                               |
| ---------------------- | ------ | ------------------------------------------------------------------------------------------------------------------ |
| `STATIC_DRAW`          | 0x88E4 | バッファーの内容が頻繁に使用され、頻繁には変更されないと予想されるかどうかのヒントとして `bufferData` に渡します。 |
| `STREAM_DRAW`          | 0x88E0 | バッファーの内容があまり使用されないと予想されるかどうかのヒントとして `bufferData` に渡します。                   |
| `DYNAMIC_DRAW`         | 0x88E8 | バッファーの内容が頻繁に使用され、頻繁に変更されると予想されるかどうかのヒントとして `bufferData` に渡します。     |
| `ARRAY_BUFFER`         | 0x8892 | 使用するバッファーの種類を指定するために `bindBuffer` または `bufferData` に渡します。                             |
| `ELEMENT_ARRAY_BUFFER` | 0x8893 | 使用するバッファーの種類を指定するために `bindBuffer` または `bufferData` に渡します。                             |
| `BUFFER_SIZE`          | 0x8764 | バッファーのサイズを取得するために `getBufferParameter` に渡します。                                               |
| `BUFFER_USAGE`         | 0x8765 | バッファーの作成時に渡されたヒントを取得するために `getBufferParameter` に渡します。                               |

### 頂点属性

{{domxref("WebGLRenderingContext.getVertexAttrib()")}} に渡す定数です。

| 定数名                               | 値     | 説明                                                          |
| ------------------------------------ | ------ | ------------------------------------------------------------- |
| `CURRENT_VERTEX_ATTRIB`              | 0x8626 | 現在の頂点属性を読み取るために `getVertexAttrib` に渡します。 |
| `VERTEX_ATTRIB_ARRAY_ENABLED`        | 0x8622 |                                                               |
| `VERTEX_ATTRIB_ARRAY_SIZE`           | 0x8623 |                                                               |
| `VERTEX_ATTRIB_ARRAY_STRIDE`         | 0x8624 |                                                               |
| `VERTEX_ATTRIB_ARRAY_TYPE`           | 0x8625 |                                                               |
| `VERTEX_ATTRIB_ARRAY_NORMALIZED`     | 0x886A |                                                               |
| `VERTEX_ATTRIB_ARRAY_POINTER`        | 0x8645 |                                                               |
| `VERTEX_ATTRIB_ARRAY_BUFFER_BINDING` | 0x889F |                                                               |

### カリング

{{domxref("WebGLRenderingContext.cullFace()")}} に渡す定数です。

| 定数名           | 値     | 説明                                                                                                                                              |
| ---------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CULL_FACE`      | 0x0B44 | カリングを有効化/無効化するために `enable`/`disable` に渡します。現在のカリング方式を調べるために `getParameter` と一緒に使用することもできます。 |
| `FRONT`          | 0x0404 | 前面だけをカリングすることを指定するために `cullFace` に渡します。                                                                                |
| `BACK`           | 0x0405 | 背面だけをカリングすることを指定するために `cullFace` に渡します。                                                                                |
| `FRONT_AND_BACK` | 0x0408 | 前面と背面の両方をカリングすることを指定するために `cullFace` に渡します。                                                                        |

### 有効化と無効化

{{domxref("WebGLRenderingContext.enable()")}} または {{domxref("WebGLRenderingContext.disable()")}} に渡す定数です。

| 定数名                     | 値     | 説明                                                                                                                                                                                                                              |
| -------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BLEND`                    | 0x0BE2 | ブレンディングを有効化/無効化するために `enable`/`disable` に渡します。現在のブレンディング方式を調べるために `getParameter` と一緒に使用することもできます。                                                                     |
| `DEPTH_TEST`               | 0x0B71 | 深度テストを有効化/無効化するために `enable`/`disable` に渡します。深度テストの状態を調べるために `getParameter` と一緒に使用することもできます。                                                                                 |
| `DITHER`                   | 0x0BD0 | ディザリングを有効化/無効化するために `enable`/`disable` に渡します。現在のディザリング方式を調べるために `getParameter` と一緒に使用することもできます。                                                                         |
| `POLYGON_OFFSET_FILL`      | 0x8037 | ポリゴンオフセットを有効化/無効化するために `enable`/`disable` に渡します。隠線画像、デカール、強調表示された辺を持つソリッドの描画に役立ちます。シザーテストの状態を調べるために `getParameter` と一緒に使用することもできます。 |
| `SAMPLE_ALPHA_TO_COVERAGE` | 0x809E | アルファからカバレッジへの変換を有効化/無効化するために `enable`/`disable` に渡します。マルチサンプリングのアルファチャンネルで使用します。                                                                                       |
| `SAMPLE_COVERAGE`          | 0x80A0 | サンプルカバレッジを有効化/無効化するために `enable`/`disable` に渡します。マルチサンプリングで使用します。                                                                                                                       |
| `SCISSOR_TEST`             | 0x0C11 | シザーテストを有効化/無効化するために `enable`/`disable` に渡します。シザーテストの状態を調べるために `getParameter` と一緒に使用することもできます。                                                                             |
| `STENCIL_TEST`             | 0x0B90 | ステンシルテストを有効化/無効化するために `enable`/`disable` に渡します。ステンシルテストの状態を調べるために `getParameter` と一緒に使用することもできます。                                                                     |

### エラー

{{domxref("WebGLRenderingContext.getError()")}} から返される定数です。

| 定数名               | 値     | 説明                        |
| -------------------- | ------ | --------------------------- |
| `NO_ERROR`           | 0      | `getError` から返されます。 |
| `INVALID_ENUM`       | 0x0500 | `getError` から返されます。 |
| `INVALID_VALUE`      | 0x0501 | `getError` から返されます。 |
| `INVALID_OPERATION`  | 0x0502 | `getError` から返されます。 |
| `OUT_OF_MEMORY`      | 0x0505 | `getError` から返されます。 |
| `CONTEXT_LOST_WEBGL` | 0x9242 | `getError` から返されます。 |

### 前面の向き

{{domxref("WebGLRenderingContext.frontFace()")}} に渡す定数です。

| 定数名 | 値     | 説明                                                                              |
| ------ | ------ | --------------------------------------------------------------------------------- |
| `CW`   | 0x0900 | ポリゴンの前面を時計回りに描画することを指定するために `frontFace` に渡します。   |
| `CCW`  | 0x0901 | ポリゴンの前面を反時計回りに描画することを指定するために `frontFace` に渡します。 |

### ヒント

{{domxref("WebGLRenderingContext.hint()")}} に渡す定数です。

| 定数名                 | 値     | 説明                                                                                                                           |
| ---------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `DONT_CARE`            | 0x1100 | この動作については特に優先するものはありません。                                                                               |
| `FASTEST`              | 0x1101 | 最も効率のよい動作を使用します。                                                                                               |
| `NICEST`               | 0x1102 | 最も正確な動作または最高品質の選択肢を使用します。                                                                             |
| `GENERATE_MIPMAP_HINT` | 0x8192 | {{domxref("WebGLRenderingContext.generateMipmap()")}} でミップマップ画像を生成するときのフィルタリング品質に関するヒントです。 |

### データ型

| 定数名           | 値     | 説明 |
| ---------------- | ------ | ---- |
| `BYTE`           | 0x1400 |      |
| `UNSIGNED_BYTE`  | 0x1401 |      |
| `SHORT`          | 0x1402 |      |
| `UNSIGNED_SHORT` | 0x1403 |      |
| `INT`            | 0x1404 |      |
| `UNSIGNED_INT`   | 0x1405 |      |
| `FLOAT`          | 0x1406 |      |

### ピクセル形式

| 定数名            | 値     | 説明 |
| ----------------- | ------ | ---- |
| `DEPTH_COMPONENT` | 0x1902 |      |
| `ALPHA`           | 0x1906 |      |
| `RGB`             | 0x1907 |      |
| `RGBA`            | 0x1908 |      |
| `LUMINANCE`       | 0x1909 |      |
| `LUMINANCE_ALPHA` | 0x190A |      |

### ピクセル型

| 定数名                   | 値     | 説明 |
| ------------------------ | ------ | ---- |
| `UNSIGNED_BYTE`          | 0x1401 |      |
| `UNSIGNED_SHORT_4_4_4_4` | 0x8033 |      |
| `UNSIGNED_SHORT_5_5_5_1` | 0x8034 |      |
| `UNSIGNED_SHORT_5_6_5`   | 0x8363 |      |

### シェーダー

{{domxref("WebGLRenderingContext.createShader()")}} または {{domxref("WebGLRenderingContext.getShaderParameter()")}} に渡す定数です。

| 定数名                             | 値     | 説明                                                                                                                                                                                                                |
| ---------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FRAGMENT_SHADER`                  | 0x8B30 | フラグメントシェーダーを定義するために `createShader` に渡します。                                                                                                                                                  |
| `VERTEX_SHADER`                    | 0x8B31 | 頂点シェーダーを定義するために `createShader` に渡します。                                                                                                                                                          |
| `COMPILE_STATUS`                   | 0x8B81 | コンパイル状態を取得するために `getShaderParameter` に渡します。シェーダーがコンパイルされていない場合は false を返します。その後、`getShaderInfoLog` を調べると正確なエラーを確認できます。                        |
| `DELETE_STATUS`                    | 0x8B80 | シェーダーが `deleteShader` で削除されたかどうかを調べるために `getShaderParameter` に渡します。削除されていれば true、そうでなければ false を返します。                                                            |
| `LINK_STATUS`                      | 0x8B82 | プログラムが正しくリンクされたかどうかを調べるために、`linkProgram` の呼び出し後に `getProgramParameter` に渡します。エラーがあった場合は false を返します。正確なエラーは `getProgramInfoLog` で確認してください。 |
| `VALIDATE_STATUS`                  | 0x8B83 | 有効かどうかを調べるために、`validateProgram` の呼び出し後に `getProgramParameter` に渡します。エラーが見つかった場合は false を返します。                                                                          |
| `ATTACHED_SHADERS`                 | 0x8B85 | シェーダーが正しくアタッチされたかどうかを調べるために、`attachShader` の呼び出し後に `getProgramParameter` に渡します。エラーが発生した場合は false を返します。                                                   |
| `ACTIVE_ATTRIBUTES`                | 0x8B89 | プログラム内で有効な属性の数を取得するために `getProgramParameter` に渡します。                                                                                                                                     |
| `ACTIVE_UNIFORMS`                  | 0x8B86 | プログラム内で有効なユニフォームの数を取得するために `getProgramParameter` に渡します。                                                                                                                             |
| `MAX_VERTEX_ATTRIBS`               | 0x8869 | 頂点属性リストで使用できる項目の最大数です。                                                                                                                                                                        |
| `MAX_VERTEX_UNIFORM_VECTORS`       | 0x8DFB |                                                                                                                                                                                                                     |
| `MAX_VARYING_VECTORS`              | 0x8DFC |                                                                                                                                                                                                                     |
| `MAX_COMBINED_TEXTURE_IMAGE_UNITS` | 0x8B4D |                                                                                                                                                                                                                     |
| `MAX_VERTEX_TEXTURE_IMAGE_UNITS`   | 0x8B4C |                                                                                                                                                                                                                     |
| `MAX_TEXTURE_IMAGE_UNITS`          | 0x8872 | 実装依存の最大テクスチャーユニット数です。少なくとも 8 です。                                                                                                                                                       |
| `MAX_FRAGMENT_UNIFORM_VECTORS`     | 0x8DFD |                                                                                                                                                                                                                     |
| `SHADER_TYPE`                      | 0x8B4F |                                                                                                                                                                                                                     |
| `SHADING_LANGUAGE_VERSION`         | 0x8B8C |                                                                                                                                                                                                                     |
| `CURRENT_PROGRAM`                  | 0x8B8D |                                                                                                                                                                                                                     |

### 深度テストまたはステンシルテスト

{{domxref("WebGLRenderingContext.depthFunc()")}} または {{domxref("WebGLRenderingContext.stencilFunc()")}} に渡す定数です。

| 定数名     | 値     | 説明                                                                                                                                                                 |
| ---------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NEVER`    | 0x0200 | 深度テストまたはステンシルテストが常に失敗し、何も描画されないことを指定するために `depthFunction` または `stencilFunction` に渡します。                             |
| `LESS`     | 0x0201 | 新しい深度値が保存されている値より小さい場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。   |
| `EQUAL`    | 0x0202 | 新しい深度値が保存されている値と等しい場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。     |
| `LEQUAL`   | 0x0203 | 新しい深度値が保存されている値以下の場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。       |
| `GREATER`  | 0x0204 | 新しい深度値が保存されている値より大きい場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。   |
| `NOTEQUAL` | 0x0205 | 新しい深度値が保存されている値と等しくない場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。 |
| `GEQUAL`   | 0x0206 | 新しい深度値が保存されている値以上の場合に深度テストまたはステンシルテストが成功することを指定するために `depthFunction` または `stencilFunction` に渡します。       |
| `ALWAYS`   | 0x0207 | 深度テストまたはステンシルテストが常に成功し、ピクセルが描画される順序で描画されることを指定するために `depthFunction` または `stencilFunction` に渡します。         |

### ステンシル操作

{{domxref("WebGLRenderingContext.stencilOp()")}} に渡す定数です。

| 定数名      | 値     | 説明 |
| ----------- | ------ | ---- |
| `KEEP`      | 0x1E00 |      |
| `REPLACE`   | 0x1E01 |      |
| `INCR`      | 0x1E02 |      |
| `DECR`      | 0x1E03 |      |
| `INVERT`    | 0x150A |      |
| `INCR_WRAP` | 0x8507 |      |
| `DECR_WRAP` | 0x8508 |      |

### テクスチャ

{{domxref("WebGLRenderingContext.texParameter", "WebGLRenderingContext.texParameteri()")}}、{{domxref("WebGLRenderingContext.texParameter", "WebGLRenderingContext.texParameterf()")}}、{{domxref("WebGLRenderingContext.bindTexture()")}}、{{domxref("WebGLRenderingContext.texImage2D()")}} などに渡す定数です。

| 定数名                        | 値              | 説明                                 |
| ----------------------------- | --------------- | ------------------------------------ |
| `NEAREST`                     | 0x2600          |                                      |
| `LINEAR`                      | 0x2601          |                                      |
| `NEAREST_MIPMAP_NEAREST`      | 0x2700          |                                      |
| `LINEAR_MIPMAP_NEAREST`       | 0x2701          |                                      |
| `NEAREST_MIPMAP_LINEAR`       | 0x2702          |                                      |
| `LINEAR_MIPMAP_LINEAR`        | 0x2703          |                                      |
| `TEXTURE_MAG_FILTER`          | 0x2800          |                                      |
| `TEXTURE_MIN_FILTER`          | 0x2801          |                                      |
| `TEXTURE_WRAP_S`              | 0x2802          |                                      |
| `TEXTURE_WRAP_T`              | 0x2803          |                                      |
| `TEXTURE_2D`                  | 0x0DE1          |                                      |
| `TEXTURE`                     | 0x1702          |                                      |
| `TEXTURE_CUBE_MAP`            | 0x8513          |                                      |
| `TEXTURE_BINDING_CUBE_MAP`    | 0x8514          |                                      |
| `TEXTURE_CUBE_MAP_POSITIVE_X` | 0x8515          |                                      |
| `TEXTURE_CUBE_MAP_NEGATIVE_X` | 0x8516          |                                      |
| `TEXTURE_CUBE_MAP_POSITIVE_Y` | 0x8517          |                                      |
| `TEXTURE_CUBE_MAP_NEGATIVE_Y` | 0x8518          |                                      |
| `TEXTURE_CUBE_MAP_POSITIVE_Z` | 0x8519          |                                      |
| `TEXTURE_CUBE_MAP_NEGATIVE_Z` | 0x851A          |                                      |
| `MAX_CUBE_MAP_TEXTURE_SIZE`   | 0x851C          |                                      |
| `TEXTURE0 - 31`               | 0x84C0 - 0x84DF | テクスチャーユニットです。           |
| `ACTIVE_TEXTURE`              | 0x84E0          | 現在有効なテクスチャーユニットです。 |
| `REPEAT`                      | 0x2901          |                                      |
| `CLAMP_TO_EDGE`               | 0x812F          |                                      |
| `MIRRORED_REPEAT`             | 0x8370          |                                      |

### ユニフォーム型

| 定数名         | 値     | 説明 |
| -------------- | ------ | ---- |
| `FLOAT_VEC2`   | 0x8B50 |      |
| `FLOAT_VEC3`   | 0x8B51 |      |
| `FLOAT_VEC4`   | 0x8B52 |      |
| `INT_VEC2`     | 0x8B53 |      |
| `INT_VEC3`     | 0x8B54 |      |
| `INT_VEC4`     | 0x8B55 |      |
| `BOOL`         | 0x8B56 |      |
| `BOOL_VEC2`    | 0x8B57 |      |
| `BOOL_VEC3`    | 0x8B58 |      |
| `BOOL_VEC4`    | 0x8B59 |      |
| `FLOAT_MAT2`   | 0x8B5A |      |
| `FLOAT_MAT3`   | 0x8B5B |      |
| `FLOAT_MAT4`   | 0x8B5C |      |
| `SAMPLER_2D`   | 0x8B5E |      |
| `SAMPLER_CUBE` | 0x8B60 |      |

### シェーダーの精度指定型

| 定数名         | 値     | 説明 |
| -------------- | ------ | ---- |
| `LOW_FLOAT`    | 0x8DF0 |      |
| `MEDIUM_FLOAT` | 0x8DF1 |      |
| `HIGH_FLOAT`   | 0x8DF2 |      |
| `LOW_INT`      | 0x8DF3 |      |
| `MEDIUM_INT`   | 0x8DF4 |      |
| `HIGH_INT`     | 0x8DF5 |      |

### フレームバッファーとレンダーバッファー

| 定数名                                         | 値     | 説明 |
| ---------------------------------------------- | ------ | ---- |
| `FRAMEBUFFER`                                  | 0x8D40 |      |
| `RENDERBUFFER`                                 | 0x8D41 |      |
| `RGBA4`                                        | 0x8056 |      |
| `RGB5_A1`                                      | 0x8057 |      |
| `RGB565`                                       | 0x8D62 |      |
| `DEPTH_COMPONENT16`                            | 0x81A5 |      |
| `STENCIL_INDEX8`                               | 0x8D48 |      |
| `DEPTH_STENCIL`                                | 0x84F9 |      |
| `RENDERBUFFER_WIDTH`                           | 0x8D42 |      |
| `RENDERBUFFER_HEIGHT`                          | 0x8D43 |      |
| `RENDERBUFFER_INTERNAL_FORMAT`                 | 0x8D44 |      |
| `RENDERBUFFER_RED_SIZE`                        | 0x8D50 |      |
| `RENDERBUFFER_GREEN_SIZE`                      | 0x8D51 |      |
| `RENDERBUFFER_BLUE_SIZE`                       | 0x8D52 |      |
| `RENDERBUFFER_ALPHA_SIZE`                      | 0x8D53 |      |
| `RENDERBUFFER_DEPTH_SIZE`                      | 0x8D54 |      |
| `RENDERBUFFER_STENCIL_SIZE`                    | 0x8D55 |      |
| `FRAMEBUFFER_ATTACHMENT_OBJECT_TYPE`           | 0x8CD0 |      |
| `FRAMEBUFFER_ATTACHMENT_OBJECT_NAME`           | 0x8CD1 |      |
| `FRAMEBUFFER_ATTACHMENT_TEXTURE_LEVEL`         | 0x8CD2 |      |
| `FRAMEBUFFER_ATTACHMENT_TEXTURE_CUBE_MAP_FACE` | 0x8CD3 |      |
| `COLOR_ATTACHMENT0`                            | 0x8CE0 |      |
| `DEPTH_ATTACHMENT`                             | 0x8D00 |      |
| `STENCIL_ATTACHMENT`                           | 0x8D20 |      |
| `DEPTH_STENCIL_ATTACHMENT`                     | 0x821A |      |
| `NONE`                                         | 0      |      |
| `FRAMEBUFFER_COMPLETE`                         | 0x8CD5 |      |
| `FRAMEBUFFER_INCOMPLETE_ATTACHMENT`            | 0x8CD6 |      |
| `FRAMEBUFFER_INCOMPLETE_MISSING_ATTACHMENT`    | 0x8CD7 |      |
| `FRAMEBUFFER_INCOMPLETE_DIMENSIONS`            | 0x8CD9 |      |
| `FRAMEBUFFER_UNSUPPORTED`                      | 0x8CDD |      |
| `FRAMEBUFFER_BINDING`                          | 0x8CA6 |      |
| `RENDERBUFFER_BINDING`                         | 0x8CA7 |      |
| `MAX_RENDERBUFFER_SIZE`                        | 0x84E8 |      |
| `INVALID_FRAMEBUFFER_OPERATION`                | 0x0506 |      |

### ピクセル格納モード

{{domxref("WebGLRenderingContext.pixelStorei()")}} に渡す定数です。

| 定数名                               | 値     | 説明 |
| ------------------------------------ | ------ | ---- |
| `UNPACK_FLIP_Y_WEBGL`                | 0x9240 |      |
| `UNPACK_PREMULTIPLY_ALPHA_WEBGL`     | 0x9241 |      |
| `UNPACK_COLORSPACE_CONVERSION_WEBGL` | 0x9243 |      |

## WebGL 2 で定義される追加の定数

これらの定数は {{domxref("WebGL2RenderingContext")}} インターフェイスで定義されています。WebGL 1 の定数もすべて WebGL 2 コンテキストで利用できます。

### GL パラメーター情報の取得

返す情報を指定するために {{domxref("WebGLRenderingContext.getParameter()")}} に渡す定数です。

| 定数名                            | 値     | 説明 |
| --------------------------------- | ------ | ---- |
| `READ_BUFFER`                     | 0x0C02 |      |
| `UNPACK_ROW_LENGTH`               | 0x0CF2 |      |
| `UNPACK_SKIP_ROWS`                | 0x0CF3 |      |
| `UNPACK_SKIP_PIXELS`              | 0x0CF4 |      |
| `PACK_ROW_LENGTH`                 | 0x0D02 |      |
| `PACK_SKIP_ROWS`                  | 0x0D03 |      |
| `PACK_SKIP_PIXELS`                | 0x0D04 |      |
| `TEXTURE_BINDING_3D`              | 0x806A |      |
| `UNPACK_SKIP_IMAGES`              | 0x806D |      |
| `UNPACK_IMAGE_HEIGHT`             | 0x806E |      |
| `MAX_3D_TEXTURE_SIZE`             | 0x8073 |      |
| `MAX_ELEMENTS_VERTICES`           | 0x80E8 |      |
| `MAX_ELEMENTS_INDICES`            | 0x80E9 |      |
| `MAX_TEXTURE_LOD_BIAS`            | 0x84FD |      |
| `MAX_FRAGMENT_UNIFORM_COMPONENTS` | 0x8B49 |      |
| `MAX_VERTEX_UNIFORM_COMPONENTS`   | 0x8B4A |      |
| `MAX_ARRAY_TEXTURE_LAYERS`        | 0x88FF |      |
| `MIN_PROGRAM_TEXEL_OFFSET`        | 0x8904 |      |
| `MAX_PROGRAM_TEXEL_OFFSET`        | 0x8905 |      |
| `MAX_VARYING_COMPONENTS`          | 0x8B4B |      |
| `FRAGMENT_SHADER_DERIVATIVE_HINT` | 0x8B8B |      |
| `RASTERIZER_DISCARD`              | 0x8C89 |      |
| `VERTEX_ARRAY_BINDING`            | 0x85B5 |      |
| `MAX_VERTEX_OUTPUT_COMPONENTS`    | 0x9122 |      |
| `MAX_FRAGMENT_INPUT_COMPONENTS`   | 0x9125 |      |
| `MAX_SERVER_WAIT_TIMEOUT`         | 0x9111 |      |
| `MAX_ELEMENT_INDEX`               | 0x8D6B |      |

### テクスチャ

{{domxref("WebGLRenderingContext.texParameter", "WebGLRenderingContext.texParameteri()")}}、{{domxref("WebGLRenderingContext.texParameter", "WebGLRenderingContext.texParameterf()")}}、{{domxref("WebGLRenderingContext.bindTexture()")}}、{{domxref("WebGLRenderingContext.texImage2D()")}} などに渡す定数です。

| 定数名                     | 値     | 説明 |
| -------------------------- | ------ | ---- |
| `RED`                      | 0x1903 |      |
| `RGB8`                     | 0x8051 |      |
| `RGBA8`                    | 0x8058 |      |
| `RGB10_A2`                 | 0x8059 |      |
| `TEXTURE_3D`               | 0x806F |      |
| `TEXTURE_WRAP_R`           | 0x8072 |      |
| `TEXTURE_MIN_LOD`          | 0x813A |      |
| `TEXTURE_MAX_LOD`          | 0x813B |      |
| `TEXTURE_BASE_LEVEL`       | 0x813C |      |
| `TEXTURE_MAX_LEVEL`        | 0x813D |      |
| `TEXTURE_COMPARE_MODE`     | 0x884C |      |
| `TEXTURE_COMPARE_FUNC`     | 0x884D |      |
| `SRGB`                     | 0x8C40 |      |
| `SRGB8`                    | 0x8C41 |      |
| `SRGB8_ALPHA8`             | 0x8C43 |      |
| `COMPARE_REF_TO_TEXTURE`   | 0x884E |      |
| `RGBA32F`                  | 0x8814 |      |
| `RGB32F`                   | 0x8815 |      |
| `RGBA16F`                  | 0x881A |      |
| `RGB16F`                   | 0x881B |      |
| `TEXTURE_2D_ARRAY`         | 0x8C1A |      |
| `TEXTURE_BINDING_2D_ARRAY` | 0x8C1D |      |
| `R11F_G11F_B10F`           | 0x8C3A |      |
| `RGB9_E5`                  | 0x8C3D |      |
| `RGBA32UI`                 | 0x8D70 |      |
| `RGB32UI`                  | 0x8D71 |      |
| `RGBA16UI`                 | 0x8D76 |      |
| `RGB16UI`                  | 0x8D77 |      |
| `RGBA8UI`                  | 0x8D7C |      |
| `RGB8UI`                   | 0x8D7D |      |
| `RGBA32I`                  | 0x8D82 |      |
| `RGB32I`                   | 0x8D83 |      |
| `RGBA16I`                  | 0x8D88 |      |
| `RGB16I`                   | 0x8D89 |      |
| `RGBA8I`                   | 0x8D8E |      |
| `RGB8I`                    | 0x8D8F |      |
| `RED_INTEGER`              | 0x8D94 |      |
| `RGB_INTEGER`              | 0x8D98 |      |
| `RGBA_INTEGER`             | 0x8D99 |      |
| `R8`                       | 0x8229 |      |
| `RG8`                      | 0x822B |      |
| R16F                       | 0x822D |      |
| R32F                       | 0x822E |      |
| RG16F                      | 0x822F |      |
| RG32F                      | 0x8230 |      |
| R8I                        | 0x8231 |      |
| R8UI                       | 0x8232 |      |
| R16I                       | 0x8233 |      |
| R16UI                      | 0x8234 |      |
| R32I                       | 0x8235 |      |
| R32UI                      | 0x8236 |      |
| RG8I                       | 0x8237 |      |
| RG8UI                      | 0x8238 |      |
| RG16I                      | 0x8239 |      |
| RG16UI                     | 0x823A |      |
| RG32I                      | 0x823B |      |
| RG32UI                     | 0x823C |      |
| R8_SNORM                   | 0x8F94 |      |
| RG8_SNORM                  | 0x8F95 |      |
| RGB8_SNORM                 | 0x8F96 |      |
| RGBA8_SNORM                | 0x8F97 |      |
| `RGB10_A2UI`               | 0x906F |      |
| `TEXTURE_IMMUTABLE_FORMAT` | 0x912F |      |
| `TEXTURE_IMMUTABLE_LEVELS` | 0x82DF |      |

### ピクセル型

| 定数名                           | 値     | 説明 |
| -------------------------------- | ------ | ---- |
| `UNSIGNED_INT_2_10_10_10_REV`    | 0x8368 |      |
| `UNSIGNED_INT_10F_11F_11F_REV`   | 0x8C3B |      |
| `UNSIGNED_INT_5_9_9_9_REV`       | 0x8C3E |      |
| `FLOAT_32_UNSIGNED_INT_24_8_REV` | 0x8DAD |      |
| UNSIGNED_INT_24_8                | 0x84FA |      |
| `HALF_FLOAT`                     | 0x140B |      |
| `RG`                             | 0x8227 |      |
| `RG_INTEGER`                     | 0x8228 |      |
| `INT_2_10_10_10_REV`             | 0x8D9F |      |

### クエリー

| 定数名                            | 値     | 説明 |
| --------------------------------- | ------ | ---- |
| `CURRENT_QUERY`                   | 0x8865 |      |
| `QUERY_RESULT`                    | 0x8866 |      |
| `QUERY_RESULT_AVAILABLE`          | 0x8867 |      |
| `ANY_SAMPLES_PASSED`              | 0x8C2F |      |
| `ANY_SAMPLES_PASSED_CONSERVATIVE` | 0x8D6A |      |

### 描画バッファー

| 定数名                  | 値     | 説明 |
| ----------------------- | ------ | ---- |
| `MAX_DRAW_BUFFERS`      | 0x8824 |      |
| `DRAW_BUFFER0`          | 0x8825 |      |
| `DRAW_BUFFER1`          | 0x8826 |      |
| `DRAW_BUFFER2`          | 0x8827 |      |
| `DRAW_BUFFER3`          | 0x8828 |      |
| `DRAW_BUFFER4`          | 0x8829 |      |
| `DRAW_BUFFER5`          | 0x882A |      |
| `DRAW_BUFFER6`          | 0x882B |      |
| `DRAW_BUFFER7`          | 0x882C |      |
| `DRAW_BUFFER8`          | 0x882D |      |
| `DRAW_BUFFER9`          | 0x882E |      |
| `DRAW_BUFFER10`         | 0x882F |      |
| `DRAW_BUFFER11`         | 0x8830 |      |
| `DRAW_BUFFER12`         | 0x8831 |      |
| `DRAW_BUFFER13`         | 0x8832 |      |
| `DRAW_BUFFER14`         | 0x8833 |      |
| `DRAW_BUFFER15`         | 0x8834 |      |
| `MAX_COLOR_ATTACHMENTS` | 0x8CDF |      |
| `COLOR_ATTACHMENT1`     | 0x8CE1 |      |
| `COLOR_ATTACHMENT2`     | 0x8CE2 |      |
| `COLOR_ATTACHMENT3`     | 0x8CE3 |      |
| `COLOR_ATTACHMENT4`     | 0x8CE4 |      |
| `COLOR_ATTACHMENT5`     | 0x8CE5 |      |
| `COLOR_ATTACHMENT6`     | 0x8CE6 |      |
| `COLOR_ATTACHMENT7`     | 0x8CE7 |      |
| `COLOR_ATTACHMENT8`     | 0x8CE8 |      |
| `COLOR_ATTACHMENT9`     | 0x8CE9 |      |
| `COLOR_ATTACHMENT10`    | 0x8CEA |      |
| `COLOR_ATTACHMENT11`    | 0x8CEB |      |
| `COLOR_ATTACHMENT12`    | 0x8CEC |      |
| `COLOR_ATTACHMENT13`    | 0x8CED |      |
| `COLOR_ATTACHMENT14`    | 0x8CEE |      |
| `COLOR_ATTACHMENT15`    | 0x8CEF |      |

### サンプラー

| 定数名                          | 値     | 説明 |
| ------------------------------- | ------ | ---- |
| `SAMPLER_3D`                    | 0x8B5F |      |
| `SAMPLER_2D_SHADOW`             | 0x8B62 |      |
| `SAMPLER_2D_ARRAY`              | 0x8DC1 |      |
| `SAMPLER_2D_ARRAY_SHADOW`       | 0x8DC4 |      |
| `SAMPLER_CUBE_SHADOW`           | 0x8DC5 |      |
| `INT_SAMPLER_2D`                | 0x8DCA |      |
| `INT_SAMPLER_3D`                | 0x8DCB |      |
| `INT_SAMPLER_CUBE`              | 0x8DCC |      |
| `INT_SAMPLER_2D_ARRAY`          | 0x8DCF |      |
| `UNSIGNED_INT_SAMPLER_2D`       | 0x8DD2 |      |
| `UNSIGNED_INT_SAMPLER_3D`       | 0x8DD3 |      |
| `UNSIGNED_INT_SAMPLER_CUBE`     | 0x8DD4 |      |
| `UNSIGNED_INT_SAMPLER_2D_ARRAY` | 0x8DD7 |      |
| `MAX_SAMPLES`                   | 0x8D57 |      |
| `SAMPLER_BINDING`               | 0x8919 |      |

### バッファー

| 定数名                        | 値     | 説明 |
| ----------------------------- | ------ | ---- |
| `PIXEL_PACK_BUFFER`           | 0x88EB |      |
| `PIXEL_UNPACK_BUFFER`         | 0x88EC |      |
| `PIXEL_PACK_BUFFER_BINDING`   | 0x88ED |      |
| `PIXEL_UNPACK_BUFFER_BINDING` | 0x88EF |      |
| `COPY_READ_BUFFER`            | 0x8F36 |      |
| `COPY_WRITE_BUFFER`           | 0x8F37 |      |
| `COPY_READ_BUFFER_BINDING`    | 0x8F36 |      |
| `COPY_WRITE_BUFFER_BINDING`   | 0x8F37 |      |

### データ型

| 定数名                | 値     | 説明 |
| --------------------- | ------ | ---- |
| `FLOAT_MAT2x3`        | 0x8B65 |      |
| `FLOAT_MAT2x4`        | 0x8B66 |      |
| `FLOAT_MAT3x2`        | 0x8B67 |      |
| `FLOAT_MAT3x4`        | 0x8B68 |      |
| `FLOAT_MAT4x2`        | 0x8B69 |      |
| `FLOAT_MAT4x3`        | 0x8B6A |      |
| `UNSIGNED_INT_VEC2`   | 0x8DC6 |      |
| `UNSIGNED_INT_VEC3`   | 0x8DC7 |      |
| `UNSIGNED_INT_VEC4`   | 0x8DC8 |      |
| `UNSIGNED_NORMALIZED` | 0x8C17 |      |
| `SIGNED_NORMALIZED`   | 0x8F9C |      |

### 頂点属性

| 定数名                        | 値     | 説明 |
| ----------------------------- | ------ | ---- |
| `VERTEX_ATTRIB_ARRAY_INTEGER` | 0x88FD |      |
| `VERTEX_ATTRIB_ARRAY_DIVISOR` | 0x88FE |      |

### トランスフォームフィードバック

| 定数名                                          | 値     | 説明 |
| ----------------------------------------------- | ------ | ---- |
| `TRANSFORM_FEEDBACK_BUFFER_MODE`                | 0x8C7F |      |
| `MAX_TRANSFORM_FEEDBACK_SEPARATE_COMPONENTS`    | 0x8C80 |      |
| `TRANSFORM_FEEDBACK_VARYINGS`                   | 0x8C83 |      |
| `TRANSFORM_FEEDBACK_BUFFER_START`               | 0x8C84 |      |
| `TRANSFORM_FEEDBACK_BUFFER_SIZE`                | 0x8C85 |      |
| `TRANSFORM_FEEDBACK_PRIMITIVES_WRITTEN`         | 0x8C88 |      |
| `MAX_TRANSFORM_FEEDBACK_INTERLEAVED_COMPONENTS` | 0x8C8A |      |
| `MAX_TRANSFORM_FEEDBACK_SEPARATE_ATTRIBS`       | 0x8C8B |      |
| `INTERLEAVED_ATTRIBS`                           | 0x8C8C |      |
| `SEPARATE_ATTRIBS`                              | 0x8C8D |      |
| `TRANSFORM_FEEDBACK_BUFFER`                     | 0x8C8E |      |
| `TRANSFORM_FEEDBACK_BUFFER_BINDING`             | 0x8C8F |      |
| `TRANSFORM_FEEDBACK`                            | 0x8E22 |      |
| `TRANSFORM_FEEDBACK_PAUSED`                     | 0x8E23 |      |
| `TRANSFORM_FEEDBACK_ACTIVE`                     | 0x8E24 |      |
| `TRANSFORM_FEEDBACK_BINDING`                    | 0x8E25 |      |

### フレームバッファーとレンダーバッファー

| 定数名                                  | 値     | 説明 |
| --------------------------------------- | ------ | ---- |
| `FRAMEBUFFER_ATTACHMENT_COLOR_ENCODING` | 0x8210 |      |
| `FRAMEBUFFER_ATTACHMENT_COMPONENT_TYPE` | 0x8211 |      |
| `FRAMEBUFFER_ATTACHMENT_RED_SIZE`       | 0x8212 |      |
| `FRAMEBUFFER_ATTACHMENT_GREEN_SIZE`     | 0x8213 |      |
| `FRAMEBUFFER_ATTACHMENT_BLUE_SIZE`      | 0x8214 |      |
| `FRAMEBUFFER_ATTACHMENT_ALPHA_SIZE`     | 0x8215 |      |
| `FRAMEBUFFER_ATTACHMENT_DEPTH_SIZE`     | 0x8216 |      |
| `FRAMEBUFFER_ATTACHMENT_STENCIL_SIZE`   | 0x8217 |      |
| `FRAMEBUFFER_DEFAULT`                   | 0x8218 |      |
| `DEPTH_STENCIL_ATTACHMENT`              | 0x821A |      |
| `DEPTH_STENCIL`                         | 0x84F9 |      |
| `DEPTH24_STENCIL8`                      | 0x88F0 |      |
| `DRAW_FRAMEBUFFER_BINDING`              | 0x8CA6 |      |
| `READ_FRAMEBUFFER`                      | 0x8CA8 |      |
| `DRAW_FRAMEBUFFER`                      | 0x8CA9 |      |
| `READ_FRAMEBUFFER_BINDING`              | 0x8CAA |      |
| `RENDERBUFFER_SAMPLES`                  | 0x8CAB |      |
| `FRAMEBUFFER_ATTACHMENT_TEXTURE_LAYER`  | 0x8CD4 |      |
| `FRAMEBUFFER_INCOMPLETE_MULTISAMPLE`    | 0x8D56 |      |

### ユニフォーム

| 定数名                                        | 値     | 説明 |
| --------------------------------------------- | ------ | ---- |
| `UNIFORM_BUFFER`                              | 0x8A11 |      |
| `UNIFORM_BUFFER_BINDING`                      | 0x8A28 |      |
| `UNIFORM_BUFFER_START`                        | 0x8A29 |      |
| `UNIFORM_BUFFER_SIZE`                         | 0x8A2A |      |
| `MAX_VERTEX_UNIFORM_BLOCKS`                   | 0x8A2B |      |
| `MAX_FRAGMENT_UNIFORM_BLOCKS`                 | 0x8A2D |      |
| `MAX_COMBINED_UNIFORM_BLOCKS`                 | 0x8A2E |      |
| `MAX_UNIFORM_BUFFER_BINDINGS`                 | 0x8A2F |      |
| `MAX_UNIFORM_BLOCK_SIZE`                      | 0x8A30 |      |
| `MAX_COMBINED_VERTEX_UNIFORM_COMPONENTS`      | 0x8A31 |      |
| `MAX_COMBINED_FRAGMENT_UNIFORM_COMPONENTS`    | 0x8A33 |      |
| `UNIFORM_BUFFER_OFFSET_ALIGNMENT`             | 0x8A34 |      |
| `ACTIVE_UNIFORM_BLOCKS`                       | 0x8A36 |      |
| `UNIFORM_TYPE`                                | 0x8A37 |      |
| `UNIFORM_SIZE`                                | 0x8A38 |      |
| `UNIFORM_BLOCK_INDEX`                         | 0x8A3A |      |
| `UNIFORM_OFFSET`                              | 0x8A3B |      |
| `UNIFORM_ARRAY_STRIDE`                        | 0x8A3C |      |
| `UNIFORM_MATRIX_STRIDE`                       | 0x8A3D |      |
| `UNIFORM_IS_ROW_MAJOR`                        | 0x8A3E |      |
| `UNIFORM_BLOCK_BINDING`                       | 0x8A3F |      |
| `UNIFORM_BLOCK_DATA_SIZE`                     | 0x8A40 |      |
| `UNIFORM_BLOCK_ACTIVE_UNIFORMS`               | 0x8A42 |      |
| `UNIFORM_BLOCK_ACTIVE_UNIFORM_INDICES`        | 0x8A43 |      |
| `UNIFORM_BLOCK_REFERENCED_BY_VERTEX_SHADER`   | 0x8A44 |      |
| `UNIFORM_BLOCK_REFERENCED_BY_FRAGMENT_SHADER` | 0x8A46 |      |

### 同期オブジェクト

| 定数名                       | 値         | 説明 |
| ---------------------------- | ---------- | ---- |
| `OBJECT_TYPE`                | 0x9112     |      |
| `SYNC_CONDITION`             | 0x9113     |      |
| `SYNC_STATUS`                | 0x9114     |      |
| `SYNC_FLAGS`                 | 0x9115     |      |
| `SYNC_FENCE`                 | 0x9116     |      |
| `SYNC_GPU_COMMANDS_COMPLETE` | 0x9117     |      |
| `UNSIGNALED`                 | 0x9118     |      |
| `SIGNALED`                   | 0x9119     |      |
| `ALREADY_SIGNALED`           | 0x911A     |      |
| `TIMEOUT_EXPIRED`            | 0x911B     |      |
| `CONDITION_SATISFIED`        | 0x911C     |      |
| `WAIT_FAILED`                | 0x911D     |      |
| `SYNC_FLUSH_COMMANDS_BIT`    | 0x00000001 |      |

### その他の定数

| 定数名                          | 値         | 説明 |
| ------------------------------- | ---------- | ---- |
| `COLOR`                         | 0x1800     |      |
| DEPTH                           | 0x1801     |      |
| `STENCIL`                       | 0x1802     |      |
| `MIN`                           | 0x8007     |      |
| MAX                             | 0x8008     |      |
| `DEPTH_COMPONENT24`             | 0x81A6     |      |
| `STREAM_READ`                   | 0x88E1     |      |
| `STREAM_COPY`                   | 0x88E2     |      |
| `STATIC_READ`                   | 0x88E5     |      |
| `STATIC_COPY`                   | 0x88E6     |      |
| `DYNAMIC_READ`                  | 0x88E9     |      |
| `DYNAMIC_COPY`                  | 0x88EA     |      |
| `DEPTH_COMPONENT32F`            | 0x8CAC     |      |
| `DEPTH32F_STENCIL8`             | 0x8CAD     |      |
| `INVALID_INDEX`                 | 0xFFFFFFFF |      |
| `TIMEOUT_IGNORED`               | -1         |      |
| `MAX_CLIENT_WAIT_TIMEOUT_WEBGL` | 0x9247     |      |

## WebGL 拡張機能で定義されている定数

### ANGLE_instanced_arrays

| 定数名                              | 値     | 説明                                             |
| ----------------------------------- | ------ | ------------------------------------------------ |
| `VERTEX_ATTRIB_ARRAY_DIVISOR_ANGLE` | 0x88FE | インスタンス描画に使用する頻度の除数を表します。 |

詳細は {{domxref("ANGLE_instanced_arrays")}} を参照してください。

### WEBGL_debug_renderer_info

| 定数名                    | 値     | 説明                                                                                 |
| ------------------------- | ------ | ------------------------------------------------------------------------------------ |
| `UNMASKED_VENDOR_WEBGL`   | 0x9245 | グラフィックドライバーのベンダー文字列を取得するために `getParameter` に渡します。   |
| `UNMASKED_RENDERER_WEBGL` | 0x9246 | グラフィックドライバーのレンダラー文字列を取得するために `getParameter` に渡します。 |

詳細は {{domxref("WEBGL_debug_renderer_info")}} を参照してください。

### EXT_texture_filter_anisotropic

| 定数名                           | 値     | 説明                                                                                 |
| -------------------------------- | ------ | ------------------------------------------------------------------------------------ |
| `MAX_TEXTURE_MAX_ANISOTROPY_EXT` | 0x84FF | 利用可能な最大異方性を返します。                                                     |
| `TEXTURE_MAX_ANISOTROPY_EXT`     | 0x84FE | テクスチャーの最大異方性として希望する値を設定するために `texParameter` に渡します。 |

詳細は {{domxref("EXT_texture_filter_anisotropic")}} を参照してください。

### WEBGL_compressed_texture_s3tc

| 定数名                          | 値     | 説明                                                                                                   |
| ------------------------------- | ------ | ------------------------------------------------------------------------------------------------------ |
| `COMPRESSED_RGB_S3TC_DXT1_EXT`  | 0x83F0 | RGB 画像形式の DXT1 圧縮画像です。                                                                     |
| `COMPRESSED_RGBA_S3TC_DXT1_EXT` | 0x83F1 | オン/オフのアルファ値を持つ RGB 画像形式の DXT1 圧縮画像です。                                         |
| `COMPRESSED_RGBA_S3TC_DXT3_EXT` | 0x83F2 | RGBA 画像形式の DXT3 圧縮画像です。32 ビット RGBA テクスチャーと比べて、4:1 の圧縮率を実現します。     |
| `COMPRESSED_RGBA_S3TC_DXT5_EXT` | 0x83F3 | RGBA 画像形式の DXT5 圧縮画像です。圧縮率も 4:1 ですが、アルファの圧縮方法が DXT3 圧縮とは異なります。 |

詳細は {{domxref("WEBGL_compressed_texture_s3tc")}} を参照してください。

### WEBGL_compressed_texture_etc

| 定数名                                      | 値     | 説明                                                                                                                        |
| ------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------- |
| `COMPRESSED_R11_EAC`                        | 0x9270 | 1 チャンネル（赤）の符号なし形式の圧縮です。                                                                                |
| `COMPRESSED_SIGNED_R11_EAC`                 | 0x9271 | 1 チャンネル（赤）の符号付き形式の圧縮です。                                                                                |
| `COMPRESSED_RG11_EAC`                       | 0x9272 | 2 チャンネル（赤と緑）の符号なし形式の圧縮です。                                                                            |
| `COMPRESSED_SIGNED_RG11_EAC`                | 0x9273 | 2 チャンネル（赤と緑）の符号付き形式の圧縮です。                                                                            |
| `COMPRESSED_RGB8_ETC2`                      | 0x9274 | アルファチャンネルなしの RGB8 データを圧縮します。                                                                          |
| `COMPRESSED_RGBA8_ETC2_EAC`                 | 0x9275 | RGBA8 データを圧縮します。RGB 部分は `RGB_ETC2` と同じ方法でエンコードされますが、アルファ部分は別にエンコードされます。    |
| `COMPRESSED_SRGB8_ETC2`                     | 0x9276 | アルファチャンネルなしの sRGB8 データを圧縮します。                                                                         |
| `COMPRESSED_SRGB8_ALPHA8_ETC2_EAC`          | 0x9277 | sRGBA8 データを圧縮します。sRGB 部分は `SRGB_ETC2` と同じ方法でエンコードされますが、アルファ部分は別にエンコードされます。 |
| `COMPRESSED_RGB8_PUNCHTHROUGH_ALPHA1_ETC2`  | 0x9278 | `RGB8_ETC` と似ていますが、アルファチャンネルを完全に不透明または透明にする機能があります。                                 |
| `COMPRESSED_SRGB8_PUNCHTHROUGH_ALPHA1_ETC2` | 0x9279 | `SRGB8_ETC` と似ていますが、アルファチャンネルを完全に不透明または透明にする機能があります。                                |

詳細は {{domxref("WEBGL_compressed_texture_etc")}} を参照してください。

### WEBGL_compressed_texture_pvrtc

| 定数名                             | 値     | 説明                                                                        |
| ---------------------------------- | ------ | --------------------------------------------------------------------------- |
| `COMPRESSED_RGB_PVRTC_4BPPV1_IMG`  | 0x8C00 | 4 ビットモードの RGB 圧縮です。4×4 ピクセルごとに 1 ブロックを使用します。  |
| `COMPRESSED_RGBA_PVRTC_4BPPV1_IMG` | 0x8C02 | 4 ビットモードの RGBA 圧縮です。4×4 ピクセルごとに 1 ブロックを使用します。 |
| `COMPRESSED_RGB_PVRTC_2BPPV1_IMG`  | 0x8C01 | 2 ビットモードの RGB 圧縮です。8×4 ピクセルごとに 1 ブロックを使用します。  |
| `COMPRESSED_RGBA_PVRTC_2BPPV1_IMG` | 0x8C03 | 2 ビットモードの RGBA 圧縮です。8×4 ピクセルごとに 1 ブロックを使用します。 |

詳細は {{domxref("WEBGL_compressed_texture_pvrtc")}} を参照してください。

### WEBGL_compressed_texture_etc1

| 定数名                      | 値     | 説明                                                        |
| --------------------------- | ------ | ----------------------------------------------------------- |
| `COMPRESSED_RGB_ETC1_WEBGL` | 0x8D64 | アルファチャンネルなしの 24 ビット RGB データを圧縮します。 |

詳細は {{domxref("WEBGL_compressed_texture_etc1")}} を参照してください。

### WEBGL_depth_texture

| 定数名                    | 値     | 説明                                                    |
| ------------------------- | ------ | ------------------------------------------------------- |
| `UNSIGNED_INT_24_8_WEBGL` | 0x84FA | 24 ビット深度テクスチャーデータ用の符号なし整数型です。 |

詳細は {{domxref("WEBGL_depth_texture")}} を参照してください。

### OES_texture_half_float

| 定数名           | 値     | 説明                                  |
| ---------------- | ------ | ------------------------------------- |
| `HALF_FLOAT_OES` | 0x8D61 | 半精度浮動小数点型（16 ビット）です。 |

詳細は {{domxref("OES_texture_half_float")}} を参照してください。

### WEBGL_color_buffer_float

| 定数名                                      | 値     | 説明                                                |
| ------------------------------------------- | ------ | --------------------------------------------------- |
| `RGBA32F_EXT`                               | 0x8814 | RGBA の 32 ビット浮動小数点カラー描画可能形式です。 |
| `RGB32F_EXT`                                | 0x8815 | RGB の 32 ビット浮動小数点カラー描画可能形式です。  |
| `FRAMEBUFFER_ATTACHMENT_COMPONENT_TYPE_EXT` | 0x8211 |                                                     |
| `UNSIGNED_NORMALIZED_EXT`                   | 0x8C17 |                                                     |

詳細は {{domxref("WEBGL_color_buffer_float")}} を参照してください。

### EXT_blend_minmax

| 定数名    | 値     | 説明                                           |
| --------- | ------ | ---------------------------------------------- |
| `MIN_EXT` | 0x8007 | 送信元色と宛先色の各成分の最小値を生成します。 |
| `MAX_EXT` | 0x8008 | 送信元色と宛先色の各成分の最大値を生成します。 |

詳細は {{domxref("EXT_blend_minmax")}} を参照してください。

### EXT_sRGB

| 定数名                                      | 値     | 説明                                                        |
| ------------------------------------------- | ------ | ----------------------------------------------------------- |
| `SRGB_EXT`                                  | 0x8C40 | 精度をドライバーに委ねるサイズ未指定の sRGB 形式です。      |
| `SRGB_ALPHA_EXT`                            | 0x8C42 | アルファ成分もサイズ未指定の sRGB 形式です。                |
| `SRGB8_ALPHA8_EXT`                          | 0x8C43 | サイズ指定された（8 ビットの）sRGB 形式とアルファ形式です。 |
| `FRAMEBUFFER_ATTACHMENT_COLOR_ENCODING_EXT` | 0x8210 | フレームバッファーの色エンコーディングを返します。          |

詳細は {{domxref("EXT_sRGB")}} を参照してください。

### OES_standard_derivatives

| 定数名                                | 値     | 説明                                                                        |
| ------------------------------------- | ------ | --------------------------------------------------------------------------- |
| `FRAGMENT_SHADER_DERIVATIVE_HINT_OES` | 0x8B8B | GLSL の組み込み関数 `dFdx`、`dFdy`、`fwidth` の導関数計算の精度を示します。 |

詳細は {{domxref("OES_standard_derivatives")}} を参照してください。

### WEBGL_draw_buffers

| 定数名                        | 値     | 説明                                                           |
| ----------------------------- | ------ | -------------------------------------------------------------- |
| `COLOR_ATTACHMENT0_WEBGL`     | 0x8CE0 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT1_WEBGL`     | 0x8CE1 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT2_WEBGL`     | 0x8CE2 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT3_WEBGL`     | 0x8CE3 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT4_WEBGL`     | 0x8CE4 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT5_WEBGL`     | 0x8CE5 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT6_WEBGL`     | 0x8CE6 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT7_WEBGL`     | 0x8CE7 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT8_WEBGL`     | 0x8CE8 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT9_WEBGL`     | 0x8CE9 | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT10_WEBGL`    | 0x8CEA | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT11_WEBGL`    | 0x8CEB | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT12_WEBGL`    | 0x8CEC | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT13_WEBGL`    | 0x8CED | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT14_WEBGL`    | 0x8CEE | フレームバッファーのカラーアタッチメントポイントです。         |
| `COLOR_ATTACHMENT15_WEBGL`    | 0x8CEF | フレームバッファーのカラーアタッチメントポイントです。         |
| `DRAW_BUFFER0_WEBGL`          | 0x8825 | 描画バッファーです。                                           |
| `DRAW_BUFFER1_WEBGL`          | 0x8826 | 描画バッファーです。                                           |
| `DRAW_BUFFER2_WEBGL`          | 0x8827 | 描画バッファーです。                                           |
| `DRAW_BUFFER3_WEBGL`          | 0x8828 | 描画バッファーです。                                           |
| `DRAW_BUFFER4_WEBGL`          | 0x8829 | 描画バッファーです。                                           |
| `DRAW_BUFFER5_WEBGL`          | 0x882A | 描画バッファーです。                                           |
| `DRAW_BUFFER6_WEBGL`          | 0x882B | 描画バッファーです。                                           |
| `DRAW_BUFFER7_WEBGL`          | 0x882C | 描画バッファーです。                                           |
| `DRAW_BUFFER8_WEBGL`          | 0x882D | 描画バッファーです。                                           |
| `DRAW_BUFFER9_WEBGL`          | 0x882E | 描画バッファーです。                                           |
| `DRAW_BUFFER10_WEBGL`         | 0x882F | 描画バッファーです。                                           |
| `DRAW_BUFFER11_WEBGL`         | 0x8830 | 描画バッファーです。                                           |
| `DRAW_BUFFER12_WEBGL`         | 0x8831 | 描画バッファーです。                                           |
| `DRAW_BUFFER13_WEBGL`         | 0x8832 | 描画バッファーです。                                           |
| `DRAW_BUFFER14_WEBGL`         | 0x8833 | 描画バッファーです。                                           |
| `DRAW_BUFFER15_WEBGL`         | 0x8834 | 描画バッファーです。                                           |
| `MAX_COLOR_ATTACHMENTS_WEBGL` | 0x8CDF | フレームバッファーのカラーアタッチメントポイントの最大数です。 |
| `MAX_DRAW_BUFFERS_WEBGL`      | 0x8824 | 描画バッファーの最大数です。                                   |

詳細は {{domxref("WEBGL_draw_buffers")}} を参照してください。

### OES_vertex_array_object

| 定数名                     | 値     | 説明                                                |
| -------------------------- | ------ | --------------------------------------------------- |
| `VERTEX_ARRAY_BINDING_OES` | 0x85B5 | バインドされている頂点配列オブジェクト（VAO）です。 |

詳細は {{domxref("OES_vertex_array_object")}} を参照してください。

### EXT_disjoint_timer_query

| 定数名                       | 値     | 説明                                                               |
| ---------------------------- | ------ | ------------------------------------------------------------------ |
| `QUERY_COUNTER_BITS_EXT`     | 0x8864 | 指定された対象のクエリー結果を保持するために使用するビット数です。 |
| `CURRENT_QUERY_EXT`          | 0x8865 | 現在有効なクエリーです。                                           |
| `QUERY_RESULT_EXT`           | 0x8866 | クエリー結果です。                                                 |
| `QUERY_RESULT_AVAILABLE_EXT` | 0x8867 | クエリー結果が利用可能かどうかを示す論理値です。                   |
| `TIME_ELAPSED_EXT`           | 0x88BF | 経過時間（ナノ秒）です。                                           |
| `TIMESTAMP_EXT`              | 0x8E28 | 現在の時刻です。                                                   |
| `GPU_DISJOINT_EXT`           | 0x8FBB | GPU が分離操作を実行したかどうかを示す論理値です。                 |

詳細は {{domxref("EXT_disjoint_timer_query")}} を参照してください。

## 仕様書

{{Specifications}}

## 関連情報

- {{domxref("WebGLRenderingContext")}}
