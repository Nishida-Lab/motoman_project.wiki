# CHOMPとSTOMPの使い方
## 準備
この文章は，Ubuntu 14.04，ROS Indigo向けです．
CHOMPを使う場合，moveitを自分でビルドする必要があります（まだapt経由でインストールされるmoveitでは上手に動作しない）．

STOMPを使う場合，ROS-Iが開発しているindustrial_moveitを引っ張ってきてビルドする必要があります．
今回はどちらも導入するための手順をメモしておきます．

## build
`moveit`と`industrial_moveit`のソースをcloneしてくる．ビルドに必要な依存パッケージも同様にcloneしてきます．
`wstool`を本来使ってぜんぶ持ってくればいいのですが，今回はメモのためわざと自分で引っ張ってくるようなコマンドを書いておきます．

**これ以降の操作はmotoman_projectのインストール手順を終えたあとのことを書いています．**

### CHOMP

```bash
git clone https://github.com/ros-planning/moveit.git
cd moveit
git branch indigo-devel origin/indigo-devel
git checkout indigo-devel
```

```bash
git clone https://github.com/ros-planning/moveit_msgs.git
cd moveit_msgs
git branch indigo-devel origin/indigo-devel
git checkout indigo-devel
```

```bash
git clone https://github.com/ros-planning/moveit_resources.git
```

```bash
git clone https://github.com/ros-planning/srdfdom.git
cd srdfdom
git branch indigo-devel origin/indigo-devel
git checkout indigo-devel
```

### STOMP
最新版のmoveitの`moveit_experimental`とパッケージ名が競合するので削除したものを西田研究室でforkしているのでそれを持ってくる．

```bash
git clone https://github.com/Nishida-Lab/industrial_moveit.git
cd industrial_moveit
git branch delete_moveit_experimental origin/delete_moveit_experimental
git checkout delete_moveit_experimental
```

これで`catkin_make`するだけ．

## どこでプランナーを切り替えているか

`motoman_project/motoman_sia5_moveit_config/launch/move_group.launch`の46行目からの

```xml
  <!-- Planning Functionality -->
  <include ns="move_group" file="$(find motoman_sia5_moveit_config)/launch/planning_pipeline.launch.xml">
    <arg name="pipeline" value="$(arg planning_config)" />
    <arg name="ompl_config" value="$(arg ompl_config)" if="$(arg use_ompl)" />
    <arg name="use_ompl" value="$(arg use_ompl)"/>
  </include>
```

基本的に引数の`pipeline`に`ompl`or`stomp`or`chomp`の文字列を突っ込んでるだけ．

### その他の追加記述
`motoman_sia5_moveit_config/launch/chomp_planning_pipeline.launch.xml`と
`motoman_sia5_moveit_config/launch/stomp_planning_pipeline.launch.xml`を追加しています．
先ほどの`planning_pipeline.launch.xml`によって読みに行くファイルを変えています．

STOMPは追加の引数が必要なので
`motoman_project/motoman_sia5_moveit_config/launch/move_group.launch`の79行目にこれを追加しています．

```xml
<param name="collision_detector" value="IndustrialFCL" if="$(arg use_stomp)" />
```

## launchの仕方
motomanにD-handが装備されているモデルを例に示します．
いつもmoveitを利用するときにlaunchファイルである`motoman_project/motoman_moveit/launch/sia5_with_dhand_moveit_planning_execution.launch`を調整します．

```xml
<!-- Choose planner [ompl|chomp|stomp] -->
<arg name="planning_config" default="ompl"/>
<!-- If you choose ompl, "use_ompl" is true. -->
<arg name="use_ompl" default="true"/>
<!-- If you choose stomp, "use_stomp" is true. -->
<arg name="use_stomp" default="false"/>
```

2行目で`ompl`，`chomp`，`stomp`どれがいいかを書く．
もしomplを使うなら4行目を`true`に，それ以外のプランナーを使うなら`false`に．
もしstompを使うなら...同じ要領で調整してください．

これで設定は終了．

### CHOMPの注意点
issueに書いているので，エラーが起こった場合は確認してみてください．

> CHOMPプランナーにおけるFailed to call service get_planning_sceneについて  
> https://github.com/Nishida-Lab/motoman_project/issues/78

## スクリーンショット
### CHOMP
![img](.image/stomp_and_chomp/Planning_library_chomp.png)

### Movie
画像をクリックするとYoutubeに飛びます．

[![img](.image/stomp_and_chomp/CHOMP_motion_planner_test_with_Nishida_lab_motoman.png)](https://youtu.be/PTFhdzWlXxI)

## STOMP
![img](.image/stomp_and_chomp/Planning_library_stomp.png)

### Movie
画像をクリックするとYoutubeに飛びます．

[![img](.image/stomp_and_chomp/STOMP_motion_planner_test_with_real_sia5.png)](https://youtu.be/cZ9csLgWVAY)
