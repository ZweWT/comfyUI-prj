# Guide: The Admin-Assisted Input Mapping Process

## 1. Introduction

This document provides a comprehensive reference for the process of mapping user-friendly UI controls to the technical inputs required by ComfyUI nodes. This process is a collaboration between our system and a human administrator.

The mapping is achieved in a two-step flow:

1.  **System Detection:** The application automatically inspects a ComfyUI workflow and identifies the fundamental data type of each potential input (e.g., `Number`, `Text`, `Boolean`).
2.  **Admin Selection:** Based on the detected type, the Admin Mapping UI presents the administrator with a filtered list of compatible UI controls. The admin then selects the most appropriate control for the end-user experience.

This guide breaks down the process by the fundamental data type detected by the system.

---

## 2. The Mapping Process by Detected Type

### 2.1 Detected Type: `NUMBER`

- **Detection Logic:** The system identifies an input as a `NUMBER` if its type in the ComfyUI definition is `INT` or `FLOAT`.

- **Admin's Choice:** For any input detected as a `NUMBER`, the admin will be presented with the following compatible `ui_field_type` options to choose from:

| Admin's Choice | End-User UI Component | Best For... | ComfyUI Source Definition (Example) |
| :--- | :--- | :--- | :--- |
| **`slider`** | Slider with number display | `INT` or `FLOAT` values with a practical, bounded range. | ```python
"steps": ("INT", {"min": 1, "max": 10000})

"cfg": ("FLOAT", {"min": 0.0, "max": 100.0, "step": 0.1})
``` |
| **`number_input`** | Simple number field | `INT` or `FLOAT` values with no defined range, or an extremely large range. | ```python
"seed": ("INT", {"min": 0, "max": 0xffffffffffffffff})
``` |

### 2.2 Detected Type: `STRING`

- **Detection Logic:** The system identifies an input as a `STRING` if its type in the ComfyUI definition is `STRING`.

- **Admin's Choice:** The system will automatically suggest the best control based on the `multiline` flag, but the admin can often choose between them.

| Admin's Choice | End-User UI Component | Best For... | ComfyUI Source Definition (Example) |
| :--- | :--- | :--- | :--- |
| **`textarea`** | Multi-line text box | Long-form text like prompts. Automatically suggested if `"multiline": true` is present. | ```python
"text": ("STRING", {"multiline": true})
``` |
| **`text_input`** | Single-line text box | Short text, like filenames or custom titles. The default for any `STRING` without the multiline flag. | ```python
"file_name": ("STRING", {"default": "output"})
``` |

### 2.3 Detected Type: `COMBO`

- **Detection Logic:** The system identifies an input as a `COMBO` if its type in the ComfyUI definition is a Python `list` of strings.

- **Admin's Choice:** For this detected type, there is only one logical mapping.

| Admin's Choice | End-User UI Component | Best For... | ComfyUI Source Definition (Example) |
| :--- | :--- | :--- | :--- |
| **`dropdown`** | Dropdown select menu | Any field where the user must select one option from a predefined list. | ```python
# A literal list of strings
"sampler_name": (["euler", "dpm"], )

# A variable that contains a list
"scheduler": (comfy.samplers.SCHEDULERS, )
``` |

### 2.4 Detected Type: `BOOLEAN`

- **Detection Logic:** The system identifies an input as a `BOOLEAN` if its type in the ComfyUI definition is `BOOLEAN`.

- **Admin's Choice:** For this detected type, there is only one logical mapping.

| Admin's Choice | End-User UI Component | Best For... | ComfyUI Source Definition (Example) |
| :--- | :--- | :--- | :--- |
| **`toggle`** | On/Off switch or checkbox | Any feature that is either enabled or disabled. | ```python
"save_image": ("BOOLEAN", {"default": true})
``` |

---

### 3. Special Case: `image_upload`

The `image_upload` type is unique as it does not map to a primitive input type. Instead, it corresponds to a specific node whose purpose is to load an image.

- **`ui_field_type`**: `image_upload`
- **End-User UI Component**: A file upload control that accepts image files (e.g., PNG, JPG).
- **ComfyUI Target Node**: `LoadImage`
- **Detection Logic**: This mapping cannot be fully automated. The Admin Mapping UI should detect any `LoadImage` nodes in the workflow and suggest them as primary candidates for an `image_upload` field. The administrator must then confirm this link.