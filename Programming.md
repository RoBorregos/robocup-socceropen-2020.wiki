## Control
Two classes are used for the movement of the robot. 
### Motor class
This class is used to create four objects, one for each motor. This allows the movement class to control each individual motor, making the code more simple and easy to read.
`class Motor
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
};` 

### Movement class
This class uses the motor class to indicate the motors when to move, it also has the capacity to change the pwm of each individual motor, which allows the robot to move in non-standard angles.

`class Movements
{
public:
  Motor front_right_motor_;
  Motor front_left_motor_;
  Motor back_right_motor_;
  Motor back_left_motor_;

  Movements();
  void movement(int angle);
  void stop();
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
  static constexpr int frontLeftMotorPins[2] = {10, 9}; 
  static constexpr int frontRightMotorPins[2] = {30, 16};
  static constexpr int backLeftMotorPins[2] = {11, 12}; 
  static constexpr int backRightMotorPins[2] = {18, 17}; 
  static constexpr int frontLeftPwm = 5; 
  static constexpr int frontRightPwm = 8; 
  static constexpr int backLeftPwm = 13; 
  static constexpr int backRightPwm = 4; 
};`