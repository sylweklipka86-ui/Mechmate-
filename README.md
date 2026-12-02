# ♟️ KnightShift
## A Robotic Chess Player

## What is KnightShift?

KnightShift is a project where I am building a robot that can play chess against a human. The robot will use a camera to scan the chessboard and a robotic arm to move real chess pieces on a board.

I wanted to combine my interests chess and engineering to build my first serious project and when i saw a hack club i decided to join and try my best to make something that will realy work.
## How does it work?

The general idea is:

1. A camera takes a picture of the chessboard.
2. The software analyses the board and detects the human player's move.
3. The current game position is updated.
4. Stockfish calculates the robot's next move.
5. The software converts the move into a command for the robotic arm.
6. The arm picks up the chess piece and moves it to the correct square.

The chess software is able to analyse the board, detect moves, update the game state and calculate Stockfish's response. I am now working on connecting it with the physical robot.

## Mechanical Design

I designed the robotic arm in FreeCAD. Most of its parts will be 3D-printed, with metal screws and other hardware used for assembly.

## Current progress

- Designed the main mechanical parts in FreeCAD.
- Created and assembled the gripper.
- Tested the gripper by picking up and lifting a real chess piece.
- Added cable-routing paths to the arm.
- Designed the electronics compartment inside the base.
- Added a mounting hole for the DC power connector.
- Continued improving the design of the arm and its joints.

## Gripper test

I printed and assembled the gripper to check if it could actually pick up a chess piece. The test was successful.

![Gripper lifting a chess piece](Images/gripper_test.jpg)

![KnightShift robotic arm assembly](Images/asamble2.png)

## Electronics

The ESP32-S3 will be the main controller of the robotic arm. It will receive commands from the computer and control the servos through a PCA9685 module.

Planned components:

- ESP32-S3 – main microcontroller.
- PCA9685 – servo controller.
- MG996R servos – main arm joints.
- MG90S servos – smaller joints and gripper.
- External power supply for the servos.
- DC-DC converters for the power supply.

## PCB Design Decision

I was thinking to make  a custom PCB for KnightShift  but I decided to use  modules instead.

The main reason was the limited time available for the project. Designing, checking and ordering a custom PCB would require additional time. I also had to consider the cost of ordering components and PCBs from abroad.
With the recent changes to EU import fees, ordering small electronic parts from platforms such as AliExpress can also become more expensive.
Since the ESP32-S3, PCA9685 and power converters are already available as separate modules I decided that using them would be a more practical solution for this version of KnightShift.
I still prepared a wiring schematic in KiCad to document the connections between the modules. This means the project has an electronics design even though it does not include a custom PCB or Gerber files.I also had to consider the cost of ordering components and PCBs from abroad. Recent changes to EU import rules can add extra costs to small orders from platforms such as AliExpress.

## Electronics documentation

- [KiCad schematic (PDF)](Schematics/KngihtSHift.kicad.pdf)

## Software

The main software is written in Python. It handles the chessboard image, detects moves and uses Stockfish to calculate the robot's response.

libraries used:

- **Python** – main programming language.
- **OpenCV** – image processing.
- **YOLO** – chess piece detection.
- **python-chess** – chess rules, game state and move validation.
- **Stockfish** – chess engine.

## What i have

- Capturing and analysing the chessboard.
- Detecting chess pieces and human moves.
- Updating the game position.
- Checking moves using python-chess.
- Calculating the robot's response with Stockfish.
- Determining which move should be performed by the robotic arm.

## ESP32 Communication

I also started working on communication between the computer and the ESP32-S3.

I wrote firmware in MicroPython that can receive text commands, check their format and respond to them. For example, the command MOVE e2e4 represents a move from square e2 to e4.

The firmware also supports commands such as PING and STATUS, which are useful for testing. I tested the command system using Thonny.

The next step is to connect this firmware with the main Python software using USB Serial communication. After that, I will work on sending movement commands to the robotic arm.

## Project Structure

- `Assamble/` - the assamble file from FreeCAD.
- `STEP/` - Step files.
- `CAD/` – FreeCAD models and exported 3D parts as stl to visualy see the parts.
- `Schematics/` – KiCad schematics.
- `Code/` – Python software and ESP32 codes.
- `Images/` – project photos and screenshots.

## Current Status

**Work in progress.**

The chess software can already analyse the board and calculate the robot's next move. I have also designed most of the mechanical parts and tested the gripper with a real chess piece.

The ESP32 firmware can process test commands, but the complete communication with the computer and servo control are still being developed.

There is still quite a lot to do, especially with assembling and calibrating the arm, but the main parts of the project are coming together.

## Next Steps

- Print the remaining 3D parts.
- Assemble the robotic arm.
- Connect the ESP32 with the main Python software.
- Connect and test the PCA9685 servo driver.
- Calibrate the arm.
- Test moving chess pieces on the physical board.

## Demo

Videos  will be added when the robot is ready.

## Author

Created by me as part of **Hack Club Fallen**:).
