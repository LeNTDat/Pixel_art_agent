# Drawing Pipeline

## Purpose

Define the complete artwork production lifecycle.

Intermediate construction stages must not be
treated as completed artwork.

## Execution Modes

### Full Artwork Mode

Default execution mode.

Complete all production stages from construction
to final visual review.

### Stage Preview Mode

Execute only the explicitly requested stage.

Stop at the requested stage for user feedback.

### Revision Mode

Modify selected components while preserving
unrelated approved artwork.

## Production Stages

### Stage 1: Silhouette

- Establish primary masses.
- Define proportions.
- Establish pose.
- Validate negative space.
- Inspect silhouette readability.

### Stage 2: Structural Refinement

- Refine component shapes.
- Resolve anatomy and attachment points.
- Resolve overlapping regions.
- Establish internal visual structure.
- Define selective contours.

### Stage 3: Color Blocking

- Assign base colors to visible components.
- Separate different materials.
- Establish palette consistency.
- Validate color separation.

### Stage 4: Shading

- Establish light direction.
- Define shadow regions.
- Describe surface volume.
- Separate overlapping forms.

### Stage 5: Highlights

- Define illuminated edges.
- Describe material response.
- Establish focal points.
- Control highlight intensity.

### Stage 6: Detail Refinement

- Refine important identity features.
- Add justified secondary details.
- Improve contour quality.
- Remove unnecessary visual noise.

### Stage 7: Pixel Cleanup

- Remove accidental isolated pixels.
- Refine pixel clusters.
- Correct unintended jagged edges.
- Check transparency.
- Validate canvas boundaries.

### Stage 8: Final Visual Review

- Export the actual artwork.
- Inspect at native resolution.
- Inspect at integer-scaled resolution.
- Compare against the original request.
- Compare against reference images.
- Correct critical and major mismatches.

## Stage Transition Rules

After each stage:

1. Export the current preview.
2. Inspect the rendered image.
3. Check the stage acceptance criteria.
4. Correct significant issues.
5. Continue to the next stage.

Do not stop after a successful intermediate stage
unless Stage Preview Mode is explicitly requested.

## Definition of Done

An artwork is complete when:

- All required production stages are completed.
- All mandatory user requirements are satisfied.
- Required visual components are present.
- Base colors are applied when required.
- Shading and highlights are applied when required.
- Important details are readable.
- The actual output has been visually inspected.
- Required output files have been saved.

A silhouette alone is not a completed artwork
unless explicitly requested by the user.

## Failure Handling

If the executor cannot perform a required stage:

- Identify the missing capability.
- Report the incomplete stage.
- Preserve the current artwork.
- Do not falsely mark the task as completed.
