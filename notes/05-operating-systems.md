## Operating System Roles

The operating system is at the heart of the modern computer. It plays the same role on Windows, macOS, and Linux.

### Two Interfaces  

- Between you and the computer: translates keystrokes into bits and bytes and displays output on screen
- Between applications and hardware: gives software the memory, storage, and network access it needs

### Layer of Abstraction

The OS hides the details of the hardware from applications. Developers of a new web browser don't design it for every hardware configuration, they design it for common operating systems, and the OS handles the hardware.

### Major Roles

| Role | Details |
|---|---|
| Disk management | A hard drive is like an enormous empty warehouse with no natural organization; the OS builds a folder structure (like aisles and shelving), remembers where all the bits of each file are stored, and puts them back together when you read the file |
| Memory management | Organizes the contents of memory; makes sure each application can only access the memory areas reserved for it (one app accessing another's memory would be a security issue) |
| Task and process management | Each actively running application is a process; the OS makes sure each gets its fair share of the CPU (process scheduling); every OS provides a way to manually kill a process that crashes or won't respond |
| Application management | Another major role of the OS |
| Device management | Runs the drivers that tell the computer how to interact with devices; interprets data received from devices and sends data to them |
| Access control and protection | Makes sure only authorized users get access to the system and that users can't access data beyond their assigned permissions |

Processes include things you use (web browser, Word document, music) and background tasks (syncing files to the cloud, scanning for security issues).

---

## Operating System Types

| Type | Details |
|---|---|
| Desktop, laptop, workstation | Most common: Microsoft Windows and Apple macOS; Apple computers run macOS, most other brands run Windows; Linux is possible but few choose it because consumer software is usually only available for Windows and Mac |
| Chrome OS | Built around Google's Chrome browser; runs on very inexpensive minimal computers called thin clients (Chromebooks); cheap way to get on the web and use software as a service; popular in schools |
| Mobile | Apple iOS (iPhones and iPads); Google Android (wide variety of mobile devices); Microsoft stopped supporting Windows phones and now makes a version of desktop Windows that runs on tablets |
| Server | Similar to desktop operating systems but built for file sharing, web hosting, and other server functions; two major ones: Microsoft Windows Server and many Linux distributions |
| Embedded | Run on IoT devices so they can interact with users, communicate on the network, and do their function; very small with limited functionality because the hardware has limited memory and processing power; many can be stored in firmware, so the device needs no hard drive |

---

## File Systems

The file system describes how data is stored on a disk. The operating system manages it.

- Remembers where the bits that make up a file are stored on the disk
- Organizes files into folders or directories
- Directories are hierarchical: folders can go inside other folders
- Example: a My Documents folder with subfolders for math, science, and history; the science folder holds a Word document report

### Permissions

Control which users and groups can read, write, delete, and modify files. A core feature of the file system.

- Example: owner has read and write permissions; the group "staff" and everyone on the computer can read the file
- For sensitive files, change the setting to limit access to just the owner
- On a Mac: right click the file > Get Info > Sharing and Permissions section

### File Names and Extensions

Every file has a name and an extension. The extension tells the OS and users the file type and which application opens it (example: .docx for Word documents).

Reserved characters that file systems restrict (avoid them to be safe):

- Forward slash and backslash
- Asterisk
- Less than and greater than signs
- Double quote
- Vertical line (pipe)
- Question mark
- Colon

### GUI and CLI Access

| Interface | Details |
|---|---|
| GUI (graphical user interface) | Navigate the file system interactively with mouse, trackpad, and keyboard |
| CLI (command line interface) | Also called console or terminal; navigate using text-based commands; shows file attributes and properties more directly (example: permissions in text form) |

### Compression

Some file systems compress files. Compression replaces duplicate chunks of data with smaller values.

- Example: the full text of Macbeth as an HTML file is 306 KB; compressed to a zip it is 133 KB, less than half
- The word "strange" appears 16 times; the compressed file stores it once and uses a smaller placeholder everywhere else

### Encryption

Makes a file impossible to read without the decryption key. Many file systems can apply encryption automatically to files, folders, and entire disks.

---

## Applications and Processes

Each application is stored as one or more files on the hard drive. Applications are stored in executable files, which the OS runs rather than reads as data.

| OS | Executable Files |
|---|---|
| Windows | Must end with .exe |
| Android | Stored in Android packages with the .apk extension |
| Linux and Unix | No specific extension required; the user sets an attribute on the file marking it executable |

### Processes

A process is an instance of an executable application that is actively in use. Processes are stored in memory and have access to the CPU, memory, and disk.

- Some applications use multiple processes to run more efficiently
- Example: Google Chrome uses a separate process for each open tab, so pages load at the same time and each gets its own resources

### Monitoring Processes

- Mac: Activity Monitor; Windows: Task Manager
- Each line is a single process, with the percent of CPU time used by each and in total
- Useful for troubleshooting performance issues
- Also lets you kill misbehaving processes that consume more resources than expected

### Services

- Processes that run in the background, mostly invisible to the end user
- Manage networking, disk access, memory, and other OS tasks
- Part of the operating system
- Show up in performance monitors, and that information helps when troubleshooting performance problems

---

## Drivers, Interfaces, and Utilities

### Drivers

Software components that tell the operating system how to interact with a particular piece of hardware. They let Windows, Mac, and Linux all use the same printers, monitors, and other peripherals.

- The OS comes pre-installed with hundreds or thousands of common drivers, which makes plug and play possible
- Hardware manufacturers create drivers for each OS they support and make them available to customers
- If hardware doesn't work with plug and play, go to the manufacturer's website and find the driver matching the exact hardware model and your OS version
- The wrong driver can make hardware behave strangely or not work at all

### Interfaces

| Interface | Details |
|---|---|
| GUI | Graphical user interface; point and click with a mouse; the most common way people use computers; access to all OS functionality |
| Console / command line | Text-based interface where you type commands; launch applications, navigate the file system, modify running processes; requires knowing the commands and is technically complex, but skilled administrators and power users often find it faster for administrative tasks |

Console utilities:

- Mac: Terminal (examples: change directories, list files in a directory, delete a file)
- Windows command shell: most commonly used by end users, installed automatically on all Windows systems
- Windows PowerShell: advanced shell with scripting capabilities, favored by system administrators and people who want advanced OS capabilities

### Utilities

Tools that make using the OS easier.

- Activity Monitor (Mac) and Performance Monitor (Windows)
- Schedule tasks to run later
- Accessibility features for the vision and hearing impaired
- Manage disks
- Fine tune other aspects of the OS
