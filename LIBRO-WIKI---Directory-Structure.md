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

