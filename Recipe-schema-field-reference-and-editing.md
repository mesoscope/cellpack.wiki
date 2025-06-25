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
| `inherit` | Linked name of the inherited object | No |  | Defined by the object. Must exist in `objects` |
| `radius` | Object radius | Yes | Slider / Numeric input |  |
| `jitter_attempts` | Max retries for packing | Yes? | Numeric input | |
| `max_jitter` | Maximum jitter offset in X, Y, Z | Yes? | Array input | Values between 0–1 per axis 
| `place_method` | Method used for packing the object | Yes | Dropdown | e.g. `jitter` |
| `available_regions` | Regions where the object can be placed | No for now? | Multi-select or checklist | e.g. `interior`, `surface`, `outer_leaflet`, `inner_leaflet` |
| `packing_mode` |  | No? |  | Tied to the recipe  |
| `gradient` | Linked gradient name | Yes | Dropdown | Must exist in `gradients` |
| `representations.mesh.path` | Mesh file path | No |  | Managed backend |
| `representations.mesh.name` | Mesh filename | No |  | Tied to the object |
| `representations.mesh.format` | Mesh file format | No |  | Tied to the object |


## Gradients Section

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `description` | Description of gradient | No for now |  | For user clarity |
| `mode` | Gradient method | No? |  | Defined by gradient |
| `pick_mode` | Gradient direction? | Yes | Dropdown | e.g., `rnd` |
| `weight_mode` | Gradient direction? | Yes | Dropdown | e.g., `linear`, `cube` |
| `reversed` | Reverse gradient direction | Yes | Toggle | Boolean |
| `invert` | Invert gradient? | Yes? | Toggle |  |
| `weight_mode_settings.decay_length` | Decay sharpness? | Yes | Slider / Numeric input|
| `mode_settings.object` | Reference object | No |  | Links to a mesh object |
| `mode_settings.scale_to_next_surface` | Scaling toggle | Yes? | Toggle | |
| `mode_settings.direction` | Direction vector for mode | No |  | Format: `[x, y, z]`. Defined by the mode |
| `mode_settings.center` | Center point for the gradient | No | | Format: `[x, y, z]`. Used as the origin for radial or directional gradients, defined by the mode |


## Composition

| Field Path | Description | Editable | Editing Method | Notes |
|------------|-------------|----------|----------------|-------|
| `object` | Linked object name | No |  | Must exist in `objects` |
| `count` | Number of objects | Yes | Numeric input | Integers >= 0. Range? Validation depending on the object type? e.g. `nucleus`|
| `regions.interior` | Interior contents of object | Yes? | List editor? | Validation? e.g. `peroxisome` can't be placed inside `nucleus` |



