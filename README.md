# All-Terrain Obstacle Robot

An original tri-wheel robot designed from scratch for a brand-new obstacle course. Built by a four-person team for the UCL Year 1 Robotics Challenge, April–June 2025.

[Project page](https://www.aryanrishi.com/projects/obstacle-robot) · [Design report (PDF)](https://www.aryanrishi.com/reports/obstacle-robot.pdf) · Videos: [gap crossing](https://youtu.be/IrNiT4VefZA), [line following](https://youtu.be/LCtuqLyVVOg)

<p align="center">
  <img src="media/FullBuild.webp" alt="The finished robot: black acrylic chassis on tri-wheels, with folding antennas for gap crossing and a hook for the zipline" width="720">
  <br>
  <em>The finished robot: tri-wheels for climbing, folding antennas for gap crossing and a pop-up hook for the zipline.</em>
</p>

| **20 cm** | **50 mm** | **17.9 s** |
|:---:|:---:|:---:|
| gap crossed by deploying the antennas as a bridge | steps climbed by rotating the whole tri-wheel | fastest run of the competition: 1st place for speed (the slowest runs took around 4 minutes) |

This is the robot code for team 3 (Ezdubz) for the UCL Robotics and AI Term 3 challenge. 

## Videos

Click either one to watch it on YouTube.

| | |
|:---:|:---:|
| <a href="https://youtu.be/IrNiT4VefZA"><img src="media/gap_crossing.gif" alt="The robot in the gap-crossing video" width="400"></a><br>Crossing the 20 cm gap | <a href="https://youtu.be/LCtuqLyVVOg"><img src="media/line_following.jpg" alt="The robot at the start of a taped line that forks" width="400"></a><br>Autonomous line following |

## The problem

The course was new, so there was no existing solution to copy. One robot had to cover flat ground and 30° inclines, climb steps of 20, 30 and 50 mm, cross a "Giant's Causeway" of uneven blocks and a cratered lunar surface, ride a treadmill, cross a gap, fit through a low tunnel, follow lines and walls, and finish by hanging from a zipline.

<p align="center">
  <img src="media/Course.webp" alt="The obstacle course" width="640">
  <br>
  <em>The course: steps, uneven terrain, a gap, a tunnel and a zipline in one run.</em>
</p>

## Highlights

| | |
|:---:|:---:|
| <img src="media/triwheel_cad.webp" alt="Tri-wheel CAD assembly" width="400"><br>Tri-wheel: rolls on two wheels, rotates to climb | <img src="media/gap_crossing_arm.webp" alt="Assembled gap-crossing antenna" width="400"><br>Gap-crossing antenna with its spring-loaded hook |
| <img src="media/lava_pit_crossing.webp" alt="Robot crossing the gap in testing" width="400"><br>Gap crossing in testing | <img src="media/stair_climb.webp" alt="Robot climbing the stairs in testing" width="400"><br>Stair climb in testing |
| <img src="media/electrical_schematic.webp" alt="Labelled electrical schematic" width="400"><br>Electrical layout | <img src="media/integrated_perfboard.webp" alt="Soldered perforated board mounted in the robot" width="400"><br>The soldered board in the chassis |

## How it works

- **Locomotion.** The front axle uses geared tri-wheels: three small wheels roll normally on flat ground, and the whole cluster can rotate over a step. The same motor drives both modes, and climbing a step means briefly reversing it. Standard rear wheels keep pushing forward while the front climbs.
- **Gap crossing.** Servo-driven antennas, tipped with free-spinning wheels, swing forward to land on the far side of the gap and carry the chassis across.
- **Zipline.** The antennas double as the zipline mount: a spring-loaded folding hook on each one pops up when needed, held by a rocker so it locks onto the wire.
- **Control.** An Arduino Giga R1 runs PID loops for line and wall following, from a line sensor on an adjustable arm and an infrared distance sensor, plus timed routines for the stairs and the gap. A Wi-Fi kill switch can stop the robot remotely; it is off in this code, because `NO_WIFI` is defined in [globals.h](robot_program/globals.h).

Flowcharts: [main program](Program%20Flowcharts/MainProgram.png) · [line following](Program%20Flowcharts/LineFollow.png) · [stairs](Program%20Flowcharts/Stairs.png) · [lava pit](Program%20Flowcharts/Lava%20Pit.png)

## Results

The robot set the fastest time of the competition: **17.9 s, first place for speed**. In evaluation the line following was fast and accurate, and wall following held its distance even on the ramp.

Competition day was harder. Switching from bench power to batteries changed the motor speeds, so the PID loops and timed routines were retuned. On the day the motors couldn't give the stair and gap routines the momentum they'd had in testing the day before, so those sections failed despite working with an identical setup. The control code held up; the failures came from the power and drive train.

**Next steps:** encoder feedback on motor speed, so timed manoeuvres don't depend on battery level; tighter line-following triggers at sharp turns and Y-junctions; more power in the rear drive.

## Guide to use

### Configuration

To start, most key parameters for robot behaviour are contained in the [globals.h](robot_program/globals.h) file, including `#define` statements which will enable or disable features such as debugging, the WiFi kill switch and runtime sensor calibration. 

When using the program, the first thing to do is to pick which of these you want enabled or disabled. 

Then, you will want to set up the obstacle order and count. The obstacles are defined in the `CurrentAction` enum, again in `globals.h`, and the sequence is stored in the constant array `obstacleSequence`.

> Certain obstacles are used as a technical feature for more complex sequencing, and should not be directly included in the array. These are `ACTION_LAVA_PIT_CROSS`, `ACTION_ZIPWIRE_EXTEND` and `ACTION_ZIPWIRE_DRIVE`. These are auto-triggered after their corresponding `APPROACH` actions.

If you are using line following, for more reliable performance, it is recommended to also specify a sequence, using the `NextLineEvent` enum. This sequence is stored in another constant array - `lineEventSequence`. While the robot can perform without this, complex sequences are a challenge, and there are certain edge-cases which can confuse the standard PID approach, especially with junctions. 

There are a number of other parameters in this file, from speeds to timings to sensor thresholds, all of which can also be changed to affect robot behaviour within each obstacle.

### Robot Setup

With the program configured, you can then compile and upload it to the Arduino Giga. When the program starts, the top arms will open up, and unless `NO_SPRING_ARMS` is defined, the first setup stage will begin.

1. The front spring arm should be manually retracted so that it sits within the pink rocker part. Then you can press the kill button at the back of the robot to close the lock on that arm, holding the arm in place. This should then be repeated for the back arm. (Note that the main arms will retract instantly after the second button press, so mind your hands). 

After this, regardless of whether the first stage was run or not, the next stage will begin. If `MANUAL_LINE_CALIBRATION` is not defined, simply press the button again and the line sensor servo will rapidly extend and retract. However, if it is defined, the following should be performed.

2. The sensor will extend and stay there for around 10 seconds. During this time, you should pass the robot back and forward across the line it will need to follow (while keeping the wheels on the floor) in order to threshold the sensor. 

The defaults provided work well for a black line on a white surface, but other cases should be calibrated in this manner. 

Once the sensor has retracted, you can place the robot.

### Starting the Robot

If starting with a line, the robot should be placed either on or directly behind the line it will be following - it defaults to a moderate crawl forward to start, allowing it to find the line if it does not immediately detect it. 

If starting with wall following, it is recommended to place the robot the correct distance away from the wall - although it will correct, it can induce oscillations, especially when simultaneously going over obstacles and making these large corrections. 

Once the robot is placed, the previously mentioned kill switch can be pressed, and the robot will start moving. Pressing this button again, or transmiiting a UDP packed containing the string `"STOP"` (unless `NO_WIFI` is defined) will immediately halt the robot and detach all servos to prevent any injuries.

## Gallery

<details>
<summary>CAD views and build photos</summary>

| | |
|:---:|:---:|
| <img src="media/cad_render.webp" alt="CAD render of the robot" width="400"><br>CAD render | <img src="media/cad_exploded.webp" alt="Exploded CAD view of the robot" width="400"><br>Exploded view of the full assembly |
| <img src="media/TopView.webp" alt="Top view of the robot" width="400"><br>Top view | <img src="media/motor_unit.webp" alt="Upgraded motor unit" width="400"><br>Upgraded motor unit |

<p align="center">
  <img src="media/zipline_hook_cad.webp" alt="CAD of the rocker and hook mechanism" width="240">
  <br>
  <em>Rocker holding the zipline hook in place.</em>
</p>

![Robot Image](Images/Robot.jpg)

</details>

## Team

Han Se Kendall, Aryan Rishi, Arzaan Kapadia, Youran Fang
