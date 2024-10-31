PoseSynthを用いた融合身体の実装の基本について、step-by-stepで説明します．

0. 新しいSceneを作成し，床オブジェクト等の追加してバーチャル環境を作成する．
1. Prefabs/Humanoid Pose.prefabを3つSceneに配置する（以下A，B，C）．
2. Cに `PoseMixer` コンポーネントをアタッチする．
3. Cの `PoseMixer.Poses` にAとBを追加する．
4. Cの `PoseMixer.MixedBoneGroups` に関節グループごとにまとめられたスライダが追加されていることを確認する．<br>
   以下ではこのスライダの値を変更するとAとBとの融合割合を関節グループごとに変更できる．
5. PlayボタンをクリックしてPlayモードに入る．
6. `PoseMixer` のGUIがGameビューに表示されることを確認する．<br>
   GUIのスライダの仕様は上記 `PoseMixer.MixedBoneGroups` のスライダと同様である．
7. AとBの関節の姿勢をSceneビューやInspectorビュー等で変更すると，Cの関節の姿勢も変更されることを確認する．
8. GUIのスライダを操作するとCの関節の姿勢が変更されることを確認する．

```mermaid
graph LR
PoseA -->|3.で入力として追加| PoseMixer
PoseB -->|3.で入力として追加| PoseMixer
PoseMixer -->|出力| PoseC


PoseA(("Pose A"))
PoseB(("Pose B"))
PoseC(("Pose C"))
PoseMixer["PoseMixer"]
```