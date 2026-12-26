---
title: Operating System
description: The kernel and user space, files, processes, memory and I/O, logs, booting and boot methods, virtual machines, and installing and using Windows, Linux, ChromeOS and macOS.
updated: 2026-12-26
---

These notes cover the Module 3 videos and readings, and expand on each idea so that someone with **no background in computers** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the course simplified something, misspoke or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: What an Operating System Is](#part-1-what-an-operating-system-is) — the kernel, the user space, and the major operating systems
2. [Part 2: Files and File Systems](#part-2-files-and-file-systems) — file systems, data blocks, metadata, and extensions
3. [Part 3: Processes and Memory](#part-3-processes-and-memory) — programs vs. processes, time slices, and virtual memory
4. [Part 4: Input and Output](#part-4-input-and-output) — drivers, device communication, and finding the bottleneck
5. [Part 5: Interacting with the OS](#part-5-interacting-with-the-os) — GUI, CLI, and the shell
6. [Part 6: Logs](#part-6-logs) — the system's diary
7. [Part 7: Booting](#part-7-booting) — the boot process, boot order, and boot methods
8. [Part 8: Mobile Operating Systems](#part-8-mobile-operating-systems) — how phones and gadgets differ
9. [Part 9: Choosing and Installing an OS](#part-9-choosing-and-installing-an-os) — the questions to ask, installation media, and virtual machines
10. [Part 10: Windows](#part-10-windows) — installing Windows 10, the desktop, and Windows 10 vs. 11
11. [Part 11: Linux](#part-11-linux) — installing Ubuntu, the desktop, and first shell commands
12. [Part 12: ChromeOS and macOS](#part-12-chromeos-and-macos) — the browser-based OS and Apple's desktop
13. [Part 13: Remote Connections](#part-13-remote-connections) — SSH, RDP, and VPN terms from the module's glossary
14. [Glossary](#glossary)
15. [Key Takeaways](#key-takeaways)
16. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: What an Operating System Is

### 1.1 Why it matters for IT support

Everything a person does on a computer, from browsing to gaming, goes through the operating system. When an application will not start or a game's graphics look wrong, you need to understand the layer underneath to fix it.

The instructor for this module is **Cindy Quach**, a Site Reliability Engineer at Google. She started out as an IT support specialist on her college campus. Her first self-built computer did not work because some of the parts were incompatible, and she got it running through trial, error and long searches.

### 1.2 Kernel and user space

> **Key idea:** An **operating system (OS)** is the whole package that manages the computer's resources and lets us interact with it. It has two parts: the **kernel** and the **user space**.

- The **kernel** is the core. It talks directly to the hardware and manages resources. You never use it directly.
- The **user space** is everything outside the kernel: programs, settings, menus, windows.

```
┌────────────────────────────────────────────┐
│ USER SPACE   browser, text editor, music   │
│              player, settings, desktop     │
├────────────────────────────────────────────┤
│ KERNEL       files · processes · memory ·  │
│              input/output                  │
├────────────────────────────────────────────┤
│ HARDWARE     CPU, RAM, drives, keyboard    │
└────────────────────────────────────────────┘
```

> **Analogy:** In a restaurant you sit in the dining room (user space) and order from a menu. The kitchen (kernel) decides which order is cooked when, and by whom. You never walk in and use the stove yourself.

### 1.3 The four jobs of the kernel

| Job | What it means |
|---|---|
| **File management** | Storing files and keeping track of them |
| **Process management** | Deciding which programs run, when, and with how many resources |
| **Memory management** | Giving each application enough memory |
| **I/O management** | Talking to devices such as disks, keyboards, networks and audio |

Parts 2 to 4 take these one at a time.

### 1.4 The major operating systems

| OS | Made by | Where you find it |
|---|---|---|
| **Windows** | Microsoft | Most PCs, very common in business |
| **macOS** | Apple | Apple computers, mainly consumers |
| **Linux** | An open-source community | Servers and business infrastructure, also personal computers |
| **ChromeOS** | Google | Chromebooks |
| **Android / iOS** | Google / Apple | Phones and tablets |

**PC** literally means personal computer, but in everyday speech it usually means a Windows computer. The course uses it that way.

**Linux** is strictly speaking only a kernel, created by Linus Torvalds. Because it is open source, many organisations package it with their own selection of software. Each package is called a **distribution**. Well-known ones are **Ubuntu**, **Debian** and **Red Hat**.

Android and ChromeOS both run on the Linux kernel, so you have probably used Linux without noticing.

> **Key idea:** Operating systems share the same building blocks. Learn them once and you can find your way around any OS.

---

## Part 2: Files and File Systems

A **computer file** is simply stored data: a document, a picture, a song, anything. Storing one file is easy. The challenge is keeping track of hundreds of thousands. Three things make that possible.

### 2.1 The file system

A **file system** is the method the OS uses to organise files on a drive. Files are grouped in **folders**, also called **directories**. A brand-new drive must first be erased and set up with a file system (this is called **formatting**) before the OS can use it.

| OS | Recommended file system | Notes |
|---|---|---|
| Windows | **NTFS** | Came with Windows NT. Supports encryption, security settings and fast access |
| Linux | **ext4** | A common standard. Compatible with older ext versions |
| macOS | **APFS** | Apple's current system. **HFS+** came before it |

Microsoft is also developing **ReFS**, which is used mainly on servers.

> **Key idea:** Use the file system your operating system recommends. Different file systems often do not work well together, so a drive formatted for one OS may not be readable, or not writable, on another.

> **Going further:** For a USB stick that has to work on Windows, macOS and Linux, **exFAT** is a common choice. An older one, **FAT32**, cannot store a single file of 4 GB or larger, which is a classic reason why a big video "won't copy" to a stick.

> **Warning:** Formatting a drive erases the files on it.

### 2.2 The file data

Data is not written in one long piece. It is split into **data blocks** that can sit in different places on the disk. This is **block storage**. It makes data quicker to handle and uses space better, because small gaps can be filled.

> **Analogy:** Friends arriving late at a cinema rarely find ten free seats in a row. They split up and take whatever seats are empty, and someone notes who sits where.

### 2.3 The metadata

**Metadata** is information *about* a file: who created it, when it was last changed, who may open it and what type it is.

The type is often shown by the **file extension**, the part after the dot. In `cool_image.jpg`, `.jpg` marks an image.

> **Clarification:** Renaming `photo.jpg` to `photo.pdf` does not turn it into a PDF. The content stays the same, and only the label changes.

**When you need this in practice:** recovering data from a damaged disk, or setting up one computer to start either Windows or Linux.

---

## Part 3: Processes and Memory

### 3.1 Programs and processes

- A **program** is an application you *can* run, such as Chrome.
- A **process** is a program that *is* running.

One program can have many processes. Open several Chrome windows and you have several processes of one program.

> **Analogy:** The program is a recipe. Each process is a dish being cooked from it right now. One recipe can be on several stoves at once.

Every process needs resources, mainly CPU time and RAM. These are limited, so the kernel shares them out. It creates processes, schedules them efficiently, ends them, and collects their resources for others to use.

### 3.2 Time slices

A CPU works on one process at a time. It gives each a **time slice**, a very short interval measured in milliseconds, then moves to the next. It switches so quickly that everything seems to run at once. The part of the kernel that organises this is the **process scheduler**, and the result is **multitasking**.

```
CPU:  │music│editor│browser│music│editor│browser│music│ ...
       each slice lasts a few milliseconds
```

> **Clarification:** The video speaks of one CPU doing one thing at a time. Modern CPUs have several **cores**, and each one can run a process, so some things really do happen simultaneously. There are still far more processes than cores, so time slicing is needed all the same.

**If a computer is slow and the CPU is maxed out,** two causes are typical:

- one process takes more time slices than it should
- too many processes want CPU time at once

Then you may have to step in, for example by ending a process.

> **Tip:** To see what is running, open **Task Manager** in Windows (`Ctrl` + `Shift` + `Esc`), **Activity Monitor** on a Mac, or run `top` in a Linux terminal.

### 3.3 Virtual memory

Processes also need memory, and RAM is much smaller than the hard drive. **Virtual memory** combines RAM and drive space, so that processes can use more memory than is physically installed.

It works in chunks called **pages**. Pages in active use are kept in RAM. Pages not needed right now can wait on the drive, in an area called **swap space**. The kernel moves them back and forth.

> **Analogy:** You do not need to read an entire cookbook to make one dish. Open it at the page you need and leave the rest closed.

This is why a program sometimes hesitates when you open a menu you rarely use. The page for that menu first has to be loaded into RAM.

> **Going further:** Even an SSD is much slower than RAM. If RAM is so short that the kernel constantly swaps pages, the whole computer crawls. This is called **thrashing**. Closing programs helps, and adding RAM solves it.

---

## Part 4: Input and Output

**I/O devices** handle input, output or both: monitors, keyboards, mice, drives, speakers, headsets, webcams and network adapters.

The kernel

- loads the **drivers** needed to recognise and talk to each device
- controls the transfer of data to and from devices
- lets devices communicate with each other
- picks an efficient way to transfer data and tries to keep errors out

### 4.1 "It's slow"

This is one of the most frequent complaints in IT support. The cause is usually a shortage of some hardware resource, called a **bottleneck**.

| Bottleneck | What happens | Typical sign |
|---|---|---|
| **RAM** | Not enough room for all processes | Slows down as you open more programs |
| **CPU** | Instructions cannot be carried out fast enough | CPU at or near 100%, loud fan |
| **I/O** | Too much data going in or out blocks other data | Drive or network constantly busy |

> **Analogy:** The width of the neck decides how fast a bottle empties. Making the bottle bigger does not help. In the same way, a faster CPU does nothing for a computer that is short of RAM.

> **Try it (kernel):**
> 1. What is the difference between a program and a process?
> 2. A laptop is fine with two programs open but crawls with ten. The CPU is at 20%. Which resource do you check first?
> 3. Where do pages go when they are not needed in RAM?

---

## Part 5: Interacting with the OS

There are two ways to use an operating system.

| | GUI (graphical user interface) | CLI (command-line interface) |
|---|---|---|
| How | Click, drag, look at icons and windows | Type text commands |
| Good for | Everyday use, discovering what is possible | Repetitive jobs, remote machines, precise control |
| Examples | Windows desktop, phone screen, cash machine | Bash on Linux, PowerShell on Windows |

A **shell** is a program that interprets your text commands and passes them to the OS to carry out. There are many shells. This course uses **Bash**, the Bourne Again Shell, which is the most common one on Linux.

**Why learn commands when clicking is easier?**

1. Some tasks can only be done with commands.
2. Most Linux machines you look after are accessed remotely, usually without a GUI.
3. It scales. With a thousand computers, you do not want to click through a menu a thousand times when one command does it.

A **power user** is someone with above-average computer skills. Power users rely heavily on the shell.

---

## Part 6: Logs

> **Key idea:** **Logs** are files that record events on a system, like a diary: when the computer was switched on, when a driver was loaded, and when something went wrong.

If a console keeps switching itself off, you would love it to tell you why. Computers do exactly that, in their logs. All operating systems keep them.

The difficulty is that logs record nearly everything, so the interesting line is buried. A simplified example:

```text
10:02:11 kernel: usb 1-2: new high-speed USB device
10:02:12 systemd: Started Network Manager
10:02:15 kernel: disk sda: I/O error, sector 20481
10:02:15 app: ERROR could not save settings
10:02:16 app: ERROR settings file missing
```

The last lines are the ones the user noticed, but the first error, on the disk, is the likely cause of the others. [Module 6](/google-it-support/technical-support-fundamentals/troubleshooting) returns to this.

> **Tip:** On Windows, open **Event Viewer**. On most Linux systems, look in the folder `/var/log` or run `journalctl`. On a Mac, use the **Console** app.

---

## Part 7: Booting

To **boot** a computer is to start it. The word comes from "pulling yourself up by your bootstraps", meaning to begin with nothing and get going step by step.

### 7.1 The boot process

1. **Power on.**
2. **BIOS/UEFI** initialises the hardware.
3. **POST** (power-on self-test) checks that it works.
4. A **boot device** is chosen according to the **boot order**.
5. The **bootloader** on that device runs. This is a small program whose job is to load the operating system.
6. The **kernel** loads. It takes control of the resources and loads drivers.
7. **System processes and user space** start: the login screen, then the desktop.

> **Analogy:** It is a relay race. Each stage is only big enough to start the next, larger one.

**This list is a troubleshooting tool.** Find out how far the computer gets. No lights points to power. Beeps point to hardware found by POST. "No bootable device" points to the boot order or the drive. A crash after the logo points to the OS or a driver.

### 7.2 Changing the boot order

The computer searches its devices in the configured order and uses the first bootloader it finds. To start from a USB stick, move it to the top of the list, or choose it for one start only.

- **Windows or Linux PC:** switch on and press the key shown on the screen before the OS loads. Common ones are `Del`, `F2` and `F12`. Look for the **Boot Options** menu.
- **Mac with an Intel chip:** hold the `Option` key at start-up to open the Startup Manager.

> **Clarification:** The reading mentions only the `Option` key for Macs. On Macs with Apple silicon (M-series), press and hold the **power button** until the startup options appear.

### 7.3 Boot methods

**External**

| Method | How it works | When you use it |
|---|---|---|
| **USB drive** | Start from a prepared USB stick | Installing or repairing an OS, trying a different one |
| **Optical media** | The same from a CD, DVD or Blu-ray disc | Older computers |
| **Solid state boot drive** | Start from an SSD, internal or a small external one | A fast start-up drive |
| **External hot-swappable drive** | A drive that can be moved between running computers | One setup for several machines |
| **Network boot** | Load the OS over the local network, using **PXE** (Preboot Execution Environment) | Computers with no OS, setting up many at once |
| **Internet-based boot** | Start a machine remotely from a secure source | A server is down and you are not on site |

Internet-based boot is achieved in one of two ways:

- **Remote access controller:** a separate management chip, such as Dell's iDRAC or anything using the IPMI standard, that works even when the server itself is off.
- **Wake on LAN (WoL):** a network message that switches a computer on. It has to be enabled in the BIOS and supported by the network card.

> **Clarification:** Wake on LAN only *powers on* the machine. It then starts from its normal boot device.

**Internal: disk partitions**

A drive can be divided into **partitions** that behave like separate drives. With Windows on one and Linux on another, you choose at start-up which to use. This is **dual booting**. It also gives you a way back in: if one system will not start, boot the other and repair from there.

> **Warning:** Partitioning mistakes can erase data. Back up before changing partitions.

> **Try it (booting):**
>
> 4. Put in order: kernel, POST, bootloader, login screen, power on.
> 5. You want to install Linux from a USB stick, but the computer keeps starting Windows. What do you change?

---

## Part 8: Mobile Operating Systems

Phones and tablets run a **mobile operating system** derived from a larger one. **Android** is based on Linux. **iOS** shares core components with macOS.

What is different:

- **Power comes first.** Features that are not needed are removed, so the battery lasts longer.
- **Other kinds of input.** Touch, motion and voice need their own drivers and support.

Specialised devices such as fitness trackers, e-readers and GPS units often use a custom OS. It is slimmed down even further for small hardware and tiny batteries, and may support special chips that a general-purpose OS cannot use.

---

## Part 9: Choosing and Installing an OS

### 9.1 Which operating system?

Ask in this order:

1. **Has it already been decided?** If the organisation or a service requires a certain OS, you are done.
2. **Which software has to run?** Some programs exist for one OS only. **Cross-platform** software runs on several.
3. **Which hardware will be used?** Common hardware is widely supported, but some manufacturers allow their OS only on their own devices, as Apple does with macOS.
4. **Which CPU architecture?** With a 64-bit CPU, install the 64-bit version.

### 9.2 Ways to install

- **Pre-installed:** the computer continues from where the vendor stopped. You choose a computer name and set up the network.
- **From scratch:** from a disc, a USB stick, or over the internet.

A single USB stick is fine for one computer. For a hundred you need something that **scales**, such as installing over the network. **Scalability** means coping with growth without the effort growing at the same rate.

### 9.3 Virtual machines

A **virtual machine (VM)** is a computer simulated by software inside your real computer. It borrows part of the real CPU, memory and storage.

```
┌───────────────┐  ┌───────────────┐
│ VM: Ubuntu    │  │ VM: Windows   │
├───────────────┴──┴───────────────┤
│ Virtualisation software           │
│ (for example VirtualBox)          │
├───────────────────────────────────┤
│ Your real operating system        │
├───────────────────────────────────┤
│ Your real hardware                │
└───────────────────────────────────┘
```

Why use one?

- Run several operating systems at the same time on one computer.
- Learn Linux without buying a second machine or touching your existing setup, because the VM is **isolated**.
- Create one when you need it, delete it afterwards, and get the resources back.
- Run a program that exists only for another OS.

> **Analogy:** A VM is like a rented flat inside your house. It has its own door and furniture. When the tenant leaves you simply have the space back.

**VM or dual boot?** A VM is more convenient, because both systems run together. A dual boot gives each OS the full power of the hardware, but only one runs at a time.

### 9.4 Qwiklabs

The course's exercises use **Qwiklabs**, an online platform where you work on real virtual machines running Windows or Linux. They run **in the cloud**, meaning on servers in a data centre, so your own computer's OS does not matter. You complete a list of tasks and receive credit. The course still encourages practising on a local machine if you can.

---

## Part 10: Windows

### 10.1 Installing Windows 10 from USB

1. Set the boot order to start from the USB drive and restart.
2. Choose language, time format and keyboard, then **Install now**.
3. Enter the product key, or skip it for now.
4. Accept the licence terms.
5. Choose **Custom** for a clean installation.
6. Select the drive to install on.
7. Wait. The computer restarts, more than once.
8. Choose the settings. The video uses the express settings.
9. Create an account. A **username** is the unique identifier of an account. Add a password.

> **Warning:** A Custom installation replaces what is on the chosen drive or partition. Back up first and make sure you pick the right one.

> **Tip:** Express settings are quick, but they switch on several data-sharing options. Reading through the individual privacy settings takes only a minute.

### 10.2 Finding your way around

- **Desktop:** the main screen, with files, folders and applications.
- **Taskbar:** the strip along the bottom. Its right-hand end shows network, sound, date and notifications.
- **Start menu:** programs, files, settings, and shutting down or restarting.
- **Settings:** display, accounts, network, devices and more.

**Creating a file with the GUI:** right-click the desktop → **New** → **Text Document** → type a name.

### 10.3 Windows 10 and Windows 11

| | Windows 10 | Windows 11 |
|---|---|---|
| Look | Start menu at the bottom left | Centred Start menu and taskbar, rounded corners, softer colours |
| Virtual desktops | Available, less obvious to set up | Easier to create, for example one for work and one for private use |
| Widgets | Not a central feature | Opened directly from the taskbar |
| Teams | Included, with Skype as the default for video calls | Built into the taskbar |
| Touch and pen | Basic support | More features, such as vibrating pens |
| Minimum RAM | 1 GB (32-bit) or 2 GB (64-bit) | 4 GB |

**Unchanged for IT work:**

| Feature | What it is | Edition needed |
|---|---|---|
| **Domain** | Centrally managed group of computers | Pro or higher |
| **Workgroup** | Computers on one LAN that share access and responsibility without central control | Any |
| **Group Policy** (`gpedit.msc`) | Tool for setting rules on how Windows behaves | Not in Home |
| **Remote Desktop** | Control another computer's desktop over the network | The computer being controlled needs at least Pro |
| **BitLocker** | Drive encryption | Pro and Enterprise |

> **Clarification — what has changed since the reading was written:**
> - Microsoft ended regular support for **Windows 10** on 14 October 2025. Computers without extended security updates no longer receive fixes, so companies are moving to Windows 11.
> - The reading praises Android apps in Windows 11. Microsoft ended that feature in March 2025.
> - **Skype** was shut down in May 2025.
> - Windows 11 has further requirements besides RAM, including a 64-bit CPU from a supported list, 64 GB of storage, UEFI with Secure Boot, and a security chip called **TPM 2.0**. That is why many working Windows 10 PCs cannot be upgraded.

---

## Part 11: Linux

### 11.1 Installing Ubuntu

**Ubuntu** is the most popular Linux distribution for consumers, and it is free to download.

1. Download the **install image**, a file containing the whole installer, from the Ubuntu website.
2. Write it to a USB stick with a tool such as **Etcher**. Simply copying the file does not work, because the stick has to be made **bootable**.
3. Boot from the stick. You can try Ubuntu first without changing anything, or install it.
4. Go through the installer. The defaults are fine.
5. Enter your name, a **hostname**, a username and a password.
6. Restart and log in.

> **Warning:** Writing an image to a USB stick deletes everything already on it.

The **hostname** identifies the computer to others on the network. At home it can be anything. In an organisation, use a consistent pattern such as `username-location`, for example `cindy-nyc`. This is called **standardization**, and it lets you tell at a glance whose machine it is and where.

### 11.2 Finding your way around

- A **dock** on the left holds shortcuts.
- The **top right corner** has network, Bluetooth, sound, time and the power menu.
- **Files** is the file manager.

The exact layout changes between Ubuntu versions.

### 11.3 First commands

Open the **Terminal**. You will see a **prompt**:

```text
cindy@cindy-nyc:~/Desktop$
└─┬─┘ └───┬───┘ └───┬───┘
 user   hostname   where you are now
```

`~` is short for your home folder.

| Command | What it does |
|---|---|
| `echo hello` | Prints "hello" |
| `echo $SHELL` | Shows your default shell, for example `/bin/bash` |
| `touch my_super_cool_file` | Creates an empty file |

> **Clarification:** Write file names without spaces when using the shell. `touch my super cool file` creates **four** files, because a space separates one name from the next. If you need spaces, use quotation marks: `touch "my super cool file"`.

> **Going further — a few more to try:** `pwd` shows the folder you are in, `ls` lists its contents, `cd Documents` moves into a folder, and `cd ..` goes back up.

> **Try it (Linux):**
>
> 6. What does the prompt `sam@office-berlin:~/Documents$` tell you?
> 7. Which command creates an empty file called `notes.txt`?

---

## Part 12: ChromeOS and macOS

### 12.1 ChromeOS

**ChromeOS** has one main purpose: a simple and secure way to use the web. So much now happens in the browser (email, documents, photo editing) that an OS built around one makes sense. It can also run Android and Linux apps in **containers**, isolated areas separate from the rest of the system.

What makes it different:

- **Pre-installed.** There is nothing to install.
- **Signing in to the computer signs you in to Chrome.** Settings and extensions come from Google's servers.
- **Devices are interchangeable.** Most data is in the cloud, so you can log in on another Chromebook and carry on.
- **Hard to break.** Users have no administrator rights and cannot alter the system configuration.
- **Automatic updates** with a fail-safe if something goes wrong.
- **Strong security,** also when a device is shared or stolen.

Processes, memory and I/O are still managed underneath. You just do not see it.

> **Clarification:** The video says users need not worry about malware. The protection really is strong, but no system is immune. Harmful browser extensions and **phishing** (fake websites and messages that steal passwords) work on ChromeOS too.

### 12.2 macOS

Every Mac comes with **macOS** installed.

- **Dock** at the bottom: shortcuts to applications.
- **Menu bar** at the top: its contents change with the active application.
- **Apple menu**, top left: sleep, restart, shut down and system settings.
- **Top right:** time, network, battery and quick settings.
- **Finder:** the file manager.
- Right-click a file, or click with two fingers on a trackpad, for more options.

> **Clarification:** The video opens "System Preferences". Since macOS Ventura (2022) it is called **System Settings** and looks different.

**The same thing in three systems:**

| Task | Windows | Ubuntu | macOS |
|---|---|---|---|
| Browse files | File Explorer | Files | Finder |
| Change settings | Settings | Settings | System Settings |
| App shortcuts | Taskbar | Dock | Dock |
| Command line | PowerShell | Terminal | Terminal |

---

## Part 13: Remote Connections

The course glossary introduces several terms for working on computers that are not in front of you. A **remote connection** lets an authorised person manage many machines from anywhere.

| Term | Meaning |
|---|---|
| **SSH** (secure shell) | Protocol for securely controlling another computer by text commands |
| **SSH client** | The program on *your* computer that starts the connection |
| **SSH server** | The software on the *other* computer that accepts it |
| **SSH authentication key** | A secure pair of digital keys used to log in instead of a password |
| **OpenSSH** | The most popular SSH program on Linux |
| **PuTTY / Plink** | An SSH program for Windows / its command-line version |
| **RDP** (Remote Desktop Protocol) | Microsoft's protocol for controlling another computer's desktop with a GUI |
| **Microsoft Terminal Services Client** | The Windows program that opens RDP connections (`mstsc`) |
| **VPN** (virtual private network) | Secure connection to a private network over the internet, for example from home to the office |

> **Key idea:** SSH gives you a remote **command line**. RDP gives you a remote **desktop**. A VPN gets you **into the network** where the machines are.

---

## Glossary

| Term | Meaning |
|------|---------|
| **Android / iOS** | Google's Linux-based mobile OS / Apple's mobile OS. |
| **Bash** | The Bourne Again Shell, the most common shell on Linux. |
| **Block storage** | Storing data in blocks, so it is quicker to access. |
| **Boot** | To start up a computer. |
| **Boot order** | The order in which devices are searched for a bootloader. |
| **Bootloader** | Small program that loads the operating system. |
| **ChromeOS** | Linux-based operating system by Google, built around the browser. |
| **Command-line interface (CLI)** | Interaction through text commands. |
| **Data blocks** | Pieces of a file that can be written to different parts of the disk. |
| **Desktop** | Main screen for navigating files, folders and applications. |
| **Distribution** | A version of Linux packaged by an organisation, such as Ubuntu, Debian or Red Hat. |
| **Driver** | Program that lets the OS use a device. |
| **Dual booting** | Having two operating systems on one computer and choosing at start-up. |
| **Etcher** | Tool that writes an install image to a USB drive and makes it bootable. |
| **ext4 / NTFS / APFS** | Usual file systems for Linux / Windows / macOS. |
| **File extension** | The last part of a file name, which indicates its type. |
| **File system** | The method for organising files on a drive. |
| **Finder** | The file manager of macOS. |
| **Folder / directory** | Container used to organise files. |
| **Graphical user interface (GUI)** | Interaction through windows, icons and a pointer. |
| **Hardware resource deficiency** | Shortage of memory, CPU, storage or another resource. |
| **Hostname** | Name that identifies a computer to other computers. |
| **Install image** | Downloadable file used to install an operating system. |
| **I/O device** | Device for input, output or both. |
| **I/O management** | The kernel's handling of data to and from devices. |
| **Kernel** | The core of an OS, which manages the hardware and resources. |
| **Logs** | Files that record system events. |
| **Memory management** | The kernel's distribution of memory to applications. |
| **Metadata** | Information about a file, such as owner, date and permissions. |
| **Operating system** | The whole package that manages a computer's resources and lets us use it. |
| **Page** | Chunk of data moved between RAM and drive. |
| **Partition** | Separate section of a drive. |
| **PowerShell** | A shell for Windows. |
| **Process** | A program that is running. |
| **Process scheduler** | The part of the kernel that makes multitasking possible. |
| **PXE** | Lets a computer boot over the network. |
| **Qwiklabs** | Online platform used for the course's exercises. |
| **Scalability** | Ability to cope with growth. |
| **Shell** | Program that interprets text commands and sends them to the OS. |
| **Standardization** | A systematic way of doing something, here naming computers. |
| **Swap space** | Drive space used for virtual memory. |
| **Taskbar** | The strip in Windows with quick options and system information. |
| **Terminal** | Text-based interface to the computer. |
| **Time slice** | Very short interval of CPU time given to a process. |
| **Username** | Unique identifier of a user account. |
| **User space** | Everything in the OS outside the kernel. |
| **Virtual machine (VM)** | Computer simulated by software. |
| **Virtual memory** | RAM and drive space combined to act as memory. |

---

## Key Takeaways

1. An OS consists of a **kernel**, which manages the hardware, and a **user space**, which you interact with.
2. The kernel handles **files, processes, memory and I/O**.
3. A **file system** organises files. Use the one your OS recommends.
4. A **process** is a running program. **Time slices** create the impression that everything runs at once.
5. **Virtual memory** extends RAM with drive space, but it is slower than real RAM.
6. "It's slow" usually means a **bottleneck** in RAM, CPU or I/O. Find out which before you act.
7. Learn the **shell**. It works remotely, it scales, and some tasks need it.
8. **Logs** are the system's diary.
9. Boot sequence: **power → BIOS/UEFI → POST → boot device → bootloader → kernel → user space**.
10. You can boot from USB, disc, network or another partition by changing the **boot order**.
11. Choose an OS by **requirements, software, hardware and architecture**.
12. **Virtual machines** let you run and discard complete systems without touching your own.
13. Windows, Linux, macOS and ChromeOS look different but work on the **same principles**.

---

## Answers to the "Try it" Exercises

**Kernel (Part 4)**

1. A program is an application that can be run. A process is a program that is running. One program can have many processes.
2. **RAM.** The CPU has capacity to spare, and the slowdown grows with the number of open programs.
3. To **swap space** on the drive.

**Booting (Part 7)**

4. Power on → POST → bootloader → kernel → login screen.
5. The **boot order** in the BIOS/UEFI: put the USB drive first, or pick it in the one-time boot menu. Also check that the stick was made bootable.

**Linux (Part 11)**

6. The user is `sam`, the computer's hostname is `office-berlin`, and the current folder is `Documents` inside Sam's home folder.
7. `touch notes.txt`
