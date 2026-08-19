 
activate ros2_rl python env inside FastaDog_ws/ros2_rl
    
     source ../FastaDog_ws/ros2_ws/setup_pc.sh
     python3 run_collection_quadruped_ros2.py  (only use trajectory)

run optimization:

    python3 sysid_mujoco/my_fit.py --chunk-size 500 --identify-link-mass --identify-center-of-mass --identify-inertia-tensor

evaluation:

     python3 sysid_mujoco/eval_fit.py