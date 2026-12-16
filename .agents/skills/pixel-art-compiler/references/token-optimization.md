# Token and Execution Optimization

## Purpose

Minimize total token consumption while preserving
artistic intent, visual quality, and execution accuracy.

Optimization must apply to the entire workflow,
including compiler agents, execution agents,
tool calls, and visual reviews.

## 1. Selective Knowledge Loading

- Read only references relevant to the current task.
- Do not load the entire knowledge base by default.
- Reuse previously extracted knowledge when available.
- Avoid repeatedly reading unchanged files.
- Load specialized knowledge only when necessary.

## 2. Compact Context

- Preserve essential user requirements.
- Remove redundant descriptions.
- Avoid repeating the original request in every response.
- Use structured data instead of verbose explanations.
- Pass artifact paths instead of duplicating large content.
- Retrieve artifact contents only when required.

## 3. Compile Once, Execute Many

- Compile user intent into a reusable specification.
- Persist the approved specification to disk.
- Reuse the specification during execution.
- Do not reinterpret unchanged requirements.
- Update only affected fields during revisions.

## 4. Deterministic Execution

Prefer reusable scripts and deterministic operations
over repeated model reasoning.

Delegate the following to scripts when possible:

- Canvas initialization
- Polygon rasterization
- Pixel mask processing
- Region filling
- Palette mapping
- Layer creation
- Image compositing
- Coordinate transformations
- Pixel cleanup
- Asset exporting

Do not generate thousands of individual pixel
instructions when equivalent batch operations exist.

## 5. Batch Tool Execution

- Group compatible drawing operations.
- Minimize unnecessary tool calls.
- Prefer bulk drawing operations over pixel-by-pixel calls.
- Return concise execution summaries.
- Avoid returning large pixel arrays to the model.

## 6. Reusable Components

Reuse existing:

- Drawing scripts
- Shape primitives
- Pixel masks
- Color palettes
- Approved asset components
- Style profiles
- Animation templates

Do not regenerate unchanged components.

## 7. Incremental Revisions

When modifying existing artwork:

- Identify the affected components.
- Preserve unaffected components.
- Generate only the required changes.
- Avoid reconstructing the complete specification.
- Avoid redrawing the entire canvas.

Use component-level or region-level patches.

## 8. Visual Review Optimization

Review at meaningful checkpoints:

- Primary structure
- Color and lighting
- Final artwork

Additional reviews are required only when
significant visual problems are detected.

- Do not inspect after every pixel operation.
- Use native-resolution or appropriately scaled previews.
- Inspect the affected region for localized revisions.
- Limit automatic revision loops.

Default automatic revision limit: 2.

## 9. Agent Delegation

- Delegate only when specialization provides value.
- Avoid spawning unnecessary subagents.
- Combine closely related tasks.
- Return compact structured results.
- Avoid duplicating reasoning between agents.

## 10. Execution State

Persist:

- Current specification
- Completed drawing stages
- Current asset paths
- Outstanding visual issues
- Revision history

Resume from the latest valid state.

Do not restart completed stages unnecessarily.

## 11. Output Policy

Return concise summaries containing:

- Completed actions
- Generated artifact paths
- Remaining issues
- Required next actions

Do not output full specifications or scripts
unless requested by the user.

## 12. Optimization Constraints

Never reduce token consumption by:

- Ignoring explicit user requirements.
- Skipping necessary visual verification.
- Fabricating execution results.
- Removing essential visual details.
- Marking incomplete artwork as completed.
