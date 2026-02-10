# Pacman AI Projects

Implementation of UC Berkeley's Pacman AI projects, featuring advanced search algorithms, multi-agent adversarial techniques, and reinforcement learning. Developed as part of an Artificial Intelligence course at Universitatea Babeș-Bolyai.

## Team

- **Lupu Catalina** - Author of search algorithms, heuristics, and reinforcement learning agents
- **Lupulescu Radu** - Author of multi-agent implementations and optimization techniques

> **Note:** Each function in the source code is attributed to its respective author in the comments.

---

## Projects Overview

This repository contains three progressive AI projects that explore different paradigms of artificial intelligence through the classic Pac-Man game:

### 1. **Complex Search** (`complexsearch/`)
Advanced pathfinding and heuristic design for maze navigation

### 2. **Multi-Agent** (`multiagent - 2025/`)
Adversarial search with minimax, alpha-beta pruning, and expectimax

### 3. **Reinforcement Learning** (`reinforcement - 2025/`)
Model-free learning with value iteration and Q-learning

---

## Project 1: Complex Search

### Overview
Implementation of search algorithms and custom heuristics for complex Pac-Man navigation problems.

### Key Problems Solved

#### **Q1: Finding All Corners**
- **Problem:** Navigate to all 4 corners of the maze using the shortest path
- **Implementation:** `CornersProblem` in `searchAgents.py`
- **Algorithm:** BFS with efficient state representation
- **Performance:** < 2000 nodes expanded on `mediumCorners`

```bash
python pacman.py -l mediumCorners -p SearchAgent -a fn=bfs,prob=CornersProblem
```

#### **Q2: Corners Heuristic**
- **Problem:** Design an admissible and consistent heuristic for A* search
- **Implementation:** `cornersHeuristic` in `searchAgents.py`
- **Features:** Non-trivial, admissible heuristic significantly reducing node expansions

```bash
python pacman.py -l mediumCorners -p AStarCornersAgent -z 0.5
```

#### **Q3: Food Search Problem**
- **Problem:** Collect all food pellets with minimal steps
- **Implementation:** `foodHeuristic` in `searchAgents.py`
- **Performance:** < 9000 nodes expanded on `trickySearch` with A*

```bash
python pacman.py -l trickySearch -p AStarFoodSearchAgent
```

#### **Q4: Closest Dot Search**
- **Problem:** Greedy agent that always eats the nearest food pellet
- **Implementation:** `findPathToClosestDot` in `searchAgents.py`
- **Use Case:** Suboptimal but fast solution for large mazes

```bash
python pacman.py -l bigSearch -p ClosestDotSearchAgent -z 0.5
```

### Testing
```bash
cd complexsearch
python autograder.py
```

---

## Project 2: Multi-Agent Search

### Overview
Adversarial search algorithms for Pac-Man competing against intelligent ghosts.

### Implemented Agents

#### **Q1: Reflex Agent**
- **Implementation:** Improved `ReflexAgent` with sophisticated evaluation function
- **Features:** Considers food locations, ghost positions, and scared timers
- **Performance:** Clears `openClassic` layout consistently (10/10 wins)
- **Scoring:** Average score > 1000 on successful runs

```bash
python pacman.py -p ReflexAgent -l openClassic -k 2
```

#### **Q2: Minimax Agent**
- **Implementation:** `MinimaxAgent` with recursive tree exploration
- **Features:** Handles arbitrary number of ghosts, depth-limited search
- **Algorithm:** Standard minimax with alternating MAX (Pacman) and MIN (ghosts) layers
- **Performance:** Correctly explores game states for various depths

```bash
python pacman.py -p MinimaxAgent -l minimaxClassic -a depth=4
```

**Expected Values on `minimaxClassic`:**
- Depth 1: 9
- Depth 2: 8
- Depth 3: 7
- Depth 4: -492

#### **Q3: Alpha-Beta Pruning**
- **Implementation:** `AlphaBetaAgent` with efficient tree pruning
- **Features:** Maintains minimax values while reducing explored nodes
- **Optimization:** Depth-3 alpha-beta ≈ speed of depth-2 minimax
- **Details:** No reordering, prunes without equality cuts

