# Welcome to Mr.Assetto's Assetto Corsa Server Manager Wiki!

This wiki provides instructions, background information, and frequently asked questions about the Assetto Corsa Server Manager.

## Background

This application is developed in Java using Apache NetBeans 20 and was initiated on June 5th, 2023. As a novice in coding, I am learning throughout the development process. The project has evolved significantly from its initial concept, with a focus on functionality over aesthetics.

## Instructions

### Initial Setup

1. **Java Requirements**: For optimal compatibility, download Java and Java JDK-19. The launcher checks for these installations, providing download links if absent.

2. **Installation**: 
   - Download the project zip file.
   - Create a new folder and transfer all files and folders from the zip into this folder. Alternatively, move the zip file to the desired location and use the 'Extract Here' option.

3. **Launching the Application**: 
   - Execute 'MrAssettoManager Launcher.exe', a batch script that performs compatibility checks and launches the manager. This approach prevents the command prompt from remaining open. The batch file contains:
     ```batch
     @echo off
     start "" /B wscript.exe "run_program.vbs"
     exit
     ```

