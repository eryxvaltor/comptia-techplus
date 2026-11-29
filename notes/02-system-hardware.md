## Basics of Binary

Humans count in base 10 (0-9). Computing devices use wires and electricity, so they use binary (base 2). Electricity on a wire is on (1), no electricity is off (0).

Every wire added doubles the number of combinations. Two wires give 00, 10, 01, 11.

|Wires|Combinations|
|---|---|
|1|2|
|2|4|
|3|8|
|4|16|
|5|32|
|6|64|
|7|128|

### 32-bit and 64-bit

CPUs and operating systems come in 32-bit and 64-bit. The bit count decides how much RAM can be handled.

- 32-bit CPU + 32-bit OS: max 4 GB RAM
- 32-bit = 4,294,967,296 possibilities
- 32 to 33 bit already doubles possibilities
- 64-bit CPU + 64-bit OS: far more than 4 GB RAM

## Decimal, Hexadecimal, Octal

Binary is the only true way to command a computer, but not everything is practical to write in binary. Other notation systems are used in computing and programming.

|System|Base|Digits|
|---|---|---|
|Decimal|10|0-9|
|Binary|2|0, 1|
|Hexadecimal|16|0-9, A-F|
|Octal|8|0-7|

### Hexadecimal

Compact notation for large binary numbers.

- F3 hex = 243 decimal (3 + 16 x 15)
- Same number in binary: 11110011

### Octal

Octa means eight. Octal was once popular for simplifying binary but is less common today. Computers don't understand it directly, so it is converted to binary. It converts easily to binary, decimal, and hex.

Exam: no conversions required.

## Bits and Bytes

A bit is the smallest unit of information, either 0 or 1.

- Nibble: 4 bits
- Byte: 8 bits
- 1 byte = 256 combinations (2^8)

### Storage Units

Order from smallest to largest matters.

|Unit|Size|
|---|---|
|Bit|single 0 or 1|
|Byte|8 bits|
|Kilobyte (KB)|1,024 bytes|
|Megabyte (MB)|1,024 KB|
|Gigabyte (GB)|1,024 MB|
|Terabyte (TB)|1,024 GB|
|Petabyte (PB)|1,024 TB|

### Throughput (Bandwidth)

Throughput is how much data can be transferred between a storage device and a host system in one second. Data moves via wires or over the air (cell, wifi). Large files are broken into pieces, like moving 20 pieces of furniture per hour.

Measured in bits per second.

- 1 bit per second = one 1 or 0 moving down a cable each second
- 8 bits = 1 byte
- 1 million bits per second = 1 megabit per second (Mbps)
- Slowest to fastest: bits per second up to terabits per second
- ISPs measure speed this way

Google has a built-in speed test (search "speed test"). Example result: about 600 Mbps download, about 35 Mbps upload. Download is usually faster than upload. A home connection of 400 Mbps is 400 million bits per second.

File size runs from bits to petabytes. Throughput runs from bits per second to terabits per second.

## Inside a Computer

Computers come in different shapes and sizes depending on the task.

|Type|Description|
|---|---|
|Laptop|Small, lightweight, portable|
|Desktop|Stationary, powerful, more upgradeable|
|Workstation|Robust desktop or laptop for demanding workloads|
|Server|More power than a desktop, for corporate use (services, data storage)|

A server rack holds a battery backup, network storage, firewall, switches, router, and the server itself.

### Internal Components

|Component|Role|
|---|---|
|Motherboard|Main backbone, the nervous system|
|CPU|Brain, sits under a large heat sink and fan|
|RAM|Temporary memory, stick goes in a RAM slot on the motherboard|
|HDD / SSD|Permanent storage for files and data|

CPUs are fast calculators but can't remember anything, so computers need memory. All computers have the same essential components: motherboard, CPU, memory.

## CPUs

CPU stands for Central Processing Unit. It processes data and instructions from memory, which is the thinking of the computer.

- Makers: Intel, AMD (almost every PC-compatible computer)
- Mac: Apple Silicon processor (Apple used to use Intel)

### Speed

CPU speed is measured by clock speed. Higher clock speed means faster processing. Hertz is one cycle per second, and modern CPUs are measured in gigahertz (GHz), billions of cycles per second.

- Fastest: about 5.8 GHz
- Most CPUs: 2.5-4 GHz

