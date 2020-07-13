# Path Planning Module
The purpose of this module is to compute a path for each robot, that manages to avoid obstacles (other robots, the defense area, staying inside the field, etc.) and, using velocity control, have the robot reach its destination as fast as possible. The structure is divided into multiple parts:
* Path Planning;
* Path Tracking;
* Collision Detection;
* The integration of all of the above.

## Path Planning
The purpose of the Path Planning algorithm is to generate a path / paths that the current robot has to follow, in order to reach its destination without colliding with obstacles. The path is implemented as a tree, containing the position of the node (_consider adding more information - like the time needed to get there_) and the node's parent (the root will have a null parent). By calling the collision detector, a new point can be evaluated in terms of collisions, to which the distance to the goal, cost to get there, etc. can be added to determine whether it should be added to the path or not.

### Current Implementation
1. Check if the current path point is valid for the path (whether there is a collision between the current point and its parent)
2. If there are collisions, determine the collision point and branch to the sides of the obstacle. Add the 2 new candidates to a path queue and go back to step 1
3. If there are no collisions, update the current best path (in case the current point is closer to the destination than the previous best)
4. From the current position, we trace a path directly to the target position and repeat step 2
5. If there are no collisions to reach the target, return the path
6. The algorithm ends when:
* A path to the target is found
* The algorithm reaches a maximum number of iterations or branches too much (returning the current best path)
* The current point is close (e.g. within 10cm) of the target (returning the current path)

The algorithm currently ignores the points that are outside of the field. The result is a sparse path that avoids obstacles according to some avoidance distance (the branching distance from the collision point).

## Path Tracking
After obtaining the path, a velocity and angle has to be computed (as the robots use velocity control). Depending on the planning algorithm, the path may or may not be smooth, so the robot will experience bottlenecks on the corners. The purpose of this module is following a given path as efficiently as possible.

### Current Implementation
1. Remove the first point in the path if it has been reached (distance < some threshold)
2. The velocity is computed by filtering the difference between the current position and the target position through a decoupled PID controller.
3. The parameters of the filter are taken directly from the interface, depending on the PID type needed (e.g. the keeper will have different PID values than default).