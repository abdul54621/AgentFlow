# AgentFlow

A comprehensive framework for managing agent runtime, state, data models, and interactive UI components. AgentFlow provides the necessary infrastructure to build complex, interactive, and stateful agent systems by unifying agent execution, data storage, server communication, and user interface capabilities.

## ✨ Features

*   **Agent Runtime Management:** Manages the execution lifecycle and state of agents through dedicated execution and synthesis executors.
*   **State and Data Modeling:** Features robust data models (`data_model.ts`) and runtime storage (`runtime_store.ts`) to persist and track complex agent states.
*   **Interactive UI Components:** Includes a suite of reactive UI components (`create_space_modal.tsx`, `combobox.tsx`, `nav_component.tsx`) enabling interactive management of agent flows and settings.
*   **Server & Communication:** Seamless integration with external systems via server adapters (`agent_server_adapter.ts`, `mcp_server_connector.ts`) and real-time notification mechanisms (`notification_redis_emitter.ts`).
*   **Vector Indexing:** Integrated capabilities for vector index API integration and classification strategies, supporting advanced data retrieval and agent decision-making.
*   **Testing and Quality Assurance:** Comprehensive testing suite covering agent behavior, performance, system boot detection, and data integrity (`test_handler.ts`, `boot_detector_test.ts`, `zoom_easing_test.ts`).

## 🚀 Getting Started

### Prerequisites

*   Node.js (or compatible runtime)
*   npm or yarn

### Installation

Clone the repository and install dependencies:

```bash
git clone [repository-url]
cd AgentFlow
npm install
```

### Setup

The framework requires configuration to connect to external services (e.g., vector stores, notification services, or agent servers).

1.  **Configure Server Adapter:** Set up the connection parameters for the backend agent server using `mcp_server_connector.ts` and `agent_server_adapter.ts`.
2.  **Initialize State:** Define and initialize the core data models using `data_model.ts`.
3.  **Configure Testing:** Run the integrated test suite to ensure the framework functions correctly:
    ```bash
    npm test
    ```

## ⚙️ Core Modules

The framework is built around several interconnected modules:

*   **Agent Core:** Handles agent execution, command triggering, and synthesis processes (`synthesis_executor.ts`, `trigger_command.ts`).
*   **State Management:** Manages the persistent state of agents and the overall runtime store (`runtime_store.ts`, `state_utils.ts`).
*   **UI Layer:** Provides reusable components for agent interaction and flow visualization (`share_agent_dialog.tsx`, `browser_controls.tsx`).
*   **Data & Intelligence:** Manages vector index interactions, classification strategies, and data resolution (`vector_index_api_integration_tests.ts`, `classifier_strategy.ts`, `snapshot_resolver.ts`).

## 📚 Repository Structure

The repository contains the foundational code for the AgentFlow framework, organized into modules for agent management, state handling, UI components, testing utilities, and server integration.