# The Last Answer

A narrative quiz-RPG with progression, achievements, cloud saves, and an in-game guide system.

![The Last Answer Cover](./screenshots/cover-page.png)

## Live Demo

**Deployed project:** https://group-project-8-bit.vercel.app

## Overview

**The Last Answer** is a story-driven quiz RPG built with Next.js, React, TypeScript, and Zustand. It combines question-based battles, branching story progression, player growth, and player support systems designed to make the game easier to understand and more rewarding to play.

This project focuses on three main goals:
- clear progression feedback
- better in-game guidance
- a stronger and more polished interface experience

This repository is a cleaned portfolio version of a university team project. I am using it here as a personal showcase of the systems and interface work I contributed most directly.

## What I Contributed

My work focused on player-facing systems, interface design, persistence support, testing, and UI polish.

### Achievement System
I designed and implemented the achievement system, including:
- achievement definitions and progress tracking
- support for wins, losses, combos, coins, tools, levels, quests, and endings
- hidden achievements
- achievement panel UI
- unlock toast feedback
- custom achievement icon set
- local and cloud save support for achievement progress

### Guide System
I built and refined the in-game Guide panel, including:
- structured gameplay and world explanation sections
- search with highlighted matches
- glossary support with hover explanations
- section navigation
- keyboard-friendly interaction
- mobile-friendly layout improvements
- high-contrast mode for readability

### Rookie Training Simulator
Inside the Guide system, I added a safe practice mode that helps players learn:
- battle flow
- combo building
- support tool usage
- timeout and pressure handling
- HP recovery logic

### Tavern and Interface Work
I also contributed to the Tavern and surrounding UI systems, including:
- Tavern page layout and interaction design
- menu and panel styling
- responsive layout improvements
- InfoPanel polish
- general UI and readability improvements across several screens

### Testing and Stability Work
I added tests for important systems, including:
- achievement logic
- achievement cloud save behaviour
- achievement toast rendering
- guide search and glossary behaviour
- rookie training helper logic

I also fixed a timeout typing compatibility issue in the modal close animation hook to improve build and deployment stability.

## Highlights

- custom game-style frontend UI
- achievement and progression systems
- in-game guide and training support
- local and cloud save integration
- testing for important gameplay support logic
- deployment and build compatibility work

## Screenshots

### Tavern Hub
![Tavern Hub UI](./screenshots/tavern-ui.png)

The Tavern acts as a narrative hub and interaction screen. My work here focused on layout, menu structure, panel styling, readability, and responsive interface polish.

### Achievement System
![Achievement Panel](./screenshots/achievements-panel.png)

This screen shows achievement progression, category grouping, icon-based feedback, and the broader player progression system tied to save data.

### Guide System
![Guide Panel](./screenshots/guide-panel.png)

The Guide panel provides structured gameplay and world explanation with search, glossary support, keyboard-friendly interaction, and accessibility-focused UI details.

### Rookie Training Simulator
![Rookie Training Simulator](./screenshots/rookie-training.png)

Rookie Training gives players a safe way to practise battle flow, combo building, support tools, timer pressure, and HP recovery before real combat.

### Battle Screen
![Battle Screen](./screenshots/battle-screen.png)

This question-driven battle screen gives context for the support systems above and shows the combat loop that the Guide and Achievement features were designed to support.

## Key Features

- narrative quiz-based battle system
- story progression with multiple scenes and quest routes
- achievement progression with hidden achievements and visual feedback
- local and cloud save support
- in-game guide with glossary and training support
- responsive fantasy-themed game UI

## Tech Stack

- **Frontend:** Next.js, React, TypeScript
- **State Management:** Zustand
- **Backend / Data:** Next.js API routes, PostgreSQL
- **Styling:** CSS and Tailwind-based project styling
- **Testing:** Vitest
- **Deployment:** Vercel

## Running the Project

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the app in your browser:

```text
http://localhost:3000
```

Other useful commands:

```bash
npm run lint
npm test
npm run build
```

## Notes

- This repository is intended as a portfolio showcase.
- The original project was developed as a team project.
- This version highlights the systems and implementation areas I worked on most directly.
- Many visual assets in this project were AI-assisted and then selected, adapted, and integrated into the final game experience by the team.
