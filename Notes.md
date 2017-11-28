# Group9 diary
Group 9
Quang, Utsab, Sontra

## 7.11.
- don't change the library functions
- red is plus, black is minus
- keep the practise track clean
- the robot doesn't leave the lab
- documentation is a lion's share of the grade
- use github for version management

## Voltage measurements:
- voltimeter reading (a) with rechargable batteries - 5.08V
- voltimeter reading (b) with alkaline batteries - 5.94V
- digital reading (a) 3.365479*4095/2757 = 4.99878002V
- digital reading (b) 3.859863*4095/3162 = 4.99877893V

## 8.11.
- Doxygen is a program that generates documentation from source code
  which explains the HTML tags in the comments of the main().
  Extra points for learning how to use it (Joseph said so).
- The practise track is about 1,15m x 1m x 1,15m x 1,1m.
- The library motor_forward() makes the robot curve to the left.
  Need to write a new forward motion function.
  Currently we are using the library turn function to move forward.
- Battery reading today (a) 3.275146*4095/2683 = 4.99877855758V
- Group 2's batteries gave out at 4.8V. Telltale sign: timings got 
  shortened while testing motor functions on the practise track.
  Edit: although that may have been a motor disfunction instead.

## 10.11.
- We learned that the robot will move indefinitely just from
  the motor_start() function.
- Washed the tracks with water and soap to help keep the black and
  white practise platform clean.
- For some reason, telling the motor to stop when all sensors are
  detecting black works as expected, but when you do the same for
  detecting white, the motor does not run at all.
- We fixed the above mentioned problem by first observing that the
  sensors all read black when the robot boots up. We gave the reading
  a counter (int count = 0), and gave the statement the condition
  that it is the second time it reads all black (count == 1).
- We got the robot to follow a rounded black line by making it turn
  a little every time the middle sensors changed from reading
  black to reading white.
- Battery reading today (a) 3.273926*4095/2682 = 4.99877963087V

## 14.11.
- Got another practise track today, one similar to the final track.
- To fix motor_forward(), the following values in Motor.c can be changed:
  PWM_WriteCompare1(speed) and PWM_WriteCompare2(speed). Today, to make
  the robot move forward in a straight line, the following change helped:
  PWM_WriteCompare2(speed +2).

## 15.11.
- The basic functionality for the race track is now implemented, including
  stopping in the beginning of the track, and stopping in the end.
- The disadvantage for having a counter for how many times the black line 
  has been read since the start of the program, and using that as the 
  rationale for stopping on the second finish line, is that the robot may
  accidentally read the black lines more times than anticipated.

## 17.11.
- Learned about how the in-code HTML comments work with Doxygen.

## 21.11.
- CyDelayUs and motor_forward_us are modified "library" functions that 
  use microseconds instead of milliseconds.
- The flag is for changes from all black to all white, rather than just
  reading moments when the sensors are all black.
- "Braking" is negative acceleration, so reducing speed is in that category.

## 22.11.
- Today we have been provided with a practise sumo ring.
- Dereferencing / multiplying is the only place where spaces matter for
  the compiler (because both use the asterisk).
- For extra points on the documentation: make a flow chart about the sumo
  program.

## 24.11.
- Speed in the motor functions is an 8uint, so the range is 0-255.
- Left motor died today. Waiting for veterinary action.
- Joe said: Don't feed the motors with floats. That might be what's breaking
  them.

## 28.11.
- Joe will make a code review, checking for the following, on the Seminar day:
	* indentation
	* clarity
	* understanding (that everyone in the group understands the code)
	* comments
	* unused code
- The final deadline for the technical documentation is 15.12.
- We were quite taken by the tornado sumo strategy we saw in a video.
- We are using "Zumo Robot for Arduino, v1.2", but we are _not_ using any
  parts by Arduino (a software and hardware company), because that would
  mean writing in a Arduino-specific, hobbyist, C-like language. In order
  to make it more professional, Metropolia created custom shields for the
  robots that could connect C-language Cypress PSoCs to the robots.