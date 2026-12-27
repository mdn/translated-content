---
title: 三次元の衝突検出
slug: Games/Techniques/3D_collision_detection
l10n:
  sourceCommit: 1a0be468b9e7c88a09ea3438a81341c4f6a619a6
---

この記事では、三次元環境で衝突検出を実装するために使用されるさまざまなバウンディングボリューム技術の概要を説明します。続く記事では、特定の三次元ライブラリーでの実装を取り上げます。

## 座標軸に沿ったバウンディングボックス

二次元の衝突検出と同様に、「座標軸に沿ったバウンディングボックス」（Axis-Aligned Bounding Boxes、AABB）は、2 つのゲームエンティティが重複しているかどうかを判断する最も高速なアルゴリズムです。ゲームエンティティを回転しない（つまり座標軸に沿った）ボックスで包み、三次元座標空間におけるこれらのボックスの位置を確認して、重なっているかどうかを判定します。

![仮想的な長方形のボックスに包まれた、空間を浮遊する三次元の非正方形オブジェクト 2 つ。](screen_shot_2015-10-16_at_15.11.21.png)

「軸に沿った制約」があるのは、パフォーマンス上の理由からです。回転していない 2 つのボックスの間の重複領域は論理比較だけで確認できますが、回転したボックスでは追加の三角関数演算が必要となり、計算に時間がかかります。回転するエンティティがある場合、バウンディングボックスの寸法を変更してオブジェクトを包むようにするか、球などの回転に対して不変な別のバウンディングジオメトリーを使用できます。以下のアニメーション GIF は、回転するエンティティに合わせてサイズが変化する AABB の例です。ボックスは常に寸法を変えて、内部のエンティティにぴったりフィットします。

![回転する結び目を包む仮想的な長方形のボックスが、結び目の回転に合わせて縮小または拡大するアニメーション。ボックスは回転しません。](rotating_knot.gif)

> [!NOTE]
> この手法の実際の実装については、[Three.js を使用したバウンディングボリューム](/ja/docs/Games/Techniques/3D_collision_detection/Bounding_volume_collision_detection_with_THREE.js)の記事を確認してください。

### 点 対 AABB

点が AABB 内にあるかどうかを確認するのは非常に簡単です。各座標軸を個別に検討し、点の座標が AABB 内にあるかどうかを確認します。P<sub>x</sub>、P<sub>y</sub>、P<sub>z</sub> を点の座標、B<sub>minX</sub>–B<sub>maxX</sub>、B<sub>minY</sub>–B<sub>maxY</sub>、B<sub>minZ</sub>–B<sub>maxZ</sub> を AABB の各座標軸の範囲とすると、次の式を使用して、2 つのオブジェクト間で衝突が発生したかどうかを判定できます。

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>P</mi><mo>,</mo><mi>B</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><msub><mi>P</mi><mi>x</mi></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>X</mi></mrow></msub><mo>∧</mo><msub><mi>P</mi><mi>x</mi></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>X</mi></mrow></msub><mo stretchy="false">)</mo><mo>∧</mo><mo stretchy="false">(</mo><msub><mi>P</mi><mi>y</mi></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Y</mi></mrow></msub><mo>∧</mo><msub><mi>P</mi><mi>y</mi></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Y</mi></mrow></msub><mo stretchy="false">)</mo><mo>∧</mo><mo stretchy="false">(</mo><msub><mi>P</mi><mi>z</mi></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Z</mi></mrow></msub><mo>∧</mo><msub><mi>P</mi><mi>z</mi></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Z</mi></mrow></msub><mo stretchy="false">)</mo></mrow><annotation encoding="TeX">f(P, B)= (P_x \ge B_{minX} \wedge P_x \le B_{maxX}) \wedge (P_y \ge B_{minY} \wedge P_y \le B_{maxY}) \wedge (P_z \ge B_{minZ} \wedge P_z \le B_{maxZ})</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

または、JavaScript では、次のようになります。

```js
function isPointInsideAABB(point, box) {
  return (
    point.x >= box.minX &&
    point.x <= box.maxX &&
    point.y >= box.minY &&
    point.y <= box.maxY &&
    point.z >= box.minZ &&
    point.z <= box.maxZ
  );
}
```

### AABB 対 AABB

AABB が別の AABB と交差するかどうかの確認は、点のテストと同様です。ボックスの境界を使用して、座標軸ごとに 1 つのテストを実行します。次の図は、X 軸上で実行するテストを示しています。基本的には、A<sub>minX</sub>–A<sub>maxX</sub> と B<sub>minX</sub>–B<sub>maxX</sub> の範囲が重複しているかを確認します。

![A の右上隅が B の左下隅と重なる、2 つの長方形の手描き図。A の最大 x 座標が B の最小 x 座標より大きくなっています。](aabb_test.png)

