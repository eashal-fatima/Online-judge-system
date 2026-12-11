# Online Judge System

A desktop online judge platform, similar to LeetCode or Codeforces, built in C++ with an SFML graphical interface. Users register, verify their account, join timed contests and submit code that is compiled and checked automatically.

Built as a semester project for **Object-Oriented Programming** at FAST-NUCES Islamabad (Spring 2026). The C++ standard library containers (`vector`, `map`, `string`) were not allowed, so every core data structure is implemented from scratch.

![Welcome screen](screenshots/welcome.png)

## Features

- **User accounts:** registration, token-based account verification, login and session management
- **Contests:** timed contests with difficulty-based groups and a countdown timer
- **Problem bank:** problems at several difficulty levels, each with test cases
- **Automatic evaluation:** submitted code is compiled with g++, run against test cases and given a verdict
- **Storage:** a simulated virtual file system (volumes, partitions, directories, permissions) stores all data
- **Custom data structures:** dynamic array, linked list, hash-based key-value store and a string class

## My role

I built the **user system and custom data structures**:

- Registration, token-based account verification, and login/session management, so only verified, logged-in users can use the platform
- A dedicated folder for each user in the virtual file system, with a full data wipe on account deletion
- Custom replacements for the STL: dynamic array, linked list, key-value store and string class

## Screenshots

| Registration | Account verification |
|---|---|
| ![Registration](screenshots/register.png) | ![Verification](screenshots/verification.png) |

| Dashboard | Live contest |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Contest](screenshots/contest.png) |

## How to run

The project runs on Linux (or WSL on Windows) with SFML 2.

```bash
sudo apt install build-essential libsfml-dev
g++ -std=c++17 *.cpp -o OnlineJudge -lsfml-graphics -lsfml-window -lsfml-system
./OnlineJudge
```

Run it from inside the project folder so the fonts and images in `assets/` load correctly.

## Team

- Eashal Fatima: user system and custom data structures
- Aamna Mubashar: SFML interface and evaluation engine
- Hania Touqeer: contest system, problem bank and virtual file system