```bash
python pacman.py -p AlphaBetaAgent -l openClassic -a depth=3
```

#### **Q4: Expectimax Agent**
- **Implementation:** `ExpectimaxAgent` for probabilistic ghost behavior
- **Features:** Models random ghost movement as uniform probability distribution
- **Performance:** Wins majority of games on `trappedClassic` (vs AlphaBeta losses)

```bash
python pacman.py -p ExpectimaxAgent -l minimaxClassic -a depth=3
```

#### **Q5: Better Evaluation Function**
- **Implementation:** `betterEvaluationFunction` for superior state evaluation
- **Features:** Considers food distance, ghost proximity, capsules, and game score
- **Performance:** Clears `smallClassic` with average score ≈ 1000, < 30 seconds runtime

```bash
python pacman.py -l smallClassic -p ExpectimaxAgent -a evalFn=better -q -n 10
```

### Testing
```bash
cd "multiagent - 2025"
python autograder.py
```

---

## Project 3: Reinforcement Learning

### Overview
Model-free reinforcement learning agents using MDPs, value iteration, and Q-learning.

### Implemented Algorithms

#### **Q1: Value Iteration**
- **Implementation:** `ValueIterationAgent` in `valueIterationAgents.py`
- **Algorithm:** Batch value iteration using Bellman equations
- **Methods:**
  - `computeQValueFromValues(state, action)` - Computes Q-values from value function
  - `computeActionFromValues(state)` - Extracts optimal action from values
- **Features:** Offline planning, returns π_{k+1} and Q_{k+1}

```bash
python gridworld.py -a value -i 100 -k 10
```

#### **Q2: Bridge Grid Analysis**
- **Problem:** Find parameters allowing agent to cross risky bridge
- **Implementation:** `question2()` in `analysis.py`
- **Solution:** Modify either discount or noise (not both) to incentivize bridge crossing

```bash
python gridworld.py -a value -i 100 -g BridgeGrid -d 0.9 -n 0.2
```

#### **Q3: Policy Design**
- **Problem:** Create policies for 5 different behaviors on `DiscountGrid`
- **Implementation:** `question3a()` through `question3e()` in `analysis.py`
- **Policies:**
  1. Avoid both exits and -10 cliffs (infinite episode)
  2. Prefer distant exit (+10), risk cliff
  3. Prefer distant exit (+10), avoid cliff
  4. Prefer close exit (+1), risk cliff
  5. Prefer close exit (+1), avoid cliff

#### **Q5: Q-Learning Agent**
- **Implementation:** `QLearningAgent` in `qlearningAgents.py`
- **Methods:**
  - `update(state, action, nextState, reward)` - Q-value update rule
  - `computeValueFromQValues(state)` - Extracts value from Q-values
  - `getQValue(state, action)` - Returns Q-value for state-action pair
  - `computeActionFromQValues(state)` - Selects best action from Q-values
- **Features:** Trial-and-error learning, handles unseen states

```bash
python gridworld.py -a q -k 100
```

#### **Q6: Epsilon-Greedy**
- **Implementation:** `getAction()` in `QLearningAgent`
- **Strategy:** Random action with probability ε, greedy action otherwise
- **Testing:** Works on GridWorld and Crawler robot

```bash
python gridworld.py -a q -k 100 --noise 0.0 -e 0.1
python crawler.py
```

#### **Q7: Q-Learning with Bridge**
- **Problem:** Find epsilon and learning rate for 99% success on `BridgeGrid`
- **Implementation:** `question8()` in `analysis.py`
- **Parameters:** 50 episodes, no noise

```bash
python gridworld.py -a q -k 50 -n 0 -g BridgeGrid -e 1
```

#### **Q8: Pac-Man Q-Learning**
- **Implementation:** `PacmanQAgent` (inherits from `QLearningAgent`)
- **Parameters:** ε=0.05, α=0.2, γ=0.8
- **Performance:** > 80% win rate on `smallGrid` after 2000 training games
- **Benchmark:** 1000-1400 games to positive average reward

