# Creating Your First HAL Program
## The Basic Structure of a HAL Program
To create a program in HAL, you need 3 things: one or more subsystems, a robot, and an opmode. The robot controls all of your subsystems, and sets up the conditions under which they will run (enabling the opencv viewport, turning on the GUI, ect.). Each subsystem contained within the robot is where you tell the robot _how_ to do something and when to do something _automatically_. It is where you put the specific code for making motors spin, servos turn, and computer vision to run. Finally, the opmode is where you tell the subsystems _what you want them to do_ by controlling them through the robot. It is where you control what each subsystem is doing _manually_. Essentially, the robot manages the subsystems, and the opmode manages the robot.

In image form, the general structure of a HAL program looks like this:

![](https://github.com/SCHS-Robotics/HAL9001/blob/master/images/ProgramStructure.PNG)

## Making Your First Subsystem
In order to make your first subsystem, you will first need to create a new java class in the teamcode folder. In this example I will call it MySubSystem.java:
```java
public class MySubSystem {

}
```
Now, in order for this to be a subsystem class, it must extend the base subsystem class. The keyword, extend, basically translates as "is a type of," so by changing the code to this:
```java
public class MySubSystem extends SubSystem {

}
```
we are saying that MySubSystem is a type of SubSystem.

Now, after doing that you may have noticed a red line was created under the `public class MySubSystem extends SubSystem` line. This is because every subsystem has a set of functions that must be overridden in order for it to function. In order to avoid typing all these functions, you can right click in between the curly brackets, click generate, then click implement methods and ok. That should change your code to this:
```java
public class MySubSystem extends SubSystem {
    @Override
    public void init() {

    }

    @Override
    public void init_loop() {

    }

    @Override
    public void start() {

    }

    @Override
    public void handle() {

    }

    @Override
    public void stop() {

    }
}
```
Now you may have noticed that there is still a red line under the class line. This is because you also need to create a constructor for your subsystem. A constructor is a function that is run every time a new instance of your subsystem is created. If you use the generate tool again to create your constructor (click generate, constructor instead of generate, implement methods), your final empty subsystem class will look like this (Note: by convention constructors are on the top of a class):
```java
public class MySubSystem extends SubSystem {

    public MySubSystem(Robot robot) {
        super(robot);
    }

    @Override
    public void init() {

    }

    @Override
    public void init_loop() {

    }

    @Override
    public void start() {

    }

    @Override
    public void handle() {

    }

    @Override
    public void stop() {

    }
}
```
Ok, now lets talk about each of the functions in detail.
### The Constructor
The constructor is where you put everything that you want to happen when your class is first created. For example, hardwaremapping the motors and setting their directions would most likely go in the constructor. Every subsystem constructor must take a robot as input. This robot is the robot using the subsystem, and will be used throughout your code. The constructor can also take other objects as parameters in addition to the robot, you just need to add more parameters as if you were adding parameters to a function. For example, if you wanted the user to provide a string (perhaps for hardwaremapping) to the subsystem in order for it to be created, you would change the constructor line to `public MySubSystem(Robot robot, String hardwaremap_config)`. The `super(robot)` line takes the robot and passes it to the base subsystem class, which does stuff with it internally. You don't have to worry too much about the super(robot) line, just make sure it is always the first line in your constructor.
### init()
The init() function runs once immediately after you press the initialize button on the robot controller. The init() functions of every subsystem in the robot are run automatically, so you most likely will never need to call init() explicitly.
### init_loop()
As its name suggests, this function runs over and over again after you press the init() button, then stops once you press the start button. If you want to do something in a loop after your robot is initialized, you would put it here.
### start()
Start runs once when you press the start button. This is where you will do things that need to be set up right before the program runs, but can't be set in init() (like configuration settings, which are covered later).
### handle()
Handle is a bit of a weird function. While every other function gets run in both autonomous and teleop programs, **handle() is only run in teleop**. It runs over and over again in a loop. This is where the main teleop code for your subsystem should go.
### stop()
Stop runs when you stop the program. You would put cleanup code here in case you wanted to be extra sure that no still-running code causes problems when you stop the robot.

#### Optional Methods (initVars())
There is one optional method in subsystem that we won't be covering in detail. The function initVars(), which can be overridden if desired, runs whenever a new instance of the subsystem is created, and is used to set up and initialize all the variables necessary for the subsystem's operation. This is only really useful if you have multiple constructors (so you can create your subsystem in different ways) because it will always run regardless of which constructor is used.

### How to Program the Subsystem
In order to program the subsystem, adopt a mindset of telling the subsystem how to do something, and then when to do it. For example, if I wanted to make the robot drive in a certain direction on start, I would write a drive() function that tells it how to drive, then use that function in the start() function. This will help a LOT for writing autonomous programs.

Here is an example of this type of programming style:
```java
public class MySubSystem extends SubSystem {

    public MySubSystem(Robot robot) {
        super(robot);
    }

    @Override
    public void init() {

    }

    @Override
    public void init_loop() {

    }

    @Override
    public void start() {
    
    }

    @Override
    public void handle() {
        //This is where we tell the robot WHEN to do this task. Here we are taking the input of the gamepad and plugging it into the function. If this was a driving function, it would drive the robot at the power provided by the gamepad. There is a much better way to access the gamepad controls, but this will be covered in a later tutorial.
        doThisCoolThing(robot.gamepad1.left_stick_x);
    }

    @Override
    public void stop() {

    }

    public void doThisCoolThing(double parameter) {
        //Put code to define HOW to do this cool thing here. If this was a driving function, for example, you would have the robot drive at the specified power (double parameter).
    }
}
```

## Making a robot
The next step in creating a HAL program is to make a robot. We start this the same way as we did the subsystem, by creating a new java class in the teamcode. In this example, I will call it MyRobot.java.
```java
public class MyRobot {

}
```
We now need to tell HAL that MyRobot is a type of Robot. Just like when we made our subsystem, we used the "extends" keyword to accomplish this, making MyRobot extend Robot.
```java
public class MyRobot extends Robot {

}
```
Unlike in subsystem, however, MyRobot does not need to override a huge number of methods. All it needs is a constructor.
```java
public class MyRobot extends Robot {
    public MyRobot(OpMode opMode) {
        super(opMode);
    }
}
```
Notice that the robot's constructor takes an OpMode as input. This opmode is the program the robot will run. Don't worry too much about how we actually GET the opmode, that part will come later. The ```super(opMode);``` line then takes the OpMode and passes it to the overall Robot class, where it does magic things with it behind the scenes. ```super(opMode);``` should always be in your robot's constructor.

Now that we have a robot class, we need to fill it with subsystems. Think of the robot as a code version of your physical robot. You need to fill it with all the subsystems it will use in the competition: A drivetrain, an intake, ect.

So, lets add our subsystem to the robot.

First, you define the subsystem as a public field right above the robot's constructor, like this:
```java
public class MyRobot extends Robot {
    public MySubSystem mySubSystem;
    public MyRobot(OpMode opMode) {
        super(opMode);
    }
}
```
Note that we haven't actually set the subsystem equal to anything yet, we are just telling the robot that it exists. Now, in the constructor, we have to actually create the subsystem. Also note that the field is declared as public. This is so the internal robot class can access the subsystem to register it. Making the subsystem private or protected will cause an error to occur.
```java
public class MyRobot extends Robot {
    public MySubSystem mySubSystem;
    public MyRobot(OpMode opMode) {
        super(opMode);
        mySubSystem = new MySubSystem(this);
    }
}
```
Here we create a new instance of MySubSystem. This is what the "new" keyword does, it is telling the computer to create a new version of that subsystem. MySubSystem's constructor takes only one parameter, the robot using the subsystem (go look back at the code for MySubSystem to confirm this!). Because THIS robot is using the subsystem, not any random robot, we give MySubSystem the "this" keyword to tell it that MyRobot is the robot using it.

The subsystem will then be automatically registered with the robot's internal wizardry. If you want to disable the subsystem (possibly for debugging purposes), you can add `@DisableSubSystem` to make HAL skip over it.
```java
public class MyRobot extends Robot {
    //This subsystem is now disabled    
    public @DisableSubSystem MySubSystem mySubSystem;
    public MyRobot(OpMode opMode) {
        super(opMode);
        mySubSystem = new MySubSystem(this);
    }
}
```
Congratulations! You have made a robot with one subsystem! To add more subsystems, simply repeat the process of defining a subsystem, creating it with the "new" keyword, and putting it into the robot's wizardry basket of doom! You are now ready to create your first HAL programs!
## Creating your First HAL Teleop Program
Now, if you have been reading for this long, you might predict that the first step in creating a teleop program is to make a new java class in the teamcode folder... and you would be right! I will be calling this class MyHALTeleop.java, because I am much creative :).
```java
public class MyHALTeleop {

}
```
And just like the previous two tutorials, you need to make it extend something. In this case, because it is a type of teleop program, it should extend BaseTeleop.
```java
public class MyHALTeleop extends BaseTeleop {
    
}
```
Now the next step is to override a method called buildRobot(). This method sets up your robot at the beginning of the program so all the subsystems can be run behind the scenes. Instead of typing this out, you can right click where you want it, click generate, then click "Override Methods". There should be one called buildRobot than you can double click on to auto-create it. Your program will then look like this:
```java
public class MyHALTeleop extends BaseTeleop {
    @Override
    public Robot buildRobot() {
        
    }
}
```
Now, obviously, we want buildRobot() to actually build our robot, so we start by defining a Robot variable above buildRobot(). Because we are going to use MyRobot (the robot we created previously) in this program, it will be a variable of type MyRobot.
```java
public class MyHALTeleop extends BaseTeleop {

    private MyRobot robot;
    
    @Override
    public Robot buildRobot() {
        
    }
}
```
It doesn't have to be a private variable, I just decided to do that for fun. Next, we want to create our robot and give it back to HAL to run in the program. We do this in a similar way to creating subsystems: using the "new" keyword.
```java
public class MyHALTeleop extends BaseTeleop {

    private MyRobot robot;
    
    @Override
    public Robot buildRobot() {
        robot = new MyRobot(this);
        return robot;
    }
}
```
MyRobot takes "this" as input because the program the robot will run is THIS program that the robot is currently in. We then return the robot from buildRobot(), giving it to the internal HAL code to get it to run all our programs.

