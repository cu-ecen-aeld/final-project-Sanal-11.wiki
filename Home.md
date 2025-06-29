Welcome to the final-project-Sanal-11 wiki!

# Project Overview - Remote-Gpio

Remote access to control Gpio.

<img src="https://github.com/user-attachments/assets/e7e4eeee-8bb1-4bf1-8ced-6f6d8d139ab0" alt="FinalProjectOverview" width="400"/>

# Overview
Will use Flask to create a simple web interface that interacts with the kernel driver, to the control board and that way to turn OFF or ON the connedted device. Plan dosent included the actual connected devce control(relay - device) will be an upgraded/extended plan. The aim that the project can be upgraded to control devices connected to with Realys switches or other switching devices.

https://flask.palletsprojects.com/en/stable

# Target Build System

Plan to use buildroot.

# Hardware Platform

Raspberry Pi-1

https://www.raspberrypi.com/documentation/computers/getting-started.html

https://buildroot.org/downloads/manual/manual.html

# Open Source Projects Used

Base platform buildroot packages already used in assignments.

# Previously Discussed Content

Gpio char driver implementaion, will use some part of the aesdchar driver.

We'll use Flask to create a minimal web interface that interacts with the kernel driver.

# Shared Material
### Flask:
Flask is a micro web framework for Python.
It's called "micro" because it doesn’t come with extra tools (like database layers or form handling) by default—though you can add them.
It’s ideal for small to medium web projects, IoT dashboards, APIs, and quick prototyping.
Can serve HTML pages, process forms, or send data from sensors (especially useful on a Raspberry Pi).

# Source Code Organization

Gpio char driver and Flask web app be configured as external package.

Project link: https://github.com/Sanal-11/AESD_Final_Project.git

Build System: https://github.com/Sanal-11/AESD_Build_System.git

Project wiki link: https://github.com/cu-ecen-aeld/final-project-Sanal-11/wiki

Project schedule: https://github.com/users/Sanal-11/projects/2

# Team project members:

Individual project

# Schedule Page

Include link to shared schedule wiki page below.

https://github.com/users/Sanal-11/projects/2
