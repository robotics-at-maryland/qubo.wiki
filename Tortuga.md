drivers/ contains a lot of old code from the old robot team, we try to keep it sectioned off more or less. 

The imu is an inertial measurement unit, it gives us heading and pose

The dvl is a doppler velocity log, it tells us our X and Y velocity across the bottom of the pool. 

the include directory has a abstract base class every other ROS node in this vehicle layer inherits from, it honestly doesn't
do all that much, but it's good to have around if we want to add some stuff to every node idk it seemed like a good idea at 
the time what can I say

sensor board is where things get a little interesting it contains code to talk to the:

depth sensor
power system
sonar (hydrophones)
temperature sensors
and thrusters

plus some more stuff we didn't actually get around to implementing

the reason why they're all in this one directory is because they all share the same ROS node. The reason why that is
is because all these sensors talk to the main CPU via the same serial port. it's kind of tricky to share a serial port 
between multiple processes. To circumvent this we pass all the nodes we launch the same nodehandle, which means
they all run in the same process. but we still keep the code for different sensors pretty distinct and modular, which is 
awesome. You'll probably just want to take a look at the source code if you want to understand the individual modules
further. 
