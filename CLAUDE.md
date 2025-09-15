# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Resource Empire - A board game linear programming optimization model that helps players maximize their civilization score through optimal token allocation.

## Development Setup

### Running the Board Game LP Model

#### Web Version (Recommended)
```bash
# Open the interactive HTML version
open token_game.html
# OR serve locally
python -m http.server 8000
```

#### Julia Version (Advanced)
```bash
# Install Julia dependencies
julia -e 'using Pkg; Pkg.add(["JuMP", "HiGHS"])'

# Run the optimization model
julia token_game_lp.jl
```

## Architecture

### Game Model
- **Tokens**: 5 resource types (Food, Wood, Stone, Gold, Research)
- **Actions**: 5 allocation options (Survive, Build, Trade, Explore, Advance)
- **Objective**: Maximize civilization score through optimal allocation
- **Constraints**: Resource limits, minimum survival, maximum trade

### Implementation
- **HTML/CSS/JS**: Self-contained web interface using greedy approximation algorithm
- **Julia/JuMP**: Exact linear programming solution with advanced scenarios

### Key Files
- `token_game.html`: Complete interactive web application
- `token_game_lp.jl`: Advanced Julia implementation with optimization framework

## Notes

This CLAUDE.md file should be updated as the project grows to include:
- Essential development commands
- High-level architectural decisions
- Key patterns and conventions used in the codebase
- Important configuration or setup requirements