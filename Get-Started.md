# Get Started（准备工作）
在使用 Libro 的 packages 之前，需要先创建工作空间
``` bash
$ mkdir ~/libro_ws
$ cd ~/libro_ws
$ mkdir ./src
```
复制 Libro 的 packages 到 src 目录下，然后执行
```
$ rosdep install --from-paths src --ignore-src --rosdistro=melodic -y # ROS Melodic
$ rosdep install --from-paths src --ignore-src --rosdistro=kinetic -y # ROS Kinetic
$ catkin_make
```  
至此，完成了环境的搭建，使用方法请见 [Libro WIKI](https://github.com/df-club/libro/wiki)