# LIBRO（图书管理机器人） WIKI
## 简介
### 支持平台
Libro (Library Robot) 主要基于 ROS Melodic 开发，但是理论上可以在 Kinetic 上运行，因此认定 Libro 的支持平台有 **Melodic** 和 **Kinetic**。
### 项目构成
Libro 项目共含有 2 个有效包 —— libro_model 和 explore_lite（需要说明的是，libro_model 依赖 explore_lite），其中 explore_lite 引用自现有的 package [explore_lite](http://wiki.ros.org/explore_lite)，特此说明。
## 详细介绍（在使用如下功能之前，需要先进行[准备工作](https://github.com/df-club/libro/wiki/Get-Started)）
### 结构介绍
Libro_team 主要开发了 libro_model 功能包，所以 LIBRO WIKI 仅介绍 libro_model package 的结构。
libro_model 功能包包括 config,launch,maps,rviz,,scripts,urdf,world 文件夹，以及功能包配置文件，具体介绍请见 [LIBRO WIKI - Directory Structure](https://github.com/df-club/libro/wiki/LIBRO-WIKI---Directory-Structure)
### 功能介绍
目前共有如下功能（launch 单层文件夹下的每个 launch 文件都可视为独立的功能）
#### 自动建图（rrt.launch）
##### 介绍
  自动建图主要依赖 explore_lite，由 AMCL 定位，move_base 导航，当执行该 launch 文件时，将自动对目前的环境进行建图，需要手动保存，更多详细信息请见 [LIBRO WIKI - explore_lite (Automatically scanning map)](https://github.com/df-club/libro/wiki/LIBRO-WIKI---explore_lite-(Automatically-scanning-map))
##### 使用
```bash
  $ roslaunch libro_model rrt.launch
```
#### 手动建图（slam.launch）
##### 介绍
Libro 自动建图的功能主要基于gmapping开发，可以看作是自动建图的基础，自动建图的前身，主要分为建图（slam.launch）和键盘控制（libro_teleop.py）两部分，更多详细信息请见 [LIBRO WIKI - slam.launch (Manually control the robot to scan the map)](https://github.com/df-club/libro/wiki/LIBRO-WIKI---slam.lauch-(Manually-control-the-robot-to-scan-the-map))
##### 使用
```bash
  $ roslaunch libro_model slam.launch
  $ rosrun libro_model libro_teleop.py
```
#### 自动导航（navigation.launch）
##### 介绍
Libro 自动导航功能基于现有的地图（地图存放在 maps 文件夹，具体介绍请见 [LIBRO WIKI - Directory Structure](https://github.com/df-club/libro/wiki/LIBRO-WIKI---Directory-Structure)），使用 move_base 导航，AMCL 配合定位。当然，你需要在 RVIZ 中指定 Libro 的目标点，更多详细信息请见 [LIBRO WIKI - navigation.launch (Automatic navigation of designated target points)](https://github.com/df-club/libro/wiki/LIBRO-WIKI---navigation.launch-(Automatic-navigation-of-designated-target-points))
##### 使用
```bash
  $ roslaunch libro_model navigation.launch
```
具体使用说明请见 [LIBRO WIKI - navigation.launch (Automatic navigation of designated target points)](https://github.com/df-club/libro/wiki/LIBRO-WIKI---navigation.launch-(Automatic-navigation-of-designated-target-points))