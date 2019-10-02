Welcome to the world of LEGO Mindstorms ev3! Work together with your teammates to create the best robot and impress everyone.

## Preliminaries

This mission will be done in groups of 3 or 4 students (depending on the size of your Studio group). Only one person needs to submit the group's programs on the Source Academy, with their group name and members written in a comment at the top of the submission. Other members should submit their group name and members only, but need not submit their programs.

During your teamwork, please follow the **No-Sponge Rule**: _in intra-team collaboration where the group, as a whole, produces a single product, each member of the team must actively contribute._ Usually, everyone in the group will get the same grade. However, the teaching staff may adjust the grade if we find team members who do not contribute actively.

As this project requires a fair amount of time and effort, you are encouraged to start working on it as soon as possible! This may also be your first time to write programs for real hardware (i.e., the LEGO ev3). Hardware is supposed to be _literally_ harder than software (and that may be the reason why people call it hardware). To become a good robotic programmer, you have to think in the hardware way.

You are also recommended to perform sufficient testing, as your program often behaves differently when it is running on the real hardware (i.e., the LEGO ev3) rather than your computer. It is essential for you to understand that your program may be affected by the constraints from the physical environment. For instance, think about a few questions: will the battery level affect the motors? Will the lighting in the room affect the values read from the light sensors? Will surface roughness affect the speed?

In order to complete this project, please follow the steps as follows:

1. Kit Checkout
2. Environment Set Up
3. Writing and testing your solutions
4. Assessment
5. Kit Return

## 1. Kit Checkout

Only one robot kit will be loaned to each group. Each robot kit consists of two boxes, one basic set and one extension set. The robot kit will be distributed to your group by your Avenger _during Week 7 Studio (1 October or 2 October)_.

## 2. Environment Set Up

### Hardware Setup

Instructions for a default robot design are included in the manual, which can be found in the robot kit. Try that out if you don't know where to start. You are, however, encouraged to come up with your own design!

For the mission, it must be a robot that your group has built. Sharing of the same robot for grading, no matter using the same program or different programs, is strictly **NOT** allowed.

#### Installing the ev3dev Image

