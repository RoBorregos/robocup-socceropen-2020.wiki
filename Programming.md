## Control
Two classes are used for the movement of the robot. 
### Motor class
This class is used to create four objects, one for each motor. This allows the movement class to control each individual motor, making the code more simple and easy to read.
```c++
class Motor
{
public:
    Motor(const int motorBackwards_, const int motorForward_, const int analogPin_);
    void forward();
    void backward();
    void stop();
    void changePwm(int data);

private:
    int motorBackwards;
    int motorForward;
    int analogPin;
    float pwm = 0;
};
``` 

### Movement class
This class uses the motor class to indicate the motors when to move, it also has the capacity to change the pwm of each individual motor, which allows the robot to move in non-standard angles.
```c++
class Movements
{
public:
  //Motors initialization.
  Motor front_right_motor_;
  Motor front_left_motor_;
  Motor back_right_motor_;
  Motor back_left_motor_;

  Movements();
  //Move in 8 standard angles.
  void movement(int angle);
  //Stop the robot.
  void stop();
  //Move in non standard angles.
  void angleMovement(int angle);
  void seguirPelota();

private:
  void move0();
  void move45();
  void move90();
  void move135();
  void move180();
  void move225();
  void move270();
  void move315();
  static constexpr int frontLeftMotorPins[2] = {10, 9}; //Pins for the front left motor. First backwards, then forward.
  static constexpr int frontRightMotorPins[2] = {30, 16}; //Pins for the front right motor. First backwards, then forward.
  static constexpr int backLeftMotorPins[2] = {11, 12}; //Pins for the back left motor. First backwards, then forward.
  static constexpr int backRightMotorPins[2] = {18, 17}; //Pins for the back right motor. First backwards, then forward.
  static constexpr int frontLeftPwm = 5; //Pin of the front left motor pwm.
  static constexpr int frontRightPwm = 8; //Pin of the front right motor pwm.
  static constexpr int backLeftPwm = 13; //Pin of the back left motor pwm.
  static constexpr int backRightPwm = 4; //Pin of the back right motor pwm.
}; 
```
## BNO class
The code also has a BNO class which allows it to know when the robot is off the table, and also the angle to which it is facing.

## Pixy class
A Pixy class is used to detect the ball, this will allows the movement class to try and reach the ball.