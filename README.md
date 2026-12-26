# Nobody Should Stay Alone

*[Version française](https://github.com/samy623/Nobody-Should-Stay-Alone-Vitrine)*

![Nobody Should Stay Alone](https://samy623.github.io/assets/jeu/banniere.jpg)

**1993. Ray goes down alone, at night, into the abandoned offices of Aldren. The power is out, and only one area can be lit at a time.**

First-person horror game, a personal project in progress on Unreal Engine 5.9. Two parts of the first level are playable.

> The source code stays private. This repository presents the game, its architecture and my contribution. You can also [explore the rooms by flashlight on my portfolio](https://samy623.github.io/#jeu).

## The game

| | |
| --- | --- |
| **Genre** | First-person horror |
| **Status** | In development, two parts playable |
| **Platform** | Windows |
| **Text** | English and French |

- **Choose where you accept the dark.** Lighting one area turns off all the others. You learn a place in the light, then walk back through it without.
- **Count your batteries.** A flashlight battery lasts four minutes, and the longer you stay in the dark, the more happens there.
- **Read and listen.** The answers are in the notes and tapes left by the people who worked there.

## Screenshots

| | |
| --- | --- |
| ![Offices](https://samy623.github.io/assets/jeu/bureaux.jpg) | ![Workstation](https://samy623.github.io/assets/jeu/poste.jpg) |
| ![The electrician's workshop](https://samy623.github.io/assets/jeu/atelier.jpg) | ![Generator room](https://samy623.github.io/assets/jeu/generateur.jpg) |
| ![Freight elevator](https://samy623.github.io/assets/jeu/monte-charge.jpg) | ![Front counter](https://samy623.github.io/assets/jeu/comptoir.jpg) |

## Architecture

The game rules live in their own C++ module, which only uses Unreal's base `Core` module: no actors, no levels, no rendering. The rest of the game shows them, plays their sounds, and passes them time and input.

```mermaid
flowchart LR
  subgraph J[Game module, Unreal Engine]
    P[Player and input]
    S[Scene: lights, sounds, doors]
    E[Screen, menus, subtitles]
  end
  subgraph D[Rules module, C++]
    R[Flashlight, batteries, inventory, puzzles, sequence]
  end
  P --> R
  E --> R
  S --> R
  R -. interfaces .-> S
```

**Why the split.** A rule such as "the battery drains in four minutes" is tested in milliseconds, without opening the editor or loading a level. Rules announce what happens through interfaces, and the scene decides how to show it.

**Tests.** More than 1,300 automated tests, on the rules and on the integration with Unreal. Before a release, about 50 scripted scenarios also run inside the game.

**Controlled randomness.** The order of the tape's tracks and the generator's values change from one playthrough to the next. The draw goes through an interface, so tests can fix it.

## My contribution

- The concept, story, mechanics, puzzles and level layout.
- The architecture, technical choices and code review.
- The visual direction and 3D objects, rebuilt in Blender for a 1993 office.
- The design and orchestration of specialized AI agents (code, testing, 3D modeling, audio), with written specs, isolated Git branches and acceptance criteria.
- About 15 playable builds, refined through playtesting.

## Technologies

Unreal Engine 5.9, C++, Blender, MetaHuman, Git LFS.

---

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
