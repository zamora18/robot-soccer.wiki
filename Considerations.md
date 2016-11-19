Robot Soccer Considerations
===========================

*Things we learned, thought about, and wished we had done differently.*

## Motion ##

1. Max Current limit. This may prevent damaging the motors / RoboClaws
2. We didn't limit voltage / current to the RoboClaws/Motors. The motors were spec'ed for 12v, but the batteries ran as high as 16v (we didn't run motors at full speed). We burned out two RoboClaw v3; the max current limiting may have helped.
3. Don't let the robot drive up against the wall, this is how we burned out a RoboClaw.
4. One team used an Observer to estimate states and tell the robots what kind of velocity they need in order to get to the desired point. We just used a PID controller (well, really just a 'P' controller). It would be cool to do a state-space / Observer-based controller. You can measure inertia by how it is related to the frequency of oscillation if you hang your robot from a string and watch it rotate back-and-forth.

## Vision ##

## State Estimation ##

1. We implemented a LPF and a Kalman filter. Have a way to quickly tune your parameters without having to run the robots on the field. We had a script in our `tests/estimation` folder to help with this.
2. It would be cool to get the Kalman filter working. We have the code, we just didn't have the time.
3. Visualizing the data (raw camera data vs estimated position / position / future position) was powerful.

## System Architecture ##

1. Take the time to read through the [Gentle Intro to ROS](https://cse.sc.edu/~jokane/agitr/) book. It will be very worth it to try and understand it before building your system.
2. We split everything up into modular services. This was nice for silo'ing functionality and being able to probe the connections between the nodes using the `Chicken McThuggets Command Center`. However, it would be interesting to implement the robot code in one Python node to compare speed/performance. We didn't really struggle with any, but there have been times when I wondered if making our nodes run at >100Hz would make motion better. I would also be curious to compare Python ROS vs C++ ROS.
3. We chose Python ROS for ease of testing and prototyping functionality. Those prototypes become actual code. Python is nice because of `numpy`, `scipy`, and `matplotlib`; though similar libraries exist for C++.
4. Spend time drawing out the nodes and figuring out how they should effectively communicate. Use `rqt_graph` to help visualize this.

## Artificial Intelligence and Strategy ##

## Path-Planning / Avoidance ##

1. `A*` > `Dijkstra` for Robot Soccer (typically). `A*` is much faster and is ideal in situations where the robot knows where you want to go. The heuristic pulls you toward your goal by minimizing euclidean distance (or other heuristic). Whereas `Dijkstra's` is good for exploring what's all around you if you don't know where you want to go.

## Mechanical System ##

1. Get started early. There will be lots of problems and you will need lots of time to get it right.
2. Try to spend all your money (i.e., don't be afraid of redoing something to make it better).
3. Clean wiring prevents shorts and other crazy problems. That's why we went with vector boards at first, and then created PCBs from those.
4. [The First Order](https://github.com/snydergo/RobotSoccer_TheFirstOrder) used SolidWorks to build their robot in assembly view. It was pretty nice. But SVGs, laser cutters, and acrylic win championships. :wink:

## Miscellaneous ##

1. Think about using UDP instead of TCP (especially for the camera server stuff that your vision node subscribes to). That way, you can drop frames just fine and won't have too much latency. TCP buffers and wants you to have *every* detail, thus creating lag if you get behind.
2. Use the Gazebo simulator.
3. The `Command Center` helped immensely. Use it, or build something like it. Having a way to control the game (i.e., press `spacebar` to have the robots go back to their home positions) is super nice because you don't have to interact with the robots physically during competitions. It makes it look really clean at the final competition.
4. Use `bash` scripts and other tools to setup your environment correctly. That way, you can simply type in commands into the terminal to kick off big tasks for you. See the `scripts/` directory for more ideas.