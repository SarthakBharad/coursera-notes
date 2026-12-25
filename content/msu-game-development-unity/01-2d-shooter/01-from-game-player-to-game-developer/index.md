---
title: From Game Player to Game Developer
description: How games are made, what a game designer does, teams and budgets, what a game engine is, and a first tour of Unity from installation to the Inspector.
updated: 2026-12-25
---

These notes cover the lecture videos of Module 1 and the Unity Editor Quick Reference, and expand on each idea so that someone who has **never made a game or opened Unity** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

The module has two halves. Parts 1 to 6 are **theory**: how games get made and why engines exist. Parts 7 to 11 are **practice**: installing Unity, creating the Solar System project and finding your way around the editor. For the second half it helps to have Unity open next to the notes.

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the video simplified something or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: Welcome to Game Development](#part-1-welcome-to-game-development) — playing vs. making, the industry, the five courses
2. [Part 2: How Games Are Made](#part-2-how-games-are-made) — audience, platform, and the technology stack
3. [Part 3: The Role of the Game Designer](#part-3-the-role-of-the-game-designer) — six things a designer does, and the DPE framework
4. [Part 4: The Game Development Team](#part-4-the-game-development-team) — who does what, and how teams change with size
5. [Part 5: Costs and Limitations](#part-5-costs-and-limitations) — where the money goes, and designing within limits
6. [Part 6: Game Engines and Unity](#part-6-game-engines-and-unity) — what an engine does for you, and why this course uses Unity
7. [Part 7: The Solar System Project](#part-7-the-solar-system-project) — what you'll build and how to work through it
8. [Part 8: Setting Up Unity](#part-8-setting-up-unity) — account, Unity Hub, license, editor
9. [Part 9: Creating the Project](#part-9-creating-the-project) — template, location, layout
10. [Part 10: Importing Assets](#part-10-importing-assets) — getting files into Unity
11. [Part 11: The Unity Editor](#part-11-the-unity-editor) — the five views, moving around, Play mode, components
12. [Shortcut Reference](#shortcut-reference)
13. [Glossary](#glossary)
14. [Key Takeaways](#key-takeaways)
15. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: Welcome to Game Development

### 1.1 Playing games is not the same as making them

The instructor, **Brian Winn**, is a professor of games and interactive media at Michigan State University and an independent developer of indie and serious games. He opens the course with a warning.

> **Key idea:** Playing games and developing games are different activities. Playing teaches you what good and bad design feels like, but development is far more rigorous.

> **Analogy:** Watching a film is relaxing. Producing one means scripts, budgets, lighting, retakes and months of editing. Loving films doesn't guarantee you'd love making them, and the same goes for games.

Some people find they enjoy making games even more than playing them. Others try it and decide they'd rather just play. Both are useful results, and helping you find out is one of the goals of the program. Winn's phrase for the work is **"hard fun"**: a lot of effort, but rewarding.

### 1.2 The six disciplines

Game development is a mix of very different jobs. The specialization gives a first taste of all of them:

| Discipline | What it covers | Example roles |
|------------|----------------|---------------|
| **Design** | Rules, levels, goals, how the game should feel | Creative director, game designer, level designer, technical designer |
| **Engineering** | The code that makes everything work | Technical director, lead programmer, programmer |
| **Art** | Everything you see | Art director, lead artist, computer graphics artist, technical artist |
| **Production** | Schedule, budget, keeping people coordinated | Executive producer, producer, associate producer |
| **Quality assurance (QA)** | Finding bugs and problems before players do | QA director, test lead, tester |
| **Audio** | Everything you hear | Sound design, music and effects, voice acting |

### 1.3 The industry in numbers

The course uses Newzoo's estimate from July 2024: a global market of **\$187.7 billion**, up 2.1% on the year before.

| Platform | Revenue 2024 | Share | Growth |
|----------|-------------:|------:|-------:|
| Mobile | \$92.6 bn | 49% | +3.0% |
| Console | \$51.9 bn | 28% | −1.0% |
| PC | \$43.2 bn | 23% | +4.0% |

| Region | Revenue 2024 | Share | Growth |
|--------|-------------:|------:|-------:|
| Asia-Pacific | \$85.9 bn | 46% | +1.5% |
| North America | \$50.2 bn | 27% | +0.6% |
| Europe | \$34.8 bn | 18% | +3.2% |
| Latin America | \$9.1 bn | 5% | +6.2% |
| Middle East & Africa | \$7.7 bn | 4% | +8.9% |

Two things stand out: **mobile is almost half the market**, and nearly three quarters of the money is spent **outside North America**.

Growth means opportunities, but the field is competitive, much like Hollywood. Many people dream of getting in. What helps is skill, experience, motivation and personal connections.

### 1.4 Beyond entertainment

What you learn making games also applies elsewhere:

- **Interactive entertainment** is what most people mean by "games".
- **Serious games** have a purpose beyond fun, such as teaching, training or health.
- **Interactive (digital) media** is the much larger field around both: apps, simulations, museum installations, virtual reality experiences.

You can locate almost any job or project by combining four questions:

| Which industry? | Which platform? | How is it distributed? | Who makes it? |
|-----------------|-----------------|------------------------|---------------|
| AAA entertainment, indie games, serious games, digital media | Console, handheld, PC, web, mobile, VR/AR/MR/XR | Retail, digital distribution, indirect | Publisher, development studio, individual consultant, hobbyist |

For example: a *AAA game, for console, sold at retail, by a major publisher*, or an *indie game, for VR, distributed digitally, by a small studio*.

> **Going further:** **AAA** ("triple-A") is an informal label for games with the largest budgets and teams. **Indie** is short for *independent*: usually small teams working without a big publisher. **VR** replaces what you see with a virtual world, **AR** adds virtual objects to the real one, **MR** mixes the two, and **XR** is the umbrella term.

### 1.5 The five courses

The program teaches theory (concept lectures) and practice (hands-on tutorials and projects), with the emphasis on practice: the best way to learn to make games is to make them.

| # | Course | Project | Design topics |
|---|--------|---------|---------------|
| 1 | 2D Shooter | Solar System, then a 2D shooter | The design process, engines, Unity programming *(these notes)* |
| 2 | 2D Platformer | A 2D platformer | The Design, Play and Experience framework |
| 3 | 3D Shooter | A 3D shooter | More design concepts, intermediate Unity techniques |
| 4 | 3D Platformer | A 3D platformer | Generating and documenting ideas, the industry, impact on society |
| 5 | Capstone Project | A game of your own | Everything together |

---

## Part 2: How Games Are Made

### 2.1 What makes games unique

Books and films can take you to a wonderful place and *show* it to you. Games go one step further: they let you **act** inside that world. The course credits this observation to game designer Ernest Adams.

> **Key idea:** The unique characteristic of games is **interactivity**. The player doesn't just watch the world; they do things in it.

To explain how games are made, the lectures use one analogy throughout: **building a game is like building a house.**

### 2.2 Who are you building for? The target audience

You would design a house for four students differently from one for a family with a second child on the way. In the same way, the first question for a game is: *who is it for?*

The **target audience** is the group of people you're making the game for. You can describe it by:

- **Demographics**: age, gender, culture.
- **Play style**: how and why they play. For games this is one of the most important differences.

| | Core gamer | Casual gamer |
|---|------------|--------------|
| **Plays for** | The thrill of beating the game | Simple enjoyment |
| **When it gets frustrating** | Pushes through to reach the next level | Puts it down, maybe finds another game |

> **Clarification:** Core and casual are the two ends of a scale rather than two boxes. The same person might play a brutally difficult game on the weekend and a relaxed puzzle game on the train.

### 2.3 Where are you building? The platform

In real estate, everything is about *location, location, location*. A game's location is its **platform**. The four main categories:

| Category | Examples |
|----------|----------|
| PC | Windows, macOS |
| Console | Nintendo, Microsoft Xbox, Sony PlayStation |
| Mobile | iOS, Android |
| Web | Games that run in the browser |

Each reaches a different audience and has its own strengths and limits. A phone is always in your pocket but has a small touch screen; a console has a controller and a big TV but stays in the living room.

### 2.4 What are you building with? The technology stack

A house is made of brick, concrete, steel and wood. A game is ultimately made of code: ones and zeros controlling millions of tiny switches. Early developers sometimes worked close to that level to squeeze everything out of primitive hardware. Today you build on layers that others have already made.

A set of layers where each one rests on the one below is called a **technology stack**:

![The game technology stack from bottom to top: hardware and operating system, which together form the platform, then the game engine, game-specific code, and graphics and sounds at the top](images/game-technology-stack.png "The game technology stack, from the Game Engines lecture")

| Building a house | Building a game | What it provides |
|------------------|-----------------|------------------|
| Earth | **Hardware** | The physical device |
| Foundation | **Operating system** | Lets software use the hardware |
| Framing | **Game engine** | Graphics, physics, networking, reading input, and more |
| Finishing work | **Your game**: code, graphics, sounds | Everything that makes this game *this* game |

> **Key idea:** Hardware + operating system = the **game platform**. The engine sits between the platform and your game.

### 2.5 Build from the bottom, design from the top

The technology is *built* from the ground up, but a game should be *designed* from the top down:

![A funnel next to the technology stack: target audience at the top, game design in the middle, technical details at the bottom](images/top-down-design.png "Designing from the top down, from the lecture")

1. **Target audience.** Which graphics, sounds, scenarios and mechanics would they love?
2. **Game design.** Come up with a design that meets those needs.
3. **Technical details.** Only now decide which engine and platform serve that design.

> **Example:** You want a five-minute puzzle game for commuters. That points to short sessions and one-handed controls, which points to mobile, which points to an engine that exports to iOS and Android. Starting with "I want to use engine X" would have reversed the logic.

> **Try it (stack):**
> 1. Which two layers together form the game platform?
> 2. A studio has recorded footstep sounds for its game. Which part of the house do they correspond to?
> 3. Someone says: "I've bought a VR headset, now I need a game idea for it." Which direction are they working in?

---

## Part 3: The Role of the Game Designer

A game designer first has to **understand fun**. What makes a game fun? Why do people play? What draws them in? With that as a basis, the designer does six things: **imagine, define, describe, transmit, implement, listen.**

### 3.1 Imagine

Ideas rarely come from nowhere. They come from playing around, from looking at one thing and seeing another, from asking "why?" and "why not?". The photographer Henri Cartier-Bresson put it this way: "There are no new ideas in the world, only different arrangements of things."

Good sources:

- **Film, TV and books**: think how many games grew out of *Star Wars* or *The Lord of the Rings*.
- **Life experiences**: travel, sports, meeting people, new cultures.
- **Education**: history, art, the humanities, even engineering.
- **Other games**: and not only digital ones. A board game can inspire a video game.

> **Key idea:** Creativity is **active**. Ideas are everywhere, but you have to go looking for them.

### 3.2 Define: the Design, Play, Experience framework

The designer must define every element that makes up the game. For this the course uses the **Design, Play, Experience (DPE) framework**, which Winn developed himself:

![The DPE framework. Columns: design, play, experience. Rows: storytelling, gameplay, user experience. Technology lies underneath all of them, and an arrow leads from experience back to design](images/design-play-experience.png "The Design, Play, Experience framework, from the lecture")

**Read the columns first.** The designer is on the left, the player on the right:

- **Design**: what the designer creates.
- **Play**: what happens when a player meets that design. The designer can't control this directly.
- **Experience**: what the player walks away with.

**Then the rows**, the elements to be designed:

| | Design | Play | Experience |
|---|--------|------|------------|
| **Storytelling** | Designer's story: the story as written | Storytelling: how it unfolds this time | Player's story: the one they tell afterwards |
| **Gameplay** | Mechanics: the rules | Dynamics: how the rules behave in action | Affect: the emotions they create |
| **User experience** | User interface: menus, controls, display | Interactivity: actually using them | Engagement: how absorbed the player is |

Underneath it all lies **technology**, which enables and limits everything above it.

> **Key idea:** A designer designs the *experience* only **indirectly**. You create rules and content, players play, and the experience emerges. That's why the arrow leads back from experience to design: you watch what really happened, then adjust.

> **Example:** One rule in a racing game is that players at the back get better items (*mechanics*). In play, the field stays close together and the lead keeps changing (*dynamics*). Players feel tension until the finish line (*affect*).

> **Going further:** The gameplay row will look familiar if you know the **MDA framework** (Mechanics, Dynamics, Aesthetics) by Hunicke, LeBlanc and Zubek. DPE builds on it and adds storytelling, user experience and technology. Course 2 covers DPE in detail.

### 3.3 Describe

An idea that exists only in your head is no use to a team. A designer describes the game in three ways:

| Way | What it means | Typical form |
|-----|---------------|--------------|
| **Conceptual** | Clear, concise and unambiguous, so anyone can understand the idea | Conversation, written pitch |
| **Functional** | Explicit about every condition: how does this mechanic behave in *all* situations? | Detailed rules |
| **Artistic** | Showing how it should look and feel | Illustrations, storyboards, renderings |

Two consequences: a good designer should be a **good writer**, and doesn't have to be a great artist but must be able to **work with** one.

> **Example:** "The player can double jump" is conceptual. The functional version answers the awkward questions: Can you double jump after walking off a ledge? While being hit? Does the second jump go as high? When does it recharge?

### 3.4 Transmit

The description then has to reach the team, usually through **meetings** and **design documentation**.

### 3.5 Implement

> **Clarification — the "idea person" myth:** Many people picture a designer who thinks up great ideas and hands them to others to build. The course calls this a myth. Designers are active members of the implementation team.

What they actually do:

- **Hold the vision** and keep checking the game against it. The vision may not even be theirs; it could come from a publisher or an earlier game in a series.
- **Playtest**, both by playing it themselves and by watching others play.
- **Prototype** ideas, on paper or digitally, to test and communicate them.
- **Build levels** from the programmers' mechanics and the artists' assets.
- **Design the user interface**.
- Sometimes **lead the team**, especially on small projects.

### 3.6 Listen

This one runs through all the others. A designer listens to:

- **Themselves**: trust your instincts as the game develops.
- **Players**: if their experience isn't the one you intended, change the design, not the players.
- **The team**: the best idea may come from a programmer or an artist.
- **The industry**: what's emerging, what's fading, how is the world changing?

> **Try it (design):**
> 4. Name the six things a game designer does.
> 5. Sort these into mechanics, dynamics and affect: (a) players form temporary alliances, (b) each player may take one action per turn, (c) players feel betrayed when an alliance breaks.

---

## Part 4: The Game Development Team

> **Key idea:** Games are made **by people, for people**. A game's success depends on its team.

### 4.1 The construction crew

| On a building site | In game development | What they do |
|--------------------|---------------------|--------------|
| Architect | **Designer** | Plans what will be built |
| Manager, supervisor | **Producer** | Manages people and resources |
| Masons, carpenters, electricians, plumbers | **Programmer** | Build the core structure |
| Interior designers, painters, landscapers | **Artist, sound designer** | Make it appealing to the people who'll use it |

### 4.2 Teams grow with the project

A few people can build a shed. A skyscraper takes hundreds, if not thousands. Games are the same:

| Team size | People | What changes |
|-----------|--------|--------------|
| **Small** | 1–5 | Designer, programmer and artist. Everyone "wears multiple hats". Little management needed, short lines of communication |
| **Medium** | 4–25 | **Producers** join to manage schedule, budget and above all communication. People begin to **specialize**, e.g. into gameplay, graphics and network programmers |
| **Large** | 25+ | Each discipline gets a **lead**. **In-between roles** connect the disciplines |

The numbers are rough guides and overlap on purpose.

> **Going further — why communication becomes a job:** With *n* people there are $n(n-1)/2$ possible pairs who might need to talk. For 5 people that's 10; for 25 it's already 300. That's why bigger teams need producers and leads.

### 4.3 The in-between roles

![Overlapping circles for design, programming and art with production in the centre. Smaller circles for level designers, technical artists and scripters sit where two disciplines meet](images/large-team-roles.png "Roles in a large team, from the lecture")

| Role | Connects | Typical task |
|------|----------|--------------|
| **Level designer** | Design and art | Building the spaces the player moves through |
| **Technical artist** | Art and programming | Getting artwork to look right *and* run fast |
| **Scripter** (mission planner) | Design and programming | Programming events, missions and encounters |

Names vary between companies: at one studio a level designer may lean towards programming, at another towards art. According to the course, people who understand several disciplines are especially in demand.

> **Clarification:** In the diagram the technical artist's circle is labeled "TD", while the legend says "Tech Artist". They mean the same role.

---

## Part 5: Costs and Limitations

### 5.1 What does a game cost?

The course shows average figures from the Games for Impact group:

| Type of game | Average cost |
|--------------|-------------:|
| Web or mobile game | \$150K–\$250K |
| Desktop game (Windows/Mac) | \$500K–\$2M |
| Budget console game | \$1M–\$5M |
| AAA console game | \$20M and up |

These are averages. A console game can cost far less (it just won't be AAA), and an ambitious mobile game can cost far more.

> **Clarification:** The slide mentions the Wii, so the figures are quite old. Use them to compare the **categories**, not as current prices. Budgets above \$100 million have been reported for recent AAA games.

### 5.2 What drives the cost

| Item | What's in it |
|------|--------------|
| **Labor** | Usually the biggest item. Games are made by people, and people need to be paid |
| **Technology** | Devices, development kits, servers, backups, motion capture, VR headsets |
| **Licensing** | The right to use someone else's technology or creative work, such as an engine or a film brand |
| **Distribution** | Formerly boxes and shipping, today mostly the store's share |
| **Marketing** | Reaching players and turning them into customers. Can cost as much as development |
| **Overhead** | Rent, utilities, taxes, legal, accounting, supplies, travel |

Two terms worth knowing:

- **Burn rate**: how much money a company spends per month. A 10-person team costing \$8,000 per person per month burns \$80,000 a month, whether or not the game is making progress.
- **70/30 split**: a common arrangement in digital stores such as Steam or the App Store, where the store keeps 30%. On a \$10 game, \$3 goes to the store and \$7 to you.

> **Clarification:** 70/30 is the classic split, not a law of nature. Rates differ between stores and some charge smaller developers less, so check the current terms before planning a budget.

### 5.3 Designing within limits

You're always designing within four limitations:

1. **Money**: there's never enough for everything you'd like to do.
2. **Technology**: it makes things possible and sets the boundary. What can this platform and this engine do?
3. **Time**: you can always earn more money, but never more time.
4. **Expertise**: what can your team do *today*? Winn's advice is to take small steps in new directions, not giant leaps on several fronts at once.

> **Key idea:** Good design turns limitations into advantages. The course quotes this mindset from game designer Richard Rouse III.

> **Example:** Early 3D games used thick fog partly because the hardware couldn't draw distant objects. In *Silent Hill* that fog became one of the scariest things about the game: a technical limit turned into atmosphere.

> **Try it (budget):**
> 6. You sell 1,000 copies of a game at \$25 with a 70/30 split. How much do you receive (before taxes and refunds)?
> 7. A team of 6 costs \$7,000 per person per month. What's the burn rate, and what does an 18-month project cost in labor?

---

## Part 6: Game Engines and Unity

### 6.1 What every game needs

Whatever the genre, almost every game has to:

- load and display **visuals**
- load and play **sound**
- receive **player input** from a keyboard, mouse, controller, or even a camera or microphone
- run **game logic**: the rules, translated into code
- include **game assets**: the images, models and sounds that make it unique

### 6.2 Build it all, or use an engine?

**Option 1: build everything yourself.** Suppose you want to show one JPEG image. You'd write code to load the file, decompress it and draw it on the screen. Then the same for audio, for input, and so on. Only then could you start on *your* game. That was normal in the early days; today it's rare.

**Option 2: use a game engine.**

> **Key idea:** A **game engine** is software that provides the core functions most games need, such as rendering, sound, input and physics, so you can concentrate on what makes your game special.

> **Analogy:** A car manufacturer develops one engine and uses it in several models. Nobody reinvents the engine for each car. Buyers notice the differences in everything built around it.

An engine also makes it easier to **move between platforms**, for instance from Windows to macOS or from iOS to Android, because it handles the differences between them.

### 6.3 Engine and editor

A **game editor** is the tool used to put the game together visually rather than purely in code. That speeds things up and lets designers and artists work directly in the game.

| Engine | Editor |
|--------|--------|
| Unity | Unity Editor |
| Unreal Engine | Unreal Editor ("UnrealEd") |
| CryEngine | Sandbox |
| GameMaker | GameMaker Studio |
| Godot | Godot |

> **Clarification:** The slide lists "CryTek" as CryEngine's editor. Crytek is the *company* behind the engine; the editor is called Sandbox.

### 6.4 Why Unity?

| Reason | What it means |
|--------|---------------|
| **Not tied to a genre** | 2D, 3D, any kind of mechanic |
| **Rich in features** | Rendering, lighting, physics, particles, sound |
| **Easy to start, deep to master** | Quick first results, with room to grow |
| **Good asset pipeline** | Getting graphics and sounds into the engine is mostly painless |
| **Documentation and community** | Someone has probably already had your problem |
| **Iterative development** | You can test a change almost at once |
| **Relatively efficient** | Suitable for smooth, high-performance games |
| **Many platforms** | Mac, Windows, Linux, WebGL, iOS, Android, consoles, VR and AR |
| **Inexpensive** | A free version for students, hobbyists and indies |
| **In demand** | Employers look for Unity skills |
| **Transferable** | What you learn applies to other engines too |

> **Going further:** **Iterative development** means working in short loops: build a little, test it, learn from it, improve it. You can't tell on paper whether something is fun, so the faster you can test, the better the game gets.

### 6.5 What Unity doesn't do

You create your content in other programs, then bring it into Unity:

| You need | Examples from the course |
|----------|--------------------------|
| Script editor | Microsoft Visual Studio, or any code editor you like |
| Image editor | Photoshop, Illustrator |
| 3D modeler | Maya, 3ds Max, Blender |
| Sound editor | A program for editing effects and music |

> **Try it (engines):**
> 8. Which of these would the engine normally provide, and which would you make yourself? (a) Playing a sound file, (b) the rule that three hits end the game, (c) detecting that two objects collide, (d) the drawing of your main character.

---

## Part 7: The Solar System Project

### 7.1 What you'll build

The first project is a simple model of the **solar system**. Strictly speaking it isn't a game, but it covers the basic workflow used for every later project:

- creating **GameObjects**
- understanding **3D space**: vectors and transformations
- creating **materials**, which determine how surfaces look
- adding **behaviors**, so objects move and react to the player
- **lighting**, **audio** and **cameras**
- **building and testing**, then saving and submitting the project

Module 1 gets everything ready: Unity installed, project created, assets imported, editor explored. The scene itself is built in Module 2.

### 7.2 How to work with the tutorial videos

Pick whatever suits you, or mix them:

1. **Follow along** while the video plays.
2. **Watch a bit, pause, reproduce it**, then continue.
3. **Watch it all**, then reproduce it and rewatch the difficult parts.

> **Key idea:** Don't just copy the clicks. Ask **why** each step is done. The goal is to understand the process and the terms, not to memorize a sequence.

> **Tip:** Read the assignment **twice**: before the videos, so you know where you're heading, and afterwards, to check you haven't missed anything. You need both the videos and the written assignment to finish.

---

## Part 8: Setting Up Unity

You need four things: a **Unity account**, **Unity Hub**, a **license** and the **Unity Editor**.

> **Key idea:** **Unity Hub** is the launcher that manages your projects and editor versions. The **Unity Editor** is the program you make games in. You can have several editors but need only one Hub.

### 8.1 Account and Hub

1. Go to [unity.com](https://unity.com) and click **Download Unity** at the top right. (The site changes regularly, so it may look different from the video.)
2. Create a free account or sign in.
3. Download the Hub for your system:

   | Computer | Button |
   |----------|--------|
   | Most Windows PCs | Windows **x64** |
   | Windows on an ARM processor | Windows **ARM64** |
   | Newer Macs (M-series) | macOS **Apple Silicon** |
   | Older Macs | macOS **Intel** |

4. Run the installer, then launch Unity Hub.
5. The Hub opens on a guided setup. **Don't follow it**: the course needs a specific editor version, which you'll pick yourself in 8.3.

### 8.2 License

Open **Licenses** in the Hub. If none is listed, click **Add license** and get the free **Unity Personal** license. It's all you need for this course.

> **Note:** As of December 2026, Unity Personal is available if your revenue and funding over the last 12 months don't exceed US\$200,000. Above that you need a paid plan. Check [Unity's plans](https://unity.com/products) for current conditions.

### 8.3 The right editor version

> **Warning:** Use the version named on the course website, not simply the newest one. The projects may not work in other versions. The video uses **Unity 2022.3 (LTS)**, specifically `2022.3.62f3`.

1. In the Hub, go to **Installs → Install Editor**.
2. If your version isn't listed, open the **Archive** tab and click **download archive**. Your browser opens Unity's archive.
3. Choose **2022** and find the version. Skip entries marked for Enterprise and Industry; the Personal license doesn't cover them.
4. Click **Install**. The browser hands over to the Hub.

> **Going further — reading a version number:** In `2022.3.62f3`, *2022.3* is the release line, *62* the update within it, and *f3* the third final build of that update. **LTS** stands for *Long Term Support*: a version that gets fixes for a longer time instead of new features, which makes it a safe choice for projects.

### 8.4 Modules

The Hub now asks which **modules** to add. A module is an optional extra, usually support for another platform.

![Unity Hub's Add modules window with Mac Build Support, WebGL Build Support and Windows Build Support ticked](images/unity-hub-modules.png "Choosing modules in Unity Hub, from the video")

For this course, tick:

- **Microsoft Visual Studio** (if you don't already have a code editor)
- **Mac Build Support**
- **WebGL Build Support**, for games in the browser
- **Windows Build Support**

Click **Continue**, accept the terms and **Install**. This can take a while. In the video, the selection needs about 12 GB of disk space.

On Windows, the Visual Studio installer appears as well. Under *Gaming*, select **Game development with Unity**.

> **Clarification:** Microsoft retired Visual Studio *for Mac* in August 2024. On a Mac, use Visual Studio Code or JetBrains Rider instead.

### 8.5 Several versions side by side

The Hub can manage many editor versions. That's useful because moving a project to a newer Unity version **can break it**. Finish old projects in the version they were started in, and use a newer one for new projects. **Locate** adds an editor that's already on your drive.

The other tabs you'll use: **Projects** (often), **Learn** (extra lessons) and **Resources** (such as the manual).

---

## Part 9: Creating the Project

### 9.1 New project

In the Hub, choose **Projects → New project**:

![Unity Hub's New project window with editor version 2022.3, the 3D Core template selected and SolarSystem as the project name](images/unity-hub-new-project.png "Creating the SolarSystem project, from the video")

1. **Editor version**: 2022.3 LTS at the top, if you have several.
2. **Template**: **3D (Core)**. In newer Hub versions it's called **3D (Built-In Render Pipeline)**.
3. **Project name**: `SolarSystem`.
4. **Location**: a folder for all your Unity projects, e.g. `C:\Users\<name>\UnityProjects`.
5. Click **Create project**.

> **Warning:** Don't store Unity projects in a folder synced by OneDrive, iCloud, Dropbox or similar. On many computers that includes **Documents** and the **Desktop**.

> **Going further — why not?** Unity constantly writes thousands of small temporary files. A sync service tries to upload each one, may lock files Unity needs, and can create conflicting copies. For backups and teamwork, developers use **version control** such as Git.

### 9.2 Setting up the layout

Unity starts with the default layout:

![Unity's default layout with Hierarchy on the left, Scene in the middle, Project at the bottom and Inspector on the right](images/default-layout.png "The default layout, from the video")

The course uses a different one that shows the Scene and Game views together:

1. **Window → Layouts → 2 by 3** (or use the layout menu at the top right).
2. In the Project panel, click the **⋮** menu and choose **One Column Layout**. The panel then looks like an ordinary folder tree.
3. Save it: layout menu → **Save Layout…**, and give it a name such as `Favorite`.

> **Tip:** You can drag the borders between panels, pull tabs out into their own windows and dock them elsewhere. If it gets messy, just pick your saved layout again and everything snaps back.

---

## Part 10: Importing Assets

### 10.1 What is an asset?

> **Key idea:** An **asset** is a file your game uses: an image, 3D model, sound, script and so on.

The Solar System assets come as a zip archive, linked in the assignment. It contains four folders: **Icons**, **Scripts**, **Sounds** and **Textures**.

### 10.2 Importing step by step

1. **Extract the zip.** On Windows, right-click → **Extract All…**. On a Mac this often happens automatically, otherwise double-click it.
2. **Open the extracted folder** until you can see the four subfolders.
3. **Arrange the windows** so you can see both the folder and Unity.
4. **Select all four folders**: click the first, hold <kbd>Shift</kbd>, click the last.
5. **Drag them onto the `Assets` folder** in Unity's Project panel.

![The Project panel after importing: the Textures folder is open and shows textures for the planets, the moon, the sun and space](images/imported-textures.png "The imported textures in the Project panel, from the video")

You should now see five folders under Assets: the four new ones and **Scenes**, which was already there.

> **Clarification:** Importing makes a **copy**. The files in your Downloads folder are no longer connected to the project, so editing them there changes nothing in Unity.

---

## Part 11: The Unity Editor

### 11.1 The five views

![The Unity editor in the 2 by 3 layout with numbers: 1 Scene view at the top left, 2 Game view below it, 3 Hierarchy, 4 Project, 5 Inspector on the right](images/editor-2-by-3-layout.png "The 2 by 3 layout, from the video. Numbers added to match the course's Quick Reference")

| # | View | Question it answers | What you do there |
|---|------|---------------------|-------------------|
| 1 | **Scene** | What does my level look like? | Move around and arrange objects |
| 2 | **Game** | What does the player see? | Preview and test; no editing |
| 3 | **Hierarchy** | What's in this scene? | Select, rename, delete and group objects |
| 4 | **Project** | Which files do I have? | Organize your assets |
| 5 | **Inspector** | What are the details of the selected thing? | View and change its settings |

> **Analogy:** Think of a theater. The **Project** panel is the storeroom with all the props. The **Hierarchy** is the list of everything on stage right now. The **Scene** view is you walking around the stage arranging things. The **Game** view is the audience's seat. The **Inspector** is the label describing one prop in detail.

### 11.2 The Project panel and your files

The Project panel mirrors the project on your drive one to one. Right-click a folder → **Show in Explorer** (**Reveal in Finder** on a Mac) to see it.

![The SolarSystem folder in Windows Explorer with Assets, Library, Logs, Packages, ProjectSettings, Temp and UserSettings](images/project-folder.png "The project folder on disk, from the video")

| Folder | Contents | Your job |
|--------|----------|----------|
| `Assets` | Everything you create and import | **Work here** |
| `Packages` | Add-ons that extend Unity or your project | Ignore for now |
| `Library`, `Temp`, `Logs`, `UserSettings`, … | Caches and settings | **Leave alone**; Unity manages them |

> **Warning:** You may *add* new files to `Assets` through Explorer or Finder. But **rename and move** assets only **inside Unity's Project panel**. Otherwise the connections between your scenes and those files can break.

> **Going further — why it breaks:** Unity stores a small `.meta` file next to every asset, containing a unique ID. Scenes refer to that ID, not the file name. If you move an asset in Unity, the `.meta` file moves with it. If you move only the asset in Explorer, the ID gets left behind.

### 11.3 Scenes and GameObjects

A **scene** is a level or a screen of your game. A new project starts with `SampleScene`, which contains two objects: a **Main Camera** and a **Directional Light**.

> **Key idea:** Every object in a scene is a **GameObject**: the camera, the light, a cube, the player, an invisible spawn point.

Add a cube to practice with: **GameObject → 3D Object → Cube**.

### 11.4 Moving around the Scene view

A mouse with **two buttons and a scroll wheel** makes this much easier.

| What you want | Windows | Mac |
|---------------|---------|-----|
| Select an object | Left-click it | Left-click it |
| Deselect | Left-click empty space | Left-click empty space |
| Look around on the spot | Hold right button and drag | Hold right button and drag |
| Zoom | Scroll wheel, or <kbd>Alt</kbd> + right-drag | Scroll wheel, or <kbd>Option</kbd> + right-drag |
| Orbit around something | <kbd>Alt</kbd> + left-drag | <kbd>Option</kbd> + left-drag |
| Pan sideways | <kbd>Alt</kbd> + middle-drag | <kbd>Option</kbd> + middle-drag |
| Jump to the selected object | <kbd>F</kbd> | <kbd>F</kbd> |
| Maximize the panel under the mouse | <kbd>Shift</kbd> + <kbd>Space</kbd> | <kbd>Shift</kbd> + <kbd>Space</kbd> |

> **Tip:** Lost in empty space? Click the object in the Hierarchy, move the mouse over the Scene view and press <kbd>F</kbd>.

> **Going further:** While holding the right mouse button you can also fly with <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd>, just like in a first-person game. Unity calls this *flythrough mode*.

**The orientation gizmo** at the top right shows which way you're looking. Click one of its arms for a straight view from the front, side or top. Click the cube in the middle to switch back to perspective.

> **Going further — perspective or isometric?** In **perspective**, distant things look smaller, as in real life. In **isometric** (orthographic) view, size doesn't change with distance, which is useful for lining things up precisely.

### 11.5 Axes: X, Y and Z

A position in 3D space needs three numbers. Unity gives each axis its own color:

| Axis | Color | Direction in Unity |
|------|-------|--------------------|
| **X** | Red | Left / right |
| **Y** | Green | Up / down |
| **Z** | Blue | Back / forward |

> **Tip:** Remember **RGB = XYZ**: red, green, blue in the same order as X, Y, Z.

> **Clarification:** In the video, X looks like "left and right" and Z like "in and out" only because of where the camera happens to be. The axes are fixed to the world; what you *see* depends on your viewpoint. The gizmo tells you which is which.

> **Going further:** Not every program agrees on "up". In Unity it's **Y**, but in Blender it's **Z**. Keep that in mind if an imported model is lying on its side.

### 11.6 Move, rotate, scale

Select an object, choose a tool in the palette on the left (or press its key), then drag a handle:

![Three pictures of a cube: arrows for moving, circles for rotating, and lines with small cubes at the ends for scaling](images/move-rotate-scale-gizmos.png "The move, rotate and scale gizmos, from the video")

| Tool | Key | Gizmo | How to use it |
|------|-----|-------|---------------|
| View (hand) | <kbd>Q</kbd> | none | Drag to pan the view |
| **Move** | <kbd>W</kbd> | Arrows | Drag an arrow to move along that axis |
| **Rotate** | <kbd>E</kbd> | Circles | Drag a circle to turn around that axis |
| **Scale** | <kbd>R</kbd> | Lines with cubes | Drag one end to stretch one axis, or the middle cube to scale evenly |

A **gizmo** is a visual aid drawn in the Scene view. It isn't part of the game and players never see it.

Made a mistake? <kbd>Ctrl</kbd> + <kbd>Z</kbd> (<kbd>Cmd</kbd> + <kbd>Z</kbd> on a Mac) undoes almost anything, several steps back.

### 11.7 The Game view and Play mode

The **Game view** shows what the active camera sees. You can't edit here. Click **▶ Play** at the top to run the game, and click it again to stop.

> **Key idea:** Unity is always in one of two states. In **Edit mode** you're building the game. In **Play mode** you're testing it.

> **Warning:** Changes you make to objects in the scene during Play mode are **lost when you stop**. It happens to everyone: ten minutes of careful adjustments, gone. The next section shows how to protect yourself.

Useful controls in the Game view's toolbar:

- **Play Focused / Play Maximized**: whether the Game view fills the editor while playing. Maximized is more immersive; Focused lets you watch the other panels, which helps with debugging.
- **Scale**: zooms into the picture. 1× is normal size.
- **Aspect ratio**: *Free Aspect*, 16:9, Full HD (1920 × 1080), or your own, e.g. for a particular tablet.
- **Stats**: performance figures such as **FPS** (frames per second).

> **Going further:** **Aspect ratio** is the relationship of width to height. 16:9 and 1920 × 1080 have the same shape (1920 ÷ 1080 = 16 ÷ 9), but the second also fixes the exact number of pixels.

### 11.8 Making Play mode obvious

Tint the editor so you can always tell when the game is running:

1. **Edit → Preferences** (on a Mac: **Unity → Settings**).
2. Choose **Colors**.
3. Under *General*, click **Playmode tint**.
4. Enter **R 255, G 225, B 225** (hex `FFE1E1`). Any color you'll notice will do.

![The Unity editor in Play mode, with the whole interface tinted slightly red](images/play-mode-tint.png "The editor in Play mode with the reddish tint, from the video")

If the editor looks reddish, stop the game before you edit.

### 11.9 The Hierarchy: parents and children

The **Hierarchy** lists every GameObject in the scene. It shows the same scene as the Scene view, once as a list and once as a picture, so selecting something in one selects it in the other.

Drag one object onto another and it becomes its **child**:

![The Hierarchy with Directional Light indented beneath Cube, and the light selected in the Scene view](images/parent-child-hierarchy.png "The directional light as a child of the cube, from the video")

> **Key idea:** When a **parent** moves, rotates or scales, its **children** follow. A child can still move on its own without affecting the parent.

> **Analogy:** Passengers on a train. When the train moves, they all move with it. When a passenger walks to the dining car, the train doesn't care.

Drag the child back out to break the connection. In the solar system this will be very handy: if the moon is a child of the Earth, it comes along automatically as the Earth moves.

### 11.10 The Inspector and components

The **Inspector** shows the details of whatever is selected. For the cube:

![The Inspector for the cube with the components Transform, Mesh Filter, Mesh Renderer and Box Collider](images/inspector-cube.png "The cube's components in the Inspector, from the video")

> **Key idea:** A GameObject by itself does nothing. It's a **container**. What it is and does comes from its **components**.

| Component on the cube | What it does |
|-----------------------|--------------|
| **Transform** | Position, rotation and scale |
| **Mesh Filter** | Holds the shape (the *mesh*) |
| **Mesh Renderer** | Draws that shape on the screen |
| **Box Collider** | Gives it a boundary for collisions |

> **Analogy:** A GameObject is like an empty phone and components are its apps. Install a camera app and it takes photos; install a map and it navigates.

**Every** GameObject has a **Transform**, because everything in a scene has to be somewhere. The camera has a Transform plus a Camera component, the light a Transform plus a Light component.

The Inspector and the Scene view are linked: drag the cube and the numbers change, type `0` for the position and the cube jumps back. Drag for a rough placement, type for an exact one.

> **Tip:** Every component has a small **?** at the top right. It opens the matching page of the Unity manual, usually the quickest way to find out what a setting does.

### 11.11 Asset, GameObject, component

Telling these three apart is one of the module's learning objectives:

| | What it is | Where you find it | Example |
|---|-----------|-------------------|---------|
| **Asset** | A file in your project | Project panel | `EarthTexture` |
| **GameObject** | An object in a scene | Hierarchy, Scene view | `Cube` |
| **Component** | A part that gives a GameObject an ability | Inspector | `Box Collider` |

### 11.12 Three more terms from the Quick Reference

- **Prefab**: a reusable GameObject saved as an asset. You can place as many copies (*instances*) as you like, in any scene. Change the prefab and all its instances change too.
- **Package**: a bundle of ready-made functions or assets that you can add to a project.
- **Build**: the finished, exported version of your game for a particular platform, which runs without Unity.

> **Analogy:** A prefab is a cookie cutter and its instances are the cookies. This cutter has a special power: reshape it, and the cookies you've already made change shape as well.

> **Try it (editor):**
> 9. In which view would you (a) rename a texture, (b) see what the player sees, (c) type an exact position?
> 10. You make the moon a child of the Earth, then move the moon. Does the Earth move?
> 11. You adjusted a cube perfectly, but after clicking Stop it was back where it started. What happened?
> 12. Asset, GameObject or component? (a) `Main Camera` in the Hierarchy, (b) `SunTexture`, (c) Transform.
> 13. What color is the axis pointing up in Unity, and which letter does it have?

---

## Shortcut Reference

From the course's Quick Reference (which was made for an older Unity version; the shortcuts are still the basic ones):

| Action | Windows | Mac |
|--------|---------|-----|
| View, move, rotate, scale tool | <kbd>Q</kbd> <kbd>W</kbd> <kbd>E</kbd> <kbd>R</kbd> | <kbd>Q</kbd> <kbd>W</kbd> <kbd>E</kbd> <kbd>R</kbd> |
| Zoom to the selected object | <kbd>F</kbd> | <kbd>F</kbd> |
| Move in fixed steps (snapping) | <kbd>Ctrl</kbd> + drag | <kbd>Cmd</kbd> + drag |
| Snap to a surface (move tool) | <kbd>Shift</kbd> + <kbd>Ctrl</kbd> + drag | <kbd>Shift</kbd> + <kbd>Cmd</kbd> + drag |
| Look at a point (rotate tool) | <kbd>Shift</kbd> + <kbd>Ctrl</kbd> + drag | <kbd>Shift</kbd> + <kbd>Cmd</kbd> + drag |
| Snap corner to corner (vertex snapping) | Hold <kbd>V</kbd> + drag | Hold <kbd>V</kbd> + drag |
| Maximize the panel under the mouse | <kbd>Shift</kbd> + <kbd>Space</kbd> | <kbd>Shift</kbd> + <kbd>Space</kbd> |
| Delete object | <kbd>Shift</kbd> + <kbd>Delete</kbd> | <kbd>Cmd</kbd> + <kbd>Delete</kbd> |
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>Cmd</kbd> + <kbd>Z</kbd> |

**Placing the camera quickly:** move around the Scene view until you like what you see, select the camera, then choose **GameObject → Align With View**. The camera jumps to your viewpoint.

---

## Glossary

| Term | Meaning |
|------|---------|
| **AAA** | Informal label for games with the biggest budgets and teams. |
| **Aspect ratio** | Relationship of width to height, e.g. 16:9. |
| **Asset** | A file used in the game: image, model, sound, script and so on. |
| **Asset pipeline** | The route by which assets get into the engine. |
| **Build** | An exported version of the game that runs on a platform without the editor. |
| **Burn rate** | How much money a company spends per month. |
| **Component** | A part of a GameObject that gives it an ability or property. |
| **Core / casual gamer** | Plays for the challenge / plays for easy enjoyment. |
| **DPE framework** | Design, Play, Experience: a model of how a design becomes a player's experience. |
| **Dynamics** | How the rules behave once people are playing. |
| **Edit mode** | The state in which you build the game in Unity. |
| **Frames per second (FPS)** | How many pictures the game draws each second. Higher is smoother. |
| **Game editor** | Tool for assembling a game visually. |
| **Game engine** | Software providing the core functions most games need. |
| **Game logic** | The rules of the game, translated into code. |
| **Game platform** | Hardware plus operating system. |
| **Game view** | Shows the game through the active camera. |
| **GameObject** | Any object in a scene; a container for components. |
| **Gizmo** | A visual aid in the Scene view, such as the move arrows. |
| **Hierarchy** | List of all GameObjects in the scene, including parent-child relationships. |
| **Indie** | Independent development, usually by small teams. |
| **Inspector** | Shows and edits the details of the selected item. |
| **Instance** | One copy of a prefab placed in a scene. |
| **Iterative development** | Working in short loops of building, testing and improving. |
| **Layout** | The arrangement of Unity's panels. Can be saved and restored. |
| **LTS** | Long Term Support: a version that receives fixes for a longer period. |
| **Mechanics** | The rules and actions the designer defines. |
| **Mesh** | The shape of a 3D object. |
| **Module (Unity Hub)** | Optional add-on for an editor, usually support for a platform. |
| **Package** | A bundle of functions or assets that can be added to a project. |
| **Parent / child** | Connected GameObjects: the child follows the parent. |
| **Play mode** | The state in which the game runs in the editor. Scene changes are lost when you stop. |
| **Playtest** | Letting people play the game to learn from how they do it. |
| **Prefab** | A reusable GameObject saved as an asset. |
| **Producer** | Manages schedule, budget and communication. |
| **Project** | The folder containing the whole game. |
| **Prototype** | A quick, rough version for testing an idea. Can be made of paper. |
| **Scene** | A level or screen in which GameObjects are placed. |
| **Scene view** | The visual editor for the current scene. |
| **Serious game** | A game with a purpose beyond entertainment. |
| **Target audience** | The people a game is made for. |
| **Technology stack** | Layers of technology, each building on the one below. |
| **Template** | A starting point for a new project. |
| **Texture** | An image placed on the surface of an object. |
| **Transform** | The component for position, rotation and scale. Every GameObject has one. |
| **Unity Hub** | Launcher that manages Unity versions, licenses and projects. |

---

## Key Takeaways

1. **Playing** and **making** games are different things. Making them is "hard fun".
2. What sets games apart is **interactivity**: players act, they don't just watch.
3. **Design from the top down** (audience → design → technology), even though the technology is built from the bottom up.
4. A designer **imagines, defines, describes, transmits, implements and listens**, and is much more than the "idea person".
5. The **DPE framework**: you create the design, players play it, and the experience emerges. Then you adjust.
6. Games are made **by people, for people**. The bigger the team, the more specialization and coordination it needs.
7. **Labor** is usually the biggest cost. Money, technology, time and expertise limit every design.
8. A **game engine** handles what most games have in common, so you can focus on what makes yours unique.
9. Use the **Unity version the course specifies**, and keep projects **out of cloud-synced folders**.
10. The five views: **Scene** (build), **Game** (preview), **Hierarchy** (list), **Project** (files), **Inspector** (details).
11. **Assets** are files, **GameObjects** are objects in a scene, **components** give them abilities. Every GameObject has a **Transform**.
12. Rename and move assets **only inside Unity**.
13. Changes made in **Play mode are lost** when you stop. A tint reminds you.

---

## Answers to the "Try it" Exercises

**Technology stack (Part 2.5)**

1. **Hardware** and **operating system**.
2. The **finishing work**. Sounds belong to the top layer, along with graphics and game-specific code.
3. From the **bottom up**: they're starting with the technology. The course recommends beginning with the audience.

**Game design (Part 3.6)**

4. Imagine, define, describe, transmit, implement, listen.
5. (a) **Dynamics**: alliances emerge during play. (b) **Mechanics**: it's a rule. (c) **Affect**: it's an emotion.

**Budget (Part 5.3)**

6. 1,000 × \$25 = \$25,000. You receive 70% of that: **\$17,500**.
7. Burn rate: 6 × \$7,000 = **\$42,000 per month**. Over 18 months: 18 × \$42,000 = **\$756,000**.

**Engines (Part 6.5)**

8. (a) and (c) come from the **engine**: sound and physics are core functions. (b) and (d) are **yours**: game logic and game assets.

**Unity Editor (Part 11.12)**

9. (a) **Project** panel, (b) **Game** view, (c) **Inspector**.
10. **No.** Children follow their parent, not the other way round.
11. The game was still in **Play mode** while you were editing. Those changes are discarded when you stop.
12. (a) **GameObject**, (b) **asset**, (c) **component**.
13. **Green**, the **Y** axis.
