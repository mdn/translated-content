---
title: "ANGLE_instanced_arrays: drawElementsInstancedANGLE() メソッド"
short-title: drawElementsInstancedANGLE()
slug: Web/API/ANGLE_instanced_arrays/drawElementsInstancedANGLE
l10n:
  sourceCommit: dd898d5f2411a1743936097781268b5d649acdf9
---

{{APIRef("WebGL")}}{{AvailableInWorkers}}

**`ANGLE_instanced_arrays.drawElementsInstancedANGLE()`** は [WebGL API](/ja/docs/Web/API/WebGL_API) のメソッドで、配列データから、{{domxref("WebGLRenderingContext.drawElements()", "gl.drawElements()")}} メソッドと同様にプリミティブをレンダリングします。さらに、一連の要素の複数のインスタンスを実行することができます。

> [!NOTE]
> {{domxref("WebGL2RenderingContext", "WebGL2")}} を使用する場合、このメソッドは既定で {{domxref("WebGL2RenderingContext.drawElementsInstanced()", "gl.drawElementsInstanced()")}} として利用できます。

## 構文

```js-nolint
drawElementsInstancedANGLE(mode, count, type, offset, primcount)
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

- `count`
  - : レンダリングする要素の数を指定する {{domxref("WebGL_API/Types", "GLsizei")}}。
- `type`
  - : 要素配列バッファー内の値の型を指定する {{domxref("WebGL_API/Types", "GLenum")}}。許可されている値は次のとおりです。
    - `gl.UNSIGNED_BYTE`
    - `gl.UNSIGNED_SHORT`
    - {{domxref("OES_element_index_uint")}} 拡張機能を使用する場合は `gl.UNSIGNED_INT`

- `offset`
  - : 要素配列バッファー内のオフセットを指定する {{domxref("WebGL_API/Types", "GLintptr")}}。指定した `type` のサイズの有効な倍数でなければなりません。
- `primcount`
  - : 実行する要素のセットのインスタンス数を指定する {{domxref("WebGL_API/Types", "GLsizei")}}。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `mode` が許可された値のいずれでもない場合、`gl.INVALID_ENUM` エラーが発生します。
- `offset` が指定した型のサイズの有効な倍数でない場合、`gl.INVALID_OPERATION` エラーが発生します。
- `count` または `primcount` が負の場合、`gl.INVALID_VALUE` エラーが発生します。

## 例

```js
const ext = gl.getExtension("ANGLE_instanced_arrays");
ext.drawElementsInstancedANGLE(gl.POINTS, 2, gl.UNSIGNED_SHORT, 0, 4);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ANGLE_instanced_arrays.drawArraysInstancedANGLE()", "ext.drawArraysInstancedANGLE()")}}
- {{domxref("ANGLE_instanced_arrays.vertexAttribDivisorANGLE()", "ext.vertexAttribDivisorANGLE()")}}
- {{domxref("WebGLRenderingContext.drawArrays()")}}
- {{domxref("WebGLRenderingContext.drawElements()")}}
- {{domxref("WebGL2RenderingContext.drawArraysInstanced()")}}
- {{domxref("WebGL2RenderingContext.drawElementsInstanced()")}}
- {{domxref("WebGL2RenderingContext.vertexAttribDivisor()")}}
- {{domxref("WEBGL_multi_draw.multiDrawElementsInstancedWEBGL()")}}
