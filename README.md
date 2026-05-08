# Wumpus World AI

## Overview
This repository contains a comprehensive graphical implementation of the classic Wumpus World problem in Artificial Intelligence. Developed using Python and Pygame, the project demonstrates logic-based AI techniques through an autonomous agent navigating a hazardous grid. The environment is highly customizable and features multiple agent behaviors, including an advanced logic-driven Hybrid Agent capable of propositional inference and procedural planning.

## Key Features
- **Intelligent Hybrid Agent**: Implements propositional logic inference to deduce the state of unvisited cells based on environmental percepts (Stench, Breeze, Glitter).
- **Procedural Planning**: Translates inferred knowledge into a sequence of optimal actions for safe navigation, hazard avoidance, and objective retrieval.
- **Configurable Environment**: Users can customize the grid size (ranging from 4x4 up to 20x20), the number of Wumpus entities, and the probability distribution of pits.
- **Dynamic Wumpus Expansion**: Features an advanced module where Wumpus entities are permitted to move periodically, significantly increasing the complexity of the agent's decision-making process.
- **Interactive Graphical Interface**: Built on Pygame, the UI visualizes both the true state of the environment and the agent's internal knowledge base (safe cells, visited areas, and inferred hazards) in real-time.
- **Execution Modes**: Supports both a manual step-by-step mode for detailed observation and an automatic execution mode.
- **Reproducibility**: Incorporates a seed-based world generation system, allowing specific maze configurations and edge cases to be retested and analyzed.

## System Architecture
The application is structured into modular components, separating environment simulation from agent logic and graphical rendering:
- `Source/main.py`: The application entry point. Handles the primary game loop, user configuration dialogs, and main event processing.
- `Source/environment.py`: Contains the `WumpusWorld` class. Defines the rules, state transitions, grid generation, and percept emissions.
- `Source/agent.py`: Defines the agent classes, primarily the `HybridAgent` and a baseline `RandomAgent`.
- `Source/inference.py`: Houses the `LogicInference` engine responsible for updating the agent's knowledge base and deducing the safety of grid coordinates.
- `Source/planning.py`: Implements the pathfinding and action sequencing algorithms that direct the agent based on current inferences.
- `Source/movingwumpus.py`: An extension module that governs the logic for dynamic Wumpus movement across valid adjacent cells.
- `Source/gui.py`: Manages Pygame rendering, state visualization, and UI component interactions.

## Prerequisites
- Python 3.8 or higher
- Pygame library

## Installation
1. Clone this repository to your local machine.
2. Navigate to the project directory:
   ```bash
   cd "Wumpus-World-AI/Source"
   ```
3. Install the required dependencies using pip:
   ```bash
   pip install -r requirements.txt
   ```

## Usage Instructions
To start the application, execute the main script from the `Source` directory:
```bash
python main.py
```

### Initial Configuration
Upon execution, a configuration interface will prompt you to define the initial state of the simulation:
- **Map Size**: Set the dimension of the grid (minimum 4, maximum 20).
- **Wumpus Count**: Specify the initial number of Wumpus entities on the map.
- **Pit Probability**: Set the probability (a float between 0.0 and 1.0) of a pit generating in each valid cell.

### Controls and Interaction
- **SPACEBAR**: In Step mode, pressing the spacebar advances the agent's logic and executes a single action.
- **GUI Buttons**: Use the on-screen interface to switch between agent types, toggle execution modes (Step/Auto), generate new random seeds, or reset the current board state.

## Test Cases
The `Source/testcases` directory contains predefined scenarios and configurations designed to evaluate the inference and planning capabilities of the agent under specific, challenging conditions.

---
*Note: This project is intended for educational purposes, demonstrating fundamental AI concepts including propositional logic, knowledge representation, and autonomous planning.*
