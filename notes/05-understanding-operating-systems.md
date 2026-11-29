## Operating System Functions

Computing devices come in all shapes and sizes, from handheld to desktop, gas pumps to supermarket checkout machines. Every computing device has an operating system.

Personal computing operating systems: Windows, macOS, Chrome OS, Linux, iOS, Android.

### Four Features of Every OS

- Provides a user interface
- Coordinates hardware components
- Monitors health and functionality
- Provides a way to store and retrieve data

### User Interface

Every OS provides a way to interact with the machine.

|Device|Interface|
|---|---|
|Windows PC|Icons to click to open programs, desktop screen for output|
|Smartphone (iOS)|Shows all apps, touchscreen loads an app (example: Safari), swipe left or right to switch apps|
|Tablet|OS and hardware are intimately entwined, one unit|

### Hardware Coordination

The OS enables input, output, and processing hardware to work together. Only the OS has the programming to handle this.

Example, Windows PC running a networked racing game:

- Joystick: steer, accelerate, brake (input)
- Internal processing components: take the input and send it out
- Monitor and speakers: output
- Network interface: keeps all players updated about each other

### Health Monitoring

Example: HWMonitor utility on Windows shows core temperatures of components, electrical usage, fan speeds, and more.

### Data Storage and Retrieval

The OS creates structures for saving files and folders, plus naming systems to access what is saved.

- macOS: hard drive icon on desktop (example: Macintosh HD), double click to open the folder structure, links on the left (example: All My Files) show contents
- Chromebook: designed to always be connected to the internet, uses web-based tools and cloud storage; open all apps > Files app > My Drive to view online files, search or sort by various options

## Operating System Interfaces

Desktop and laptop operating systems look and act alike, and mobile operating systems look and act alike. Developers don't agree on what to call things users interact with.

Task used for comparison: open a web browser, go to a website, download a picture, find the picture. Run a program, have it do something, access the results.

|OS|Default Browser|Open the Browser|Find the Picture|
|---|---|---|---|
|Windows 10|Microsoft Edge|Start menu, taskbar icon, or type "Edge"|File Explorer (taskbar) > Pictures|
|macOS|Safari|Finder > Applications, Launchpad, or dock icon|Finder|
|Linux|Mozilla Firefox (often, varies by distro)|Tools on the left side of the screen|Files (Ubuntu: Nautilus)|
|Chrome OS|Chrome|Common app icons, no taskbar or dock|Files|
|iOS|Safari|Dock|Pictures|
|Android|Chrome (in this implementation)|App icon|Pictures|


## Understanding Virtualization

Virtualization allows multiple operating system environments in one computer. It solves the problem of an application that won't run on the host machine's operating system, without buying a new computer.

### How It Works

Install a hypervisor on the host machine, then install a guest operating system and the needed applications inside it. It is like a computer inside a computer. A small amount of the host machine's CPU, storage, and RAM is allocated to the virtual machine.

|Term|Meaning|
|---|---|
|Host machine|Main physical computer|
|Host operating system|OS running on the host machine|
|Hypervisor|Program that lets a single physical computer run multiple virtual machines|
|Guest operating system|Virtual OS installed inside the hypervisor|

Hypervisor options: VMware, Oracle VirtualBox, Proxmox.

### Example

- Host machine: Windows 11
- Oracle VirtualBox with a Kali Linux virtual machine and a Windows 10 virtual machine
- Run an app that needs Windows 10 inside the Windows 10 VM
- Run Firefox in the Kali Linux box even though the host is Windows

### Uses

- Run an application that only works in a specific OS
- Virtual environment for working with malicious files (security)
