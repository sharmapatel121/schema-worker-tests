# schema-worker-tests

A framework for processing contextual data, executing agent actions, and verifying module code integrity using structured data pipelines.

## Overview

`schema-worker-tests` is a comprehensive testing and processing framework designed to handle complex workflows involving contextual data, agent execution, and structured validation of module code. It utilizes structured data pipelines to ensure the integrity and correctness of processed information and module behaviors.

This framework empowers developers and agents to manage complex logic by providing tools for:
*   **Contextual Data Processing:** Handling and manipulating context information via structured data pipelines.
*   **Agent Action Execution:** Defining and executing specific actions driven by contextual input.
*   **Code Integrity Verification:** Systematically testing and verifying the integrity of module and function code.
*   **Structured Testing:** Running comprehensive tests across various module types, data structures (e.g., typed arrays), and linguistic or computational property checks.

## Features

*   **Structured Data Pipelines:** Utilize structured pipelines to process contextual data and maintain data integrity throughout the workflow.
*   **Agent Interaction:** Capabilities for executing agent actions and rendering external console/output displays.
*   **Module Code Verification:** Core functionality focused on the verification and integrity check of application source code modules.
*   **Advanced Testing Utilities:** Integrated testing primitives for various data types, complex operations, and property assertions (e.g., for large integers, structured array constructs, and Unicode property escapes).
*   **Performance Benchmarking:** Tools for monitoring and benchmarking file operations and overall performance statistics.
*   **Parser Integration:** Specialized parsers for specific domain structures (e.g., URDF parsing).

## Setup and Installation

### Prerequisites

*   Node.js environment
*   npm or yarn

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/sharmapatel121/schema-worker-tests.git
cd schema-worker-tests
npm install
```

### Running Tests

To execute the primary test suites:

```bash
# Execute general tests
node tests/src_tests.js

# Execute specific module tests
node tests/test_schema_resolver.js
node tests/test_typedarray.js
```

## Project Structure

The project is organized to separate concerns between core logic, utility functions, testing tools, and demo structures:

*   **`src/`**: Contains the core logic and modules of the framework.
    *   `src/core/`: Core module processing logic.
    *   `src/worker/`: Logic related to worker execution (e.g., `test_worker.js`).
    *   `src/parsers/`: Components for specific file format processing (e.g., `urdf_parser.js`).
    *   `src/utils/`: Utility functions for specific tasks (e.g., `lazy_observable_value.js`, `benchmark_file_operations.js`).
    *   `src/agent/`: Components for agent rendering and interaction (`agent_renderer.js`).
*   **`tests/`**: Dedicated directory for all framework tests.
*   **`scripts/`**: Contains setup and utility scripts (`install_script.js`).
*   **Root Files**: Include configuration, documentation hints (`github_dedup_workflow`), and visualization elements (`bento_grid.jsx`, `agent_action_console.html`).