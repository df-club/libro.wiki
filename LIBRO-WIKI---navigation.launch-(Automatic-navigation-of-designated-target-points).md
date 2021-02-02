# LIBRO WIKI - navigation.launch (Automatic navigation of designated target points) 
## Overview
Libro 自动导航功能基于现有的地图（地图存放在 maps 文件夹，具体介绍请见 [LIBRO WIKI - Directory Structure](https://github.com/df-club/libro/wiki/LIBRO-WIKI---Directory-Structure)），使用 move_base 导航，AMCL 配合定位。当然，你需要在 RVIZ 中指定 Libro 的目标点
![Automatically-scanning-map-overview](https://github.com/df-club/libro/wiki/imgs/1.3-overview.png)
## Architecture
![Automatically-scanning-map-overview](https://github.com/df-club/libro/wiki/imgs/1.3-rosgraph.png)
## Usage
```bash
  $ roslaunch libro_model navigation.launch
```
在 RVIZ 中指定目标点
![Automatically-scanning-map-overview](https://github.com/df-club/libro/wiki/imgs/1.3-usage.png)