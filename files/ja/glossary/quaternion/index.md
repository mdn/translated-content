---
title: Quaternion (四元数)
slug: Glossary/Quaternion
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**四元数**は、2 つの三次元ベクトルの商であり、三次元グラフィックや加速度計を基にしたセンサーで、向きや回転のデータを表すために使用されます。

数学における四元数はこれよりも複雑ですが、例えば {{Glossary("WebGL")}} や [WebXR](/ja/docs/Web/API/WebXR_Device_API) を使用して回転を表現する**単位四元数**（または**回転四元数**）は、三次元の点と同じ構文で表されます。そのため、{{domxref("DOMPoint")}}（または {{domxref("DOMPointReadOnly")}}）型を使って四元数を格納します。

## 関連情報

- [Quaternions and spatial rotation](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation)<sup>(英語)</sup>
- [四元数](https://ja.wikipedia.org/wiki/四元数)
- {{domxref("XRRigidTransform.orientation")}}（WebXR Device API リファレンス）
