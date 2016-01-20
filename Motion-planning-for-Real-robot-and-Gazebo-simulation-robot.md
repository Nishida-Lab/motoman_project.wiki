# 前提条件
そもそもurdfに何種類化ある。
- sia5 だけ
- sia5 + 台
- sia5 + 台 + ジャミグリ
- sia5 + 台 + ジャミグリ + kinectv2
西田件では、一番最後の全部のせurdfをlaunchすることにしている。
# Gazeboモデルのlaunch
### 大まかな仕組み
Gazeboモデルでは、いくつかの重要なnodeをlaunchしている。
1. gzserver + gzclient
   所謂Gazebo
2. ros_controller
   motomanでは、`JointPositionController` と `JointTrajectoryController` を用意しているが、  
   実機を動かすときに`JointTrajectory`メッセージを使っているので、Gazeboモデルでも後者のコントローラを使用している。
### 具体的なlaunch手段
1. Gazeboの立ち上げ
   ```bash
   roslaunch motoman_gazebo motoman_nishida_lab.launch
   ```
2. MoveItの立ち上げ
   ```bash
   roslaunch motoman_sia5_moveit_config moveit_planning_execution.launch
   ```
   
以上でプランニングで遊べるようになります。
# 実機モデルのlaunch
### 大まかな仕組み
[Issue](https://github.com/Nishida-Lab/motoman_project/issues/46)にて森てぅーさんと話してるのでそこ見てください。
### 具体的なlaunch手段
1. motomanを動かしているコントロールPCと通信を開始するためのlaunch
   ```bash
   roslaunch motoman_control sia5_nishida_lab_streaming.launch
   ```
2. `FollowJointTrajectory`のactionメッセージを`JointTrajectory`のtopicメッセージにrepublishしてくれるlaunch
   ```bash
   roslaunch motoman_control sia5_real_control.launch
   ```
3. Moveitの立ち上げ
   ```bash
   roslaunch motoman_sia5_moveit_config moveit_planning_execution.launch
   ```
以上で実機を使ったプランニングで遊べるようになります。