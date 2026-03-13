# AI Coding Agent Instructions for LLM-Memory Project

Welcome to the LLM-Memory project! This document provides essential guidance for AI coding agents to be productive in this codebase. It covers the architecture, workflows, conventions, and integration points specific to this project.

## Project Overview
The LLM-Memory project focuses on implementing Short-Term Memory (STM) mechanisms for generative AI models. The project is organized into Jupyter notebooks, each addressing a specific aspect of STM:

- `1_stm.ipynb`: Introduction to STM concepts and basic implementation.
- `2_persistance_stm.ipynb`: Persistent STM mechanisms.
- `3_trimming_stm.ipynb`: Techniques for trimming STM data.
- `4_deletion_stm.ipynb`: Strategies for STM data deletion.
- `5_summarisation_stm.ipynb`: Summarization techniques for STM.

## Architecture
The project is structured around Jupyter notebooks, which serve as both documentation and executable code. Each notebook builds on the previous one, creating a sequential learning and development flow. Key architectural decisions include:

- **Notebook-centric development**: Code and documentation are intertwined to facilitate iterative experimentation.
- **Docker-based environment**: The `docker-compose.yaml` file defines the runtime environment, ensuring consistency across setups.

## Developer Workflows
### Setting Up the Environment
1. Ensure Docker is installed and running.
2. Use the following command to start the environment:
   ```bash
   docker-compose up
   ```

### Running Notebooks
1. Open the Jupyter interface by navigating to `http://localhost:8888` in your browser.
2. Execute cells sequentially to understand and modify the STM implementations.

### Debugging
- Use the Jupyter interface to debug code interactively.
- Modify cells and re-run them to test changes incrementally.

## Project-Specific Conventions
- **Sequential Notebook Execution**: Always execute notebooks in the order they are numbered to maintain context.
- **Inline Documentation**: Use markdown cells extensively to explain code logic and decisions.
- **Dockerized Environment**: All dependencies and configurations are managed via Docker; avoid installing packages locally.

## Integration Points
- **External Dependencies**: The project relies on Python libraries specified in the Docker image. Update the `Dockerfile` or `docker-compose.yaml` to add new dependencies.
- **Cross-Notebook Communication**: Data generated in one notebook may be used in subsequent notebooks. Ensure outputs are saved consistently.

## Examples
### Adding a New Notebook
1. Create a new notebook (e.g., `6_new_feature.ipynb`).
2. Follow the existing numbering convention.
3. Document the purpose and implementation details in markdown cells.

### Modifying the Docker Environment
1. Update `docker-compose.yaml` to include new services or configurations.
2. Rebuild the Docker environment:
   ```bash
   docker-compose down
   docker-compose up --build
   ```

## Key Files
- `docker-compose.yaml`: Defines the runtime environment.
- `1_stm.ipynb` to `5_summarisation_stm.ipynb`: Core implementation notebooks.

---

This document is a living guide. Update it as the project evolves to ensure AI agents and developers remain aligned.