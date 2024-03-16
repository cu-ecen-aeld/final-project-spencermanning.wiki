# Overview
My goals for this project are to create a custom-made Yocto Linux distribution for a Raspberry Pi and utilize an OLED screen to display written numbers. I am motivated by the desire to learn more about embedded systems, Linux kernel customization, and graphical user interfaces on resource-constrained devices. By building a custom distribution, I aim to gain a deeper understanding of the build process, package management, and device driver integration. Additionally, I am excited to explore the capabilities of the OLED screen and develop applications that can effectively display written numbers, potentially for use in educational or informational contexts.

I will first test out the functionality of the linux image on my local Qemu instance (step 1 shown below) and then will put the final image on the hardware (step 2 below).

## Block Diagram
![Block Diagram](ProjectBlockDiagram.png "Block Diagram")

# Target Build System
I will use Yocto for my final project.

# Hardware Platform
TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).
I plan to use a Raspberry Pi 4 Model B as my hardware platform. 
## Relevant Links
* [Basic image for Raspberry Pi page for reference](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi) 
* [OLED Libraries](https://www.arduinolibraries.info/libraries/oled-ssd1306-sh1106)
* [Git repo for OLED SSD1306](https://github.com/adafruit/Adafruit_SSD1306.git)

I will use hardware I already have at my availability.

# Open Source Projects Used
I will be using the open source repo for the Adafruit SSD1306 OLED screen. https://github.com/adafruit/Adafruit_SSD1306.git

# Previously Discussed Content
I will probably use the aesdchar component as a base for my project. I will use the basic funtionality of writing to the kernel module, which then outputs to the OLED screen. 

# New Content
I will be learning how to write and apply Kernel code for a module to write output to an OLEN screen. And applying it to a Raspberry Pi will also be new. In fact, putting code on any hardware was not covered in class so it all will be new. 

# Shared Material
I will be attempting to use the Qemu principels from class to emulate the Raspberry Pi image before actually putting it on the hardware. This will prevent me from having to repeatedly connect and disconnect the SD card each time I make a minor change to the linux distribution. 

# Source Code Organization
Yocto Repository will be hosted [here](https://github.com/cu-ecen-aeld/final-project-spencermanning)

# Schedule Page
[Schedule page](https://github.com/users/spencermanning/projects/3/views/1?groupedBy%5BcolumnId%5D=84441022)