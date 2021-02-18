## General
STP stands for Skill (Role) Tactic Play. The goal is to divide robot behaviour into small, reusable, testable blocks that can be used to create more complex behaviour, as well as create a maintainable system design where each layer (Play, Role, Tactic and Skill) has a single clear responsibility.

## Skill
A skill is an atomic class. It encapsulates a "basic" robot behaviour, like kick or go to position. Skills return Status::Success or Status::Running. They are not allowed to fail, failing would be a result of incorrect constants or too strict margins. If they do not return with a Success, the Skill will simply try again until it does. They use the structure STPInfo to receive the data the skill needs to execute, like what dribbler speed it should run at.

#### Requirements
A skill;
* should perform 1 task only (Turn/Move/Shoot).
* does not decide/calculate anything.
* should not be able to fail.
* should be a building block which can be applicable for many Tactics.

## Tactic
A tactic is a state machine of skills. It is to be kept quite small to make it overseeable. It moves linearly through the skills, progressing when the current skill is successful. The tactic has a calculateInfoForSkill function, making it responsible for ensuring the skill has the right information.

#### Requirements
A tactic;
* should decide/calculate all the necessary information for the Skills it uses.
* should be simple where a minimal amount of skills are used (strongly prefer max. 2).
* should be a simple building block which can be applicable for many Plays.

Example:
Old:GetBallInDirection (GoToPos+Rotate+GoToPos) was to get behind the ball, rotate towards it and then move to the ball. This should be GetBehindBallInDirection (GoToPos+Rotate), MoveToBallInDirection (GoToPos+Rotate).

### End-Tactics
A tactic can also be an end-tactic. In this case, the tactic will return Status::Running forever, because it represents robot behaviour that has no clear endpoint, such as blocking a robot. However, the Role can still progress beyond the end-tactic. This is decided by the Play. To illustrate: 

**Defender: BlockRobot, Intercept**

Blocking the robot can be done forever, hence why BlockRobot is an end-tactic. However, at some point the ball will be shot. At that point, the Play can realise this and make one of the robots intercept the ball. The Play will look through all the defenders and progress one of them to the Intercept tactic.

This can be compared to the non-Active categorization from CMDragons.

### Resetting a Tactic
It can happen that the tactic is already in the next state of the state machine, but it needs to execute the first part again. For example:

**Receive: GoToPos, Rotate, SetDribbler**

Suppose the tactic has gone to the right position and is now rotating. However, the Play decides the receiver should actually move a little bit to the right, but the receiver is already in the next skill. This is solved by checking, if the tactic is not in the first state of execution, whether it needs to reset. 
Going back to the Receive skill, the reset condition would be if robot.pos != target_point. This is because then it has already finished the GoToPos, so it needs to reset and do that again. 

### Failing a Tactic
Tactics are small and modular. That means they rely on each other a lot. For example, these tactics used in the Pass Role:

**Pass: GetBall, ShootAtPos**

ShootAtPos assumes the robot already has the ball. Therefore, it should fail if the robot does not have the ball anymore, and the state machine should reset. In this case, that means the state machine will try and get the ball again. 

## Role
A Role is a state machine of tactics. It progresses whenever a tactic is successful, unless the tactic is an end-tactic. In that case, as explained before, the Play will progress the Role past the end-tactic if it is deemed necessary.

#### Requirements
* should be assigned (by the Dealer) to 1 robot that is best positioned for the Role.
* should contain all the necessary tactics for a Role to perform its task in a Play.

## Play
The Play is where the decision making happens. This is done in a central location to promote better cooperation between the robots. The Play is responsible for deciding which Roles are needed to perform a coordinated action and decides which robots take on which Roles (through the Dealer). If there is a pass, the Play decides where to pass and towards which robot.

Furthermore, the Play is responsible for any decision-making related to the tactics. For example, the BlockRobot tactic should receive a BlockDistance enum from the Play that decides how close our robot should be to their robot. Another example is which enemy robots should be blocked by the defenders.

Play is meant to be used in a modular way. Small Plays with small Roles is the intended usage of this part of the structure. This means Plays stay small and overseeable. For example, a Pass Play, Receive, ShootAtGoal, GetBehindBallInDirection, etc. Then the PlayDecider will lead the progression through the small Plays and decide every time a Play is finished which Play would be the best candidate to start with. This is expected to lead to dynamic behaviour while keeping the structure small.

#### Requirements
* should select which Roles are necessary.
* should divide these Roles over robots the best way possible (Hungarian algorithm + Dealer).
* should give each Role a task to perform (depending on the Role this can be active or passive).
* should decide how a Role performs its task (wherever coordination between robots is necessary).