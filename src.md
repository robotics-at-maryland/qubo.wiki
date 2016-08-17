you can find a nice block diagram here : //TODO link to the block diagram we have.


The first important concept to grasp is the concept of a vehicle layer. We tried to design our code in a way that
maximizes the reuse of code between vehicles/simulators. To do this we group all non machine independent code into 
a vehicle layer. A VL is going to consist of, at minimum, a bunch of ROS nodes that wrap and take care of the low level 
functionality of our vehicle.We've also made the decision to put all of our drivers into the vehicle layer as well, which 
gives a nice relatively portable container we can move vehicle dependent code around in. 



We still really need to standardize what topics/actions are available via the vehicle layer, right now most of them are
designed for tortuga 

//TODO make list of topics we need/want. 

three vehicle layers ARE in existence, uwsim, tortuga, and qubo.

uwsim_vl was a simulator we started with and didn't really find that useful, development there is pretty much halted
tortuga_vl is an older AUV a previous team built
qubo_vl is the AUV this club is building, though you may have notices not much code has actually been written yet, 
though in large part that's because we don't have the hardware here. 

You can fine more details about these bits in their respective pages

41N33.296 71W20.236 


controls/ contains the code to get our robot from A to B in a stable/consistent way, there's lot's of heavy math here which 
I don't understand too well

vision/ contains all of our image processing

joystick is sort of like a mini vehicle layer for a joystick we use for teleoperations.

smach is where we're going to have our autonomy software
