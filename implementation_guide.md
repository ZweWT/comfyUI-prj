# Technical Implementation Guide: ComfyUI-as-a-Service

This document outlines the technical foundation and architecture for a service that allows administrators to create simplified "presets" from complex ComfyUI workflows, enabling end-users to generate images without any knowledge of the underlying system.

## 1. Project Objective

-   **Admin Role:** To create, manage, and deploy ComfyUI workflows as simple, configurable presets.
-   **End-User Role:** To select a preset, provide minimal inputs (e.g., upload an image, type text), and receive a generated image.

## 2. Core Architecture

The system consists of four main components:

1.  **Application Backend:** A server (e.g., Node.js, Python) that handles all business logic, user management, and communication with other services.
2.  **Runcomfy API:** The external service that manages and executes the ComfyUI workflows.
3.  **File Storage Service:** A public-by-default object storage service (e.g., AWS S3, Google Cloud Storage) to temporarily host user-uploaded images.
4.  **Application Database:** A database (e.g., MongoDB, PostgreSQL) to store preset configurations and mapping information.

## 3. Data Models & Schema

We need one primary data model to represent a `Preset`.

#### `Preset` Model

This model stores all information required to execute a workflow.

```json
{
  "_id": "preset-123",
  "name": "Anime Style Portrait",
  "description": "Turns a photo into a vibrant anime style.",
  "runcomfy_deployment_id": "depl-abc-456",
  "base_workflow_json": { ... }, // The original, unmodified workflow JSON
  "field_mappings": [
    {
      "ui_field_name": "Source Image",
      "ui_field_type": "image_upload",
      "runcomfy_node_id": "9",
      "runcomfy_node_field": "image"
    },
    {
      "ui_field_name": "Prompt",
      "ui_field_type": "text_input",
      "runcomfy_node_id": "6",
      "runcomfy_node_field": "text"
    },
    {
      "ui_field_name": "Denoise Strength",
      "ui_field_type": "slider",
      "runcomfy_node_id": "3",
      "runcomfy_node_field": "denoise",
      "validation_rules": { "min": 0.1, "max": 1.0, "default": 0.7 }
    }
  ]
}
```

**Schema Notes:**
*   This example uses a NoSQL/document structure. If using a relational database (like PostgreSQL), `field_mappings` would likely be a separate table with a foreign key linking to the `Presets` table.
*   `base_workflow_json` is stored to avoid fetching it from runcomfy every time. It's the template upon which overrides are applied.

---

## 4. Key Workflow 1: Admin Creates a Preset via the Mapping UI

To ensure a user-friendly experience for non-technical admins, the preset creation process is handled through a guided user interface. This replaces the need for manual JSON editing or command-line tools.

**Step A: Fetching the Workflow**

1.  The admin navigates to the "Create New Preset" page.
2.  They enter a **Preset Name** and the **RunComfy Deployment ID**.
3.  Upon clicking "Fetch Workflow", the backend calls the runcomfy API (`GET /deployments/{id}`) to retrieve the complete deployment configuration, which includes the `workflow.json`.

**Step B: The Mapping Interface**

The UI is a two-column layout designed for intuitive mapping via drag-and-drop.

*   **Left Column: "Available Workflow Inputs"**
    *   This panel displays a list of all potential inputs discovered by the backend parser.
    *   **Key Feature - Smart Input Tracing:** The parser is intelligent. It traces connections through organizational nodes (like `Reroute`) to identify the true source input, presenting a clean and logical list to the admin.
    *   **Key Feature - Contextual Display:** Each input "card" in the list clearly displays the node's user-given **Title** (e.g., "Positive Prompt") and its type (e.g., `CLIPTextEncode`), not just a generic name. This helps admins differentiate between similar nodes.
    *   **Key Feature - Search and Filtering:** To manage long lists, the UI includes a search bar and filter toggles (e.g., "Show Loaders", "Show Samplers") to help the admin quickly find the desired input.

*   **Right Column: "User-Facing Fields"**
    *   The admin defines the controls the end-user will see by clicking `[+ Add Field for User]`.
    *   For each user field, the admin specifies a **Label** (e.g., "Upload Your Photo") and a **Control Type** (`Image Upload`, `Text Box`, `Slider`).

*   **The Mapping Action**
    1.  The admin drags an input card from the left column.
    2.  **Key Feature - Type Safety:** The UI only allows the card to be dropped on a user field with a compatible type. For example, an `IMAGE` input can only be linked to an `Image Upload` field. This prevents runtime errors.
    3.  Once linked, the UI shows a clear confirmation.

**Step C: Saving the Preset**

1.  After all desired fields are mapped, the admin proceeds to a review screen.
2.  The system displays a summary of the mappings.
3.  Upon confirmation, the backend saves the new `Preset` to the database, including the `base_workflow_json` and the array of `field_mappings` generated by the UI.

---

## 5. Key Workflow 2: User Runs a Generation

This is the end-to-end flow for an end-user request.

1.  **Request:** The user selects a preset and provides inputs (e.g., uploads an image) via the frontend. The frontend sends this data to the backend (e.g., `POST /api/presets/{id}/run`).
2.  **Image Handling:** If an image is provided, the backend uploads it to the public **File Storage Service** and receives a public URL in return.
3.  **Fetch Data:** The backend retrieves the `Preset` document from the database using the provided ID.
4.  **Construct Prompt:**
    a. The backend creates a deep copy of the `base_workflow_json` from the preset.
    b. It iterates through the `field_mappings`.
    c. For each mapping, it finds the corresponding node in the copied JSON (`runcomfy_node_id`) and updates the input field (`runcomfy_node_field`) with the user's provided value (or the public image URL).
5.  **API Call:** The backend makes a `POST` request to the runcomfy `/run` endpoint, including the `Authorization` header and the newly constructed, modified workflow JSON as the `prompt`.
6.  **Handle Response:**
    a. Runcomfy will immediately return a `run_id`.
    b. The backend must then poll a status endpoint (e.g., `/runs/{run_id}`) until the `status` is `completed` or `failed`.
    c. Once complete, the response from the status endpoint will contain the output, including the URL of the final generated image.
7.  **Return Result:** The backend sends the output image URL back to the frontend to be displayed to the user.

## 6. Runcomfy API Interaction Summary

-   **Endpoint:** `POST {deployment_url}/run`
-   **Authentication:** `Authorization: Bearer {your_api_key}`
-   **Request Body:**
    ```json
    {
      "prompt": {
        // The full, modified workflow JSON graph
      }
    }
    ```
-   **Response Handling:** The API is asynchronous. A successful call initiates a run. You must poll for the result separately.