Download the `ev3dev` image from [the official website](http://www.ev3dev.org/downloads/). You should select the image for "LEGO Mindstorms ev3". There may be multiple versions available, however, there is no major difference in the context of this mission. Then, use an image burner of your choice to install the image onto the microSD card issued. You will require a microSD card reader for this. The instructions for each operating system is as follows:

##### Windows

- Download the Win32DiskImager software from [Source Forge](https://sourceforge.net/projects/win32diskimager/files/Archive/Win32DiskImager-1.0.0-binary.zip/download).
- You should get a zip file named "Win32DiskImager-1.0.0-binary.zip".
- Unzip it and now you have a new folder called â€œWin32DiskImager-1.0.0-binaryâ€.
- If your computer has a slot for micro SD cards, insert the card. If not, insert the card into an SD card reader, then connect the reader to your computer.
- Run the file named **Win32DiskImager.exe** (in Windows Vista and higher, you may need to right-click this file and choose â€œRun as administratorâ€).
- If the micro SD card (Device) you are using is not found automatically, then click on the drop down box on the right and select the micro SD card letter you just plugged in (e.g. [H:]). _Note: must be formatted in FAT32!_
- Be careful to select the correct drive; if you get the wrong one, you can destroy your data on your computerâ€™s hard disk!
- In the Image File box, choose the `.img` file that you downloaded and click â€œWriteâ€. _Note: if a warning message appears, click YES._
- Your microSD card is ready to be used.

_Instructions adapted from [udoo](https://www.udoo.org/docs-neo/Getting_Started/Create_a_bootable_MicroSD_card_for_UDOO_Neo.html)_

##### Mac

For Mac users, we recommend [Etcher](https://etcher.io/). Otherwise, refer to the Linux instructions to format your microSD card using the command line.

##### Linux

Follow this [link](https://www.ev3dev.org/docs/tutorials/writing-sd-card-image-linux-command-line/) for command line instructions to write the image above into the microSD card issued.

### Software Setup

The environment that we have installed in the microSD card is a Linux distribution from a project called [ev3dev](http://www.ev3dev.org/). You can find out more about it from [the official website](http://www.ev3dev.org/). Your solutions will be run in the [NodeJs](https://nodejs.org/) environment running in ev3dev. Your microSD card has already been formatted with the distro that includes `ev3dev-lang-js`, which supports Source Â§2, including the list library and the `ev3_XXX` functions listed in the Section "Source Language" below.

This is what you should see when the EV3 has booted up with the MicroSD card inserted.

![ev3-boot](https://s3-ap-southeast-1.amazonaws.com/mission-assets/missions/ev3-boot.png)

## 3. Writing and Testing your solutions

#### Introduction

To program on the EV3, we will be using the SSH protocol to remotely access the Linux distribution on the EV3. Before you can SSH into your EV3, it has to be connected in some way for it to be remotely accessible.

### How to connect

The EV3 can be connected via a Bluetooth, Wi-Fi or wired connection. However, we have had most success on the **wired connection** and we highly recommend connecting via the USB wire provided in your kit.

To connect to your EV3 via the USB wire provided, you can follow the instructions from [here](https://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-usb/). The key is to run
```bash
ssh robot@ev3dev.local
```
successfully so that you are connected to your EV3. Enter your password when prompted. The default password is `maker`.

You can also use other SSH clients like [PuTTY](http://www.putty.org/).

#### Troubleshooting

For Mac user, if you are running El Capitan (OS X 10.11) or higher, you might not see â€˜CDC Composite Gadgetâ€™ in the interfaces list from network configuration. You can try to connect via bluetooth instead. Tutorial can be found [here](https://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-bluetooth/).

### How to write programs

The first thing you need to do after successfully connecting to EV3 is to copy the library files into the system. Download and unzip the library files from [here](https://s3-ap-southeast-1.amazonaws.com/mission-assets/missions/M7_node_modules.zip) and run
```bash
scp -r path/to/your/unzipped/folder robot@ev3dev.local:./
```
You can also use other scp clients like [WinSCP](https://winscp.net/eng/download.php).

Remember to put these 2 lines at the top of your program
```javascript
#!/usr/bin/env node
require('./node_modules/ev3_source.js');
```

To run a script that you have written, execute
```
node path/to/file.js
```

To make it executable from your EV3 file browser, `chmod` the file by running
```
chmod +x path/to/file.js
```

You should now be able to execute it directly from EV3.

### Examples

#### example1.js
```javascript
#!/usr/bin/env node
require('./node_modules/ev3_source.js');

const motorA = ev3_motorA();
const motorB = ev3_motorB();

if (ev3_connected(motorA)) {
	display("CONNECTED");
}

if (ev3_connected(motorB)) {
	display("CONNECTED B");
}

ev3_runForDistance(motorA, 3000, 100);
ev3_runForDistance(motorB, -2000, 100);
```

#### example2.js
```
#!/usr/bin/env node
require('./node_modules/ev3_source.js');

const color = ev3_colorSensor();
if (ev3_reflectedLightIntensity(color) > 20) {
	// Do something
} else {
	// Do something else
}
```

### Source Language

The language for this mission is Source Â§2 (including the list library) plus the following functions from `ev3`. You may use the listing below as reference when you are working on this mission:

Motors:
- `ev3_motorA()`: returns the motor connected to the port A.
- `ev3_motorB()`: returns the motor connected to the port B.
- `ev3_motorC()`: returns the motor connected to the port C.
- `ev3_motorD()`: returns the motor connected to the port D.
- `ev3_runForDistance(motor, rotations, speed)`: causes the motor (which you get from the previous functions) to rotate at the specified speed for a specific number of rotations; if you pass a negative number of rotations, the motor will rotate backward. The speed is measured in tacho counts per second.
- `ev3_runForTime(motor, time, speed)`: causes the motor (which you get from the previous functions) to rotate at the specified speed for a specific duration (in milliseconds). The speed is measured in tacho counts per second.
- `ev3_stop(motor)`: cause the motor (which you get from the previous functions) to stop rotating.

Color sensor:
- `ev3_colorSensor()`: returns the connected color sensor.
- `ev3_colorSensorRed(colorSensor)`: returns the red value read from the `colorSensor`, it's a number within the range of 0 to 1020.
- `ev3_colorSensorGreen(colorSensor)`: returns the green value read from the `colorSensor`, it's a number within the range of 0 to 1020.
- `ev3_colorSensorBlue(colorSensor)`: returns the blue value read from the `colorSensor`, it's a number within the range of 0 to 1020.
- `ev3_reflectedLightIntensity(colorSensor)`: return the percentage of the reflected light intensity.

Touch Sensor
- `ev3_touchSensor1()`: returns the touch sensor connected to the port 1.
- `ev3_touchSensor2()`: returns the touch sensor connected to the port 2.
- `ev3_touchSensorPressed(touchSensor)`: returns a value based on the amount of pressure detected by the touch sensor.

Ultrasonic Sensor
- `ev3_ultrasonicSensor()`: returns the connected ultrasonic sensor.
- `ev3_ultrasonicSensorDistance(ultrasonicSensor)`: returns the distance between the sensor and an object in centimeters (cm).

Gyro Sensor
- `ev3_gyroSensor()`: returns the connected gyro sensor.
- `ev3_gyroSensorRate(gyroSensor)`: Returns the value of the gyro sensor.

Miscellaneous
- `ev3_pause(time)`: Pauses the program for a specified amount of time in milliseconds.
- `ev3_runUntil(terminatingCondition, task)`: repeatedly executes `task()` until `terminatingCondition()` is satisfied, note that both of the two arguments are **functions**.

Part of the fun is learning how to troubleshoot. If you have difficulties, start by googling your problems. For debugging, you can use the `display` function in your programs. The output of `display` will then appear on your screen.

## 4. Assessment

Once you have built your robot, you will need to test it to make sure that it works. This mission consists of **four** tasks, which will prepare your team for the climax of this series of assignments: the Sumobot contest!

### Submission

Submit your programs for all tasks by the deadline specified on Source Academy. Only one member of the team needs to upload the program, as stated before.

As part of the submission process, you will be required to demonstrate your robot in front of your Avenger as well. This will be done during _during Week 8 Studio (8 October or 9 October)_. The Avenger will update and finalize your grade after the completion of your demo. The tracks for task 3 and 4 will be available for demo purposes outside SR1 over the period of this mission.

## 5. Kit Return

The robot should be returned _during Week 10 Studio (22 October or 23 October)_. Please make sure all parts in the inventory list are present in the box, and that you haven't lost anything! You will be asked to do an inventory check before the return.

**Also, make sure you have erased all the data on the SD card. To make it easier, you should just format the card.** Marks will be deducted if you do not erase data on your SD card.

Have fun!