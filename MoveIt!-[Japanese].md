# MoveIt!関連ページ
* 前提
MoveIt!をインストールしておく．

```bash
sudo apt-get install ros-indigo-moveit-full
```

> 公式ページ MoveIt!  
> [http://moveit.ros.org/](http://moveit.ros.org/)

## MoveIt Setup Assistantを使ってSRDFを作成
MoveItのGUIツールを使う

```bash
roslaunch moveit_setup_assistant setup_assistant.launch
```

### URDFを読み込む

![img](.image/moveit/1.jpg)

「Load Files」を押す．

![img](.image/moveit/2.jpg)

### Self Collisionの設定
「Regenerate Default Collision Matrix」のボタン押すだけ

![img](.image/moveit/3.jpg)

### Virtual Joints
motomanは地面に固定されているので設定しなくていいです．

![img](.image/moveit/4.jpg)

### Planning Groups
`arm`グループとエンドエフェクタの`gripper`グループの2つに分けました．

![img](.image/moveit/5.jpg)

#### gripperのグループ作成

![img](.image/moveit/6.jpg)

![img](.image/moveit/7.jpg)

#### armのグループ作成
運動学ソルバーとして`kdl_kinematics_plugin/KDLKKinematicsPlugin`を使用．  
t軸(エンドエフェクタ)を除いた6自由度のアームとしてキネマティクスを解いてるっぽい（要確認）

![img](.image/moveit/8.png)

![img](.image/moveit/9.png)

#### 最後の確認
こんな感じでグループを作成しました．

![img](.image/moveit/10.png)

### Robot Poses
ロボットアームの初期姿勢を複数設定する．各関節角度が0度と設定する以外にべつの姿勢を設定してみる．

![img](.image/moveit/11.jpg)

![img](.image/moveit/12.jpg)

試しにロボットを畳んだ姿勢を登録してみた．

### End Effectors
グリッパーの名前(自由に名前をつける)，グループ名、親リンク、親グループの情報を入力する．

![img](.image/moveit/13.png)

### Passive Joints
受動関節はないので省略．

![img](.image/moveit/14.png)

### Generate Configuration Files
最後，自分のモデルをMoveIt!化したファイルを保存する．  
ファイル名は`motoman_sia5_moveit_config`としました．

![img](.image/moveit/15.png)

「Generate Package」を押して，保存が完了したら「Exit Setup Assistant」で終了させる．

## 動作確認

```bash
roslaunch motoman_sia5_moveit_config demo.launch
```

プランナを設定して...

![img](.image/moveit/rviz1.png)

自由に手をグリグリマウスで持っていって...  
実行！！

![img](.image/moveit/rviz2.png)

`Planned Path`の`Show Trail`のチェックを入れると軌跡が見れるっぽいです．

![img](.image/moveit/rviz3.png)

## Youtube

[![img](.image/moveit/youtube.png)](https://youtu.be/9YFVO9MdYrU)

## 今後の展望
* このモーションプランニング結果をどう実機やGazeboに持っていくのか勉強します．
* なにか障害物をおいて，その拘束がある状態でどうやってプランニングするのか
* 今後の展望に乞うご期待
