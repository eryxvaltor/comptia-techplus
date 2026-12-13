## How a Computer Works

Any computing device does four basic things: input, storage, processing, output.

| Stage | Details |
|---|---|
| Input | Information provided to the device; from users (keyboard, mouse, tapping the screen, voice), other computers, stored data, or sensors |
| Storage | Keeps some or all of the input; in memory for quick access, or on a hard drive, cloud storage, or another location for more permanent storage |
| Processing | Computer analyzes the data and performs math or other operations; done by the CPU (central processing unit) |
| Output | Computer reports the results of processing; shown on screen, printed, or sent as instructions to another device |

### Thermostat Example

A thermostat is a computer.

| Stage | What Happens |
|---|---|
| Input | User sets the desired temperature (example: 74 degrees); built-in thermometer reports the actual temperature (example: 77 degrees) |
| Processing | Compares: is the current temperature lower than, equal to, or above the desired temperature |
| Storage | Stores the current temperature in memory to show temperature over time |
| Output | Instructions to other devices: too cool = turn on the furnace; too warm = turn on the air conditioning |

---

## Bits and Bytes

Computers work with binary data, zeros and ones. Everything is encoded in binary: operating systems, software, Word documents, video files. Binary is easy to store on disk, keep in memory, or send over a network.

### Bit

The basic unit of storage. A single value, either 1 or 0. Nothing else can go in a bit.

- Magnetic hard drive: divided into billions of tiny spaces, each storing one bit; 1 = magnetic charge, 0 = no charge
- Solid state drive or memory: same process using electricity; 1 = small electrical charge, 0 = no charge

### Combining Bits

Each added bit doubles the number of possible values.

| Bits | Values | Range / Examples |
|---|---|---|
| 2 | 4 | 00 = 0, 01 = 1, 10 = 2, 11 = 3 |
| 3 | 8 | 000, 001, 010, 011, 100, 101, 110, 111 |
| 4 | 16 | |
| 8 | 256 | 0 to 255 |

8 bits = 1 byte. A byte can hold every character and digit a computer system uses. For text, each character is one byte.

### Storage Units

This source uses multiples of 1,000 (earlier notes used 1,024).

| Unit | Size | Typical Use |
|---|---|---|
| Kilobyte (KB) | 1,000 bytes | Text documents, small files |
| Megabyte (MB) | 1,000 KB, a million bytes | Software, audio, video, larger files |
| Gigabyte (GB) | 1,000 MB, a billion bytes | Internal memory (data actively in use) |
| Terabyte (TB) | 1,000 GB, a trillion bytes | Hard drive capacity |
| Petabyte (PB) | 1,000 TB, a quadrillion bytes | Large data center storage systems |

---

## Network Speed

Bytes measure data at rest (memory, hard disk). Networks don't store data, they move it, so capacity is measured by speed: how many bits a network can move per unit of time.

- Measured in bits per second (bps)
- Lowercase b = bits, uppercase B = bytes
- 1 byte = 8 bits, so divide bits per second by 8 to get bytes per second
- Networks send pulses: signal present = 1, no signal = 0

| Network Type | Transmits With |
|---|---|
| Wired | Pulses of electricity over copper wires |
| Wireless | Radio signal pulses over radio waves |
| Fiber optic | Pulses of light over strands of glass |

### Speed Units

| Unit | Size | Typical Use |
|---|---|---|
| Kilobit per second (Kbps) | 1,000 bps | |
| Megabit per second (Mbps) | 1,000 Kbps | Home internet |
| Gigabit per second (Gbps) | 1,000 Mbps | Workplace connection |
| Terabit per second (Tbps) | 1,000 Gbps | Extremely high speed networks inside a data center |

Network speed, throughput, capacity, and bandwidth all refer to the same general concept, measured in bits per second.

---

## CPU Speed

The CPU is the central brain of the computer. Its internal clock times how quickly it can perform a single mathematical operation. The clock ticks billions of times per second.

- Hertz (Hz): one tick per second (a household clock is a 1 Hz clock)
- Early personal computers: megahertz (millions of ticks per second)
- Modern processors: gigahertz (billions of ticks per second)

### Three Measurements

- Data storage on disks and memory: bits and bytes
- Network speed: bits per second
- Computer processing power: Hertz

---

## Notation Systems

| System | Values per Position | Digits |
|---|---|---|
| Binary | 2 | 0, 1 |
| Decimal | 10 | 0-9 |
| Hexadecimal | 16 | 0-9 and A-F (A-F represent 10-15) |
| Octal | 8 | 0-7 |

- Decimal: each added digit multiplies the values by 10 (2 digits = 0-99, 3 digits = 0-999)
- Octal: sits between binary and hexadecimal in complexity; 8 is a power of 2, which aligns with how computers process bits

### Examples

| Decimal | Binary | Hexadecimal | Octal |
|---|---|---|---|
| 5 | 101 | 5 | 5 |
| 10 | 1010 | A | 12 (video says 15, but 10 in decimal is 12 in octal) |
| 123 | 1111011 | 7B | 173 |

### Recognizing Each

- Only zeros and ones: binary
- Digits 0-9: decimal
- Letters A-F mixed with digits: hexadecimal
- Digits limited to 0-7: may be octal

Exam: no converting between hexadecimal or octal values.

---

## Troubleshooting Methodology

| Step | Details |
|---|---|
| 1. Identify the problem | Talk to the end user and identify symptoms (example: slow network, can't access a website); gather as much information as possible; try to duplicate the problem; ask what recently changed (new software, changed components, other technology changes); tackle one problem at a time |
| 2. Establish a theory of probable cause | An educated guess about the most likely cause; question obvious assumptions; consider multiple approaches; team members can divide and conquer different theories; research references, Google (error messages often lead to possible solutions), and vendor knowledge bases |
| 3. Test the theory | Confirm the root cause; if the theory holds, move forward; if not, return to the previous step and test a new theory |
| 4. Establish a plan of action | Resolve the problem and identify other effects on this user or other users; implement the solution yourself or escalate as needed |
| 5. Verify full system functionality | Confirm the system works normally; put preventive measures in place so the problem doesn't recur for this user or affect others |
| 6. Document | Record findings, lessons learned, actions, and outcomes; gives other IT team members a record to follow for similar issues |