数学的には、これは次のようになります。

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>A</mi><mo>,</mo><mi>B</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>X</mi></mrow></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>X</mi></mrow></msub><mo>∧</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>X</mi></mrow></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>X</mi></mrow></msub><mo stretchy="false">)</mo><mo>∧</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Y</mi></mrow></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Y</mi></mrow></msub><mo>∧</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Y</mi></mrow></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Y</mi></mrow></msub><mo stretchy="false">)</mo><mo>∧</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Z</mi></mrow></msub><mo>≤</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Z</mi></mrow></msub><mo>∧</mo><msub><mi>A</mi><mrow><mi>m</mi><mi>a</mi><mi>x</mi><mi>Z</mi></mrow></msub><mo>≥</mo><msub><mi>B</mi><mrow><mi>m</mi><mi>i</mi><mi>n</mi><mi>Z</mi></mrow></msub><mo stretchy="false">)</mo></mrow><annotation encoding="TeX">f(A, B) = (A_{minX} \le B_{maxX} \wedge A_{maxX} \ge B_{minX}) \wedge ( A_{minY} \le B_{maxY} \wedge A_{maxY} \ge B_{minY}) \wedge (A_{minZ} \le B_{maxZ} \wedge A_{maxZ} \ge B_{minZ})</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

そして、JavaScript では、これを使用します。

```js
function intersect(a, b) {
  return (
    a.minX <= b.maxX &&
    a.maxX >= b.minX &&
    a.minY <= b.maxY &&
    a.maxY >= b.minY &&
    a.minZ <= b.maxZ &&
    a.maxZ >= b.minZ
  );
}
```

## バウンディングスフィア

バウンディングスフィア（bounding spheres）を使用して衝突を検出することは、AABB よりも少し複雑ですが、テストはかなり高速です。球の主な利点は、回転に対して不変であることです。包まれたエンティティが回転しても、バウンディングスフィアは変わりません。主な欠点は、包むエンティティが実際に球形でない限り、バウンディングスフィアが適切な形状にならないことです。例えば、人をバウンディングスフィアで包むと誤検出が多くなるため、AABB の方が適しています。

### 点 対 球

球に点が含まれているかどうかを確認するには、点と球の中心との間の距離を計算します。この距離が球の半径以下の場合、点は球の内側にあります。

![デカルト座標系における球と点の二次元投影図。点は円の外側右下にあります。円の中心から点までの距離は D とラベル付けされた破線で示されます。円の中心から円周までの半径は R とラベル付けされた細い線で示されます。](point_vs_sphere.png)

