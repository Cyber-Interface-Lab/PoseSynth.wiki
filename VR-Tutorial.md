VR HMDを用いたシングルプレイで他のアバタと融合する方法について，step-by-stepで説明します．

ただし，このページではMeta Questシリーズを用いた場合について特に説明します．
他のVR HMDを用いる際は「OVR」を適宜読み替えて下さい．

1. Prefabs/OVR/Local CameraRig (OVR).prefabをシーン上に配置する．<br>
   Local CameraRigには `OVRLocalCameraRig` コンポーネントがアタッチされている．<br>
   このコンポーネントは `SimpleLocalCameraRig` 等と同様に扱えるようになっている．
2. Prefabs/OVR/Humanoid Mapped Pose (FinalIK, OVR).prefabをシーン上に配置する．
3. Humanoid Mapped Pose (FinalIK, OVR)の `VRIKMapper.CameraRig` に `OVRLocalCameraRig` をアタッチする．
4. Playモードに入る．

Humanoid Mapped Pose (FinalIK, OVR)を他のアバタのPoseと共に `PoseMixer.Poses` に追加することで，他のアバタと動作を融合できます．