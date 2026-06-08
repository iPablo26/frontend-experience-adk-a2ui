# Frontend Experiences with ADK and A2UI

An interactive walkthrough showcasing how to build responsive, rich frontends for AI agents using Google's **Agent Development Kit (ADK)** and the **Agent-to-User Interface (A2UI)** protocol. 

This repository demonstrates how to bridge the gap between autonomous agent reasoning and dynamic web-based user experiences, enabling AI agents to render structured UI components (such as resource cards, status bars, and tables) directly to the user in real-time.

---

## 🚀 Workflow & Architecture

The system implements a structured feedback loop between the user, the LLM agent, local tooling, and the A2UI renderer:

```mermaid
graph TD
    User([User Request]) --> Agent[ADK Root Agent]
    Agent -->|Execute Tool| Tool[get_resources Tool]
    Tool -->|Return Mock Cloud Data| Agent
    Agent -->|Generate A2UI JSON Response| Callback[A2UI Interceptor Callback]
    Callback -->|Parse & Wrap JSON| Output[Blob with a2a_datapart_json]
    Output -->|Render Components| UI[Responsive Frontend UI]
```

### 1. User Interaction
The user interacts with the assistant (e.g., asking *"What is the status of my cloud resources?"*).

### 2. Tool Execution
The agent invokes the `get_resources` tool, which simulates fetching real-time cloud resource data (e.g., health status, region, CPU/memory usage, and active issues).

### 3. Schema-Driven Generation
The agent uses `A2uiSchemaManager` to generate system prompts loaded with component schemas and formatting rules (Basic Catalog). The agent translates the raw tool output into structured UI instructions matching the A2UI specification, outputting raw JSON commands like `beginRendering`.

### 4. Response Interception & Wrapping
An after-model callback `a2ui_callback` interceptor parses the raw LLM output, extracts valid A2UI JSON instructions, wraps them in custom `<a2a_datapart_json>` binary delimiters, and forwards the response.

### 5. Frontend Rendering
The wrapped binary payload is received by the client UI, which dynamically renders interactive HTML cards, lists, status badges, and action buttons instead of plain text markdown.

---

## 🛠️ Technology Stack

*   **Core Agentic Framework:** [Google ADK (Agent Development Kit)](https://github.com/google/adk) for building structured agent orchestration, system instructions, and tool registries.
*   **Interface Protocol:** **A2UI (Agent-to-User Interface)** for declaring schema-validated frontend component definitions.
*   **LLM Provider:** **Google Gemini API** (utilizing `gemini-3-flash-preview` and `google-genai` SDKs).
*   **Programming Language:** Python 3.12+ for the agent runtime.

---

## 📂 Project Structure

*   [`a2ui_agent/agent.py`](file:///Users/peterokwukogu/Documents/agent_project/front_experience_adk/frontend-experience-adk-a2ui/a2ui_agent/agent.py): Initializes the ADK Agent, loads the A2UI schema prompts, and configures the LLM callback.
*   [`a2ui_agent/resources.py`](file:///Users/peterokwukogu/Documents/agent_project/front_experience_adk/frontend-experience-adk-a2ui/a2ui_agent/resources.py): Defines the tool (`get_resources`) and holds mock database records representing active cloud services.
*   [`a2ui_agent/a2ui_utils.py`](file:///Users/peterokwukogu/Documents/agent_project/front_experience_adk/frontend-experience-adk-a2ui/a2ui_agent/a2ui_utils.py): Performs post-generation extraction and wrapping of A2UI payloads into client-readable binary blocks.

