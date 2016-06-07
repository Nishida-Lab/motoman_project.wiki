# コマンドチートシート
## サーバー側

```bash
rosaddress server
roslaunch motoman_control sia5_with_dhand_and_multi_kinect_streaming.launch
roslaunch motoman_control sia5_real_control.launch 
roslaunch motoman_point_cloud kinect_cloud_merger.launch 
roslaunch motoman_moveit sia5_with_dhand_and_multi_kinect_moveit_planning_execution.launch
```

## クライアント側

```bash
rosaddress client 192.168.12.100
roslaunch kinect2_bridge kinect2_bridge.launch base_name:=kinect_first
# roslaunch kinect2_bridge kinect2_bridge.launch base_name:=kinect_second
roslaunch motoman_point_cloud kinect_downsampler.launch
```

![img](.image/cheatsheet/concept.png)

## キャリブレーション
### サーバー側
```bash
source Workspace/ROS/motoman_ws/src/motoman_project/scripts/rosaddress.bash 
rosaddress server
roslaunch motoman_control sia5_with_jamming_streaming.launch 
roslaunch motoman_control sia5_real_control.launch
rosrun motoman_point_cloud tf_interactive_marker.py base_link kinect_first 0.8863 -0.7398 0.7912 0.0 0.5061 1.9897
# motoman_description/robots/sia5/sia5_with_dhand_and_multi_kinect.urdf.xacroの16行目から
```

### クライアント側
```bash
roslaunch kinect2_bridge kinect2_bridge.launch base_name:=kinect_first
```

[![img](.image/cheatsheet/calib.png)](https://youtu.be/wyQ0_aFtfak)

## クラスタリング
Kinectを立ち上げた状態で

```bash
roslaunch motoman_euclidean_cluster euclidean_cluster.launch 
```

![img](.image/cheatsheet/clustering.png)

## ケーブルにかかった点群を消す
`merged_cloud`をsubscribe

```bash
roslaunch motoman_cable_removal motoman_cable_removal.launch 
```

![img](.image/cheatsheet/cable.png)