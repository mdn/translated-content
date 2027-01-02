---
title: "ANGLE_instanced_arrays: vertexAttribDivisorANGLE() メソッド"
short-title: vertexAttribDivisorANGLE()
slug: Web/API/ANGLE_instanced_arrays/vertexAttribDivisorANGLE
l10n:
  sourceCommit: dd898d5f2411a1743936097781268b5d649acdf9
---

{{APIRef("WebGL")}}{{AvailableInWorkers}}

**ANGLE_instanced_arrays.vertexAttribDivisorANGLE()** は [WebGL API](/ja/docs/Web/API/WebGL_API) のメソッドで、{{domxref("ANGLE_instanced_arrays.drawArraysInstancedANGLE()", "ext.drawArraysInstancedANGLE()")}} および {{domxref("ANGLE_instanced_arrays.drawElementsInstancedANGLE()", "ext.drawElementsInstancedANGLE()")}} を使用してプリミティブの複数のインスタンスをレンダリングする際に、一般頂点属性が進む速度を変更します。

> [!NOTE]
> {{domxref("WebGL2RenderingContext", "WebGL2")}} を使用する場合、このメソッドは既定で {{domxref("WebGL2RenderingContext.vertexAttribDivisor()", "gl.vertexAttribDivisor()")}} として利用できます。

## 構文

```js-nolint
vertexAttribDivisorANGLE(index, divisor)
```

### 引数

- `index`
  - : 一般頂点属性のインデックスを指定する {{domxref("WebGL_API/Types", "GLuint")}}。
- `divisor`
  - : 一般属性の更新の間を何インスタンス進むかを指定する {{domxref("WebGL_API/Types", "GLuint")}}。

### 返値

なし ({{jsxref("undefined")}})。

## 例

```js
const ext = gl.getExtension("ANGLE_instanced_arrays");
ext.vertexAttribDivisorANGLE(0, 2);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ANGLE_instanced_arrays.drawArraysInstancedANGLE()", "ext.drawArraysInstancedANGLE()")}}
- {{domxref("ANGLE_instanced_arrays.drawElementsInstancedANGLE()", "ext.drawElementsInstancedANGLE()")}}
- {{domxref("WebGLRenderingContext.drawArrays()")}}
- {{domxref("WebGLRenderingContext.drawElements()")}}
- {{domxref("WebGL2RenderingContext.drawArraysInstanced()")}}
- {{domxref("WebGL2RenderingContext.drawElementsInstanced()")}}
- {{domxref("WebGL2RenderingContext.vertexAttribDivisor()")}}
