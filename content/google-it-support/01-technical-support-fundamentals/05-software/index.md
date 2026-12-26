---
title: Software
description: What software is, how it is written, compiled and interpreted, licences and versions, installing and removing programs on Windows and Linux, and automating work with scripts.
updated: 2026-12-26
---

These notes cover the Module 5 videos and the scripting reading, and expand on each idea so that someone with **no background in computers** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the course simplified something, misspoke or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: What Software Is](#part-1-what-software-is) — software vs. hardware, and coding, scripting, and programming
2. [Part 2: Types of Software](#part-2-types-of-software) — licences, open source, application and system software, firmware, and versions
3. [Part 3: How Code Reaches the CPU](#part-3-how-code-reaches-the-cpu) — abstraction, assembly, compilers, and interpreters
4. [Part 4: Managing Software](#part-4-managing-software) — updates, bugs, malware, and administrator rights
5. [Part 5: Installing on Windows and Linux](#part-5-installing-on-windows-and-linux) — install, update, and remove, step by step
6. [Part 6: Automation and Scripting](#part-6-automation-and-scripting) — letting the computer do the repetitive work
7. [Glossary](#glossary)
8. [Key Takeaways](#key-takeaways)
9. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: What Software Is

### 1.1 The third layer

You have seen the hardware and operating system layers. **Software** is the third.

> **Key idea:** **Hardware** is what you can pick up and hold. **Software** is the intangible set of instructions that tells the hardware what to do.

Browsers, music players, word processors and games are software, and so is the operating system.

> **Analogy:** A piano is hardware and the sheet music is software. The same piano can play any piece you put in front of it.

The instructor is **Phelan Vendeville**, a systems engineer in Site Reliability at Google. Before that he looked after computers and networks in the US Navy, where he once blew up the power supply of a master chief's computer by setting the wrong voltage switch. (Remember that switch from [Module 2](/google-it-support/technical-support-fundamentals/hardware).)

### 1.2 Coding, scripting and programming

The three words are often used interchangeably. The course distinguishes them like this:

| Term | Meaning | Typical result |
|---|---|---|
| **Coding** | Translating from one language into another, such as English into a computer language | Any kind of code |
| **Scripting** | Coding in a **scripting language** | A **script** for one task or a small range of tasks |
| **Programming** | Coding in a **programming language** | Larger applications, such as a browser |

Don't worry about the exact borders, because professionals don't either. **Program, software and application** are also used as synonyms.

Anyone who knows a programming or scripting language can write software. You don't have to be a developer to work in IT support, but you do need to understand how software gets onto a computer and what to do when it fails.

---

## Part 2: Types of Software

### 2.1 Copyright and licences

Software is protected by **copyright**, like a book or a painting. The developer decides what others may do with it, and a **licence** sets out the terms.

| | Commercial software | Open source software |
|---|---|---|
| Use | Usually paid for with a licence | Usually free |
| Source code | Kept secret | Anyone may view, change and share it |
| Developed by | A company | Often a community, many of them volunteers |
| Examples | Microsoft Office, Adobe Photoshop | Linux kernel, LibreOffice, GIMP, Firefox |

The **Linux kernel** shows what open source can achieve. It runs on hundreds of millions of devices, including Android phones.

> **Warning:** Read the licence **before** installing anything at work. Some software is free for private use only, and some requires one licence per user or per computer. Too few licences can be expensive for a company.

> **Clarification:** "Free of charge" and "open source" are not the same thing. Many free programs are closed source, and open source licences have conditions too.

### 2.2 Application and system software

| Type | Purpose | Examples |
|---|---|---|
| **Application software** | Meets a specific need of the user | Text editor, browser, graphics editor |
| **System software** | Keeps the system itself running | Operating system tools and utilities, drivers |
| **Firmware** (a type of system software) | Permanently stored on a hardware component | The BIOS |

The BIOS has to be stored permanently, because it is needed before anything else can be loaded. Routers, printers, keyboards and SSDs also contain firmware.

### 2.3 Versions

A **version number** tells you which edition of a program you have and which features it contains. Most follow a sequence, so 1.3.4 is newer than 1.2.5.

Compare from **left to right**, and treat each part as a **whole number**:

- 1.3.4 is newer than 1.2.5, because 3 is greater than 2.
- 1.**10**.0 is newer than 1.**9**.0, because 10 is greater than 9. It is not a decimal number.

> **Going further — semantic versioning:** Many projects give the three numbers a fixed meaning, `MAJOR.MINOR.PATCH`:
>
> | Part | Goes up when | Risk when updating |
> |---|---|---|
> | **Major** (2.0.0) | Something changed that may break existing use | Highest: test first |
> | **Minor** (1.4.0) | New features, still compatible | Low |
> | **Patch** (1.3.5) | Bugs were fixed | Lowest |

> **Try it (types):**
> 1. Which is newer, 2.9.1 or 2.12.0?
> 2. Application software, system software or firmware: (a) a web browser, (b) the software inside a router, (c) a disk checking tool that comes with the OS?

---

## Part 3: How Code Reaches the CPU

### 3.1 The problem

CPUs from different manufacturers can have different instruction sets, and there are countless graphics cards and drives with their own interfaces. Writing a separate program for every combination would be impossible.

**Abstraction** solves this. You write instructions in a programming language, and tools translate them for the hardware.

### 3.2 From punch cards to programming languages

**1. Machine code on punch cards (1950s).** Programs were bits that the CPU read directly. They meant things like "fetch data from this memory location, calculate, store the result there". It was slow work, and a program filled stacks of cards.

**2. Assembly language.** Short, readable instructions replaced the bits:

```text
Machine code            Assembly (simplified)
10110000 00000101       MOV AL, 5     put 5 into register AL
00000100 00000011       ADD AL, 3     add 3 to it
```

This was a big improvement, but there was still one line for practically every CPU step, and a program worked only on the CPU family it was written for.

**3. Compiled programming languages.** You write something close to human language, and a **compiler** translates it into machine instructions. **Admiral Grace Hopper** invented the first one. For another type of CPU, you compile the same source code again.

**4. Interpreted languages.** The code is not translated beforehand. An **interpreter** reads it and turns it into CPU instructions at the moment it runs. A file of such code is usually called a **script**.

```python
print("Hello, world")
```

One line of Python does what takes many lines in assembly.

### 3.3 Compiled or interpreted?

> **Analogy:** A compiler is a **translator** who translates an entire book in advance. Afterwards you can read it at full speed. An interpreter is a **simultaneous interpreter** at a talk, who translates sentence by sentence while the speaker is talking.

| | Compiled | Interpreted |
|---|---|---|
| Translated | Once, before it runs | Each time, while it runs |
| Speed | Usually faster | Usually slower |
| After a change | Compile again | Just run it again |
| To run it you need | Only the finished program | The interpreter |
| Examples | C, C++, Go, Rust | Python, Bash, PowerShell |

> **Clarification:** The video says compiled languages allowed programs to run on many types of CPU. It is the **source code** that can be reused. The compiled file still fits only one CPU type and operating system, which is why download pages offer separate versions for Windows, macOS, 64-bit, ARM and so on.

> **Going further:** Many languages do both. Java and C# are compiled to an intermediate form, which is then run by another program. JavaScript engines compile frequently used parts while they run.

---

## Part 4: Managing Software

### 4.1 Software never stands still

New versions appear, features change, companies disappear. You cannot control that, but you can manage it.

**New software: test it first.** Imagine an update to the payroll system that changes settings or stops working with your other systems just before payday. Try updates on a few computers before giving them to everyone.

**Old software: a security risk.** A **software bug** is an error that produces unexpected results. Attackers exploit known bugs, and old versions still contain them. Updates bring security fixes, new features and better compatibility.

> **Key idea:** Update regularly, but test before you roll an update out to a whole company. Give **security updates** priority: test them quickly and do not leave them lying around.

### 4.2 The right software, and only that

When you set up a computer for a colleague:

- install everything they need for their job, so they can start straight away
- remove what they do not need: fewer programs mean fewer updates and fewer weak points

**Malicious software (malware)** harms your computer and often looks harmless. Install only from **reputable sources**, ideally the maker's own website or an official store.

Many companies let only **administrators** install software. Everyone else sees a prompt asking for an administrator's login. This protects against unwanted programs, including ones that try to install themselves.

> **Example:** A user complains, "Why can't I just install this free PDF tool myself?" A good answer gives the reason and a way forward: "We check programs first, because some free tools bring malware with them. Tell me what you need it for and I'll see what we can offer you."

---

## Part 5: Installing on Windows and Linux

The example is **Git**, a **version control system**. It keeps track of changes to files, so you can go back to an earlier version, much like the revision history in a word processor. You will use it later in the certificate.

### 5.1 Windows

**Install**

1. Download the installer from Git's website. With a 64-bit CPU, take the 64-bit version.
2. Double-click the file. Its extension is `.exe`, for **executable**: a file that runs as a program.
3. Confirm and follow the steps.
4. Restart if asked. Some system files are only reloaded at a restart.

**Check:** search for **Add or remove programs** in the Start menu. Git and its version are in the list.

**Update:** download the newer installer and run it. It offers to upgrade the existing version. Many programs also update themselves.

**Remove:** open **Add or remove programs**, choose the program, click **Uninstall**, enter the administrator password if asked, and restart to complete the clean-up.

> **Going further:** Windows also has a package manager for the command line. `winget install Git.Git` installs Git without a visit to the website.

### 5.2 Linux (Ubuntu)

Linux distributions use a **package manager**, a tool that downloads, installs, updates and removes software from trusted sources. On Ubuntu it is called **APT**.

If you enter `apt install git`, you get **permission denied**. Installing requires administrator rights. Put **`sudo`** ("superuser do") in front:

```bash
sudo apt install git      # install
sudo apt remove git       # remove
```

Enter your password, read what is going to happen, and confirm with `y`. **Nothing appears on the screen while you type the password. That is normal.**

To update, refresh the list of available versions and then run the install command again, which fetches the newer version:

```bash
sudo apt update           # refresh the list of packages
sudo apt install git      # brings git to the latest version
sudo apt upgrade          # or: update all installed packages
```

> **Clarification:** `apt update` installs nothing. It only refreshes the list. `apt upgrade` does the actual updating.

> **Warning:** `sudo` gives a command full control over the system. Never paste a `sudo` command from the internet unless you understand what it does.

### 5.3 Side by side

| | Windows | Ubuntu |
|---|---|---|
| Source | The maker's website or the Microsoft Store | Package manager |
| Install | Run the `.exe` | `sudo apt install git` |
| Update | Run the newer installer, or automatic | `sudo apt update`, then `sudo apt upgrade` |
| Remove | **Add or remove programs** | `sudo apt remove git` |
| Permission | Administrator prompt | `sudo` |
| Check the version | `git --version` | `git --version` |

> **Try it (installing):**
>
> 3. `apt install firefox` answers "permission denied". What do you enter instead?
> 4. A user downloaded a program from a site called "free-downloads-4u". What do you advise?

---

## Part 6: Automation and Scripting

### 6.1 Why automate?

Installing a program on one computer takes minutes. On five hundred computers it takes weeks, and you will make mistakes. **Automation** makes processes run by themselves.

It also helps with troubleshooting. You could read hundreds of lines of a log file to find one error, or let a command do it:

```bash
grep "ERROR" system.log
```

This prints only the lines containing "ERROR".

> **Key idea:** With scripting, you solve a problem **once** and let the computer repeat the solution.

### 6.2 Scripting languages

| Language | File ending | Where | Good to know |
|---|---|---|---|
| **PowerShell** | `.ps1` | Mainly Windows | The most common choice for Windows administration. Built on .NET |
| **Batch** | `.bat` | Windows | From the days of MS-DOS. For simple tasks, such as starting several programs at login |
| **VBScript** | `.vbs` | Windows | Outdated and replaced by PowerShell. You may still find it on old systems |
| **Shell script** (such as Bash) | `.sh` | Linux, Unix, macOS | Managing files and permissions, running programs |
| **JavaScript** | `.js` | Everywhere | Web pages, apps and servers |
| **Python** | `.py` | Everywhere | Beginner-friendly, with many ready-made libraries for automation |

### 6.3 Which tool for which job?

| Task | Windows | Linux |
|---|---|---|
| Restart machines | PowerShell | Shell script |
| Map network drives (make a shared folder appear as a drive) | PowerShell, formerly `.bat` or `.vbs` | Shell script |
| Install applications | Batch or PowerShell | Shell script |
| Automatic backups | PowerShell | Shell script |
| Start updates | PowerShell | Shell script |
| Collect information, general automation | Python | Python |

**A small example.** This Bash script copies a folder into a backup folder with today's date:

```bash
#!/bin/bash
today=$(date +%F)                          # for example 2026-12-26
mkdir -p "$HOME/backup"                    # create the folder if needed
cp -r "$HOME/Documents" "$HOME/backup/Documents-$today"
echo "Backup finished: Documents-$today"
```

You could schedule it to run every night.

### 6.4 The risks of scripts

A script does exactly what it says, very quickly and on every computer you run it on. That applies to mistakes too.

- **Malware.** A script from the internet can delete files, steal data, open a door for attackers or install **ransomware**, which encrypts files and demands money for the key.
- **Accidental changes.** One typo in a script that sets file permissions can make confidential files readable by everyone.
- **Overload.** A script that uses too much memory can crash the browser or the whole computer.

> **Warning — before you run a script you did not write:**
> 1. Read it line by line. If you do not understand a line, find out what it does.
> 2. Check where it comes from.
> 3. Test it on a virtual machine or a test computer, never on live systems first.
> 4. Make a backup.
> 5. Run it with as few permissions as possible.

> **Try it (automation):**
>
> 5. Which language would you choose to restart 50 Windows computers? And 50 Linux servers?
> 6. A colleague finds a script online that "speeds up Windows" and wants to run it on all office PCs right away. Give two reasons to wait.

---

## Glossary

| Term | Meaning |
|------|---------|
| **Administrator** | User with the right to change the system and install software. |
| **Application software** | Software that meets a specific need, such as a browser. |
| **APT** | Package manager of Ubuntu and Debian. |
| **Assembly language** | Readable form of machine instructions, specific to a CPU family. |
| **Automation** | Making processes work by themselves. |
| **Coding** | Translating one language into another. |
| **Commercial software** | Software that others may use for a fee, under a licence. |
| **Compiled programming language** | Language translated by a compiler before the program runs. |
| **Compiler** | Translates source code into machine instructions. |
| **Copyright** | Legal protection of original work, including software. |
| **.exe** | File extension of an executable file in Windows. |
| **Firmware** | Software permanently stored on a hardware component. |
| **Git** | Version control system that tracks changes to files. |
| **Interpreted programming language** | Language translated while the program runs. |
| **Interpreter** | Program that runs a script by translating it step by step. |
| **Licence** | Terms under which software may be used. |
| **Malware** | Malicious software that causes harm. |
| **Open source** | Software that others may view, change and share. |
| **Package manager** | Tool that installs, updates and removes software. |
| **Programming** | Coding in a programming language. |
| **Programming language** | Language developers use to write instructions for computers. |
| **Ransomware** | Malware that encrypts files and demands money. |
| **Script** | File of code run by an interpreter, usually for a limited task. |
| **Scripting** | Coding in a scripting language. |
| **Software** | The intangible instructions that tell hardware what to do. |
| **Software bug** | Error in software that causes unexpected results. |
| **Software management** | Installing, updating, removing and keeping track of software. |
| **sudo** | "Superuser do": runs a Linux command with administrator rights. |
| **System software** | Software that keeps the system running. |
| **Version** | A particular edition of a program, usually numbered. |

---

## Key Takeaways

1. **Software** is the instructions, **hardware** is what carries them out.
2. **Scripts** handle small tasks. Larger applications are written in **programming languages**.
3. Always check the **licence** before installing software at work.
4. **Application software** serves the user, **system software** serves the computer, and **firmware** lives on the hardware.
5. Read version numbers part by part: **1.10 is newer than 1.9**.
6. **Compilers** translate beforehand, **interpreters** translate while running.
7. **Old software is a security risk.** Update regularly, but test first.
8. Install only what is needed, only from **trusted sources**, and only with the proper permission.
9. Windows uses **installers**, Ubuntu uses the package manager **APT** with `sudo`.
10. **Automation** solves a problem once and for many computers.
11. PowerShell for Windows, shell scripts for Linux, Python for almost anything.
12. **Read and test** every script before you run it.

---

## Answers to the "Try it" Exercises

**Types of software (Part 2)**

1. **2.12.0**, because 12 is greater than 9.
2. (a) application software, (b) firmware, (c) system software.

**Installing (Part 5)**

3. `sudo apt install firefox`
4. Don't run it. Delete the file and download the program from the maker's official website or an official store. If it has already been run, scan the computer for malware. At work, report it.

**Automation (Part 6)**

5. **PowerShell** for the Windows computers, a **shell script** for the Linux servers.
6. For example: it could contain **malware**, and it could change settings in a way that breaks every PC at once. Read it and test it on one non-critical machine first.
