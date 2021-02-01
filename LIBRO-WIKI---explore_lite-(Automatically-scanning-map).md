# LIBRO WIKI - explore_lite (Automatically scanning map)
## Overview
Libro 自动建图的功能主要基于 [explore_lite](http://wiki.ros.org/explore_lite) 开发，explore_lite 主要基于贪婪算法扩张地图，并且通过 move_base 规划路径，与 gmapping 配合建图。

![Automatically-scanning-map-overview](https://github.com/df-club/libro/wiki/imgs/1.1-overview.png)
## Architecture
![Automatically-scanning-map-rosgraph](https://github.com/df-club/libro/wiki/imgs/1.1-rosgraph.png)
这张图片很好地展示了各个 node 以及各个 topic 之间的相互关系。

## Save the map

若要保存刚刚建成的地图，需要新建终端，并使用以下命令，-f 后面连接保存路径

```bash
  $ rosrun map_server map_saver -f  ~/libro_ws/src/libro_model/maps
```

