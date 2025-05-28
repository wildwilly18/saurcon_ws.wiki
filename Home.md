Welcome to the saurcon_ws wiki!

This effort is mainly a personal project of mine that I have been imagining in some form for the last 5 years or so. I believe it originated when I had seen a post for a Donkey Car. A sort of Raspberry Pi Autonomous vehicle that takes an rc car and builds some code around it. This project is that but hopefully to another level. 

Saurcon_WS stands as the autonomous brains of the vehicle. Saurcon_ws is a ROS2 implementation of a robot system. As of now the vision is a State Machine Node, that handles the current state. Saurcon_Planner, an autonomous planner node to handle the autonomous functions. Saurcon_Sensor_Handling, a sensor input node that will manage the IMU inputs and motor encoder inputs from the body of the vehicle. The body of the vehicle can be found in the repository Saurcon_RC. Saurcon_RC is a FreeRTOS implementation built around uRos communication with the Saurcon_WS Ros2 network. Finer details of that project can be located at that repository [Saurcon_RC](https://github.com/wildwilly18/saurcon_rc) 

More information is to follow as things shake out. 

Cheers!