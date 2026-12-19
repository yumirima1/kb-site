# 考察箱の町　香澄坂の大通り

## 測量データと利用条件

出典　[3D都市モデル（Project PLATEAU）千代田区（2025年度）](https://www.geospatial.jp/ckan/dataset/plateau-13101-chiyoda-ku-2025)（国土交通省、東京都）を加工して作成。
[PLATEAUサイトポリシー](https://www.mlit.go.jp/plateau/site-policy/)の「3. コンテンツの利用」に従い、[公共データ利用規約 第1.0版](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0)を適用。架空の町への再配置・作図・着色は考察箱によるものです。

- [配布目録](https://www.geospatial.jp/ckan/api/3/action/package_show?id=plateau-13101-chiyoda-ku-2025)で製品仕様V5の建築物LOD0・1・2.0（CityGML、3D Tiles）、道路LOD1・2・3.0（CityGML、MVT、3D Tiles）を確認。
- [CityGML](https://assets.cms.plateau.reearth.io/assets/d1/e11ec4-3ad6-4923-a441-32cbd7455dee/13101_chiyoda-ku_pref_2025_citygml_1_op.zip)のメッシュ53394631、53394641の建築物と道路を参照。53394631に外観用JPEGとRGBテクスチャの定義がある。店先や看板に原画像、実在の店舗名、ロゴは使用していない。
- 都道437号、北緯35.699度・東経139.7713度付近。道路 tran_86d956e5-7828-421d-a213-ea2e56c61aa4 のLOD1外周の短辺約36.8 mを36 mに丸め、元の町の東西軸に回転。間口を揃え、脇道と建物を移動。敷地をまたぐ場合は統合・分割。一部の高さと、内装、外装、道路の詳細、架空の名称は独自設計。
- 建物高さにはLOD1立体の最高点と最低点の差を使用。北側の参照元は建物ID先頭の 03b6a56、4c7bed0、89f26bf、b6e48ef、0665e08、05ea839、b8b4d1b、ccbc1a1。南側は 5e64bf3、d7c5394、6763c7b、37ecab8、c4e35e9、600c556、08e157b、c21ec12。17.5 mの棟は補間。元データの保存先はGit管理外の tmp/town-source/。

## テクスチャ

[Poly Haven](https://polyhaven.com/license) の次の素材を [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) に基づき使用。WebPに変換し、明るさと解像度を調整。

|素材|用途|
|---|---|
|[Asphalt 02](https://polyhaven.com/a/asphalt_02)|車道|
|[Pavement 04](https://polyhaven.com/a/pavement_04)|歩道|
|[Concrete Wall 007](https://polyhaven.com/a/concrete_wall_007)|外壁と店内の壁|
|[Kloofendal 48d Partly Cloudy Pure Sky](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky)|空の雲|

ロボット、書店、街路設備、車、樹木、看板と残りの表面は本プロジェクトで生成。看板は端末のフォントで描画。フォントファイルの追加配布なし。

## 香澄坂の周辺街区と地形

上記2メッシュの道路形状を参考に、都道437号沿いの格子状の街区、斜めの分岐、川沿いの曲がりを図化した。元の100 mの街区と出入口に合わせて回転・簡略化・移設している。周辺の店、公園、水際、駅と地下鉄は架空。

道路LOD3の路面356件から高さを取得。東経139.771度、北緯35.699度を基準に東・南をメートル換算し、東へ27 m、南へ9 m移動した地点を原点に、ほぼ南向きに町の +X を取った。50 m間隔で周辺（東西・南北それぞれ±40 m）の高さの中央値を求め、空白は近隣値で補間。基準高3.2 mを引き、区画間を双線形補間する。初期街区の敷居は水平に保つ。道路と標高の数値は `src/components/observer-room/city/survey.ts` に収録。

## 再生成

リポジトリ直下で npm ci の後、以下を実行。Blender 5.1.2とNode.js 24を使用。GLBはメートル、Yが上、+Zが南。道路の計測結果はスクリプトに保持しているため元のZIPは不要。

```sh
blender -b --factory-startup --python-exit-code 1 -P scripts/blender/make-city.py
blender -b --factory-startup --python-exit-code 1 -P scripts/blender/make-robot.py
node scripts/blender/town-textures.mjs
```

町のモデルと当たり判定は town/、ロボットは robot.glb に出力。WebPは町の表示時に同じフォルダから読み込む。
