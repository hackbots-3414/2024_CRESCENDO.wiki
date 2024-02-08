# 1. With the note very close to the robot, it kicks on the intake
This is the simplest case and should be our first attempt


# 2. With the note fairly close to the robot, the intake starts and aligns the robot to take in the note


# 3. With the note fairly close to the robot, the intake stats, aligns with the note and moves the robot to take it in
  The Behavior we need to see is that when the IR sensor detects a note, the robot needs to stop. If the sensor sees a note and the IR sensor doesn't detect a note then we start. If we have started then we want to continue running until the IR sensor says it has DETECTED a note. 


# 4. With the note a medium distance, the intake starts aligns with the note
The driver will have to drive over to the note to take it in.


# 5. With the note a medium distance, the intake starts, the robot aligns with the note and auto drives to the note to take in the note