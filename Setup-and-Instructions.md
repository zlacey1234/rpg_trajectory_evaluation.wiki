# Summary
This page will explain the process of analyzing the results of the recorded rosbags of the Visual Inertial Odometry Algorithms accuracy performance on various rosbag recordings provided on the [EuRoC MAV Datasets](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets). 

The process of running the VIO algorithms on the ARM Architecture (SiSR2 Platform) via a Linux Computer or AV Laptop (Using LInux on a Virtual Machine) is documented on the [VIO Parameter Study on SiSR Instructions (996)](https://avwiki.avinc.com/pages/viewpage.action?pageId=621904272) AV Wiki Page.

# Important Notes from [VIO Parameter Study on SiSR Instructions (996)](https://avwiki.avinc.com/pages/viewpage.action?pageId=621904272) AV Wiki Page.

If you already know the primary process for running and recording the VIO algorithms on the ARM Architecture, the following are important to follow.

## Recording the Odometry Rosbag on ARM
Whenever you want to record a odometry rosbag, you should follow the following rosbag naming convention:

**`<algorithm>_traj_<test number>_<dataset name>`**

We record the odometry rosbag using the following command

**`rosbag record -O <algorithm>_traj_<test number>_<dataset name> <odometry rostopic name>`**

Example Recording Rosbag Commands:

```
cd ~/vio_datasets/
rosbag record -O rovio_traj_0_mh_01.bag /rovio/odometry
```

# Setting Up RPG Trajectory Evaluation

## Installation
This repository is written in python and tested in Ubuntu 16.04 and 18.04. 

**Dependencies:** These should be installed (included in the DockerFile)
*  **`numpy`**: Used for analysis
*  **`matplotlib`**: Used for plotting
*  **`colorama`**: Used for colored console output
*  **`PyYAML`**: Read yaml files
*  **`ruamel.yaml`**: Read yaml files
*  **`pandas`**: Used for DataFrame tables 

### Clone the Repository
1.  Make a Projects Directory and Clone the RPG Trajectory Evaluation Repository
```
mkdir ~/projects && cd ~/projects
git clone git@aimlgit.aerovironment.com:vba/rpg_trajectory_evaluation.git
```

2.  Make a VIO Datasets Directory in the Project Directory 
```
mkdir ~/projects/vio_datasets
```

**Note:** This VIO Datasets Directory is where you will place your Odometry Rosbags

3.  Place the Rosbags into the `vio_datasets` directory
  
## Running the RPG Trajectory Evaluation
1.  Build the Docker Container
```
cd ~/projects/rpg_trajectory_evaluation/docker/
./build-docker-rpg.sh
```

2.  Running the Docker Container
```
cd ~/projects/rpg_trajectory_evaluation/docker/
./run-docker.sh
```

3.  Within the Docker Container, do the following:

Source the catkin workspace
```
source ~/catkin_ws/devel/setup.bash
cd rpg_trajectory_evaluation
```

Run the Analyze VIO script
```
python3 scripts/av_analyze_vio_trajectories.py   av_euroc_vio_mono_config.yaml --output_dir=./results/av_euroc_vio_mono --results_dir=./results/av_euroc_vio_mono --platform arm --odometry_error_per_dataset --plot_trajectories --rmse_table --rmse_boxplot --compare_all_abs_errors
```


```
python3 scripts/analyze_vio_trajectories.py   vio_mono_config.yaml --output_dir=./results/vio_mono --results_dir=./results/vio_mono --platform arm --odometry_error_per_dataset --plot_trajectories --rmse_table --rmse_boxplot --compare_all_abs_errors
```