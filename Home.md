Welcome to the UR3_Touch-Avoidance wiki!
## Step 1: Open the ur gazebo
    roslaunch ur_gazebo ur3.launch

## Step 2: run the planning_execution code
    roslaunch ur3_moveit_config ur3_moveit_planning_execution.launch

##step 3: make the tip of ur3 move to a safely zone
    rosrun ur_test test_joint_node 

##step 4: make the tip of ur3
    rosrun ur_test test_cunstom_node
    rosrun ur_test test_force_node