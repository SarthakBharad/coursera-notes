---
title: Networking
description: What the internet is, IP and MAC addresses, packets, routers and switches, TCP/IP, URLs and DNS, the history of the internet, IPv4 and IPv6, NAT, IoT, and online privacy and security.
updated: 2026-12-26
---

These notes cover the Module 4 videos and glossary, and expand on each idea so that someone with **no background in computers** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the course simplified something, misspoke or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: What the Internet Is](#part-1-what-the-internet-is) — networks, the internet vs. the web, clients, servers, and ISPs
2. [Part 2: Addresses and Packets](#part-2-addresses-and-packets) — IP vs. MAC addresses, and how data finds its way
3. [Part 3: Networking Hardware](#part-3-networking-hardware) — cables, Wi-Fi, fiber, routers, switches, and hubs
4. [Part 4: Protocols and the Web](#part-4-protocols-and-the-web) — TCP/IP, HTML, URLs, domain names, and DNS
5. [Part 5: The History of the Internet](#part-5-the-history-of-the-internet) — from shared computers to the World Wide Web
6. [Part 6: Running Out of Addresses](#part-6-running-out-of-addresses) — IPv4, IPv6, and NAT
7. [Part 7: How the Internet Changed Life](#part-7-how-the-internet-changed-life) — globalization, media, education, and the Internet of Things
8. [Part 8: Privacy, Copyright and Security](#part-8-privacy-copyright-and-security) — personal data, regulation, and cyber attacks
9. [Glossary](#glossary)
10. [Key Takeaways](#key-takeaways)
11. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: What the Internet Is

### 1.1 Two instructors

**Victor Escobedo**, a corporate operations engineer, teaches how the internet works (Parts 1 to 4). He got hooked at nine, when his father brought home a computer for his engineering work. **Gian Spicuzza**, a program manager in Android security, covers its history and its effects (Parts 5 to 8). His first jobs were as the only IT person at three non-profit organisations.

### 1.2 A network of networks

> **Key idea:** A **network** is a group of computers that are connected and can send data to each other. The **internet** is the worldwide connection of such networks.

Two computers joined by a cable are already a network. Your home devices form one, and so do the computers at a school or company. Connect these networks to larger ones, and those to larger ones still, and you end up with billions of linked computers. There is no magic cloud, only computers, cables, radio links and satellites.

**Networking** is the field of designing, building and managing networks. It has its own jobs and degree programmes, and everyone in IT needs the basics.

### 1.3 The internet is not the web

| | Internet | World Wide Web |
|---|---|---|
| What it is | The physical connection of computers around the world | The information you reach *through* the internet with a browser |
| Examples | Cables, routers, satellites | Websites, links, pages |

Email, chat and file sharing also use the internet, but they are not the web.

> **Analogy:** The internet is the road network. The web is one kind of traffic on it. Email and chat are other vehicles using the same roads.

### 1.4 Clients, servers and ISPs

- **Servers** store content, such as websites, and provide it on request.
- **Clients** are the devices that ask for it: phones, laptops, consoles.
- An **internet service provider (ISP)** is the company that gives you your connection. ISPs have built large networks and link them with those of other ISPs.

```
 Client ──► your ISP ──► other networks ──► Google's network ──► Server
 "May I have this page?"                                "Here it is."
```

> **Analogy:** In a restaurant, you are the client, the kitchen is the server, and the waiter carries requests and dishes between you.

> **Clarification:** "Server" describes a **role**, not a special type of machine. An ordinary laptop can act as a server, and a powerful server can act as a client of another one.

---

## Part 2: Addresses and Packets

### 2.1 IP and MAC addresses

Every computer on a network has an **IP address**, such as `100.1.4.3`. When you open a website, your computer is really contacting an address like `172.217.6.46`.

Each device also has a **MAC address**, a second identifier that is generally built permanently into its network hardware, for example `82:4f:23:59:47:4a`.

| | IP address | MAC address |
|---|---|---|
| Example | `172.217.6.46` | `82:4f:23:59:47:4a` |
| Given by | The network you are connected to | The hardware manufacturer |
| Changes? | Yes, for example when you change networks | Generally not |
| Size (IPv4 / MAC) | 32 bits | 48 bits: six pairs of hexadecimal digits |
| In a letter | The address of the house | The name of the recipient |

You need both, just as a letter has to reach the right house *and* the right person in it.

> **Going further:** MAC stands for *media access control* and has nothing to do with Apple's Mac. For privacy, modern phones and laptops often show Wi-Fi networks a random MAC address and not the built-in one, which can confuse networks that only admit known devices.

### 2.2 A letter to Tokyo

You are in New York and write to your friend May in Tokyo. You put both addresses on the envelope.

1. The New York post office has no direct route to Tokyo, but a truck is leaving for Texas.
2. Texas does not know the way either, but sends it on to San Francisco.
3. San Francisco has a plane to Tokyo.
4. The postman in Tokyo knows where May lives and delivers it.

> **Key idea:** No single station knows the whole route. Each one only needs to know the **next step** that brings the letter closer. Data travels through the internet in the same way.

### 2.3 Packets

Data is not sent in one piece. Everything, whether a picture, an email or music, is cut into small units of 1s and 0s called **packets**. At the destination they are put back in the right order.

> **Analogy:** Moving house with numbered boxes. They may travel in different vans and arrive out of order, but the numbers tell you how to put things back. If box 7 is lost, you only need to resend box 7.

**Example: looking for cat pictures**

1. Natalie's computer has the address `113.8.81.2`. She opens google.com.
2. Her computer sends a packet addressed to `172.217.6.46`.
3. The packet is passed from station to station, each closer to the goal.
4. It arrives at a Google server.
5. The server sends packets back to Natalie's address, and the cats appear.

> **Try it (addresses):**
> 1. Is a browser on your phone a client or a server?
> 2. You take your laptop from home to a café. Which address changes, the IP or the built-in MAC address?
> 3. Why is data split into packets instead of being sent as one block?

---

## Part 3: Networking Hardware

### 3.1 Ways to connect

| Connection | How it carries data | Advantages | Disadvantages |
|---|---|---|---|
| **Ethernet cable** | Electrical signals through copper | Fast, stable, inexpensive | You are tied to a cable |
| **Wi-Fi** | Radio waves and antennas | No cables, mobile | Walls and distance weaken it |
| **Fiber optic cable** | Pulses of light through glass fibers as thin as a hair | The fastest, works over long distances | The most expensive |

With copper, a 1 is a voltage. With fiber, it is a flash of light.

### 3.2 Router, switch and hub

| Device | What it does | In a building |
|---|---|---|
| **Router** | Connects **different networks** and works out where a packet should go next | Brings the mail to the right building |
| **Switch** | Connects devices **inside** a network and sends data only to the right one | The mail room, which knows everyone's desk |
| **Hub** | Also connects devices, but sends everything to everyone | A memo copied to all staff |

> **Example:** Computers A, B, C and D are on one network. A file from A to B stays inside it. A file to your friend Alejandro, who is on another network, goes from your router to your ISP and across many routers and switches until it reaches him.

> **Clarification:** The box from your provider at home usually combines several devices: router, switch, Wi-Fi access point and often the modem. Hubs are practically obsolete, because sending everything to everyone wastes capacity and is a security risk.

### 3.3 The network stack

The **network stack** is all the hardware and software that together make networking possible. When a user says "the internet isn't working", go through it step by step, from the user outwards:

1. **The computer:** is Wi-Fi on? Is airplane mode off? Do other programs work?
2. **The cable or Wi-Fi signal:** plugged in, and with a light at the port?
3. **Switch and router:** are they on? Are other people affected?
4. **The ISP:** is there an outage?

> **Tip:** "Is anyone else affected?" is one of the best first questions. One person affected suggests their device. Everyone affected suggests the router or the provider.

---

## Part 4: Protocols and the Web

### 4.1 Protocols

A **network protocol** is a set of rules for transferring data. Protocols make sure packets take an efficient route, arrive undamaged and secure, and reach the right machine.

> **Analogy:** The post has rules so that a letter to Sasha in California does not end up with a different Sasha in New York. When both sides follow the same rules, they understand each other, whoever made their equipment.

The two most important ones are almost always named together, as **TCP/IP**:

- The **Internet Protocol (IP)** delivers packets to the right computer. IP addresses get their name from it.
- The **Transmission Control Protocol (TCP)** makes delivery reliable.

> **Going further:** TCP numbers the packets, checks that they arrive, and asks for missing ones again. Its counterpart **UDP** skips these checks and is faster. Live video and games often use UDP, because a lost picture is not worth waiting for.

### 4.2 Websites and URLs

A website is basically a text document formatted with **HTML** (HyperText Markup Language), the language browsers use to display text, images, audio and video.

```html
<h1>My page</h1>
<p>Hello, <strong>world</strong>!</p>
```

A **URL** (Uniform Resource Locator) is a web address:

```text
www . reddit . com
 │      │       └── domain ending (.com, .org, .net, .edu, .de)
 │      └────────── the name someone registered
 └───────────────── World Wide Web
```

- The **domain name** here is `reddit.com`. Anyone can register an unused one, and nobody else can have it while it is taken.
- **Endings** hint at the type of site. For example `.edu` is used mainly by educational institutions.

> **Clarification:** The video says names are registered with **ICANN** (Internet Corporation for Assigned Names and Numbers). ICANN coordinates the system. In practice you register through a company called a **registrar**, usually for a yearly fee. If you stop paying, the name becomes available again.

### 4.3 DNS: the internet's directory

Computers find each other by IP address, but people remember names. The **Domain Name System (DNS)** translates one into the other. Every time you visit a website, your computer performs a **DNS lookup**.

```
1. You type        google.com
2. You ask DNS     "What is the address of google.com?"
3. DNS answers     172.217.6.46
4. Your computer contacts 172.217.6.46
```

> **Analogy:** DNS is the contacts list on your phone. You tap "Mum" and the phone dials the number.

> **Key idea:** If a site opens by its **IP address** but not by its **name**, the problem is probably **DNS**.

> **Clarification:** This is a useful test, but it does not work for every site. Many websites share one address, or refuse connections made by number. Google's addresses also vary by place and time, so the one from the video may not open for you. A more dependable test is the command `nslookup google.com`, which shows whether DNS answers.

You will also see IP addresses in **server logs**, where they show the source of each request, and in the configuration of nearly all IT equipment.

> **Try it (web):**
>
> 4. In `www.wikipedia.org`, what is the domain name?
> 5. A user can open no website by name, but `ping 8.8.8.8` gets replies. What do you suspect?
> 6. What does TCP do that IP does not?

---

## Part 5: The History of the Internet

| When | What happened | The problem it solved |
|---|---|---|
| **1950s** | Computers are huge and rare. You have to be in the same room to use one | |
| **Late 1960s** | The US government's **DARPA** creates **ARPANET**, the earliest version of today's internet | Several people can share a computer **from a distance** |
| **1970s** | **Vinton Cerf** and **Bob Kahn** develop **TCP/IP** | Separate **networks can finally talk to each other** |
| **Around 1990** | **Tim Berners-Lee** invents the **World Wide Web** | Information is no longer plain text scattered about, but **linked pages** anyone can view |
| **Since then** | From simple emails to video calls, online shopping and online courses | |

TCP/IP was first used by a handful of computers at universities, governments and businesses. Then it was hundreds, and today it is billions. It is still what the internet runs on.

> **Clarification:** The course glossary calls DARPA a "project". It is an **agency** of the US Department of Defense, and ARPANET was its project. ARPANET's first connections were made in 1969.

> **Going further:** Berners-Lee wrote his proposal in 1989 at CERN, the research centre near Geneva, to help scientists share information. In 1993 CERN made the technology free for everyone, a major reason why it spread so quickly.

---

## Part 6: Running Out of Addresses

### 6.1 IPv4

An **IPv4** address has 32 bits, written as four numbers such as `73.55.242.3`. Each number is one byte, so it runs from 0 to 255. (See [Counting in Binary](/google-it-support/technical-support-fundamentals/introduction-to-it) in Module 1.)

That allows 2³² = 4,294,967,296 addresses, just under 4.3 billion. Some are reserved for special purposes, so fewer are usable. There are more devices than that in the world, so the addresses have run out.

### 6.2 IPv6

The long-term answer is **IPv6**, with **128 bits**, four times as many.

| | IPv4 | IPv6 |
|---|---|---|
| Bits | 32 | 128 |
| Number of addresses | About 4.3 billion | 2¹²⁸, about 340 undecillion (a 39-digit number) |
| Looks like | `172.14.24.1` | `2001:db8::ff00:42:8329` |
| Written in | Decimal, separated by dots | Hexadecimal, separated by colons |

> **Key idea:** Four times as many **bits** does not mean four times as many **addresses**. Every additional bit *doubles* the number, and IPv6 has 96 more of them.

The video compares it with sand. All the grains of sand on Earth, roughly 7.5 × 10¹⁸, are not enough to match the number of IPv6 addresses. You would need the sand of a great many Earths. IPv6 is being adopted slowly but steadily.

### 6.3 NAT

Meanwhile, **network address translation (NAT)** stretches the supply. An organisation uses **one public** IP address towards the internet and many **private** ones internally.

> **Analogy:** A company has one public telephone number. The receptionist answers and connects you to the right internal extension.

```
 Laptop  192.168.1.10 ┐
 Phone   192.168.1.11 ├──► Router with NAT ──► Internet
 TV      192.168.1.12 ┘    public address: 73.55.242.3
```

Your home router does this too. Setting up NAT on a router is a task you may well be given in IT support.

> **Going further:** Private addresses come from reserved ranges: those starting with `10.` or `192.168.`, and those from `172.16.` to `172.31.`. Millions of homes use the same private addresses without conflict, because these are never used on the public internet.

> **Try it (addresses):**
>
> 7. Is `192.168.1.300` a valid IPv4 address?
> 8. Two neighbours both have a laptop with the address `192.168.1.10`. Is that a problem?

---

## Part 7: How the Internet Changed Life

### 7.1 Globalization

**Globalization** is the movement that lets governments, businesses and organisations communicate and work together internationally. The internet and IT made it possible at today's scale.

Selling something used to mean a garage sale seen by people driving past. Then came newspaper adverts for the neighbourhood, then online classifieds for the city, and now you can sell to the whole world.

| Area | Before | Now |
|---|---|---|
| **News** | The next day's newspaper | Seconds after it happens |
| **Television** | Watch it when it airs, or record it | More on demand than you could ever watch |
| **Music** | Buy the whole album in a shop | Any song, immediately |
| **Shopping** | Go to a shop | Order nearly anything online |
| **Education** | Attend in person | Online courses and degrees |
| **Access** | From a desktop or laptop | Mostly from a phone |

**Social movements** have become global as well. The course's example is the **Arab Spring** of 2011, when protests against governments in several countries of the Middle East and North Africa drew worldwide attention, helped by social media.

### 7.2 The Internet of Things

The **Internet of Things (IoT)** is the idea of connecting everyday objects to the internet and making them smarter:

- thermostats that notice when you leave and turn the air conditioning off
- fridges that keep track of the food inside
- lights that change to match the mood
- cars that drive themselves

The convenience has a price in **privacy** and **security**.

> **Going further — IoT in practice:** Smart devices are often forgotten once they are set up. Change the default password, install updates, and put them on a separate network where possible, such as the guest Wi-Fi. A poorly protected camera can be an attacker's way in.

> **Key idea:** The only constant in technology is change. An IT support specialist never stops learning.

---

## Part 8: Privacy, Copyright and Security

### 8.1 Privacy

It is hard to remain anonymous online. Purchases are logged and used for targeted advertising. Even booking a table can require your name, phone number, email address and card number. What you post in public, including your location, can be seen by anyone.

> **Key idea:** Many free services are paid for with your **data**. Look at the privacy policy and decide whether the trade is worth it to you.

Governments regulate this too:

- **European Union:** strict data protection rules that give people control over their personal information. The main law is the **GDPR** (in German *DSGVO*), in force since 2018.
- **COPPA:** the Children's Online Privacy Protection Act, a US law about children under 13.

> **Clarification:** The course says COPPA regulates the information *shown* to children. It is mainly about **collecting** children's personal data: sites need a parent's consent first.

**In IT support you see other people's data every day.** Look only at what the job requires, and never take it with you.

### 8.2 Copyright

If you publish a picture and a stranger sells it as their own, your **copyright** has been violated. Several companies specialise in tracking down such theft. On the other side are **open source** projects, whose authors choose to let others use and improve their work.

### 8.3 Security

| Attack | What happened |
|---|---|
| **Sony PlayStation Network (2011)** | Personal information from around 77 million accounts was exposed |
| **WannaCry (2017)** | Infected hundreds of thousands of computers worldwide. Damage was estimated at over a billion dollars. Hospitals were hit and staff could not open medical records |

When a hospital's computers fail, lives are at stake, not only money.

> **Going further:** WannaCry was **ransomware**: it encrypted files and demanded money for the key. It spread through a flaw in Windows for which Microsoft had released a fix about two months earlier. Many victims simply had not installed the update. It remains one of the best arguments for updating on time and keeping backups.

> **Key idea:** Security is no longer only the job of specialists. It is **everyone's responsibility**.

---

## Glossary

| Term | Meaning |
|------|---------|
| **ARPANET** | The earliest version of today's internet, created by DARPA in the late 1960s. |
| **Client** | Device that requests and receives data from a server. |
| **COPPA** | US law protecting the online privacy of children under 13. |
| **DARPA** | US government research agency behind ARPANET. |
| **Domain name** | The name of a website, such as `reddit.com`. |
| **Domain Name System (DNS)** | Translates names into IP addresses. |
| **Ethernet cable** | Cable that connects a device physically to a network. |
| **Fiber optic cable** | Cable with glass fibers that carry data as pulses of light. |
| **Globalization** | International integration of governments, businesses and organisations. |
| **HTML** | HyperText Markup Language, used to format web pages. |
| **Hub** | Device that sends incoming data to all connected devices. |
| **ICANN** | Organisation that coordinates domain names and IP addresses. |
| **Internet** | Worldwide system of interconnected networks. |
| **Internet of Things (IoT)** | Everyday devices connected to the internet. |
| **Internet Protocol (IP)** | Delivers packets to the right computer. |
| **IP address** | Number that identifies a device on a network. |
| **IPv4 / IPv6** | 32-bit addresses / 128-bit addresses. |
| **ISP** | Internet service provider: supplies the internet connection. |
| **MAC address** | 48-bit identifier of a network interface, written as six pairs of hexadecimal digits. |
| **Network** | Interconnected computers. |
| **Network address translation (NAT)** | Lets many private addresses share one public one. |
| **Network stack** | All hardware and software that make networking possible. |
| **Networking** | Managing, building and designing networks. |
| **Networking protocol** | Set of rules for transferring data. |
| **Packet** | Small unit of data sent through a network. |
| **Router** | Forwards data between separate networks. |
| **Server** | Provides data to other devices. |
| **Server logs** | Text files that record activity on a server. |
| **Switch** | Connects devices within a network and sends data to the right one. |
| **Transmission Control Protocol (TCP)** | Makes the delivery of data reliable. |
| **URL** | Uniform Resource Locator: a web address. |
| **WannaCry** | Cyber attack of 2017 that infected hundreds of thousands of computers. |
| **Wi-Fi** | Wireless networking through radio waves. |
| **World Wide Web (WWW)** | Documents and resources accessed over the internet. |

---

## Key Takeaways

1. The **internet** is a physical network of networks. The **web** is information you reach through it.
2. **Clients** request, **servers** provide, and **ISPs** connect.
3. An **IP address** says where a device is on the network. A **MAC address** says which device it is.
4. Data travels in **packets**, passed on step by step.
5. **Routers** connect networks. **Switches** connect devices within one. **Hubs** send everything to everyone.
6. **IP** gets packets to the right place. **TCP** makes sure they arrive complete.
7. **DNS** turns names into addresses. If the address works and the name does not, suspect DNS.
8. ARPANET connected computers, **TCP/IP** connected networks, and the **web** connected information.
9. **IPv4** has too few addresses. **IPv6** has more than enough, and **NAT** bridges the gap.
10. To find a network fault, work outwards: computer, cable, switch and router, provider.
11. The internet transformed trade, media and education, and **IoT** takes it to everyday objects.
12. **Privacy and security** concern everyone. Install updates, keep backups and respect other people's data.

---

## Answers to the "Try it" Exercises

**Addresses (Part 2)**

1. A **client**: it requests content.
2. The **IP address**, because it is given by the network. The built-in MAC address stays the same.
3. If something is lost or damaged, only that small piece has to be sent again. Many people can also share a connection, because their packets take turns.

**Web (Part 4)**

4. `wikipedia.org`
5. A **DNS** problem. The ping by number shows that the connection itself works, so only the translation of names fails.
6. TCP makes delivery **reliable**: it checks that everything arrives, in the right order. IP only takes care of addressing and routing.

**Running out of addresses (Part 6)**

7. No. Each number is one byte, so the maximum is **255**.
8. No. These are **private** addresses that are valid only inside each home network. To the internet, each household appears under its own public address.
