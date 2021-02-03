# LIBRO WIKI - Directory Structure

## Tree

.
├── CMakeLists.txt  
├── config  
│   ├── global_costmap_params.yaml  
│   ├── global_planner_params.yaml  
│   ├── libro_control.yaml  
│   ├── local_costmap_params.yaml  
│   ├── local_planner_params.yaml  
│   ├── move_base_params.yaml  
│   └── navfn_global_planner_params.yaml  
├── launch  
│   ├── include  
│   │   ├── amcl.launch  
│   │   ├── gazebo_show.launch  
│   │   ├── gazebo_world.launch  
│   │   ├── gmapping.launch  
│   │   ├── libro_spawn.launch  
│   │   ├── move_base.launch  
│   │   └── rviz_show.launch  
│   ├── navigation.launch  
│   ├── rrt  
│   │   ├── amcl.launch  
│   │   ├── config  
│   │   │   ├── global_costmap_params.yaml  
│   │   │   ├── global_planner_params.yaml  
│   │   │   ├── local_costmap_params.yaml  
│   │   │   ├── local_planner_params.yaml  
│   │   │   └── move_base_params.yaml  
│   │   └── move_base.launch  
│   ├── rrt.launch  
│   └── slam.launch  
├── maps  
│   ├── mzlibrary.pgm  
│   └── mzlibrary.yaml  
├── package.xml  
├── rviz  
│   ├── nav.rviz  
│   ├── rrt.rviz   
│   └── slam.rviz  
├── scripts  
│   └── libro_teleop.py  
├── urdf  
│   ├── libro.gazebo  
│   ├── libro_main.xacro   
│   ├── libro_model.urdf.xacro  
│   └── meshes  
│       ├── base_link.STL  
│       ├── left_front_wheel_link.STL  
│       ├── left_rear_wheel_link.STL  
│       ├── lidar_underframe_link.STL  
│       ├── right_front_wheel_link.STL  
│       ├── right_rear_wheel_link.STL  
│       └── ydlidar_link.STL  
└── worlds  
    ├── models  
    │   └── mz_library  
    │       ├── meshes  
    │       │   ├── bookshelf_wood.jpg  
    │       │   ├── green_leather.jpg  
    │       │   ├── library.dae  
    │       │   ├── table_wood.jpg  
    │       │   └── wood.jpg  
    │       ├── model.config  
    │       └── model.sdf  
    └── mz_library.world 

## Detailed introduction

### config
config 文件夹中存放的是 move_base 以及 libro_control 部分相关的配置。其中， global_costmap_params.yaml，global_planner_params.yaml， local_costmap_params.yaml，local_planner_params.yaml， move_base_params.yaml 五个文件为 move_base 相关参数配置，global_costmap_params 与 local_costmap_params 为 costmap 相关参数。
### launch 
launch 文件夹中存放相关 launch 文件（具体请见 Libro WIKI 条目下的相关介绍），rrt 文件夹下存放自动建图所需要的 move_base 与 amcl 的相关依赖，include 文件夹下存放各个基本功能，为 launch 一级目录下的 launch 文件所引用。
### maps
maps 文件夹存放最新的地图文件和配置，地图文件使用 explore_lite 建图后保存。
### rviz
rviz 文件夹存放各个场景下不同的 rviz 界面配置文件，被 launch 文件夹一级目录下的文件引用。
### scripts
scripts 文件夹存放有关键盘控制的 python 文件，使用键盘控制时运行。
### urdf
urdf 文件夹存放 LIBRO 的模型描述文件，gazebo 后缀文件为 gazebo 仿真中的相关插件和配置，meshes 文件夹存放 xacro 文件引用的模型文件。
### worlds
worlds 文件夹存放 gazebo 仿真时的环境 (world) 文件，其中 models 文件夹为相关引用。
### package.xml