There is an alternative way, however, to build our robot for this program. Instead of overriding BuildRobot() and returning your robot, you can make a public variable for your robot and annotate it with `@MainRobot`, as shown below:
```java
public class MyHALTeleop extends BaseTeleop {
    public @MainRobot MyRobot robot;
}
```
This will automatically build the robot for you. Even though it looks like you never set robot to any value, it is being set to your auto-built robot behind the scenes. This method shortens the amount of code you have to write to build the robot, but provides less control over the robot creation process. Note that in this case robot HAS to be a public variable in order for the internal code to reach it. If you try to do both methods by overriding buildRobot and using the `@MainRobot` annotation, HAL will prioritize the buildRobot function.

Finally, we have to add the finishing touch to our program, an `@Teleop` annotation. This tells the FTC app to put this program on the phone. It takes two parameters, a name and a group. **The name you put in the annotation is the name that shows up on the phone, not the class name!** If your program is missing, chances are you forgot to put the `@Teleop` annotation on top of the class. The group parameter is optional, and is used only for organizing your opmodes. You don't have to put it. Our program then becomes:
```java
@Teleop(name = "MyHalTeleop", group = "Example Programs")
public class MyHALTeleop extends BaseTeleop {

    private MyRobot robot;
    
    @Override
    public Robot buildRobot() {
        robot = new MyRobot(this);
        return robot;
    }
}
```
or
```java
@Teleop(name = "MyHalTeleop", group = "Example Programs")
public class MyHALTeleop extends BaseTeleop {
    public @MainRobot MyRobot robot;
}
```

