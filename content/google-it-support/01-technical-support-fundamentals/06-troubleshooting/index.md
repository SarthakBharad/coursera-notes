---
title: Troubleshooting
description: How to find the cause of a problem methodically, how to treat users well when they are stressed, how to handle difficult situations, and how to document your work.
updated: 2026-12-26
---

These notes cover the Module 6 videos, and expand on each idea so that someone with **no background in computers** can follow along. Every new term is explained the first time it appears, and there is a full glossary at the end.

**How to read these notes**

> **Key idea:** The single most important thing to remember from a section.

> **Analogy:** A comparison to everyday life that makes an abstract idea easier to picture.

> **Clarification:** A spot where the course simplified something, misspoke or is out of date, with the more precise version.

> **Going further:** Optional extra detail that goes beyond the course. Safe to skip on a first read.

> **Try it:** A small exercise. Answers are at the very end of the notes.

---

## Table of Contents

1. [Part 1: The User Layer](#part-1-the-user-layer) — why people skills and problem solving belong together
2. [Part 2: Troubleshooting Step by Step](#part-2-troubleshooting-step-by-step) — ask, isolate, trace back, and try the quickest fix first
3. [Part 3: Pitfalls to Avoid](#part-3-pitfalls-to-avoid) — autopilot, patching symptoms, and the sledgehammer
4. [Part 4: Customer Service](#part-4-customer-service) — empathy, tone, acknowledgement, and trust
5. [Part 5: Anatomy of an Interaction](#part-5-anatomy-of-an-interaction) — from the greeting to the last five minutes
6. [Part 6: Difficult Situations](#part-6-difficult-situations) — staying calm, redirecting, and knowing when to escalate
7. [Part 7: Documentation](#part-7-documentation) — tickets, audit trails, and writing instructions others can follow
8. [Part 8: Putting It Together](#part-8-putting-it-together) — a complete example, and a résumé to finish the course
9. [Glossary](#glossary)
10. [Key Takeaways](#key-takeaways)
11. [Answers to the "Try it" Exercises](#answers-to-the-try-it-exercises)

---

## Part 1: The User Layer

The last layer of the computer architecture model is the most important one: the **user**. This module covers the two skills that take up most of an IT support specialist's day:

1. **Troubleshooting:** analysing a problem, finding its cause and fixing it.
2. **Communicating:** making the experience a good one for the person with the problem.

The instructor is **Marti Clark**, a manager in Google's internal IT support programme. Her main point is that technology exists to improve people's lives. Combining technical knowledge with an understanding of people puts you in a good position to make that happen.

> **Key idea:** You are not fixing a computer. You are helping a person who cannot do what they set out to do.

---

## Part 2: Troubleshooting Step by Step

**Troubleshooting** is the ability to diagnose and resolve a problem. The course considers it harder to learn than technical knowledge. You already do it in everyday life when a light goes out or the car will not start.

The four methods at a glance:

```
1. ASK QUESTIONS          What exactly is happening?
        ▼
2. ISOLATE THE PROBLEM    Where is it, and where is it not?
        ▼
3. FOLLOW THE COOKIE      When did it start, and what
   CRUMBS                 changed at that time?
        ▼
4. QUICKEST STEP FIRST    Test the fastest possible fix
        ▼
   ROOT CAUSE FOUND  →  fix it  →  document it
```

### 2.1 Ask questions

If someone asks how long it takes to get to the bank, you first want to know where they are, which bank, and whether they are walking or driving. In IT it is tempting to skip that and start fixing straight away.

> **Analogy:** A doctor who hears "I feel sick" and prescribes allergy medicine without asking anything is a bad doctor. **Diagnose first, then treat.**

**The example from the video.** Gail says, "My computer's broken."

| Not so good | Good |
|---|---|
| "This looks bad. You need a new computer. That will be about \$1,000." | "Can you tell me a little more? Does it turn on? Has it been damaged?" |
| | Gail: there is a sound when it starts, but the screen stays black. |
| | The brightness had been turned down by accident. Fixed in seconds. |

Note *how* it was solved. The specialist mentioned that these buttons are easy to hit by mistake, and Gail did not feel foolish.

**Useful opening questions:**

- What were you trying to do, and what happened instead?
- Is there an error message? What does it say, word for word?
- When did it last work? Has anything changed since then?
- Does it happen every time, or only sometimes?
- Is anyone else affected?
- What have you already tried?

### 2.2 Isolate the problem

**Isolating** means shrinking the area where the problem could be.

> **Analogy — guess the number:** I am thinking of a number below 100. Asking "Is it 5? Is it 7?" gets you nowhere. Ask "Is it greater than 50?" and one answer rules out half the possibilities.

| Question | Answer | What is left |
|---|---|---|
| Greater than 50? | No | 1–50 |
| Greater than 25? | Yes | 26–50 |
| Greater than 38? | Yes | 39–50 |
| Lower than 45? | Yes | 39–44 |
| Is it 42? | Yes | Found |

> **Clarification:** The last guess in the video was also a little lucky, since six numbers were left. Halving finds *any* number below 100 in at most seven questions, because 2⁷ = 128. Programmers call this method **binary search**.

**The email example.** Gail's email does not work on her laptop.

- **Not so good:** "Someone had that yesterday, let's reinstall the program." It does not help.
- **Good:** "Does it work on your phone?" It does not. The specialist tries his own account, and that fails too. So the laptop is not the problem. The **mail server is down**, and will be for about another hour.

One simple question ruled out the laptop, the program and Gail's account.

**Ways to cut the problem in half:**

| Test | If it works | If it fails |
|---|---|---|
| Try it on another device | The fault is on the first device | The fault is in the account, network or service |
| Try with another user | The fault is in the user's account or settings | The fault is in the device or service |
| Try another program or website | The fault is in the one program or site | The fault is more general |
| Try another cable or port | The cable or port was faulty | Look elsewhere |

> **Key idea:** The **root cause** is the main factor behind a whole range of issues. Fix it and the problem does not come back, for this user or for others.

### 2.3 Follow the cookie crumbs

Go back to the moment the problem began and work forward from there. The key question is: **"When did it start, and what changed?"**

**The app example.** A cat app crashes on start.

- **Not so good:** reinstall it. It still crashes.
- **Good:** "When did it start?" It worked last night, then it updated, and since this morning it crashes. The **update** has a bug, and going back to the earlier version solves it.

**Systems leave crumbs too.** Users remember only part of what happened. **Logs** remember with exact times. Look at the time of the failure.

> **Key idea:** In a long list of errors, **start with the first one**. It is often what set off all the others.

```text
08:00:01 INFO  Service starting
08:00:02 ERROR Cannot open config file: permission denied   ◄ start here
08:00:02 ERROR Using empty settings
08:00:03 ERROR Database address missing
08:00:04 ERROR Service stopped                              ◄ not here
```

Repair the file permission and the other three disappear.

Some error messages explain themselves:

- **404 Not Found:** the web page has been moved or deleted, or the address is mistyped.
- **Permission denied:** you are not allowed to open this file.

> **Tip:** Copy the exact error message into a search engine, but take out personal details such as usernames, computer names and addresses first.

### 2.4 Start with the quickest step

Often several fixes are possible. Try the **fastest** one first. If it does not help, you have still ruled out a cause at little cost.

**The software example.** A newly installed program does nothing.

- **Not so good:** reinstall it. That takes a long time and does not help.
- **Good:** "Did you restart the computer after installing it?" They had not. After a restart it works.

Either could have been the solution. A restart is simply quicker to test.

> **Going further:** Weigh speed against **risk**. Restarting is quick and harmless once open work has been saved. Deleting a settings folder may be quick too, but it cannot be undone. Prefer steps that are quick *and* reversible. Change **one thing at a time**, or you will not know what helped.

> **Try it (methods):**
> 1. A user says, "The printer doesn't work." Name three questions you would ask.
> 2. The website opens on your phone using mobile data, but not on your laptop using Wi-Fi. What could you test next?
> 3. Possible fixes are reinstalling Windows, checking the cable and replacing the monitor. Which do you try first?

---

## Part 3: Pitfalls to Avoid

### 3.1 Going into autopilot

If you have seen the same problem ten times, your hands start the usual fix before you have listened. But a small difference can mean an entirely different cause. A few questions take less time than doing the work twice.

### 3.2 Not finding the root cause

It is easy to be distracted by many small problems when one large one is causing them all.

> **Analogy:** If water drips through the ceiling, you can put out more and more buckets, or you can repair the pipe.

A related trap is wiping the computer and starting from scratch. The course compares it to using a hammer where a scalpel is needed. If a user cannot open one website, reinstalling the system is out of proportion, may not help, and teaches you nothing.

> **Going further:** Reimaging is sometimes the right choice, for example after a serious malware infection, or when a company has decided that a standard reinstall is faster than hours of searching. Make it a decision and not a reflex.

---

## Part 4: Customer Service

The techniques in this part help with colleagues, managers and private relationships as well. They do not work every time, and everyone is different, so adapt them. Companies also have their own approach. Ask your employer what is expected and how much freedom you have.

> **Key idea:** If you remember only four things: show **empathy**, watch your **tone**, **acknowledge** the person, and build **trust**.

### 4.1 Empathy

| | Sympathy | Empathy |
|---|---|---|
| Someone has fallen into a dark, damp hole | You look down and say, "That must be tough." | You climb down to them and say, "This is tough." |
| What you do | Feel sorry **for** them | See it from **their** point of view |

The words are nearly the same. The perspective makes the difference.

It is hardest when you have had a bad day yourself, and that is exactly when it counts most.

### 4.2 Tone

Tone is not only how you speak. In writing, it is in your word choice, punctuation and even spelling.

| Too short | Better |
|---|---|
| "Turn your computer off and on again, and it will start working." | "Please try turning your computer off and back on. This should apply the change we made and fix the problem. If it doesn't, just let me know." |

The second version **asks** instead of orders, **explains** why, and **leaves the door open**.

- Don't overdo the friendliness, because it sounds insincere.
- Styles differ between countries and regions. Some people expect a chat, others want to get to the point.

### 4.3 Acknowledgement

**React to what people say, including the uncomfortable parts.** A user in a chat writes, "I already answered that in my last email." If you ignore it, they start giving half answers, and you can no longer solve the problem.

Better: *"Sorry for asking again. I want to fix the actual cause, so you don't have to contact us a second time."*

**Say what you are doing.** Silence is unpleasant for the person waiting.

Better: *"I need to look something up. Could you give me about five minutes?"* Now they can use the time, and they trust that you are on it.

### 4.4 Trust

Without trust, people ignore your advice. A colleague you see daily will forgive a bad day. A customer who calls once judges you by that one call.

How to build it:

- **Keep your promises.** If you say you will be in touch in an hour, do it. If you forget, admit it and apologise.
- **Be honest,** even when the answer is unwelcome. Never make something up.
- **Admit mistakes.** Apologise specifically: "I'm sorry I gave you the wrong form, that cost you time" is worth more than "Sorry for any inconvenience".
- **Assume good intentions.** Nobody gets up in the morning planning to be a jerk. You need not give up your self-respect, but give people the benefit of the doubt.

---

## Part 5: Anatomy of an Interaction

These steps apply to email, telephone, chat and conversations in person.

### 5.1 The greeting

Introduce yourself, be friendly and professional, and use what you already know.

| Good | Better |
|---|---|
| "Hi Rhori, how are you today? What can I help you with?" | "Hi Rhori, I hope you're having a good day despite your computer switching itself off. Let's see what we can do." |

The second one shows you have read the ticket, so Rhori does not have to start from the beginning.

If someone says they are having a bad day, respond to that first. "What's wrong with your phone?" skips over it. "Sorry to hear that. Let's see if we can turn that around" does not.

> **Tip:** Know your weak spots. Marti Clark spells badly when she is in a hurry, so she rereads a message before sending it.

### 5.2 During the conversation

- **Make them the priority.** You may have a hundred tickets. For this person there is only one.
- **Listen actively,** and use the details they give you.
- **Note questions you can't answer yet.** "I'd like to check this first, but I've written your other questions down." Then really write them down.
- **Small talk is welcome, not compulsory.** If they mentioned a cat, ask its name while something loads. If that isn't you, leave it.

### 5.3 Clarify the problem first

A user says, "My computer can't get online." You check the IP address and DNS and send pings for 20 minutes. Then it turns out the computer *is* online. Only one page will not open.

**Repeat the problem in your own words:** *"Just to be sure I've understood: other websites work, only the intranet page doesn't?"*

In another example from the video, a caller cannot connect to the internet. After several questions it emerges that the caller is in a café, not in the office, and does not work for the company at all. A friend had passed on the number.

> **Going further:** That last example has a security side too. Attackers call help desks and pretend to be employees, which is known as **social engineering**. Confirm who you are speaking to before giving out information or resetting a password.

### 5.4 Asking and acting

You are not expected to know everything, but you should know where to look.

- **Give the reason for your questions.** One question after another feels like an interrogation. "To find out what's going on, I need to ask a few questions" changes that.
- **Ask before you touch** someone's device, and say what you are about to do.
- **Working remotely:** explain briefly why they should enter a command.
- **Pay attention to the answers.** The decisive clue is often mentioned in passing.

### 5.5 The ending

The last few minutes shape how the user remembers the whole conversation. If they are unsure whether the problem is solved, it feels like a poor solution even if it is not.

1. **Summarise** what was done.
2. **Name the next steps.**
3. **Ask** whether they have any questions.

> **Example:** "Your email works again. The password saved on your phone was out of date. If you change it next time, please update it on the phone as well. Is there anything else I can do for you?"

> **Try it (communication):**
>
> 4. Rewrite this message: "You used the wrong password. Reset it."
> 5. You promised to call back by 3 p.m., but you have no solution yet. What do you do?

---

## Part 6: Difficult Situations

### 6.1 What happens in your body

When someone shouts at you, your body reacts as if to danger: sweaty palms, trembling hands, a dry mouth, tunnel vision. This once helped people escape wild animals. In a conversation it gets in the way, because it is hard to concentrate, and you slip into autopilot.

### 6.2 Your personal "reboot"

1. **Notice the signs,** such as a faster pulse.
2. **Have an action ready** that brings you back: a deep breath, a stress ball, looking away for a moment.
3. **Write it down,** because you will not remember it in the heat of the moment.
4. **Look back afterwards.** What triggered it? How did I react?
5. **Ask a colleague for feedback.**

Marti Clark's example: when someone ignored her while she was teaching, she used to call them out, and it never helped. Now she looks at the people who are paying attention, and feels her pulse slow down.

### 6.3 Find the turning point

The hardest technique, and arguably the best, is to notice *where* a conversation went wrong and steer it back. Practise it in hindsight first.

> **Example:** A chat starts well. Then the user begins writing IN CAPITALS. Looking back, he had not understood a question, and the specialist simply repeated it several times. It would have been better to **rephrase** the question and break it into smaller parts.

### 6.4 Common situations

| Situation | What helps |
|---|---|
| **You both talk at once** | Stop talking. Wait 5–10 seconds until they have finished, and use the time to calm down and listen. Then continue |
| **"I'm a director, give me a new laptop!"** | Show that you understand the urgency, name the rule briefly and suggest a concrete next step: "Give me five minutes for a quick check, then we'll discuss what to do" |
| **The user skips your instructions** | Be patient. Send smaller steps. Ask where exactly they got stuck, so you don't repeat what they know |
| **Someone wants an exception to a rule** | Find out more. Is it a written policy or only a habit? If it is written, refer to it. If not, offer to find out |
| **Someone crosses a line** | Don't ignore it. Tell your manager or HR. Bystanders should calmly speak up too |

> **Warning:** Good service does not mean putting up with abuse. If you ignore it, the next person will be treated the same way.

> **Key idea:** When you are frustrated, ask yourself: **If I were them, how would I feel? What would help me?**

---

## Part 7: Documentation

### 7.1 Why document?

You solve a tricky problem, and three months later you have forgotten how. Or you solve it, write nothing down, and a colleague spends hours on the same thing.

> **Key idea:** Documentation looks like extra work and **saves** time: yours, your colleagues' and your users'.

### 7.2 Ticketing systems

A **ticket** records a problem. A **bug** is a fault in the system that was not caused by an outside source. If every problem arrived by email you would lose track, so companies use systems such as **Bugzilla**, **Jira** or **Redmine**. They collect problems, let you communicate with users and show what stage each case has reached.

Write in the ticket:

1. **What** the problem is
2. **What you tried,** including what did not work
3. **The cause**
4. **The solution**

This keeps the user informed and creates an **audit trail**: a record showing what was done, and when.

| Not helpful | Helpful |
|---|---|
| "Fixed it." | "User could not print to the 2nd-floor printer. Restarting the printer didn't help. The PC was still using the printer's old IP address, which changed on Monday. Removed the printer and added it again with the new address. Test page OK, confirmed by the user." |

### 7.3 Process documentation

For problems and tasks that come up again, write instructions **once** and link to them from each ticket.

Good instructions

- begin with a **specific** problem ("Outlook asks for the password every few minutes", not "email problem")
- give some background
- list the **exact steps**, with the names of menus and settings
- leave no questions open

**A template you can copy:**

```markdown
# Printer missing after moving to a new office

**Problem:** After moving desks, the nearest printer isn't in the list.
**Affects:** Windows 11 laptops
**Cause:** Printers are assigned by office location.

**Steps**
1. Open Settings → Bluetooth & devices → Printers & scanners.
2. Click Add device and wait for the list.
3. Choose the printer with your room number.
4. Print a test page.

**If this doesn't help:** open a ticket for the IT team.
**Last updated:** 2026-12-26
```

### 7.4 Habits that keep it useful

- **Accessible:** keep it where all colleagues can find it, not on your own computer.
- **Concise:** this is a technical document and not a short story.
- **Up to date:** systems change, and outdated instructions can do more harm than none.
- **Recurring tasks too:** also write down the steps of monthly jobs, such as updating machines.

> **Warning:** Never write passwords or unnecessary personal details in a ticket or in documentation. Many people can read them, and they are kept for a long time.

> **Try it (documentation):**
>
> 6. What is missing in this ticket: "Laptop slow. Works now."?

---

## Part 8: Putting It Together

### 8.1 One case from start to finish

**Ticket:** "Can't work. Internet broken!!!" from Lena in accounting.

| Step | What you do | What you learn |
|---|---|---|
| **Greet and acknowledge** | "Hi Lena, this is Sam from IT. That's annoying, especially at month-end. Let's sort it out." | She is under time pressure |
| **Ask** | "What exactly are you trying to open? Do other websites work?" | News sites open, the accounting portal doesn't |
| **Clarify** | "So the internet works in general, and only the portal doesn't?" | Yes |
| **Isolate** | You open the portal on your own computer | It works, so the server is fine |
| **Isolate further** | She tries another browser | It works there, so the fault is in her usual browser |
| **Follow the crumbs** | "Since when? Did anything change?" | Since this morning, after she installed a browser extension |
| **Quickest step** | Switch off the extension | The portal opens |
| **End well** | Explain the cause and ask if there is anything else | She can carry on working |
| **Document** | Problem, steps, cause and solution in the ticket | The next colleague finds it in a minute |

Reinstalling the browser or the computer would have taken far longer and explained nothing.

### 8.2 Your résumé

The course materials include three résumé templates. What they have in common:

| Section | What goes in |
|---|---|
| **Header** | Name, phone, email, city, LinkedIn |
| **Summary** | Two or three sentences: who you are and what you are looking for. Career changers name their previous field here |
| **Certificate** | Google IT Support Professional Certificate, with month and year |
| **Skills** | Technical (operating systems, networking, languages) and people skills (customer support, written communication) |
| **Experience** | Position, company, dates and **what you achieved** |
| **Education** | Degrees and training |
| **Projects** | Practical examples, including IT help for family, friends or your community |

- **Mention the certificate only as completed once it is.** Until then write "in progress".
- **Adapt it to each job.** Use the skills from the advert that you really have.
- **Describe results, not duties.** "Set up 20 laptops for new starters" says more than "responsible for laptops".

> **Going further:** In Germany, employers expect a *Lebenslauf* in table form. It is usually sent with a cover letter and certificates, and a photo is common but voluntary.

---

## Glossary

| Term | Meaning |
|------|---------|
| **404 Not Found** | Error shown when a web page has been moved or deleted. |
| **Audit trail** | Record of what was done, and when. |
| **Bug** | Fault in a system that was not caused by an outside source. |
| **Documentation** | Written record of problems, solutions and procedures. |
| **Empathy** | Seeing a situation from another person's perspective. |
| **Error message** | Hint from the system that points you in the right direction. |
| **Escalate** | Pass an issue to the appropriate person, such as a manager. |
| **Isolating the problem** | Shrinking the area where the cause could be. |
| **Logs** | Files that record events with date and time. |
| **Permission denied** | Error shown when you may not access a file. |
| **Roll back** | Return to an earlier version. |
| **Root cause** | The main factor that causes a range of issues. |
| **Sympathy** | Feeling sorry for someone, without sharing their perspective. |
| **Ticket** | Record of an issue in a ticketing system. |
| **Triage** | Quick first assessment of how urgent and serious something is. |
| **Troubleshooting** | The ability to diagnose and resolve a problem. |

---

## Key Takeaways

1. **Diagnose before you fix.** Ask questions first.
2. **Isolate the problem:** halve the possibilities with every test.
3. **Follow the cookie crumbs:** when did it start, and what changed?
4. In a log, start with the **first** error.
5. Try the **quickest** safe step first, and change one thing at a time.
6. Find the **root cause**, so the problem does not come back.
7. Avoid **autopilot** and do not wipe a computer as a reflex.
8. Good service means **empathy, tone, acknowledgement and trust**.
9. **Clarify the problem** in your own words before you begin.
10. End every interaction with a **summary, next steps and an offer to answer questions**.
11. In a difficult moment, **pause and breathe**, then look at it from the other side. Report abuse.
12. **Write it down:** problem, attempts, cause and solution.

---

## Answers to the "Try it" Exercises

**Methods (Part 2)**

1. For example: What happens when you try to print? Is there an error message on the computer or the printer? Can other people print? When did it last work, and what has changed since?
2. Phone and laptop differ in **two** ways, device and network, so change only one. Connect the **phone to the same Wi-Fi**. If the site now fails there too, the network is the problem. If it works, look at the laptop.
3. **Check the cable.** It takes seconds, costs nothing and carries no risk.

**Communication (Part 5)**

4. For example: "Hi, it looks like the password didn't match, which happens easily. You can set a new one with the link below, and it takes about a minute. If you get stuck, just reply here and I'll help."
5. Call by 3 p.m. **anyway**. Say what you have checked so far, what happens next, and when you will be in touch again. A kept promise without a solution builds more trust than silence.

**Documentation (Part 7)**

6. Nearly everything: what exactly was slow and since when, what was tried, what the **cause** was, and what **fixed** it. If the problem returns, everyone starts from zero.