```bash
python pacman.py -p PacmanQAgent -x 2000 -n 2010 -l smallGrid
```

#### **Q9: Approximate Q-Learning**
- **Implementation:** `ApproximateQAgent` in `qlearningAgents.py`
- **Features:** Feature-based learning using weight vectors
- **Extractors:** `IdentityExtractor`, `SimpleExtractor`
- **Performance:** Wins on `mediumGrid` and `mediumClassic` with only 50 training games

```bash
python pacman.py -p ApproximateQAgent -a extractor=SimpleExtractor -x 50 -n 60 -l mediumGrid
```

### Testing
```bash
cd "reinforcement - 2025"
python autograder.py
```

---

## Technical Implementation

### Files Modified (Per Project Requirements)

**Complex Search:**
- `search.py` - Search algorithm implementations
- `searchAgents.py` - Problem definitions and heuristics

**Multi-Agent:**
- `multiAgents.py` - All adversarial search agents

**Reinforcement Learning:**
- `valueIterationAgents.py` - Value iteration MDP solver
- `qlearningAgents.py` - Q-learning and approximate Q-learning agents
- `analysis.py` - Parameter tuning responses

### Key Technologies
- **Language:** Python 3.6+
- **Data Structures:** Custom queues, stacks, priority queues
- **Visualization:** Tkinter-based GUI
- **Testing:** Automated autograder with Gradescope integration

---

## Getting Started

### Prerequisites
```bash
Python 3.6 or higher
```

### Installation
```bash
git clone https://github.com/YOUR_USERNAME/pacman-ai-projects.git
cd pacman-ai-projects
```

### Running Autograders
```bash
# Complex Search
cd complexsearch
python autograder.py

# Multi-Agent
cd "multiagent - 2025"
python autograder.py

# Reinforcement Learning
cd "reinforcement - 2025"
python autograder.py
```

### Running Specific Tests
```bash
# Test a specific question
python autograder.py -q q1

# Test a specific test case
python autograder.py -t test_cases/q1/test_name
```

---

## Performance Highlights

### Complex Search
- **Corners Problem:** < 2000 nodes (BFS on mediumCorners)
- **Food Search:** < 9000 nodes (A* on trickySearch)
- **Admissible Heuristics:** Consistent and efficient

### Multi-Agent
- **Reflex Agent:** 100% win rate on openClassic, avg score > 1000
- **Minimax:** Correct state exploration at all depths
- **Alpha-Beta:** ~50% speedup vs standard minimax
- **Expectimax:** Superior performance vs random ghosts

### Reinforcement Learning
- **Value Iteration:** Convergence in ~100 iterations
- **Q-Learning:** 80%+ win rate on smallGrid (2000 training episodes)
- **Approximate Q-Learning:** Effective learning on mediumGrid (50 episodes)

---

## Learning Outcomes

### Search Algorithms
- Trade-offs between BFS, DFS, UCS, and A*
- Designing admissible and consistent heuristics
- State space representation and abstraction

### Game Theory
- Minimax theorem and optimal adversarial play
- Alpha-beta pruning optimization
- Expectimax for probabilistic opponents

### Reinforcement Learning
- Markov Decision Processes (MDPs)
- Value iteration and policy extraction
- Q-learning and temporal difference learning
- Feature-based function approximation
- Exploration vs exploitation (ε-greedy)

---

## Academic Integrity

These projects were completed as coursework. Per university policy:
- Code is attributed to individual team members in function comments
- Submitted to Gradescope for automated grading
- Similarity detection enforced (0 points for high similarity)
- Worked independently as a team of 2

---

## Attribution

**Based on UC Berkeley CS188 Intro to AI:**
- Course materials by John DeNero and Dan Klein
- Framework and autograders by UC Berkeley AI team
- Student autograding by Brad Miller, Nick Hay, and Pieter Abbeel
  
---

*Completed in 2026 as part of the Artificial Intelligence course at Universitatea Babeș-Bolyai, Cluj-Napoca, Romania.*
