# 🎮 GuessLab – Number Guessing Game

A feature-rich Number Guessing Game built with **React 19, Vite 6, and Python 3.10+**. GuessLab provides an interactive web application and a standalone Python command-line application, offering multiple difficulty levels, game statistics, persistent history, and an engaging user experience.


## 📌 1. Project Overview

GuessLab is a Number Guessing Game developed in two independent versions:

1. **Web Application:** A responsive, interactive, client-side application developed using React and Vite and deployed on Netlify.
2. **Python CLI Application:** A modular, zero-external-dependency command-line application developed using Python's standard library.

The application generates a random secret number, and players attempt to identify it within a limited number of attempts. It provides hints, tracks performance, and maintains game history.

## 🛠️ 2. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6+), JSX, SVG |
| Frontend Framework | React 19, ReactDOM 19 |
| Build Tool | Vite 6 |
| Runtime & Package Manager | Node.js, npm |
| Web Storage | Browser localStorage API |
| CLI Language | Python 3.10+ |
| CLI Libraries | random, csv, datetime, pathlib |
| Testing | Python unittest |
| Version Control | Git, GitHub |
| Deployment | Netlify |

## 🏗️ 3. System Architecture

GuessLab follows two independent application architectures.

### A. Web Application Architecture

The web application uses a client-side, serverless architecture.

- React handles the user interface and component-based structure.
- JavaScript manages the game engine and application logic.
- Vite handles development and production builds.
- Browser localStorage stores game history, themes, and feedback notes.
- Netlify hosts the static production build.

**Backend:** No separate backend server is required.

**Database:** No SQL or NoSQL database is used.

### B. Python CLI Architecture

The Python application follows a modular architecture.

- `models.py` – Data models and difficulty configurations.
- `engine.py` – Game logic, random number generation, and feedback.
- `storage.py` – CSV storage, ASCII table generation, and statistics.
- `cli.py` – Command-line arguments and interactive game loop.
- `__main__.py` – Package execution entry point.
- `play.py` – Main application launcher.

The CLI application uses only Python's built-in standard library.

## 💻 4. Frontend Technologies

### Programming Languages

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure and metadata |
| CSS3 | Styling, animations, themes, and responsive layouts |
| JavaScript ES6+ | Game logic, validation, and data processing |
| JSX | React component development |
| SVG | Custom vector illustrations |

### Frameworks and Build Tools

- **React 19:** Component-based UI development and state management.
- **ReactDOM 19:** Rendering React components in the browser.
- **Vite 6:** Development server, Hot Module Replacement, and production bundling.
- **Node.js:** JavaScript runtime for frontend development tools.
- **npm:** Package and dependency management.


### Visual Features

- Three switchable dark themes: Cosmic, Cyber, and Ember.
- Responsive desktop, tablet, and mobile layouts.
- Glassmorphism-inspired interface.
- Animated background effects.
- Interactive game controls.
- Win celebration with confetti.
- Accessibility support through `prefers-reduced-motion`.

## 🎯 6. Game Features

- Three difficulty levels: Easy, Medium, and Hard.
- Random secret number generation.
- Limited guessing attempts.
- Higher and lower hints.
- Input validation.
- Game progress tracking.
- Win and loss result tracking.
- Game statistics and history.
- Theme customization.
- Feedback submission.
- Persistent browser storage.

### Difficulty Configuration

| Difficulty | Number Range | Maximum Attempts |
|---|---:|---:|
| Easy | 1–50 | 10 |
| Medium | 1–100 | 7 |
| Hard | 1–200 | 8 |

## 🐍 7. Python CLI Application

The command-line version is developed using Python 3.10+ and requires no external dependencies.

### Standard Library Modules

| Module | Purpose |
|---|---|
| random | Random secret number generation |
| csv | Reading and writing game history |
| datetime | Recording game completion timestamps |
| pathlib | Cross-platform file handling |
| unittest | Automated testing |

### Data Storage

The CLI application stores game results locally.

**CSV File:** `game_results.csv`

Stores:
- Timestamp
- Difficulty
- Maximum number
- Secret number
- Attempts
- Maximum attempts
- Outcome

**Text File:** `game_results_table.txt`

Stores game history in a formatted ASCII table.

## 🏁 15. Conclusion

GuessLab demonstrates the development of a complete Number Guessing Game using two different technologies: Python for command-line execution and React with Vite for the web application.

The project combines modular programming, interactive UI development, browser storage, file handling, automated testing, and cloud deployment.

By using a serverless frontend architecture and a zero-dependency Python CLI implementation, GuessLab provides a lightweight, maintainable, and cost-effective application.

