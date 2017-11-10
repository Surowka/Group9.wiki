# Group9 diary
Quang, Utsab, Sontra

## 7.11.
- don't change the library functions
- red is plus, black is minus
- keep the practise track clean
- the robot doesn't leave the lab
- documentation is a lion's share of the grade
- use github for version management

### Voltage measurements:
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
