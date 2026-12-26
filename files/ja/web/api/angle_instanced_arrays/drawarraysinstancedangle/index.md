---
title: "ANGLE_instanced_arrays: drawArraysInstancedANGLE() メソッド"
short-title: drawArraysInstancedANGLE()
slug: Web/API/ANGLE_instanced_arrays/drawArraysInstancedANGLE
l10n:
  sourceCommit: dd898d5f2411a1743936097781268b5d649acdf9
---

{{APIRef("WebGL")}}{{AvailableInWorkers}}

**`ANGLE_instanced_arrays.drawArraysInstancedANGLE()`** は [WebGL API](/ja/docs/Web/API/WebGL_API) のメソッドで、配列データから、{{domxref("WebGLRenderingContext.drawArrays()", "gl.drawArrays()")}} メソッドと同様にプリミティブをレンダリングします。さらに、要素の範囲の複数のインスタンスを実行することができます。

> [!NOTE]
> {{domxref("WebGL2RenderingContext", "WebGL2")}} を使用する場合、このメソッドは既定で {{domxref("WebGL2RenderingContext.drawArraysInstanced()", "gl.drawArraysInstanced()")}} として利用できます。

## 構文

```js-nolint
drawArraysInstancedANGLE(mode, first, count, primcount)
```

### 引数

- `mode`
  - : レンダリングするプリミティブの型を指定する {{domxref("WebGL_API/Types", "GLenum")}}。許可されている値は次のとおりです。
    - `gl.POINTS`: 単一の点を描画します。
    - `gl.LINE_STRIP`: 次の頂点まで直線を描画します。
    - `gl.LINE_LOOP`: 次の頂点まで直線を描画し、最後の頂点から最初の頂点に接続します。
    - `gl.LINES`: 頂点のペア間に線を描画します。
    - [`gl.TRIANGLE_STRIP`](https://en.wikipedia.org/wiki/Triangle_strip)<sup>(英語)</sup>
    - [`gl.TRIANGLE_FAN`](https://en.wikipedia.org/wiki/Triangle_fan)<sup>(英語)</sup>
    - `gl.TRIANGLES`: 3 つの頂点のグループから三角形を描画します。

- `first`
  - : ベクトル点の配列における開始インデックスを指定する {{domxref("WebGL_API/Types", "GLint")}}。
- `count`
  - : レンダリングするインデックスの数を指定する {{domxref("WebGL_API/Types", "GLsizei")}}。
- `primcount`
  - : 実行する要素の範囲のインスタンス数を指定する {{domxref("WebGL_API/Types", "GLsizei")}}。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `mode` が許可された値のいずれでもない場合、`gl.INVALID_ENUM` エラーが発生します。
- `first`、`count`、`primcount` が負の場合、`gl.INVALID_VALUE` エラーが発生します。
- `gl.CURRENT_PROGRAM` が [`null`](/ja/docs/Web/JavaScript/Reference/Operators/null) の場合、`gl.INVALID_OPERATION` エラーが発生します。

## 例

```js
const ext = gl.getExtension("ANGLE_instanced_arrays");
ext.drawArraysInstancedANGLE(gl.POINTS, 0, 8, 4);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ANGLE_instanced_arrays.drawElementsInstancedANGLE()", "ext.drawElementsInstancedANGLE()")}}
- {{domxref("ANGLE_instanced_arrays.vertexAttribDivisorANGLE()", "ext.vertexAttribDivisorANGLE()")}}
- {{domxref("WebGLRenderingContext.drawArrays()")}}
- {{domxref("WebGLRenderingContext.drawElements()")}}
- {{domxref("WebGL2RenderingContext.drawArraysInstanced()")}}
- {{domxref("WebGL2RenderingContext.drawElementsInstanced()")}}
- {{domxref("WebGL2RenderingContext.vertexAttribDivisor()")}}
- {{domxref("WEBGL_multi_draw.multiDrawArraysInstancedWEBGL()")}}
