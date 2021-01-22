In this article, you will learn how to make edits to the robot's code and get the updated code onto the robot.

You should have already followed the **Installing programs** articles at this point. If not, [go back to Home](https://github.com/Team2530/Documentation/wiki) and do those first.

# Editing code

When you open the folder that you downloaded from GitHub and navigate to src > main > java > frc > robot, you'll see something like this:

📁 commands  
📁 libraries  
📁 subsystems  
📄 Constants.java  
📄 Main.java  
📄 Robot.java  
📄 RobotContainer.java

Don't get overwhelmed -- we're going to take it one step at a time. To get started, we're going to create a new subsystem.

## Subsystems
Subsystems are where functions are created and defined. They're organized by the part of the robot they're for (elevator, LimeLight, shooter, etc.)

### To create a new subsystem:
1. Right-click on the `subsystems` folder.
2. Go to the bottom of the context menu that appears and select "Create a new class/command".
3. In the input box that appears at the top, type/click `Subsystem`.
4. Give it a relevant name.
5. Open `RobotContainer.java` and scroll down to where it says `// --- Subsystems --- \\`.
6. Below the other subsystem declarations, type `private final NAME VARNAME = new NAME();`, where NAME is the file name you gave your subsystem and VARNAME is a new name to reference in code. If applicable, add any required parameters in the parentheses.

### To add functions to a subsystem:
1. Open your subsystem's file.
2. Go to the very bottom of the file (just before the last bracket) and hit enter a couple of times. Then add a new function:
* Type `public`. This will allow the function to be used outside of the subsystem file.
* Type `void` if the function won't return a value. Otherwise, enter the data type you want the function to return.
* Type your function's name, then immediately afterwards, type a set of parentheses. `()`
* Inside the parentheses, add your parameters -- inputs that are passed into the function as premade variables. Like normal variables, you need to provide the data type and a parameter name.
* After the parentheses, type a `{` and press enter. This is where you'll write your function's code. In VSCode, a `}` should automatically appear where it needs to be.

### To call subsystem functions:
These functions shouldn't actually be run within the subsystem files, only defined. That's what the next topic is for:

## Commands
Commands are where the functions created in the subsystems are actually run. They're named with a short summary of what they do.

### To create a new command:
1. Right-click on the `commands` folder.
2. Go to the bottom of the context menu that appears and select "Create a new class/command".
3. In the input box that appears at the top, type/click `Command`.
4. Give it a relevant name.
5. Open `RobotContainer.java` and scroll down to where it says `// --- Teleop Commands --- \\`. (If your command is for autonomous, scroll down to the Autonomous Commands section.)
6. Below the other command declarations, type `private final NAME VARNAME = new NAME();`, where NAME is the file name you gave your subsystem and VARNAME is a new name to reference in code. If applicable, add any required parameters in the parentheses.

### To add subsystem functions to a command:
1. You're going to need to `import` your subsystem functions before you can call them. Beneath the other `import`s, type `import frc.robot.subsystems.NAME;`, where NAME is the file name of your subsystem.
2. Now just call the functions from your subsystems inside the proper area of the command file.
* To call a function, type `NAME(PARAMETERS);`, where NAME is the function name and PARAMETERS are the inputs you defined the function to need.
* The `initialize()` area will only run once -- when the command is called.
* The `execute()` area will run repeatedly after the command has been called.
* The `end()` area will run when the command is stopped.
* The `isFinished()` area constantly evaluates the conditional after `return`, and when it's true, `end()` is run.

### To call commands:
You're not quite done yet! Commands don't just start doing things magically! The final step is to actually run the command.
1. Locate the place where you want to run your command.
* If you're running the command in `RobotContainer.java`, you don't need to `import` the command, as it's already hooked up to do that. If you're running it somewhere else, beneath the other `import`s, type `import frc.robot.commands.NAME;`, where NAME is the name of the command.
* A common scenario is hooking up your command to a joystick button. To do this, open `RobotContainer.java` (no need to `import`) and scroll down to the `configureButtonBindings()` area. Figure out what button you want to link to (Google the controller if you're not sure), then type that button's name. If you want the command to run only once, type `.whenPressed();` -- otherwise, type `.whileHeld();`. Type Step 2 inside the parentheses.
2. Type `new NAME()`, where NAME is the command's file name.

## In review:
* Most of the robot's functionality is defined within _subsystems_, which are located in the `subsystems` folder.
* To actually carry out this functionality, _commands_ are used, which are located in the `commands` folder.
* Subsystems and commands should be declared in `RobotContainer.java`, but you can `import` and use them anywhere you need to. (Joystick/controller inputs, however, are located in `RobotContainer.java`.)

# Sending code
It's great to have some cool code, but it doesn't do any good just sitting on your computer. We want it running on the robot! Here are the steps to do that. (Note: the robot has to be physically in the same building as you for this to work.)
1. In VSCode, select the input box at the top with the little WPILib logo in it.
2. Type "Build Code" and select the option that appears. This makes a robot-ready version of the code for you.
3. Ensure that the robot is on (if it's not, with permission, turn the robot on) and connect your computer to the RoboRIO's Wi-Fi network. It will say "No internet" -- that's supposed to happen, since you're connected directly to the robot, not the Internet.
4. In the same input box, type "Deploy Code" and select the option that appears. This actually SENDS the code that you built in Step 2. Nothing will change if you forget this step!

You also want to push your code to the GitHub repository. Review [the article about GitHub and GitKraken](https://github.com/Team2530/Documentation/wiki/Setting-up-Git,-GitHub,-and-GitKraken) if you need a refresher.