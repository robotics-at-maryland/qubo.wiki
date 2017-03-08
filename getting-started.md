#Entry member software tasks

By the time you read this you should already have your dev environment all set up, you can find directions on how to do that [here](New members).


 I need everyone to at least be at the level where they can do the following:

    Add a package to the repo which at bare minimum launches a ros node and publishes and or subscribes to something. Bonus points if you can make it subscribe to a topic outputted by an existing node.

    Compile your code with our build system (run catkin_make in the root qubo directory) 

    Run your code (using rosrun, preferably) to see if it worked or not (preferably your node or nodes should print something to the console)

    Commit your new file to git, push that commit to a remote server (right now we use [github](https://github.com/)

If you can already do these things great, you don’t need to complete the above tasks unless you really want to, just let me know so I can keep track of where everyone is at. 


Otherwise I highly suggest actually performing the above tasks, it’s by far the best way to teach yourself this kind of stuff. 


Here’s some steps to take to help get you to the point where you can complete the tasks above


Familiarize yourself with the command line, we’ll be using it a lot even if you decide to set up an eclipse build environment.  there’s a good tutorial [here](http://www.ee.surrey.ac.uk/Teaching/Unix/) you really only need the first three tutorials at that page (although feel free to go banananas). 

Learn the basics of c++ and ROS. This [tutorial]( http://www.cplusplus.com/doc/tutorial/program_structure/ ) walks you through how to write hello world. If you really have no idea what you’re doing, the next couple of tutorials (if you click the little arrows at the bottom) should give you some guidance.

     
    
    Good overview of [ROS](http://wiki.ros.org/ROS/Tutorials).

    ROS  publisher / subscriber [tutorial](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber(c%2B%2B)) 


Learn how to build things using our build system. I highly recommend looking at the packages already in the repo and emulating those. you need a CMakeLists and a package.xml file to make everything work. you can basically copy these from another package and replace the names to get this working. To actually build things: 
      
      `$ cd ~/qubo`

      `$ catkin_make`

The files are in : 

~/qubo/devel/lib/[your_file]


Learn how to add and commit changes with git. You can do follow the tutorial [here](https://www.atlassian.com/git/tutorials/saving-changes) and also see the wiki page on [git](Setting up git).

Learn to submit a pull request. When you submit the request I’ll know you’ve completed all of the above.