At this point, your teleop program is done. Forever. That's right, completely done. The init(), init_loop(), start(), handle(), and stop() methods in every subsystem will be run automatically, and so whenever you add another subsystem to your robot it will reflect that in your teleop program.

### Optional Methods
If you want to add special functionality, however, you can optionally override some extra methods that get run automatically at different points in the program in addition to the subsystem program:

```onInit()``` runs whatever code it contains once when you press the init button.

```onInitLoop()``` runs whatever code it contains over and over after you press the init button.

```onStart()``` runs once when you press the start button.

```onUpdate()``` runs over and over after you press the start button.

```onStop()``` runs on stop.

The full program, with all optional methods overridden, looks like this:
```java
@Teleop(name = "MyHalTeleop", group = "Example Programs")
public class MyHALTeleop extends BaseTeleop {

    private MyRobot robot;
    
    @Override
    public Robot buildRobot() {
        robot = new MyRobot(this);
        return robot;
    }

    @Override
    protected void onInit() {

    }

    @Override
    protected void onInitLoop() {

    }

    @Override
    protected void onStart() {
        
    }

    @Override
    protected void onUpdate() {
       
    }

    @Override
    protected void onStop() {

    }
}
```
or
```java
@Teleop(name = "MyHalTeleop", group = "Example Programs")
public class MyHALTeleop extends BaseTeleop {
    public @MainRobot MyRobot robot;
    
    @Override
    protected void onInit() {

    }

    @Override
    protected void onInitLoop() {

    }

    @Override
    protected void onStart() {
        
    }

    @Override
    protected void onUpdate() {
       
    }

    @Override
    protected void onStop() {

    }
}
```
## Creating your First HAL Autonomous Program
The process for making a HAL Autonomous program is very similar to that of a HAL Teleop program, but there are a few major differences.

