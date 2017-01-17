Welcome to the UR3_Touch-Avoidance wiki!
### Step 1: Open the ur gazebo
(打开ur3在gazebo的仿真环境)

    roslaunch ur_gazebo ur3.launch

### Step 2: run the planning_execution code
（运行轨迹规划模块）

    roslaunch ur3_moveit_config ur3_moveit_planning_execution.launch

###step 3: make the tip of ur3 move to the origin
（先让ur3的末端达自定义的一个到原点位置）

    rosrun ur_test test_joint_node 

###step 4: make the tip of ur3 move casually, and then, it will turn back to the origin
(运行整个工程的主程序) 

    rosrun ur_test test_cunstom_node
    rosrun ur_test test_force_node