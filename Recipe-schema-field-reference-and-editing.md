This page documents the editable fields in the recipe JSON schema used in cellPACK Client.

## Top-Level Fields

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `name` | Name of the recipe | Yes | Text input | Required, must be unique. If missing, an automatic version number will be appended. |
| `version` | Recipe version string | No |  | Auto-generated |
| `format_version` | Schema format version | No |  |  |
| `bounding_box` | Bounding box of the packing result | No? | Array input / 3D | [minX, minY, minZ], [maxX, maxY, maxZ] |
| `grid_file_path` | Grid data file path | No |  | Managed by backend. Local file support may be added in the future. |


## Objects Section

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `color` | RGB color of object | Yes | Color picker | Values between 0–1 |
| `type` | Object type | No |  | Defined by the object |
| `radius` | Object radius | Yes | Slider / Numeric input |  |
| `jitter_attempts` | Max retries for packing | Yes? | Numeric input | |
| `packing_mode` |  | No? |  | Tied to the recipe  |
| `gradient` | Linked gradient name | Yes | Dropdown | Must exist in `gradients` |
| `mesh.path` | Mesh file path | No |  | Managed backend |
| `mesh.name` | Mesh filename | No |  | Managed backend |


## Gradients Section

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `description` | Description of gradient | No for now |  | For user clarity |
| `mode` | Gradient method | No? | - | Defined by gradient |
| `pick_mode` | Gradient direction? | Yes | Dropdown | e.g., `linear` |
| `weight_mode` | Gradient direction? | Yes | Dropdown | e.g., `linear` |
| `reversed` | Reverse gradient direction | Yes | Toggle | Boolean |
| `invert` | Invert gradient? | Yes? | Toggle |  |
| `weight_mode_settings.decay_length` | Decay sharpness? | Yes | Slider / Numeric input|
| `mode_settings.object` | Reference object | No | — | Links to a mesh object |
| `mode_settings.scale_to_next_surface` | Scaling toggle | Yes? | Toggle | |


## Composition

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `object` | Reference to mesh | No | — | Linked from `objects` |
| `count` | Number of objects | Yes | Numeric input | Integers >= 0. Range? Validation depending on the object type? e.g. `nucleus`|
| `regions.interior` | Interior contents of object | Yes? | List editor? | Validation? e.g. `peroxisome` can't be placed inside `nucleus` |



