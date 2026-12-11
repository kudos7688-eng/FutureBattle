Poly Haven 3Dモデル（遮蔽物・小物）

出典 https://polyhaven.com （各モデルのページは下表）。ライセンスはCC0 1.0（LICENSE.txt）。表記義務はないが作者を記録する。
取得：2026-12-11、api.polyhaven.com 経由で glTF 1k（テクスチャ1024px、JPG）。全ファイルをAPIのMD5と照合済み。
各フォルダの構成：`<id>_1k.gltf`、`<id>.bin`、`textures/`（diff＝基本色、nor_gl＝法線（OpenGL形式）、arm＝AO/粗さ/金属度）。

| id | 名前 | 作者 | ポリゴン数 | 寸法 mm（幅・奥・高の目安） | 用途候補 |
|---|---|---|---|---|---|
| [concrete_road_barrier](https://polyhaven.com/a/concrete_road_barrier) | Concrete Road Barrier | Amal Kumar | 80,776 | 1545×641×835 | 遮蔽（低い壁） |
| [concrete_road_barrier_02](https://polyhaven.com/a/concrete_road_barrier_02) | Concrete Road Barrier 02 | Amal Kumar | 42,578 | 1567×442×1112 | 遮蔽（高い壁） |
| [old_military_crate](https://polyhaven.com/a/old_military_crate) | Old Military Crate | Jack Mava | 10,476 | 1815×979×301 | 補給所・本拠地の飾り |
| [wooden_military_crate](https://polyhaven.com/a/wooden_military_crate) | Wooden Military Crate | Prabhjinder Singh | 22,986 | 1242×520×465 | 補給所・低い遮蔽 |
| [ammo_box](https://polyhaven.com/a/ammo_box) | Ammo Box | DanKit | 4,382 | 87×258×177 | 補給の目印 |
| [metal_jerrycan_green](https://polyhaven.com/a/metal_jerrycan_green) | Metal Jerrycan Green | Ulan Cabanilla | 9,636 | 374×171×501 | 小物 |
| [Barrel_01](https://polyhaven.com/a/Barrel_01) | Barrel_01 | Jorge Camacho | 2,682 | 563×563×880 | 小物・遮蔽 |
| [boulder_01](https://polyhaven.com/a/boulder_01) | Boulder 01 | Rico Cilliers | 123,976 | 1273×1831×1004 | 遮蔽（岩） |

注意
- ポリゴン数はPoly Havenの表記値。複数メッシュを含むモデルは、LOD分を含む可能性がある。バリアと岩は多いので、大量に置くならNaniteを有効にするか、LODを確認する。
- 法線はOpenGL形式（nor_gl）。UEはDirectX形式なので、取り込み時にテクスチャの「Flip Green Channel」を有効にする。
- 当たり判定は戦闘側の既存の簡易形状のままとし、見た目だけに使う想定。
- 状態：素材の配置のみ。UE（Interchange glTF）への取り込み・表示確認・性能確認は未実施。
