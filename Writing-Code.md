First of all, we use a programming language called **Java**  
For those who care to know, **Java** is an object-oriented, statically-typed language.

[Click Here For A Java Crash Course](https://github.com/MiltonStatic5060/5060-tutorials/wiki/How-To-Java)

When programming this robot, there are some basic things you need to do.  
You need to use and make **Variables** and **Functions**.    
- **Variables** are used to represent motors, servos, and sensors on the robot.  
- **Functions** do things for the robot like controlling motors, servos and giving info on sensors.
  

---  

# OpModes
The robot is controlled using different **opmodes**. These are **Java classes** that act as the blueprint for controlling the robot.  These opmodes are put together into an Android app that then is installed on a set of phones.  Two phones communicate with each other, one on the robot which we install and modify, and one phone with a driver who uses it to control the robot phone.
  
Each opmode has a set template which we programmers simply fill in.    
There are three sections, the **Variable Section**, the **Initialization Section**, and the **Loop Section**.  Each section represents a stage of the robot's control cycle. Variable Section is when the opmode is first chosen on the phones to use.  Then the robot is Initialized, starting its robot parts. Finally, the robot begins to run and loop a set of commands controlled by a game controller (we have those).  

--- 
***All of these sections are held within code that looks like this:***

    public class RyanOpMode extends OpMode {
        //Variable Section
    
        //Place Code Here
        
        public void init(){
            //Initialization Section

            //Place Code Here
        }

        public void loop(){
            //Loop Section

            //Place Code Here
        }
    }

# Variable Section
The **Variable Section** is where we define the variables (obviously). Variables can be devices on the robot, or they can store information, like a decimal value or a true/false.
  
    //Variable Section
    DcMotor motorLeft;
    DcMotor motorRight;
    Servo servoArm;
    double motorPower = 0.55; 
    boolean onTheGround = True;
--- 
### Variable Types
Programming languages use variables to store data and information.  This data can be numbers, letters, words, boolean (true/false).  All variables have a variable type to them.  Only variables of the same type can usually be added or subtracted, or combined in certain such ways.  
**Primitive Types** are built-in Java types that can store a number, letter or boolean.
These are pretty much the only primitive types we care about for the robot.
- `double` is a variable that can hold a decimal number and can be negative or positive.
- `int` is a variable that can hold any integer value (there is a size limit actually but it's like 1000 or -999).
- `boolean` is a variable that can hold a `true` or a `false`

Then there are **Device Types** (not actually some official term but let's use it to make things simple).  
- [`DcMotor`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/DcMotor.html)
- [`Servo`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/Servo.html)
- [`TouchSensor`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/TouchSensor.html)
- [`UltrasonicSensor`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/UltrasonicSensor.html)
- [`DcMotorController`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/DcMotorController.html)
- [`ServoController`](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/ServoController.html)
- [and a whole bunch of other ones](https://miltonstatic5060.github.io/5060-tutorials/com/qualcomm/robotcore/hardware/package-summary.html)

---
# Initialization Section
The **Initialization Section** is a set of functions that the robot executes when it initializes.  This phase lets the robot activate its hardware - Motors, Servos, or Sensors.  You can also set other variables to store data at the beginning, numerical or boolean (true/false).

    public void init(){  
        motorLeft = hardwareMap.dcmotor.get("motor_1");  
        servoArm = hardwareMap.servo.get("bob");  
        onTheGround = False;  
    }  
---
### Init Functions
In initialization we do things like activating individual robot devices, motors, servos, sensors, etc.  
  
     public void init(){
       motorLeft = hardwareMap.dcMotor.get("bob");
       //We name motors whatever we want on the phone, which is the "bob" part
       motorLeft.setMode(RUN_WITHOUT_ENCODERS);
       //Or we can set some modes

Things you can do to activate robot devices:  
- [DcMotor]()
- [Servo]()
- [DcMotorController]()
- [ServoController]()

Go to the [Device Types](https://github.com/MiltonStatic5060/5060-tutorials/wiki/Device-Types) page to learn more about which functions can be run during init
# Loop Section
The **Loop Section** is a set of functions that will run continuously as part of controlling the bot.  Functions exist to set the power of motors, the position of servos, or to retrieve the data from sensors.  One can change or use other variables that store data as well.
  
    public void loop(){  
        servoArm.setPosition(0.33);  
        if(gamepad1.left_stick_y);  
        motorRight.setPower(motorPower);
    }
---  
### Loop Functions
In the loop we write commands and conditional statements to control the robot.  These things are looped around continuously until the robot is stopped.

    public void loop(){
        motorLeft.setPower(gamepad1.left_stick_y);
        //set the power value to something between -1 and 1
        //left_stick_y will return or give a value between -1 and 1

        if(gamepad2.a){ //this is game controller 2's "a" button
            motorLeft.setPower(-1); //Full power, backwards
        }
    }

Go to the [Device Types](https://github.com/MiltonStatic5060/5060-tutorials/wiki/Device-Types) page to learn more about which functions can be run during loop  

[Back to the Top](https://github.com/MiltonStatic5060/5060-tutorials/wiki/Writing-Code#top)