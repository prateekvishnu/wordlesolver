# System Patterns: Wordle AI Solver

## Architecture Overview
- Modular design: separate components for UI, game logic, and AI solver.
- Central game simulator managing state and feedback.
- Pluggable AI module for different solving strategies.

## Key Technical Decisions
- Use Python for core logic and AI (expandable to web UI if needed).
- Read word list from wordle_words.txt for both solution and guess pool.
- UI can be CLI or web-based (to be decided based on user needs).

## Design Patterns
- Strategy pattern for AI solver selection.
- Observer pattern for UI updates on game state changes.
- MVC (Model-View-Controller) separation for maintainability.

## Component Relationships
- UI interacts with Game Simulator.
- Game Simulator manages state and communicates with AI Solver.
- AI Solver suggests guesses and receives feedback from Game Simulator. 