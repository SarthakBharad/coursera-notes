---
title: Hardware
description: What is inside a computer, how the CPU and RAM work together, storage, power, mobile devices, connectors, displays, the BIOS, and building a PC step by step.
updated: 2026-12-26
---

These notes cover the Module 2 videos and readings, and expand on each idea so that someone with **no background in computers** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the course simplified something, misspoke or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: A First Look Inside](#part-1-a-first-look-inside) — the outside, the inside, and the six core components
2. [Part 2: How Programs Run](#part-2-how-programs-run) — from the hard drive to RAM to the CPU, buses, registers, cache, and the clock
3. [Part 3: The CPU](#part-3-the-cpu) — instruction sets, sockets, cooling, and 32-bit vs. 64-bit
4. [Part 4: RAM](#part-4-ram) — volatile memory, DRAM, SDRAM and DDR, and choosing the right sticks
5. [Part 5: The Motherboard](#part-5-the-motherboard) — chipsets, expansion slots, and form factors
6. [Part 6: Storage](#part-6-storage) — units of data, HDD vs. SSD, and SATA vs. NVMe
7. [Part 7: Power](#part-7-power) — AC and DC, voltage, current, wattage, and choosing a power supply
8. [Part 8: Mobile Devices and Batteries](#part-8-mobile-devices-and-batteries) — integrated hardware, systems on a chip, charging, and BYOD
9. [Part 9: Peripherals and Connectors](#part-9-peripherals-and-connectors) — USB, display, network, and legacy connectors
10. [Part 10: Mobile Display Types](#part-10-mobile-display-types) — LCD, OLED, mini-LED, and micro-LED compared
11. [Part 11: BIOS, Drivers and Starting Up](#part-11-bios-drivers-and-starting-up) — drivers, BIOS and UEFI, POST beep codes, CMOS, and reimaging
12. [Part 12: Building a Computer](#part-12-building-a-computer) — static protection and a full assembly walkthrough
13. [Part 13: Repairing Mobile Devices](#part-13-repairing-mobile-devices) — warranties, RMA, factory resets, and good repair habits
14. [Glossary](#glossary)
15. [Key Takeaways](#key-takeaways)
16. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: A First Look Inside

### 1.1 Hardware and ports

**Hardware** is every part of a computer you can physically touch. A typical **desktop** setup is a computer that sits on or under a desk, plus a monitor, a keyboard and a mouse, and perhaps a webcam, speakers or a printer.

On the back of the machine you find the power socket and a row of **ports**: connection points for plugging in devices that extend what the computer can do. A handful of them covers the basics:

- a port for the monitor
- a few ports for the keyboard and mouse
- a network port for a wired internet connection

A laptop has the same things, but the monitor and keyboard are built in, and the internal parts are packed tightly so the machine is portable.

> **Key idea:** Once you understand how one computer is put together, you understand them all. Desktops, laptops, servers and phones use the same kinds of components in different sizes.

### 1.2 The six core components

| Component | What it does | Everyday comparison |
|---|---|---|
| **CPU** (central processing unit) | Does the calculations and data processing | The brain |
| **RAM** (random access memory) | Holds what you are working on right now | Short-term memory |
| **Hard drive** | Keeps programs, music, pictures and documents permanently | Long-term memory |
| **Motherboard** | Holds everything in place and lets the parts communicate | The body or circulatory system |
| **Power supply** | Turns wall electricity into a form the parts can use | The digestive system: it turns food into usable energy |
| **Heat sink and fan** | Carry heat away from the CPU | Sweating |

When you open a desktop you often cannot see the CPU at first, because the heat sink sits on top of it.

**Why it matters for IT support.** The IT department looks after the hardware a company uses. Knowing the internals is what lets you work out that a dead screen is a cable problem and not a broken computer.

---

## Part 2: How Programs Run

### 2.1 The chef and the recipes

A **program** is a set of instructions that tells the computer what to do. Your browser, music player and text editor are all programs. They live on **durable** storage such as a hard drive, which means they are still there after the power goes off.

> **Analogy — the kitchen:** This picture runs through the whole lesson.
> - A program is a **recipe**.
> - The hard drive is the **cookbook** where all recipes are kept.
> - The CPU is the **chef**, who can cook faster than she can read.
> - RAM is the **counter** beside her. We copy the recipe we need onto the counter, so she never has to go and search the cookbook.
> - The registers are her **chopping board**, where the ingredients of the current step lie.

So running a program means: copy it from the hard drive into RAM, then let the CPU work through it one instruction at a time. For a sandwich, the chef gets "take two slices of bread", then "spread peanut butter on one", and so on. In reality each line arrives as 1s and 0s.

```
 Hard drive  ──copy──►  RAM  ──one instruction at a time──►  CPU
 (cookbook)            (counter)                            (chef)
 slow, permanent       fast, temporary                      does the work
```

### 2.2 The external data bus

The bits travel along the **external data bus (EDB)**, a row of wires connecting the parts of the computer. A wire with voltage on it carries a 1, a wire without carries a 0.

The EDB comes in different widths: 8, 16, 32 or 64 wires. More wires means more bits moved at the same moment. With an 8-bit bus you move one byte at a time, and with a 64-bit bus eight bytes.

> **Analogy:** The EDB is a motorway and each wire is a lane. Eight lanes let eight cars (bits) arrive side by side, and 64 lanes let 64 arrive.

### 2.3 Registers

Inside the CPU are **registers**, tiny storage spots that hold the values being worked on at this instant. To add two numbers:

1. The first number goes into register A.
2. The second number goes into register B.
3. The CPU adds them and puts the result into register C.

### 2.4 Finding things in RAM: the MCC and the address bus

RAM can hold billions of rows of data, and the CPU may need any of them at any moment. **Random access** means it can reach every row equally quickly, unlike a tape that has to be wound to the right place.

Sending all of RAM over the EDB would be hopeless, so there is a go-between, the **memory controller chip (MCC)**. It works with a second set of wires, the **address bus**, which carries the *location* of data but never the data itself.

```
            1. "I need row 3"  (address bus)
   ┌─────┐ ─────────────────────────► ┌─────┐ 2. look up  ┌─────┐
   │ CPU │                            │ MCC │ ──────────► │ RAM │
   └─────┘ ◄───────────────────────── └─────┘ ◄────────── └─────┘
            4. contents of row 3 (EDB)         3. row 3
```

> **Analogy:** You hand a librarian a shelf number (address bus). They fetch the book and hand it to you (EDB). The slip of paper is not the book.

> **Going further:** The address bus explains a famous limit. With 32 address wires there are 2³² = 4,294,967,296 possible addresses, one per byte, which is 4 GB. That is why ordinary 32-bit systems cannot make full use of more than 4 GB of RAM. In modern CPUs the memory controller sits inside the CPU itself, not on a separate chip.

### 2.5 Cache

RAM is fast, but not as fast as the CPU. So the CPU keeps copies of data it uses often in its own small, very fast memory: **cache** (pronounced "cash").

> **Analogy:** RAM is a refrigerator. It holds plenty, but you have to walk over and open it. Cache is what you have in your pocket: very little, and instantly available.

There are three levels:

| Level | Size | Speed | What it holds | Where |
|---|---|---|---|---|
| **L1** | Smallest | Fastest | Data the CPU is using right now | Usually one per core |
| **L2** | Medium | Medium | Recently used data not in use at this moment | Usually one per core |
| **L3** | Largest | Slowest of the three, but still about twice as fast as RAM or better | The first stop for data arriving from RAM | Usually shared by all cores |

A **core** is a complete processing unit inside a CPU. A quad-core CPU is like four chefs in one kitchen.

The idea of caching is used far beyond the CPU. Whenever fetching something involves a long trip (over a network, from a disk, from a cloud service), keeping a local copy of recently used data saves repeating the trip. Your browser does exactly this with images from websites.

### 2.6 The clock

How does the CPU know when one instruction ends and the next begins? It has an internal **clock**. A special wire, the **clock wire**, carries a regular pulse of voltage, and each pulse is a **clock cycle**. On every tick the CPU does one step of work.

**Clock speed** is the maximum number of cycles in a given time. A CPU labelled 3.4 GHz can run at up to 3.4 billion cycles per second.

> **Clarification:** The label is a limit, not a constant. CPUs slow down when idle to save power, and many modern ones have a higher "boost" speed for short bursts. Clock speed also only allows a fair comparison between chips of the same design: a newer 3.0 GHz CPU can easily beat an older 3.6 GHz one, because it gets more done per cycle.

### 2.7 Overclocking

**Overclocking** means running a CPU faster than its manufacturer specified, for example 3.5 GHz instead of 3.2 GHz. People do it for demanding work such as gaming or video editing. Three values are involved:

- **Base clock:** the reference frequency everything is derived from.
- **Core frequency:** the base clock multiplied by the **core multiplier**. For example 100 MHz × 35 = 3.5 GHz.
- **Core voltage:** a faster CPU needs more power, so the voltage is raised in very small steps.

> **Warning:** Overclocking can overheat the CPU and the parts around it, cause crashes, shorten the computer's life and void the warranty. The course's own advice is to buy a CPU that is fast enough in the first place.

**If you are asked to do it anyway,** make sure the person requesting it understands the risks. Then:

1. **Check that it is supported.** Only some CPU models are unlocked for overclocking, and most laptop CPUs are not. The motherboard has to support it too.
2. **Clean the inside.** Switch off, unplug, put on an anti-static wristband and remove dust with compressed air, especially around the CPU, fans and vents.
3. **Fit a better cooler.** This step is critical. The cooler that came with the computer is probably not enough.
4. **Follow the manufacturer's guide.** Intel and AMD both publish guides and tools. In outline:
   1. Run a **benchmark** (a standard performance test) to record normal performance.
   2. Set every core multiplier to the lowest one's value, using the manufacturer's software or the BIOS, and reboot.
   3. Raise each multiplier by 1.
   4. Run a stability test. Watch the temperature warnings above all.
   5. If it is stable, reboot and repeat. If it becomes too unstable, go back to the last stable setting and stop.

On voltage, the reading suggests steps of 0.05 V when the CPU seems short of power, or 0.01 V when recovering from a crash, and never above 1.4 V without specialised cooling.

> **Clarification:** Safe voltages differ from one CPU generation to the next, and for some modern chips 1.4 V is already too much. Use the limit in the documentation for the exact model, not a general number.

> **Try it (how programs run):**
> 1. Put these in order from fastest to slowest: RAM, L1 cache, hard drive, L3 cache.
> 2. Which bus carries the location of data, and which carries the data?
> 3. A CPU has a base clock of 100 MHz and a multiplier of 42. What is its core frequency?

---

## Part 3: The CPU

### 3.1 Instruction sets

A CPU understands a fixed list of very simple operations: add, subtract, copy and so on. This list is its **instruction set**, and it is built into the chip. Every program, however complex, is broken down into these small steps.

Different manufacturers can use different instruction sets that achieve much the same results, just as car makers build different engines that all move the car.

You will meet names such as Intel Core i7, AMD Athlon, Qualcomm Snapdragon and Apple's A-series. These are product names for CPUs or chips that contain one.

> **Going further:** Two instruction set families matter most. **x86-64** is used by Intel and AMD in most PCs and servers. **ARM** is used in practically all phones and in Apple's M-series Macs. A program built for one does not run directly on the other.

### 3.2 Sockets

A CPU plugs into a **socket** on the motherboard, and the two must match. The course covers two main types:

| Socket type | Where the pins are | What the CPU's underside looks like |
|---|---|---|
| **LGA** (land grid array) | On the motherboard, in the socket | Flat contact points that look like dots |
| **PGA** (pin grid array) | On the CPU itself | Many tiny pins sticking out |

> **Tip:** In **P**GA, the **P**rocessor has the **p**ins.

Sockets also come in different sizes and versions. The box of the CPU and the motherboard says which socket they use, and the motherboard manufacturer's website lists compatible CPUs. Check before buying. You cannot assume that any two parts fit together.

### 3.3 Cooling

A working CPU gets hot. A **heat sink** is a block of metal with many fins that draws heat out of the CPU, and a fan blows that heat away. Without it, a CPU overheats and shuts down within a short time.

### 3.4 32-bit and 64-bit architecture

CPUs are described as **32-bit** or **64-bit**. This tells you how much data the CPU handles efficiently in one go. In practice the biggest difference is memory:

| | 32-bit | 64-bit |
|---|---|---|
| Memory addresses | 2³² (4 GB) | 2⁶⁴ in theory |
| Memory one app can use on Windows | As little as 2 GB | Up to 128 TB of virtual address space |
| Typical today | Old machines and old software | Practically everything new |

> **Clarification:** The reading says 64-bit applications can reach "18.4 million petabytes". The right unit is **terabytes**: 2⁶⁴ bytes is about 18.4 million TB, or 18.4 exabytes. No real computer comes anywhere near it.

**When to choose the 64-bit version of an application.** The reading uses Microsoft Office as its example. Choose 64-bit when you

- work with very large data sets, such as huge Excel workbooks with complex calculations and links to databases
- use add-ins that would eat up a 32-bit app's limited address space
- work with very large pictures, videos or animations in PowerPoint
- have project files over 2 GB
- develop in-house Office solutions and need to deliver both versions
- use the Large Number data type in Access

**When 32-bit is still the right choice.** Almost always the reason is **compatibility with something old**:

- add-ins or controls that exist only as 32-bit versions
- VBA code whose `Declare` statements call 32-bit Windows functions and cannot be updated
- 32-bit MAPI applications for Outlook, or a 32-bit OLE server
- 32-bit Access files (`.mde`, `.ade`, `.accde`) that cannot be recompiled
- the Legacy Equation Editor or WLL add-ins in Word
- an old media file in a presentation with no 64-bit codec

> **Key idea:** Default to 64-bit. Pick 32-bit only when something you depend on has no 64-bit version.

---

## Part 4: RAM

### 4.1 Volatile memory

Almost all RAM is **volatile**: it loses its contents when the power goes off. That is why an unsaved essay disappears in a power cut, and why progress since your last save point vanishes when a console switches off. Until you save, your work exists only in RAM.

A phone or laptop with 16 GB of RAM can hold up to 16 GB of running programs and their data at once. More RAM mainly means you can keep more things open without slowing down.

### 4.2 Types of RAM

| Type | Stands for | What is special |
|---|---|---|
| **DRAM** | Dynamic RAM | Stores each bit in a microscopic **capacitor**: charged = 1, discharged = 0 |
| **SDRAM** | Synchronous DRAM | Runs in step with the system clock, so data is processed faster |
| **DDR SDRAM** | Double data rate SDRAM | Faster, uses less power, larger capacity. Usually just called **DDR** |

DDR has gone through several generations: DDR1, DDR2, DDR3, DDR4 and now DDR5.

> **Clarification:** The video calls DDR4 the latest and fastest type. **DDR5** has since replaced it in new computers, although plenty of DDR3 and DDR4 machines are still in use.

> **Going further:** "Dynamic" refers to the capacitors leaking their charge. The memory has to refresh every bit many times per second, which is also why everything is lost without power. "Double data rate" means data is sent twice per clock cycle, on the rising and on the falling edge of the pulse.

### 4.3 Sticks and slots

DRAM chips are mounted on a small circuit board called a **DIMM** (dual inline memory module), or "RAM stick". You buy it by capacity, for example an 8 GB stick, and not by the number of chips.

Each DDR generation has a different pin layout and a notch in a different place, so a DDR4 stick physically does not fit a DDR5 slot. Laptops usually use a shorter version called **SO-DIMM**.

> **Key idea:** As with the CPU, the motherboard decides which RAM you can use. Check the supported DDR generation, the maximum capacity and the number of slots.

---

## Part 5: The Motherboard

The **motherboard** connects all components, routes power from the power supply to them, and lets you add features through expansion cards. Three characteristics tell you what a board can do.

### 5.1 Chipset

The **chipset** controls how components talk to each other. Traditionally it is two chips:

- **Northbridge** connects the fast parts: RAM and video cards.
- **Southbridge** looks after input and output (I/O), such as hard drives and USB devices.

In modern CPUs the northbridge's work has moved into the CPU itself, so there is no separate northbridge any more.

**Peripherals** are the external devices you connect, like a mouse, keyboard or monitor.

### 5.2 Expansion slots

**Expansion slots** let you add cards that give the computer new abilities, such as a better graphics card. The current standard is **PCI Express (PCIe)**, short for Peripheral Component Interconnect Express. The slot is a long narrow connector on the motherboard, and the card looks like a smaller circuit board that plugs into it.

> **Going further:** PCIe slots come in sizes named x1, x4, x8 and x16. The number is the count of data lanes. Graphics cards use the long x16 slot.

### 5.3 Form factor

The **form factor** is the size and layout of the board. It determines which case fits, how much can be built in and which expansion slots are available.

| Form factor | Size | Typical use |
|---|---|---|
| **ATX** (Advanced Technology eXtended) | Full size, and the most common in desktops | Workstations, gaming PCs, anything with many cards |
| **microATX** | A shorter ATX variant | Smaller office PCs |
| **ITX** (Information Technology eXtended) | Much smaller: mini-ITX, nano-ITX, pico-ITX | Compact PCs, media centres, small devices |

> **Clarification:** The video describes the Intel NUC, a very small PC, as using a variation of ATX and then lists ITX sizes. Mini-, nano- and pico-ITX belong to the ITX family. Also, the course glossary's definition of "form factor" as a mathematical ratio of volume to height comes from a different field. In computing it simply means the standard size, shape and layout of a part.

**Why it matters for IT support.** Imagine walking all the way to a user's desk with a new graphics card, only to find it does not fit their motherboard. Look up the board before you go.

---

## Part 6: Storage

### 6.1 Units of data

The smallest unit is the **bit** (one 0 or 1). Eight bits make a **byte**, enough for one letter, digit or symbol. Beyond that there are two naming systems, and confusing them causes a lot of puzzled questions from users.

- **Decimal units** (kilo, mega, giga, …) count in powers of 10. They follow the metric system and are used to market drives.
- **Binary units** (kibi, mebi, gibi, …) count in powers of 2, which is how computers address memory. The names join the start of the metric prefix with the start of "binary". They are defined by the IEC and ISO standards.

| Decimal unit | Bytes | Binary unit | Bytes | Binary is larger by |
|---|---:|---|---:|---:|
| Kilobyte (KB) | 10³ = 1,000 | Kibibyte (KiB) | 2¹⁰ = 1,024 | 2.4% |
| Megabyte (MB) | 10⁶ | Mebibyte (MiB) | 2²⁰ = 1,048,576 | 4.9% |
| Gigabyte (GB) | 10⁹ | Gibibyte (GiB) | 2³⁰ = 1,073,741,824 | 7.4% |
| Terabyte (TB) | 10¹² | Tebibyte (TiB) | 2⁴⁰ = 1,099,511,627,776 | 10.0% |
| Petabyte (PB) | 10¹⁵ | Pebibyte (PiB) | 2⁵⁰ | 12.6% |
| Exabyte (EB) | 10¹⁸ | Exbibyte (EiB) | 2⁶⁰ | 15.3% |
| Zettabyte (ZB) | 10²¹ | Zebibyte (ZiB) | 2⁷⁰ | 18.1% |
| Yottabyte (YB) | 10²⁴ | Yobibyte (YiB) | 2⁸⁰ | 20.9% |

The gap grows with every step. At a kilobyte it hardly matters, at a terabyte it is a tenth.

> **Clarification:** The video says a kilobyte is 1,024 bytes, while the reading says 1,000. Strictly, 1,000 is a kilobyte and 1,024 is a kibibyte, but in everyday use, and in Windows, "KB" often means 1,024.

> **Example — "Where did my storage go?":** A user buys a 1 TB drive and Windows shows about 931 GB. Nothing is missing. The maker counts 1,000,000,000,000 bytes, while Windows divides by 1,024 three times and still writes "GB".

**How big is that?** Rough figures from the course:

| Size | Holds roughly |
|---|---|
| 1 KB | A short text file or a tiny 16×16 pixel icon |
| 1 MB | A minute of MP3 music or a short novel |
| 1 GB | 300 high-resolution images |
| 1 TB | 200,000 songs or 300 hours of video |
| 1 PB | 1.5 million CD-ROMs |

With an average song of 3 MB, a 500 GB drive holds about 165,000 of them (500,000 MB ÷ 3 MB).

### 6.2 HDD and SSD

A **hard disk drive (HDD)** stores data on spinning platters, read by a moving mechanical arm. Its speed is given in **RPM** (revolutions per minute): 5,400 and 7,200 are typical, and higher is faster.

A **solid state drive (SSD)** has no moving parts. It stores data on microchips, much like a USB stick.

| | HDD | SSD |
|---|---|---|
| How it stores data | Magnetically, on spinning platters | Electrically, in flash memory chips |
| Speed | Slower | Much faster |
| Risk from bumps and drops | Higher, because of the moving parts | Lower |
| Size and shape | Bulkier | Slimmer |
| Price per GB | Cheaper | More expensive |
| Good for | Large files, backups, archives | Operating system and programs |

There are also **hybrid** drives that combine both: SSD speed for what matters, such as starting up, and HDD capacity for ordinary file storage. Many desktops simply use one of each.

> **Warning:** Every drive fails eventually, SSDs included. Keep a **backup**, meaning a second copy of your data somewhere else. Losing data from a crashed drive is one of the most common disasters you will meet in IT support.

### 6.3 How drives connect

**ATA** is the most common family of drive interfaces. Its most popular member is **Serial ATA (SATA)**, which uses a single slim cable for data. SATA drives are **hot swappable**: you can plug them in without switching the computer off.

SSDs then became faster than SATA could handle, so a new standard was made: **NVM Express (NVMe)**. An NVMe drive has no cable. It plugs into an expansion slot on the motherboard and moves far more data.

| | SATA | NVMe |
|---|---|---|
| Connects through | A data cable and a separate power cable | A slot on the motherboard, using PCIe |
| Rough top speed | About 550 MB/s | Several thousand MB/s |
| Used for | HDDs and older or cheaper SSDs | Fast SSDs |

> **Clarification:** Hot swapping only works safely when the motherboard and its settings support it. If you are not sure, shut the machine down first.

> **Try it (storage):**
>
> 4. A user asks why their new 2 TB drive shows only about 1.8 TB. What do you tell them?
> 5. You have one small SSD and one large HDD. Which gets the operating system, and which gets the photo archive?

---

## Part 7: Power

### 7.1 AC, DC and the power supply

There are two kinds of electricity:

- **Direct current (DC)** flows in one direction. Computers need this.
- **Alternating current (AC)** keeps changing direction. This is what comes out of the wall.

The **power supply unit (PSU)** converts wall AC into low-voltage DC. AC fed directly to the components would destroy them. A PSU has a fan, a label with its voltage information, a socket for the power cable, and a bundle of cables for the motherboard and drives.

### 7.2 Volts, amps and watts

> **Analogy — the water pipe:**
> - **Voltage (volts, V)** is the water pressure.
> - **Current (amps, A)** is how much water actually flows.
> - **Power (watts, W)** is the total work the water can do. It depends on both.

> **Key idea:** Watts = volts × amps.

**Voltage must match.** Electricity is pushed by voltage, so too much of it damages a device. The instructor plugged a 120 V appliance into a 220 V outlet on holiday and fried the charger. The other way round, a 220 V device on 120 V gets too little. It may run poorly, and that can damage it over time.

**Current only has to be sufficient.** A device pulls the amps it needs. A 2.1 A charger can charge a device faster than a 1 A charger, because it can supply more current. It does not force the current in.

**Wattage must be enough.** If the PSU's wattage is too low, the computer will not run. A PSU that is larger than necessary does no harm, because the system only draws what it needs.

> **Example:** A charger marked 5 V and 2.1 A delivers up to 5 × 2.1 = 10.5 W. One marked 5 V and 1 A delivers up to 5 W.

### 7.3 Choosing a power supply

1. **Input voltage of the country.** Wall sockets differ:

| Region | Common wall voltage |
|---|---|
| North and Central America, parts of South America | 110–127 V AC |
| Most other countries, including Germany (230 V) | 220–240 V AC |

2. **Total wattage.** This depends on the motherboard, CPU, drives, cards and peripherals. About 500 W powers most basic desktops. Gaming and video work need more. When in doubt, go larger.

> **Warning:** Some older PSUs have a small switch for choosing 115 V or 230 V. The wrong position can destroy the computer. Most modern PSUs and laptop chargers detect the voltage automatically. Look for "100–240 V" on the label.

### 7.4 When power fails

PSUs die from age, power surges and lightning strikes. A failing one causes all sorts of odd symptoms, and a dead one means the computer does not turn on at all. Testing for power problems and swapping a PSU is standard IT support work.

> **Warning:** Never open a power supply. Its capacitors can hold a dangerous charge even when it is unplugged. A faulty PSU is replaced, not repaired.

> **Try it (power):**
>
> 6. A device needs 12 V and 3 A. What wattage does it draw?
> 7. Can you use a 12 V, 5 A adapter with that device? What about a 19 V, 3 A one?

---

## Part 8: Mobile Devices and Batteries

### 8.1 Mobile devices are computers

Phones, tablets, e-readers, fitness trackers and smartwatches have CPUs, RAM, storage, power systems and peripherals like any other computer. What sets them apart is that they are portable and usually run on batteries.

- **General-purpose** devices, such as smartphones and tablets, do many things.
- **Specialised** devices, such as fitness monitors, e-readers and smartwatches, are optimised for a few tasks.

They are also highly **integrated**. In a desktop you can take the RAM out and hold it. In a phone the CPU, RAM and storage may be soldered to the motherboard. The smaller the device, the more integrated it tends to be.

> **Key idea:** A **system on a chip (SoC)** packs the CPU, RAM and sometimes the storage onto a single chip. It takes less space and uses less battery power than separate parts.

**Peripherals work both ways.** A phone uses Bluetooth headphones as a peripheral. A fitness tracker is a device of its own, but it is also a peripheral of your phone, and it may in turn use a heart rate monitor as *its* peripheral.

### 8.2 Ports on mobile devices

Some mobile devices use standard connectors and others use **proprietary** ones that only the manufacturer uses. There is often a good reason. A waterproof tracker with a micro-USB port would be damaged by water, so it gets a custom charging contact.

Standard connectors to recognise: USB-C, Lightning, mini-USB, micro-USB, micro-HDMI, mini-HDMI and mini DisplayPort.

### 8.3 Rechargeable batteries

Batteries are charged by a charger, a cradle or stand, or a wireless pad that transfers energy by **induction**. The energy can come from a wall outlet, another battery or a solar panel. In every case a **charging circuit** manages the transfer, converting the input to the right output, much like a small PSU.

Batteries wear out. Their life is measured in **charge cycles**: one full charge and discharge.

> **Example:** Using 50% today, recharging, and using 50% tomorrow adds up to one cycle, not two.

Signs of an ageing battery:

- it takes longer to charge
- it holds less than it used to
- the device shuts down unexpectedly
- the device runs slower than usual, because some devices slow themselves down on purpose to get by with an old battery

On some devices you can compare the current cycle count with the number the battery is rated for, to estimate how much life is left.

> **Warning — battery safety:**
> - Use the right charger for the device. A mismatch can damage the battery, the device and the charger.
> - Charge and use batteries only within their safe temperature range.
> - A damaged battery can swell, rupture or catch fire. Do not charge, press or puncture a swollen one. Stop using the device and follow your organisation's procedure for handling it.

**Troubleshooting order.** First confirm that the charger, battery and device are designed to work together. Then look at the cable, the port and the age of the battery.

> **Going further — helping users get more from a battery:** Lower the screen brightness and shorten the screen timeout, look in the battery settings for apps that use a lot in the background, install system updates, keep the device out of hot cars and direct sun, and avoid leaving it completely empty for long periods. iOS and Android both have a low-power mode.

### 8.4 Privacy and BYOD

Mobile devices hold a great deal of personal data. Some organisations let people use their own devices for work, called **bring your own device (BYOD)**. When someone hands you their personal phone, respect their privacy and follow the organisation's policy.

---

## Part 9: Peripherals and Connectors

### 9.1 Mb/s is not MB/s

Before looking at speeds, learn this difference:

- **MB** is a mega**byte**, a unit of storage.
- **Mb/s** (or Mbps) is mega**bits** per second, a unit of transfer speed.

> **Key idea:** One byte is 8 bits, so divide megabits by 8 to get megabytes. Moving 1 MB in one second takes a connection of 8 Mb/s.

> **Example:** A "40 megabit" connection downloads at most 40 ÷ 8 = 5 megabytes per second, not 40.

### 9.2 USB generations

**USB** (Universal Serial Bus) is the most common connection for peripherals and carries both data and power.

![USB 2.0 with a black port at 480 Mbps, USB 3.0 with a blue port at 5 Gbps, and USB 3.1 Gen 2 with a teal port at 10 Gbps](images/usb-generations.png "USB Type-A generations, from the course reading. The lower line shows the real-world speed in bytes.")

| Generation | Usual port colour | Maximum speed | Real-world speed, per the course |
|---|---|---|---|
| USB 2.0 | Black | 480 Mbps | 35–40 MB/s |
| USB 3.0 | Blue | 5 Gbps | About 300 MB/s |
| USB 3.1 (Gen 2) | Teal | 10 Gbps | About 1.2 GB/s |

The colours are a convention, and some manufacturers ignore it.

USB is **backward compatible**: old and new versions work together, at the speed of the **slowest** part in the chain. A USB 2.0 stick in a USB 3.0 port still runs at 2.0 speed, and so does a USB 3.0 drive in a 2.0 port.

> **Going further:** The naming was changed several times. What was launched as USB 3.0 has also been called "USB 3.1 Gen 1" and "USB 3.2 Gen 1". When buying, ignore the version number and look for the speed: 5, 10, 20 or 40 Gbps.

### 9.3 Smaller connectors

![Micro USB, USB-C, USB4 and Lightning connectors side by side](images/usb-c-micro-lightning.png "Micro USB, USB-C, USB4 and Lightning, from the course reading. USB4 uses the same plug as USB-C.")

| Connector | Used for | Notes |
|---|---|---|
| **Micro USB** | Older Android phones, small gadgets | Only fits one way round |
| **USB-C** | Phones, laptops, monitors, chargers | Reversible. Carries data, video and much more power. Up to 20 Gbps per the course |
| **USB4** | Fast laptops, docks, external drives | Uses the USB-C plug and the Thunderbolt 3 protocol. 40 Gbps |
| **Lightning** | iPhones up to the 14 series and older iPad models | Apple only |

> **Clarification:** USB-C describes the **shape of the plug**, not the speed. Two identical-looking USB-C cables can differ widely in speed, power and video support. Also, Apple has moved iPhones from Lightning to USB-C, starting with the iPhone 15 in 2023, though plenty of Lightning devices are still around.

### 9.4 Display connectors

| Connector | Video | Audio | Notes |
|---|:-:|:-:|---|
| **DVI** | Yes | Generally no | Older. Not suitable alone for a presentation with sound |
| **HDMI** | Yes | Yes | Standard on TVs and most computers |
| **DisplayPort** | Yes | Yes | Common on monitors and graphics cards |
| **USB-C** | Yes | Yes | Also carries data and power, if the device supports it |

### 9.5 Communication connectors

![RJ-11 plugs for telephone lines, RJ-45 plugs, F-type connectors for cable internet, and fiber-optic connectors](images/communication-connectors.png "Connectors for telephone, DSL, cable and fiber connections, from the course reading.")

| Service | Cable | Connector |
|---|---|---|
| **POTS** (plain old telephone service) | Twisted pairs of copper wire. Also dial-up internet and alarm systems | **RJ-11** (small) |
| **DSL** (digital subscriber line) | Fast internet over telephone lines, through a modem | **RJ-45** (wider) between modem and computer |
| **Cable internet** | The cable TV network, through a modem | **F-type** (round, screws on) |
| **Fiber optic** | Glass fibers carrying light. Long distances and high bandwidth | Special fiber connectors |

> **Clarification:** RJ-45 is the plug on an **Ethernet** cable. In a DSL setup it links the modem to your computer. The telephone line that goes into the modem typically uses a telephone-type plug.

### 9.6 Legacy connectors and punch down blocks

![A DB9 serial cable and a Molex power cable](images/db9-and-molex.png "DB9 and Molex, from the course reading. The label DB89 is a typo in the original.")

- **DB9** was used for older keyboards, mice and joysticks. You still meet it on tools and network equipment that use a serial connection.
- **Molex** is a 4-pin plug that powers devices *inside* the computer, such as older hard drives, disc drives and some video cards.

![A technician's tool pressing wires into a punch down block](images/punch-down-block.png "A punch down block, from the course reading.")

A **punch down block** is a strip of terminals for joining telephone or data lines. You press each wire into its slot with a special tool, which makes it quick to add or change a connection in a telephone system or a **LAN** (local area network).

> **Try it (connectors):**
>
> 8. Your internet plan is 200 Mb/s. Roughly how long does a 500 MB file take at best?
> 9. You need to connect a laptop to a projector for a video with sound. The options are DVI and HDMI. Which one?

---

## Part 10: Mobile Display Types

IT support staff repair screens and choose devices for employees, so it helps to know what the names on a data sheet mean.

### 10.1 Two basic ideas

- **LCD** (liquid crystal display): liquid crystals act as tiny shutters that control how much light gets through. They make no light of their own, so they need a **backlight**, usually made of LEDs. This is called a **non-emissive** or passive display. The backlight makes the panel thicker and less flexible.
- **OLED** (organic light-emitting diode): every pixel makes its own light from carbon-based material when current flows through it. This is an **emissive** or active display. A black pixel is simply off, which is why black looks truly black.

> **Analogy:** An LCD is a window with adjustable blinds in front of a lamp that is always on. An OLED is a wall of tiny lamps, each with its own switch.

### 10.2 LCD types

| Type | Crystals | Strengths | Weaknesses | Good for |
|---|---|---|---|---|
| **TN** (twisted nematic) | Twisted, and untwist with voltage | Cheap, fast response, high refresh rates | Narrow viewing angles, weak colour and contrast | Basic office work, fast games |
| **IPS** (in-plane switching) | Horizontal | Excellent colour, wide viewing angles | More expensive, traditionally slower, "IPS glow" at an angle | Design, photo and video work, touch screens |
| **VA** (vertical alignment) | Vertical, and tilt with voltage | Strong contrast, deep blacks | Motion blur and ghosting in fast scenes | General use, films |

The **refresh rate** is how many times per second the picture is redrawn. **Response time** is how quickly a pixel changes colour.

> **Clarification:** The reading lists low refresh rates as an IPS weakness, but adds that the technology is improving. Fast IPS gaming monitors are now common.

### 10.3 Emissive and next-generation types

| Type | How it differs | Strengths | Weaknesses |
|---|---|---|---|
| **OLED** | Organic diodes, one per pixel | True blacks, very high contrast, thin, can be flexible or rollable, energy efficient | Sensitive to light and moisture, blue ages fastest, risk of **burn-in** |
| **AMOLED** | OLED with a thin-film transistor controlling each pixel, touch often built in | Fast and even picture, smooth motion. Super AMOLED is easier to view in different lighting | Same as OLED, and harder to manufacture |
| **Mini-LED** | Very small inorganic LEDs, about 50–60 micrometres | Very bright, long-lived, readable in sunlight | As an LCD backlight it keeps the limits of LCD. Costs more than OLED on mobile devices |
| **Micro-LED** | Even smaller inorganic LEDs, about 15 micrometres | Better in almost every respect | Very expensive, not ready for mass production according to the reading |

**Burn-in** is a faint permanent image left by something that was displayed too long, such as a status bar.

> **Clarification:** The reading's summary groups mini-LED and micro-LED under OLED. They work in a similar way, but their diodes are **in**organic, so they are not OLEDs. Most products sold as "mini-LED" today are LCDs with a mini-LED backlight.

---

## Part 11: BIOS, Drivers and Starting Up

### 11.1 Drivers

Press a key and the CPU receives a byte. On its own that byte means nothing, because the CPU has no instructions for dealing with a keyboard. A **driver** is a small program containing the instructions the CPU needs to work with a particular device: keyboard, webcam, printer and so on.

> **Analogy:** A driver is an interpreter between the operating system and a device that speaks its own language.

### 11.2 BIOS and UEFI

But how does the computer use any device *before* the operating system and its drivers are loaded? That is the job of the **BIOS** (the course says basic input output *services*, and you will more often see basic input/output *system*). It is software that initialises the hardware and gets the operating system started.

The BIOS is not on the hard drive. It sits on the motherboard in a **ROM chip** (read-only memory). ROM is **non-volatile**: it keeps its contents without power.

| | RAM | ROM |
|---|---|---|
| Without power | Contents are lost (volatile) | Contents stay (non-volatile) |
| Used for | Running programs | The BIOS |

**UEFI** (Unified Extensible Firmware Interface) is the modern replacement. It does the same job with better support for new hardware, and practically all current computers use it. Many people still say "BIOS" when they mean UEFI.

> **Going further:** Today's "ROM" chips can in fact be rewritten, which is how BIOS updates work. Never switch a computer off during one. It may not start again.

### 11.3 POST and beep codes

When you switch the computer on, the BIOS runs the **power-on self-test (POST)** to find out what hardware is present and whether it works. At this point the video driver has not been loaded, so errors cannot be shown on the screen. Instead the computer beeps.

- A single short beep often means everything is fine.
- Other patterns point to a problem, for example with RAM or the graphics card.

The codes differ between manufacturers, so check the motherboard manual. Some machines have no internal speaker, so silence does not prove anything.

### 11.4 CMOS and BIOS settings

The **CMOS** chip on the motherboard stores basic start-up settings: date, time and how the computer should boot. To change them, press the key shown briefly on the screen at start-up, often `F2`, `F12` or `Del`.

> **Going further:** The settings are kept alive by a small coin battery on the motherboard. If a computer forgets the date every time it is unplugged, that battery is probably empty.

### 11.5 Reimaging

**Reimaging** means wiping a computer and installing a fresh operating system from a **disk image**, which is a copy of an operating system. It is one of the most frequent IT support jobs. The image is on a USB stick, a disc or a server on the network, so you first go into the BIOS and tell the computer to boot from there.

> **Warning:** Reimaging erases the drive. Confirm that the user's data is backed up first.

---

## Part 12: Building a Computer

### 12.1 Protect the parts from static

**Electrostatic discharge** is the small zap you get after walking across a carpet in socks. You barely notice it, but it can destroy a motherboard.

- **Option 1:** every couple of minutes, touch a device that is plugged in but not powered on.
- **Option 2 (more dependable):** wear an **anti-static wristband**. Clip the other end to a bare, unpainted metal surface such as the case.
- Leave parts in their **anti-static bags** until the moment you install them.

### 12.2 Step by step

The build in the videos uses a full-size ATX case and board, an LGA CPU, DDR3 RAM and a SATA SSD. The order is the same for newer parts.

**1. Motherboard**
Match the screw holes of the board to the holes in the case and screw in the **standoffs**: small spacers that lift the board so it does not touch the metal. Some cases have them built in.

**2. CPU**
Hold the CPU by its edges. Line up the **marker** in its corner with the marker on the socket, lay it in without pushing, and close the lever. The lever needs some force. The CPU itself should not.

**3. Thermal paste and heat sink**
Apply **thermal paste** evenly to the top of the CPU. It fills microscopic gaps, so heat passes into the heat sink better. Set the heat sink on top and tighten the screws **in a diagonal pattern**, opposite corners first, so the pressure is even. Then plug the heat sink's fan into the motherboard, which controls its speed.

**4. RAM**
Find the DIMM slots and match the notch in the stick with the ridge in the slot. Press down until both side clips click. If you have fewer sticks than slots, use the slots of the same colour.

> **Going further:** Matching colours usually mark a **dual-channel** pair. Two sticks in the right slots can be read at the same time, which is faster. The motherboard manual shows which slots to use.

**5. Drive**
Slide the SSD into its cage until it clicks. Connect it to the motherboard with a SATA cable, which only fits one way.

**6. Case fan**
Mount it and plug it into the header labelled for the rear fan. The aim is a **wind tunnel**: cool air in at the front, over the components, warm air out at the back.

**7. Power supply**
Hold the cables to the side so they do not scratch the motherboard, slide the unit in and screw it tight. Start all screws by hand, then tighten them. In some cases it is easier to install the PSU before the motherboard.

**8. Power cables**
- The largest plug goes to the motherboard.
- A smaller one powers the CPU.
- SATA power goes to the drives. Molex is the older type, and adapters exist.

**9. Case cables**
Thin cables from the case connect the power button and lights to the motherboard. The layout differs, so use the motherboard manual. Tidy cables improve airflow.

**10. Graphics card**
Press it firmly into the PCIe slot until it clicks and fasten it to the case.

**11. Close up and connect**
Take off the wristband, close the case and connect the keyboard and mouse by USB and the monitor, here by DisplayPort. Then switch on.

### 12.3 If it does not start

- Is the power supply strong enough, plugged in and switched on?
- Are all connectors in the right place and pushed in completely?
- Are RAM and graphics card fully seated?
- Is the monitor cable in the graphics card and not in the motherboard?

At the end of the build in the video, the screen says it found no system disk. That is **not** a fault. The hardware works, but there is no operating system yet. That is the subject of [Module 3](/google-it-support/technical-support-fundamentals/operating-system).

> **Try it (building):**
>
> 10. Why do you apply thermal paste?
> 11. A freshly built PC shows "non-system disk or disk error". Is the hardware broken?

---

## Part 13: Repairing Mobile Devices

There are thousands of different mobile devices, so the course teaches a way of working and not individual repairs.

**Before you touch a screw:**

1. Read your organisation's **policy** on mobile repairs.
2. Check the **warranty**. Repairing a device yourself usually voids it. With special training some repairs may be allowed, for example replacing a cracked screen but not a charging port.
3. If you may not repair it, send it to the vendor or manufacturer. Know the **return merchandise authorization (RMA)** process, the steps for getting a return approved and handled.

**Before sending a device away,** make sure it holds no personal or company data. A **factory reset** removes all data, apps and settings.

> **Warning:** A factory reset cannot be undone. Back up what is needed first, and sign out of the user's Apple or Google account. Otherwise the activation lock can block the next person from using it.

**Good habits during a repair:**

- protect against static discharge
- use the right tools
- keep screws and parts sorted and labelled
- take photos as you go, so you can put it back together
- follow the vendor's documentation
- test the device at the end

---

## Glossary

| Term | Meaning |
|------|---------|
| **Address bus** | Connects the CPU to the memory controller and carries the location of data, not the data itself. |
| **ATA / SATA** | The common family of drive interfaces. Serial ATA uses a single cable for data. |
| **ATX** | The most common motherboard form factor. |
| **Backward compatible** | Older hardware works with newer hardware. |
| **BIOS** | Software on the motherboard that initialises the hardware and starts the operating system. |
| **BYOD** | Bring your own device: using personal devices for work. |
| **Cache** | Small, very fast storage for recently or frequently used data. |
| **Charge cycle** | One full charge and discharge of a battery. |
| **Chipset** | Decides how components on the motherboard talk to each other. |
| **Clock cycle / clock speed** | One tick of the CPU's clock / the maximum number of ticks in a given time. |
| **CMOS** | Chip that stores start-up settings such as date, time and boot order. |
| **CPU** | Central processing unit: performs the calculations. |
| **DDR SDRAM** | Double data rate SDRAM, the type of RAM used today. |
| **DIMM** | Dual inline memory module: a RAM stick. |
| **DisplayPort / HDMI** | Connectors that carry video and audio. |
| **DRAM** | Dynamic RAM: stores each bit in a tiny capacitor. |
| **Driver** | Program with the instructions the CPU needs to use a device. |
| **DVI** | Older connector that generally carries only video. |
| **Electrostatic discharge** | Sudden flow of static electricity that can destroy components. |
| **Expansion slot** | Slot on the motherboard for adding cards. |
| **External data bus (EDB)** | Row of wires that carries data between the parts of a computer. |
| **Factory reset** | Returns a device to its original state and deletes all data. |
| **Form factor** | Standard size, shape and layout of a part. |
| **HDD** | Hard disk drive: spinning platters and a mechanical arm. |
| **Heat sink** | Metal block that draws heat away from the CPU. |
| **Hot swappable** | Can be plugged in while the computer is running. |
| **Instruction set** | The list of instructions a CPU can carry out. |
| **ITX** | Family of motherboard form factors much smaller than ATX. |
| **LGA / PGA** | CPU socket types: pins in the socket / pins on the CPU. |
| **Mb/s** | Megabits per second, a unit of transfer speed. 8 Mb/s = 1 MB/s. |
| **Memory controller chip (MCC)** | The bridge between CPU and RAM. |
| **Motherboard** | Circuit board that connects all components. |
| **Northbridge / Southbridge** | Chips for fast parts (RAM, video) / for input and output (drives, USB). |
| **NVMe** | Fast interface for SSDs that uses a slot instead of a cable. |
| **OLED** | Display in which each pixel makes its own light. |
| **Overclocking** | Running a CPU faster than specified. |
| **PCI Express** | The current standard for expansion cards. |
| **Peripheral** | External device that adds functionality. |
| **Port** | Connection point for a device. |
| **POST** | Power-on self-test run at start-up. |
| **Power supply** | Converts wall electricity (AC) to low-voltage DC. |
| **Program** | Instructions that tell the computer what to do. |
| **RAM** | Random access memory: fast, volatile, short-term memory. |
| **Register** | Tiny storage location inside the CPU. |
| **Reimaging** | Wiping a computer and installing an operating system from a disk image. |
| **RMA** | Return merchandise authorization: process for returning goods. |
| **ROM** | Read-only memory: keeps its contents without power. Holds the BIOS. |
| **RPM** | Revolutions per minute. |
| **SDRAM** | Synchronous DRAM: runs in step with the system clock. |
| **SoC** | System on a chip: CPU, RAM and sometimes storage in one chip. |
| **SSD** | Solid state drive: no moving parts. |
| **Standoffs** | Spacers that raise the motherboard off the case. |
| **Thermal paste** | Improves heat transfer between CPU and heat sink. |
| **UEFI** | Modern replacement for the BIOS. |
| **USB / USB-C** | Universal Serial Bus / its reversible plug for data, video and power. |

---

## Key Takeaways

1. Every computer, phones included, is built from the same parts: **CPU, RAM, storage, motherboard and power supply**.
2. A program is copied from the **drive** to **RAM**, and the **CPU** works through it one instruction at a time.
3. The **address bus** carries locations, the **EDB** carries data, and **cache** keeps frequently used data close to the CPU.
4. **Compatibility comes first.** CPU socket, RAM generation, form factor and slots must match the motherboard.
5. **RAM is volatile** and storage is not. Save your work, and back up your drive.
6. **HDDs** are cheap and roomy. **SSDs** are fast and robust. **NVMe** is faster than **SATA**.
7. **Watts = volts × amps.** Voltage has to match. Amps and watts have to be at least enough.
8. **Mb/s ÷ 8 = MB/s.**
9. Damaged batteries are dangerous. Use the right charger and never puncture a swollen battery.
10. **BIOS/UEFI** starts the hardware, **POST** tests it, and **beep codes** report problems before the screen works.
11. When building a PC: guard against **static**, do not force parts, and test at the end.
12. Before repairing or returning a device, check the **policy**, the **warranty** and the **data** on it.

---

## Answers to the "Try it" Exercises

**How programs run (Part 2)**

1. L1 cache → L3 cache → RAM → hard drive.
2. The **address bus** carries the location, the **external data bus** carries the data.
3. 100 MHz × 42 = 4,200 MHz = **4.2 GHz**.

**Storage (Part 6)**

4. Nothing is missing. The maker counts 2 TB as 2,000,000,000,000 bytes, while Windows counts in powers of 1,024. 2 × 10¹² ÷ 1,024⁴ ≈ **1.82**.
5. The operating system goes on the **SSD**, where speed matters. The photo archive goes on the **HDD**, where capacity matters. Both need a backup.

**Power (Part 7)**

6. 12 V × 3 A = **36 W**.
7. The 12 V, 5 A adapter is fine electrically, provided the plug and polarity match: the voltage is right, and the device only draws the 3 A it needs. The 19 V adapter is **not** fine, because the voltage is too high.

**Connectors (Part 9)**

8. 200 Mb/s ÷ 8 = 25 MB/s, and 500 ÷ 25 = **20 seconds** at best.
9. **HDMI**, because DVI generally carries no audio.

**Building (Part 12)**

10. It fills microscopic gaps between the CPU and the heat sink, so heat is carried away better.
11. Not necessarily. On a new PC it most likely means that no operating system is installed yet. If one *was* installed, check the boot order and the drive.
