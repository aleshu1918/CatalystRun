# CatalystRun

An end-to-end testing and processing framework designed for contextual runtime execution, state management, and service integration.

CatalystRun provides a robust system for executing complex processes in a controlled runtime environment, managing state effectively, and seamlessly integrating various backend services. It bridges the gap between conceptual planning and operational execution.

## Features

*   **Contextual Runtime Execution:** Designed to execute workflows based on dynamic runtime context, ensuring processes are triggered and handled correctly based on current service states.
*   **State Management:** Features sophisticated state management systems (state machines) to track the execution flow, manage intermediate states, and handle complex multi-step processes.
*   **Service Integration:** Facilitates the integration of external services, allowing the runtime environment to connect, request data, and coordinate actions across different subsystems.
*   **Extensibility (Plugins):** Offers a modular architecture that supports plugins for injecting custom processing logic and service capabilities.
*   **Testing Suite:** Includes comprehensive tests covering end-to-end workflows, context validation, state transitions, and service interactions.
*   **Modular Components:** Decomposes complex tasks into manageable modules handling state, data processing, configuration, and user interface elements.

## Setup and Installation

CatalystRun is designed to be run using standard containerization tools and associated workflow definitions.

### Prerequisites

*   Docker
*   Docker Compose

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/aleshu1918/CatalystRun.git
    cd CatalystRun
    ```

2.  **Environment Setup:** Use `docker-compose.yaml` to set up the required runtime services, environment variables, and dependencies.
    ```bash
    docker-compose up -d
    ```

3.  **Workflow Integration:** Configure CI/CD workflows and GitHub Actions using the provided YAML files to automate testing, build, and deployment processes defined in `ci_workflow.yaml` and `github_release_workflow.yaml`.

## Architecture Overview

The framework is structured around several key components that interact to manage and process runtime tasks:

*   **State Management:** Handled by `src/state_machine.test.ts` and related components, governing the entire execution flow.
*   **Core Processing:** Functions such as `src/project_processor.ts`, `src/code_deduplication.ts`, and modules managing worker uploads ensure the necessary business logic is executed at runtime.
*   **Services and Analytics:** Components like `src/extensions_profile_scanner_service.ts` and `src/insights_analyzer.ts` manage data retrieval, profiling, and reporting.
*   **Interface Components:** The repository includes UI/display components (`landing_bento.tsx`, `dialog_buttons.ts`, etc.) that facilitate interaction within the execution environment, alongside testing modules for functional verification.