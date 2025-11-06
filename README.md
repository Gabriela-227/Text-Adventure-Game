![](https://raw.githubusercontent.com/Kyle-L/Text-Adventure-Tutorial/master/docs/images/title.png)

*Estimated completion time: 20 - 30 minutes*  
*This set of instructions is intended for beginners and those inexperienced with Python.*  

## Contents

- [Prerequisites](#prerequisites)
- [Objectives](#objectives)
- [Getting Started](#getting-started)
    - [Introduction](#introduction)
    - [What is a Text-Based Adventure Game?](#what-is-a-text-based-adventure-game)
    - [Introduction to Python](#introduction-to-python)
    - [Writing Your First Python Code](#writing-your-first-python-code)
- [What You Need to Know to Build a Game](#what-you-need-to-know-to-build-a-game)
    - [How Will the User Interact with the Game?](#how-will-the-user-interact-with-the-game)
    - [Variables](#variables)
    - [Functions](#functions)
    - [How do you Format an Adventure Game's Story?](#how-do-you-format-an-adventure-games-story)
- [Putting it All Together](#putting-it-all-together)
    - [Map Your Adventure Game's Story Out](#map-your-adventure-games-story-out)
    - [How to Start an Adventure Game](#how-to-start-an-adventure-game)
    - [How to Branch an Adventure Game’s Story.](#how-to-branch-an-adventure-games-story)
    - [How to End an Adventure Game.](#how-to-end-an-adventure-game)
    - [Testing and Playing Your Adventure Game.](#testing-and-playing-your-adventure-game)
- [Closing](#closing)
    - [Review of Learned Concepts](#review-of-learned-concepts)
    - [Resources to Learn More](#resources-to-learn-more)
    - [Challenge Yourself](#challenge-yourself)
- [Thank you!](#thank-you)
- [Licenses & Links](#licenses--links)
- [References](#references)

## Prerequisites

- A computer and a reasonable level of comfort with how to use it.

## Objectives

- Learn the basics of Python.
- Become familiar with key programming terminology.
- Make a simple text-based adventure game.

## Getting Started

_What are we doing and why?_

#### Introduction

_Code does not have to be hard._

Learning to code is an incredibly daunting task if you have never done it before. Taking those first few steps can be very trying and nerve wracking. This is especially true if you start following a tutorial or book that throws you into the deep end with little explanation of how to turn code into working software. However, it does not have to be that way. Whether you are an adult looking to pick up a new skill, a hobbyist, or a student wanting to learn more about technology, learning to code does not have to be a scary experience. Code can be a fun and exciting thing to learn! To help aid in this process and introduce the basics of programming, we will be making a text-based adventure game that you will be able to play when we are done!

#### What is a Text-Based Adventure Game?

_Why are we making a text-based adventure game?_

Computers have always been in some capacity intrinsically tied to games. For almost as long as there have been computers, there have been computer games ([(“Video Game History - Timeline & Facts - HISTORY,” n.d.](#references)). Thus, it is no surprise that for many programmers their first introductions into programming was through creating a game. From Facebook's Mark Zuckerberg to Microsoft's Bill Gates, many technology company CEOs got their start by programming games ([Gebel, 2019](#references)).

One of the most accessible and oldest forms of video games is that of text-based adventure games. Inspired by the _[Choose Your Own Adventure gamebooks](https://en.wikipedia.org/wiki/Choose_Your_Own_Adventure)_ from Bantam Books in the late 70s, text-based adventure games are conceptually intuitive: The reader assumes the role of the protagonist and makes choices that determine the plot's outcome ([Kraft, 1981](#references)).

Thus, the story structure of a text-based adventure game might look something like the following:

**Figure 1: A flow chart of what a text-based adventure game.**  
![Figure 1: A flow chart of what a text-based adventure game.](https://raw.githubusercontent.com/Kyle-L/Text-Adventure-Tutorial/master/docs/images/story-tree.png)

Though this might seem complex, it is actually rather intuitive. You can think of a text-based adventure like a book. After reading a page, or a couple pages, you are faced with a few choices that each lead to other options in the form of page numbers that you should turn to next. Eventually, you will reach one of the one or more endings. It is important to note that there is no set number of choices and there is no set number of endings.

If you have never played a text-based adventure game before, it is highly encouraged that you play one before beginning this set of instructions.
Here are a few good text-based adventure games to try if you are interested that will be similar in format to what we will be making.

- [Creatures Such as We](https://www.choiceofgames.com/creatures-such-as-we/)
- [For Rent: Haunted House](https://www.choiceofgames.com/for-rent-haunted-house/)
- [Choice of the Deathless](https://store.steampowered.com/app/318310/Choice_of_the_Deathless/)

#### Introduction to Python

_What is Python?_

[Python](https://www.python.org/) is a popular programming language originally released in 1991 ([Venners, 2003](#references)) and what we will be using to create our text-based adventure game. Whether you have experience with programming or not, Python is a very simple programming language that allows everyone from beginners to experts the ability to create applications of all levels of complexity.

Before we start writing Python code, it is important that we setup an environment where we can write and run Python code. Like how we often use software like Microsoft Word or Libre Writer to create files like PDFs, we need a piece of software to create and run Python code. Though there are a plethora of tools out there, we will be using an online tool called [Repl.it](https://repl.it) to create and run our Python code. Repl.it is an online code development tool that allows users to write and run code in their web browser ([Lardinois, 2018](#references)). Thus, you do not have to worry about downloading and setting up software on your own computer.

To ease you into using Python and Repl.it, I have provided a starter project to simplify the process of creating a text-adventure game.

To get started, visit the following link in a new tab: [https://repl.it/github/Kyle-L/Text-Adventure-Tutorial](https://repl.it/github/Kyle-L/Text-Adventure-Tutorial)

Once that web pages loads, you will see the starting project that looks like the following screenshot:

**Figure 2: Starting screen of [Repl.it](https://repl.it/github/Kyle-L/Text-Adventure-Tutorial).**  
![Figure 2](https://raw.githubusercontent.com/Kyle-L/Text-Adventure-Tutorial/master/docs/images/repl-it-start.png)

There might be a lot of buttons and tabs that you are unfamiliar with. For this project we need to only concern ourselves with the following tabs and options:

- Files - Shows all the files in our project. We will only be working with `main.py` and `README.md`.
- Run - Once we have written our code and when we want to see if it works, we will hit the `Run` button to execute it.
- Terminal - Also known as the console, this is the right most window and where our code will be executed when we run it.

#### Writing Your First Python Code

_It is time to write some code!_

Before we jump into making an adventure game, it is important that you have a very basic understanding of how to run Python code. So, it is now officially time to start writing some Python code!

- _Note: If you have written Python code before, feel free to skip to [What You Need to Know to Build a Game](#what-you-need-to-know-to-build-a-game)._

###### Step 1

Hit the `Run` button at the top-center of your screen. You will see the terminal display the following:

```python
> python3 main.py
>
```

The first line simply indicates that we would like to run the code that is present in the file `main.py` with Python. If this line is a bit confusing, do not worry about it.

The second line is the result of running our code. Since we have not written any code yet, there is nothing here yet.

###### Step 2

Open `main.py` under the `Files` tab. `main.py` is where we will be writing all our code.

- _Note: you can select the three dots to open the file in a new tab if you want switch back and forth between `main.py` and `README.md`._

###### Step 3

Type `type(“Hello world!”)` below `#### TYPE YOUR CODE BELOW HERE ####`

Your code should now look like the following:

```python
from story_engine import *

#### TYPE YOUR CODE BELOW HERE ####

type("Hello world!")
```

###### Step 4

Now, click `Run`!

Your terminal will now display the following:

```
> python3 main.py
Hello world!>
```

Congratulations! You have written your first line of Python code!
You are now almost ready to start making our own text-based adventure game!

## What You Need to Know to Build a Game

_Before we start making a game, what do you need to know first?_

#### How Will the User Interact with the Game?

_What series of steps should a user expect when playing?_

Before we dive into coding our adventure game, we need to take a moment to think about how a user will interact with our game. In the spirit of the classic _Choose Your Own Adventure_ books, we will follow the exact same set of steps that a reader would experience with a physical _Choose Your Own Adventure_ book:

1. The reader starts at page 1.
2. The reader will read the page.
3. At the end of the page, they are faced with a choice.
4. Based on the choice, they navigate to a new page number corresponding with the choice.
5. Repeat steps 2 through 4 until they reach the end of the adventure.

This process can be visualized below in the flow chart (Figure c):

**Figure 3: Flow chart representing user interactions.**  
![Figure 3: Flow chart representing user interactions.](https://raw.githubusercontent.com/Kyle-L/Text-Adventure-Tutorial/master/docs/images/game-flow.png)

Since we have an idea of how the game will flow, how do we actually build this?
# Text Adventure Game by Gabriela Alvarez

A simple interactive Python adventure where you explore a **dark forest**, find treasures, and try to escape by boat!

---

## 🌲 Overview

You wake up surrounded by tall trees and moonlight.  
Paths lead deeper into the forest, toward the sound of rushing water, or into a damp cave that glitters faintly in the dark.  
Your goal: **find the treasure and escape!**

---

## 🕹️ How to Play

When you run the game, you’ll see your current location and what you can do.  
Type commands at the prompt (`>`) to move or interact.

### Available Commands
- `go [north/south/east/west]` — move between locations  
- `get [item]` — pick up an item (like `get boat` or `get gold`)  
- `use [item]` — use an item (e.g. `use boat` to win!)  
- `exit` — quit the game  

You win by collecting **both the gold and the boat**, or by using the boat at the river.

---

## 🗺️ Game Map


- **Forest** — starting point. Paths lead north and east.  
- **River** — find a *boat*. Use it to sail away.  
- **Cave** — find *gold*.  

---

## 🧩 Game Logic Highlights

- Simple command parser (split by spaces).  
- Each room has a description, exits, and optional items.  
- Tracks player’s inventory.  
- Two possible win conditions:
  1. `use boat` at the river.  
  2. Collect both *boat* and *gold*.  

---

## 💻 How to Run the Game

1. Make sure you have **Python 3.8+** installed.  
2. Save the script as `game.py`.  
3. In your terminal or command prompt, run:

   ```bash
   python game.py
#Example Gameplay
Adventure Game
==============
Commands: go [north/south/east/west], get [item], use [item], exit
---------------------------
You are in the Forest
Inventory: []
You are in a dark forest. Paths lead north and east.
> go north
---------------------------
You are in the River
Inventory: []
You stand beside a rushing river. There is a small boat here.
> get boat
You picked up the boat!
> use boat
You get into the boat and sail across the river... You win! 🏆


## Licenses & Links

This set of instructions and graphics used are licensed under a [CC BY-NC 4.0 License](https://licensebuttons.net/l/by-nc/4.0/80x15.png).

[![license: CC BY-NC 4.0](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by-nc/4.0/)

The source code is licensed under a [MIT License](https://github.com/Kyle-L/Text-Adventure-Tutorial/LICENSE).

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Kyle-L/Text-Adventure-Tutorial/LICENSE)

Additionally, this project can be run on [Repl.it](https://repl.it/github/Kyle-L/Text-Adventure-Tutorial).

[![Run on Repl.it](https://repl.it/badge/github/Kyle-L/Text-Adventure-Tutorial)](https://repl.it/github/Kyle-L/Text-Adventure-Tutorial)

## References
Gebel, M. (2019, August). Video games and software famous tech CEOs made when they were young . Retrieved September 27, 2020, from Business Insider website: [https://www.businessinsider.com/tech-ceos-software-young-zuckerberg-musk-gates-2019-8](https://www.businessinsider.com/tech-ceos-software-young-zuckerberg-musk-gates-2019-8)

Kraft, S. (1981, October 10). He Chose His Own Adventure. The Day. Retrieved from [https://news.google.com/newspapers?id=_nUfAAAAIBAJ&sjid=XXUFAAAAIBAJ&pg=1663,2191360&dq=choose-your-own-adventure&hl=en](https://news.google.com/newspapers?id=_nUfAAAAIBAJ&sjid=XXUFAAAAIBAJ&pg=1663,2191360&dq=choose-your-own-adventure&hl=en)

Lardinois, F. (2018, March 15). Repl.it lets you program in your browser. Retrieved September 27, 2020, from Tech Crunch website: [https://techcrunch.com/2018/03/15/repl-it-lets-you-program-in-your-browser/](https://techcrunch.com/2018/03/15/repl-it-lets-you-program-in-your-browser/)

Venners, B. (2003, January 13). The Making of Python. Retrieved September 27, 2020, from artima website: [https://www.artima.com/intv/python.html](https://www.artima.com/intv/python.html)

Video Game History - Timeline & Facts - HISTORY. (n.d.). Retrieved September 27, 2020, from [https://www.history.com/topics/inventions/history-of-video-games](https://www.history.com/topics/inventions/history-of-video-games)

