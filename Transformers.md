`Pose` は各種の変換器/Transformerによって数値を代入され，アバタの動作を生成します．
変換器は入力に使用する情報の参照先によって大まかに3種類に分類されます．

- `PoseMapper`: 主に `ICameraRig` の情報を参照するもの
- `PoseRemapper`: `Pose` の情報を参照するもの
- `PoseMixer`: 複数の `Pose` の情報を参照するもの（→融合身体）