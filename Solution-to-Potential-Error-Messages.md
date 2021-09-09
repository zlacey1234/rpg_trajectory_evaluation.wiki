# Assertion Errors:


# Syntax Errors:

1.  One common error is that if process of calculating the Error Metrics fails (usually through either the assertion for checking if the `<algorithm>_traj_<test number>_<dataset name>.bag` rosbag exists within the the `vio_datasets` directory or if the user terminates the program mid-calculation). This often results in the saved results located in `~/catkin_ws/src/rpg_trajectory_evaluation/results/<results directory name>/<platform>/<algorithm>/<platform>_<algorithm>_<Dataset>/<algorithm>-test-<test number>/saved_results/traj_est` which was likely corrupted (i.e., one of the saved YAML files is empty). 

Below is an example of the error message that may be seen in the command line. We can see that in this example, the `rovio-test-1` (for the `MH_01` Dataset) saved results is corrupted. The following error message states that `TypeError: 'NoneType' objects does not support item assignment`. This means that one of the YAML files that contains the saved results for `rovio-test-1` (i.e., `relative_error_statistics_32_2.yaml`) is empty as program terminated and failed to save the calculation. 


```
Saved relative error to ./results/av_euroc_vio_mono/arm/rovio/arm_rovio_MH_01/rovio-test-1/saved_results/traj_est/cached/cached_rel_err.pickle.
Traceback (most recent call last):
  File "scripts/av_analyze_vio_trajectories.py", line 1083, in <module>
    compute_odometry_error=need_odometry_error)
  File "/root/catkin_ws/src/rpg_trajectory_evaluation/scripts/analyze_trajectory_single.py", line 58, in analyze_multiple_trials
    traj.write_errors_to_yaml()
  File "/root/catkin_ws/src/rpg_trajectory_evaluation/scripts/../src/rpg_trajectory_evaluation/trajectory.py", line 323, in write_errors_to_yaml
    cur_err[et+'_stats'], label, dist_fn)
  File "/root/catkin_ws/src/rpg_trajectory_evaluation/scripts/../src/rpg_trajectory_evaluation/results_writer.py", line 34, in update_and_save_stats
    stats[label] = new_stats
TypeError: 'NoneType' object does not support item assignment
```

**Solution**
Within the Docker Container, the user must remove the corrupted YAML file and re-do the calculations to obtain valid saved_results YAML files. The easiest way to do this is to remove the `<algorithm>-test-<test number>` directory. 

In the command line:
```
cd ~/catkin_ws/src/rpg_trajectory_evaluation/results/<results directory name>/<platform>/<algorithm>/<platform>_<algorithm>_<Dataset>/
rm -r <algorithm>-test-<test number>
```

Then re-run the `av_analyze_vio_trajectories.py` Python Script
```
cd ~/catkin_ws/src/rpg_trajectory_evaluation
python3 scripts/av_analyze_vio_trajectories.py   av_euroc_vio_mono_config.yaml --output_dir=./results/av_euroc_vio_mono --results_dir=./results/av_euroc_vio_mono --platform arm --odometry_error_per_dataset --plot_trajectories --rmse_table --rmse_boxplot
```

2.  