# Setup User Project

## Run in bash
``` bash
# setup project
git clone https://github.com/ll7/psaf1.git
ln -s ~/psaf1/psaf_ros/ ~/carla-ros-bridge/catkin_ws/src/
# build project
cd ~/carla-ros-bridge/catkin_ws
catkin_make
source ~/.bashrc
```

## Further Steps
1. Download the models using the link given in the file 'psaf_perception/models/download-link_for_weights.txt' and copy them to 'psaf_perception/models/'.



# Dependencies
### ROS Packages
``` bash
sudo apt-get install ros-noetic-move-base ros-noetic-teb-local-planner ros-noetic-costmap-converter ros-noetic-map-server ros-noetic-lanelet2 ros-noetic-cv-bridge ros-noetic-mrt-cmake-modules ros-noetic-navigation ros-noetic-derived-object-msgs
```

### Python Packages
``` bash
pip install simple-pid torch torchvision seaborn tqdm pandas pyyaml

# Zur Installation der externen Repositories (Commonroad):
# in: psaf1/psaf_ros/psaf_planning/external/commonroad-search/

cd ~/psaf1/psaf_ros/psaf_planning/external/
pip install -r requirements.txt
```