### Cores and Threading

A core is a parallel channel for handling tasks at the same time. One core handles one task at a time, two cores handle two. Threading splits a single task into threads that run at the same time. Both terms mean how many parallel tasks the CPU can do.

- Slow video editing: needs more GHz or 6-10 cores instead of quad core
- Gaming and video processing: stronger CPU
- Email and word processing: simpler CPU
- Higher speed + more cores = faster computer

## Motherboards

The motherboard provides connectivity for the computing process components. Everything plugs directly or indirectly into it, and every computing device has one.

### Form Factors

- ATX: modern desktop and workstation
- Micro ATX: smaller version (mu symbol = micro)

### Back Plate Connections

|Connection|Used For|
|---|---|
|Input|Keyboard, mouse|
|Video (4 connectors)|Monitors|
|USB|Thumb drives|
|Networking|Network cable|
|Sound|Speakers|

Monitors and 3D printers also have motherboards. Opening small devices needs specialized tools (iFixit).

## Power Supplies

Computing devices need electricity. There are two types.

|Type|Used By|
|---|---|
|AC (alternating current)|US electric grid, wall sockets (Tesla)|
|DC (direct current)|Computing devices, batteries (Edison)|

Batteries provide DC, so smartphones, tablets, and laptops run on batteries. All devices need a converter from AC to DC.

|Device|Converter|
|---|---|
|Small devices|Wall wart / power adapter, recharges the battery|
|Laptop|Power brick|
|Desktop PC|Power supply unit (PSU), powers components directly with no battery|

A PSU is a big metal box with wires that plug into devices inside the case. A typical desktop uses an ATX power supply (form factor: shape, size, connector types). Smaller computers use smaller power supplies. The cable from the PSU to the wall socket plugs into the back of the computer.

## RAM vs ROM

### RAM (Random-Access Memory)

Volatile, temporary memory that clears when the computer shuts down. It lets the computer run many programs at the same time, and more RAM helps with many windows open.

- Most computers have gigabytes of RAM (example: 32 GB)
- Upgrading RAM is the simplest way to improve user experience
- Usually upgradable: buy and install

### ROM (Read-Only Memory)

Non-volatile memory, so contents stay after shutdown and are available at next boot. Usually houses instructions for the computer to function.

### Other Non-Volatile Storage

HDD and SSD are permanent storage. They hold applications and data.

## Preparing the Work Area

Setting up a workspace involves environment, power, networking, and ergonomics.

### Environment

Computers generate heat from electricity. Baseline is 72°F and 50% humidity.

### Networking

For wired networking, place the desk so a cable can run from the computer to the wall jack.

### Ergonomics

- Monitor 16-24 inches from the user
- Top of monitor at eye level (raise it if too low)
- Wrists not bent
- Chair height: legs at 90 degrees, feet flat on the floor

## Setting Up a Desktop PC

Plug everything in after the work area is ready.

- System unit power
- Monitor power
- Monitor cable into monitor and back of PC
- Keyboard (usually USB)
- Mouse (USB)
- Network cable into back of computer and wall jack
- Speakers (green jack)
- Power on

## Completing PC Setup

Power up the new PC, run through OS setup, then do post-setup tasks. Setup is mostly automated.

### Personalization

Set the time zone (not street address or city) and create a username. The system then has an administrator account and a regular user account.

### Internet

Connect to the internet for post-install tasks.

### Windows Update

Should run automatically. If not, run it first once online. Updates fix/patch problems, close security holes, and add features. Initial update can take a while (downloads, installs, reboots).

- Windows icon > Settings > Windows Update (or search "Windows Update")
- Click Check for Updates

### Uninstall Unneeded Apps

New PCs include trial software and offers (example: Dell). Don't remove anything before knowing what it is.

- Search "Add or Remove Programs"
- Select app, uninstall

### Turn Windows Features On or Off

Lets you add features not installed by default (example: games). Look up unknown features online first.

- Search "Turn Windows features on or off"
- Blue check = installed, no check = not installed
- Example: check Telnet client, click OK

### Peripherals

Add and configure joysticks, printers, etc.

### User Accounts

Settings > Accounts, then sign in or create new accounts. Exam: know where to add or remove accounts. A Microsoft account syncs settings and bookmarks, and Microsoft pushes it over local accounts.

### Finish

Install third-party applications.