First, the program extends BaseAutonomous instead of BaseTeleop, as it is an autonomous program
```java
public class MyHALAutonomous extends BaseAutonomous {

}
```
Second, it is required to override and use not just buildRobot() (or the `@MainRobot` annotation), but also another method called main().
```java
public class MyHALAutonomous extends BaseAutonomous {
    public @MainRobot MyRobot robot;
 
    @Override
    public void main() {
        
    }
}
```
Autonomous programs run each subsystem's init(), init_loop(), start(), and stop() functions automatically, but runs whatever code happens to be in main() after you press start instead of handle(). Because of this, autonomous programs also do not have optional methods for onUpdate() and onStart(), as both of those methods involve code that runs during main().

Finally, because it is an autonomous program, it uses `@Autonomous` instead of `@Teleop` as an annotation.
```java
@Autonomous(name = "MyHalAuto", group = "Example Programs")
public class MyHALAutonomous extends BaseAutonomous {
    public @MainRobot MyRobot robot;

    @Override
    public void main() {
        
    }
}
```
When programming an autonomous program, you use the robot to access your subsystem's functions directly. Here is an example using the robot we created previously.
```java
@Autonomous(name = "MyHalAuto", group = "Example Programs")
public class MyHALAutonomous extends BaseAutonomous {
    public @MainRobot MyRobot robot;

    @Override
    public void main() {
        while(opModeIsActive()) {
            //This is why you design functions inside of subsystems that do what you want (or at least its one of the reasons)
            robot.mySubSystem.doThisCoolThing(9001); 
        }
    }
}
```
Notice that we are **using the function we created in our subsystem to tell that subsystem HOW to do that cool thing.** This is part of the reason why it is important to follow the subsystem design flow, creating functions that tell it how to do something and then using those functions to tell it when to do something.

You have now written both a teleop and autonomous program in HAL, congratulations!!!! If you want to keep going, the next tutorial you should look at is "common HAL features and their uses" (to be completed soon, sorry!).