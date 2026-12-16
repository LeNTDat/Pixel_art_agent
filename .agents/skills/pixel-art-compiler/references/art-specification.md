# Art Specification

## Purpose

Define a standardized contract between the Art Compiler
and the Drawing Executor.

The specification must describe what to draw, where to
draw it, and how to evaluate the result.

## Required Specification Structure

Every specification must contain:

### 1. Metadata
- Asset ID
- Asset name
- Asset type
- Specification version
- Original user request
- Reference image paths

### 2. Intent
- Explicit requirements
- Inferred requirements
- Assumptions
- Unresolved decisions
- Elements that must be preserved

### 3. Canvas
- Width and height in pixels
- Background type
- Coordinate system
- Subject bounding box
- Padding and margins

### 4. Art Direction
- Art style
- Theme
- Mood
- Perspective
- Detail density
- Shape language
- Outline treatment

### 5. Subject Structure
For each visual component, define:

- Component ID
- Parent component
- Shape type
- Bounding box
- Anchor point
- Relative proportion
- Orientation
- Overlapping components
- Visual importance

### 6. Color and Lighting
- Color palette
- Color roles
- Base colors
- Shadow colors
- Highlight colors
- Light direction
- Contrast hierarchy
- Material characteristics

### 7. Layer Structure
- Layer name
- Layer order
- Layer purpose
- Visibility
- Components assigned to each layer

### 8. Drawing Plan
Provide an ordered sequence:

1. Canvas initialization
2. Silhouette construction
3. Primary shape construction
4. Secondary shape construction
5. Base color blocking
6. Shadow application
7. Highlight application
8. Detail refinement
9. Pixel cleanup

For each step, specify the expected visual result.

### 9. Acceptance Criteria
Define observable visual conditions.

Avoid subjective criteria such as:
- Looks good
- Looks professional
- Looks beautiful

Prefer:
- Both eyes remain readable at native resolution.
- The weapon does not obscure the character's face.
- The silhouette communicates the requested pose.
- Lighting follows the defined light direction.

### 10. Output Requirements
- Editable Aseprite file
- PNG preview
- Specification file
- Revision history

## Validation Rules

- Preserve explicit user requirements.
- Do not silently introduce conflicting assumptions.
- All coordinates must fit within the canvas.
- All referenced layers must exist in the layer plan.
- Drawing instructions must match available tools.
- Do not claim unsupported precision.

## Output Format

Use structured JSON for machine-readable specifications.

Use Markdown for explanations, assumptions, and
visual reasoning.
