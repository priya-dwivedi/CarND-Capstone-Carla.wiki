Welcome to the CarND-Capstone wiki!


# Team - Fast and Furious

## Team Members
* Priya Dwivedi (Team Lead)
* Li Ma
* Raghu Ramarao
* Shahid Siddiqui
* Timothy Tobey

## Team Best Practices
* Set weekly milestones for every member on the Projects tab
* Divide up the project into tasks and assign 1-2 members per task. Sometimes 2 people working on the same area leads to more conversations and quicker moving forward as ideas can be discussed and cross-checked
* Let people work at their own pace - some work on weekdays, other prefer weekends
* Decide dates for next check -ins

## Project Key Tasks
1. Work on waypoint updater
2. Work on Traffic Light detector
3. Work on DBW (drive by wire) controller
4. Keep track of safety, documentation, testing and act as project manager 


## Suggested Order of Project Development
Because you will be writing code across several packages with some nodes depending on messages published by other nodes, we suggest completing the project in the following order:

1. Waypoint Updater Node (Partial): Complete a partial waypoint updater which subscribes to /base_waypoints and /current_pose and publishes to /final_waypoints.
2. DBW Node: Once your waypoint updater is publishing /final_waypoints, the waypoint_follower node will start publishing messages to the/twist_cmd topic. At this point, you have everything needed to build the dbw_node. After completing this step, the car should drive in the simulator, ignoring the traffic lights.
3. Traffic Light Detection: This can be split into 2 parts:
* Detection: Detect the traffic light and its color from the /camera/image_raw. The topic /vehicle/traffic_lights contains the exact location and status of all traffic lights in simulator, so you can test your output.
* Waypoint publishing: Once you have correctly identified the traffic light and determined its position, you can convert it to a waypoint index and publish it.
4. Waypoint Updater (Full): Use /traffic_waypoint to change the waypoint target velocities before publishing to /final_waypoints. Your car should now stop at red traffic lights and move when they are green.


