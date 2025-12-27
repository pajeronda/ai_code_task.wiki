# Backend Documentation

The AI Code Task backend is a Home Assistant custom component written in Python. It acts as the bridge between the Lovelace card and the Home Assistant core services, including file management and AI agents.

## 🏛 Architecture Overview

The backend is structured to handle three main responsibilities:
1.  **Conversation Management:** Routing requests to the configured `conversation` entities in Home Assistant.
2.  **File System Access:** Securely reading and writing files within the Home Assistant `/config` directory.
3.  **Real-time Communication:** Using Websockets to provide low-latency updates to the frontend.

### Key Components

*   **`__init__.py`:** Handles the integration setup and registration of services.
*   **`websockets.py`:** Defines the websocket API handlers for file listing, reading, saving, and entity state retrieval.
*   **`helpers/`:** Contains utility functions for conversation processing, tool management, and data handling.
*   **`const.py`:** Defines constants used across the component, including versioning and default values.

## 🔌 Websocket API

The frontend communicates with the backend primarily through Home Assistant's websocket protocol.

### Supported Commands

| Command | Description |
| :--- | :--- |
| `ai_code_task/get_config_files` | Lists files and directories in the `/config` folder (respecting exclusions). |
| `ai_code_task/read_file` | Returns the content of a specific file. |
| `ai_code_task/save_file` | Saves content to a specific file (includes automatic directory creation). |
| `ai_code_task/get_providers` | Returns a list of available AI agents. |
| `ai_code_task/get_entity_states` | Fetches the full state and attributes of a list of entities. |

## 🛡 Security & Permissions

### File Access
The integration is restricted to the Home Assistant configuration directory (`/config`). It cannot access files outside this path for security reasons.

### Authentication
All websocket commands require a valid Home Assistant user session. Users must have appropriate permissions to modify configuration files.

## 🛠 Services

The component registers several services that can be used in automations or called manually:
- `ai_code_task.process`: (If implemented) Processes a chat request programmatically.
- `ai_code_task.purge_history`: Clears the conversation history stored in the integration.

## 📦 Dependencies
- **Home Assistant Core:** Requires version 2024.x or higher for full compatibility with the conversation API.
- **Python Libraries:** Standard libraries included with Home Assistant (e.g., `voluptuous` for schema validation).
