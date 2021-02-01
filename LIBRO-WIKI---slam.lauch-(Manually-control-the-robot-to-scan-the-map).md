# LIBRO WIKI - slam.launch (Manually control the robot to scan the map)
## Overview
Libro 自动建图的功能主要基于gmapping开发，可以看作是自动建图的基础，自动建图的前身，主要分为建图（slam.launch）和键盘控制（libro_teleop.py）两部分

## Architecture
![Manually-control-the-robot-to-scan-the-map-rosgraph](https://github.com/df-club/libro/wiki/imgs/1.2-rosgraph.png)
Nodes/Topics (all) relation chart

## Setup

启动 gmpping、rviz、gazebo 等 node
```bash
  $ roslaunch libro_model slam.launch
```
启动键盘控制
```bash
  $ rosrun libro_model libro_teleop.py
```

## Save the map

若要保存刚刚建成的地图，需要新建终端，并使用以下命令，-f 后面连接保存路径

```bash
  $ rosrun map_server map_saver -f  ~/libro_ws/src/libro_model/maps
```
