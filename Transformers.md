`Pose` は各種の変換器/Transformerによって数値を代入され，アバタの動作を生成します．
変換器は大まかに3種類に分類されます．

- `PoseMapper`: `Pose` 以外の情報（主に `ICameraRig` ）を参照するもの
- `PoseRemapper`: `Pose` の情報を参照するもの
- `PoseMixer`: 複数の `Pose` の情報を参照するもの（融合身体）