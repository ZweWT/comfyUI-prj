# Workflow Integration Strategy

This document outlines the strategy for integrating with the runcomfy API to manage and run ComfyUI workflows.

## Obtaining a Workflow ID

The core of creating a deployment is the `workflow_id`. There are two primary paths to obtain one:

### 1. Creating a New Custom Workflow

This path is for using your own, newly created workflows.

1.  **Design & Test:** Create and test a workflow in a standard ComfyUI environment.
2.  **Export:** Export the workflow definition as a JSON file.
3.  **Create Workflow via API:** Use the runcomfy API to upload the JSON file. The API will process it and return a **new `workflow_id`**.
4.  **Create Deployment:** Use this newly generated `workflow_id` to create a deployment.

*   **Challenge:** Validating that the user-provided JSON is a correct and functional workflow is a significant hurdle.

### 2. Using a Pre-existing Workflow

This path is for leveraging workflows that are already present in the runcomfy system (e.g., public, shared, or previously created custom workflows).

1.  **Discover:** Find the `workflow_id` of a pre-existing workflow. This might involve an admin searching a library or your system listing previously created workflows.
2.  **Create Deployment:** Use the existing `workflow_id` directly to create a new deployment.

---

## Deployment Management

Once a deployment is created, you can manage and synchronize it using the following API endpoints:

-   `GET /prod/v2/deployments`: List all deployments.
-   `GET /prod/v2/deployments/{deployment_id}`: Get details for a specific deployment.

---

# System Design & End-User Considerations

## Initial Scope (MVP)

To manage complexity, the initial version of the system will have the following constraints:

-   **Workflow Structure:** Only support workflows that accept **one input image** and produce **one output image**.

## Validation and Guardrails

-   **Workflow Validation:** A key area for research is how to validate a workflow before or during the creation process, especially for new custom workflows.
-   **User Configuration:** Investigate the "override" options in the runcomfy API. This could allow end-users to modify specific workflow parameters without needing to edit the entire workflow structure.