2 つの点 _A_ と _B_ の間のユークリッド距離が <math><semantics><msqrt><mrow><mo stretchy="false">(</mo><msub><mi>A</mi><mi>x</mi></msub><mo>−</mo><msub><mi>B</mi><mi>x</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mi>y</mi></msub><mo>−</mo><msub><mi>B</mi><mi>y</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mi>z</mi></msub><mo>−</mo><msub><mi>B</mi><mi>z</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow></msqrt><annotation encoding="TeX">\sqrt{(A_x - B_x)^2 + (A_y - B_y)^2 + (A_z - B_z)^2}</annotation></semantics></math> であることを考慮すると、点対球の衝突検出の式は次のようになります。

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>P</mi><mo>,</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><msub><mi>S</mi><mrow><mi>r</mi><mi>a</mi><mi>d</mi><mi>i</mi><mi>u</mi><mi>s</mi></mrow></msub><mo>≥</mo><msqrt><mo stretchy="false">(</mo><msub><mi>P</mi><mi>x</mi></msub><mo>−</mo><msub><mi>S</mi><mi>x</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>P</mi><mi>y</mi></msub><mo>−</mo><msub><mi>S</mi><mi>y</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>P</mi><mi>z</mi></msub><mo>−</mo><msub><mi>S</mi><mi>z</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></msqrt></mrow><annotation encoding="TeX">f(P,S) = S_{radius} \ge \sqrt{(P_x - S_x)^2 + (P_y - S_y)^2 + (P_z - S_z)^2}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

または、JavaScript では、次のようになります。

```js
function isPointInsideSphere(point, sphere) {
  // Math.pow を呼び出すよりも高速であるため、乗算を使用しています
  const distance = Math.sqrt(
    (point.x - sphere.x) * (point.x - sphere.x) +
      (point.y - sphere.y) * (point.y - sphere.y) +
      (point.z - sphere.z) * (point.z - sphere.z),
  );
  return distance < sphere.radius;
}
```

> [!NOTE]
> 上記のコードでは平方根を計算するため、コストがかかる場合があります。効果的な最適化方法は、距離の 2 乗と半径の 2 乗を比較することです。最適化された式では、代わりに `distanceSqr < sphere.radius * sphere.radius` を使用します。

### 球 対 球

球対球のテストは、点対球のテストと似ています。球の中心間の距離が、それらの半径の合計以下であることを確認します。

![一部が重なっている 2 つの円の手描き図。大きさの異なる各円には、中心から円周までの明るい線があり、R とラベル付けされています。中心点を結ぶ点線には D とラベル付けされています。](sphere_vs_sphere.png)

数学的には、これは次のようになります。

<!-- prettier-ignore-start -->
<math display="block">
  <semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>A</mi><mo>,</mo><mi>B</mi><mo stretchy="false">)</mo><mo>=</mo><msqrt><mo stretchy="false">(</mo><msub><mi>A</mi><mi>x</mi></msub><mo>−</mo><msub><mi>B</mi><mi>x</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mi>y</mi></msub><mo>−</mo><msub><mi>B</mi><mi>y</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mo stretchy="false">(</mo><msub><mi>A</mi><mi>z</mi></msub><mo>−</mo><msub><mi>B</mi><mi>z</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></msqrt><mo>≤</mo><msub><mi>A</mi><mrow><mi>r</mi><mi>a</mi><mi>d</mi><mi>i</mi><mi>u</mi><mi>s</mi></mrow></msub><mo>+</mo><msub><mi>B</mi><mrow><mi>r</mi><mi>a</mi><mi>d</mi><mi>i</mi><mi>u</mi><mi>s</mi></mrow></msub></mrow><annotation encoding="TeX">f(A,B) = \sqrt{(A_x - B_x)^2 + (A_y - B_y)^2 + (A_z - B_z)^2} \le A_{radius} + B_{radius}</annotation></semantics>
</math>
<!-- prettier-ignore-end -->

または、JavaScript では、次のようになります。

```js
function intersect(sphere, other) {
  // Math.pow を呼び出すよりも高速であるため、乗算を使用しています
  const distance = Math.sqrt(
    (sphere.x - other.x) * (sphere.x - other.x) +
      (sphere.y - other.y) * (sphere.y - other.y) +
      (sphere.z - other.z) * (sphere.z - other.z),
  );
  return distance < sphere.radius + other.radius;
}
```

### 球 対 AABB

球と AABB が衝突しているかどうかのテストは少し複雑ですが、単純で高速です。論理的なアプローチは、AABB のすべての頂点を確認し、それぞれに対して点対球のテストを実行することです。ただし、すべての頂点をテストする必要はありません。AABB の「最も近い点」（必ずしも頂点とは限りません）と球の中心との間の距離を計算し、球の半径以下であるかどうかを確認するだけです。この値は、球の中心を AABB の境界にクランプすることで取得できます。

![円の上部と一部が重なっている四角形の手描き図。半径は R とラベル付けされた明るい線で示されています。距離線は円の中心から四角形の最も近い点まで伸びています。](sphere_vs_aabb.png)

JavaScript では、次のようにこのテストを行います。

```js
function intersect(sphere, box) {
  // クランプして球の中心からボックスの最も近い点を取得します
  const x = Math.max(box.minX, Math.min(sphere.x, box.maxX));
  const y = Math.max(box.minY, Math.min(sphere.y, box.maxY));
  const z = Math.max(box.minZ, Math.min(sphere.z, box.maxZ));

  // これは isPointInsideSphere と同じです
  const distance = Math.sqrt(
    (x - sphere.x) * (x - sphere.x) +
      (y - sphere.y) * (y - sphere.y) +
      (z - sphere.z) * (z - sphere.z),
  );

  return distance < sphere.radius;
}
```

## 物理エンジンの使用

三次元物理エンジンは衝突検出アルゴリズムを提供し、そのほとんどはバウンディングボリュームに基づいています。物理エンジンは、通常は視覚的な表現に対応する「物理的なボディ」を作成することで動作します。このボディには、速度、位置、回転、トルクなどのプロパティと、「物理的な形状」があります。この形状が、衝突検出の計算で考慮されます。

このような技術が実際に動作していることを確認できる[ライブ衝突検出デモ](https://mozdevs.github.io/gamedev-js-3d-aabb/physics.html)（[ソースコード](https://github.com/mozdevs/gamedev-js-3d-aabb)付き）を用意しました。これは、オープンソースの三次元物理エンジン [cannon.js](https://github.com/schteppe/cannon.js) を使用しています。

## 関連情報

MDN の関連記事

- [Three.js によるバウンディングボリューム衝突検出](/ja/docs/Games/Techniques/3D_collision_detection/Bounding_volume_collision_detection_with_THREE.js)
- [二次元衝突検出](/ja/docs/Games/Techniques/2D_collision_detection)

外部リソース

- Game Developer の[ゲームのための簡単な交点テスト](https://www.gamedeveloper.com/game-platforms/simple-intersection-tests-for-games)<sup>(英語)</sup>
- [バウンディングボリューム](https://en.wikipedia.org/wiki/Bounding_volume) - Wikipedia<sup>(英語)</sup>
