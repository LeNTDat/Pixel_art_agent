# Visual Reference Analysis

## Purpose

Extract actionable visual information from reference
images and existing artwork.

## 1. Reference Verification

Before analysis:

- Verify that the image is accessible.
- Inspect the actual image.
- Identify image dimensions when available.
- Determine whether the reference is pixel art,
  concept art, photography, or another medium.
- Do not claim to inspect inaccessible images.

## 2. Reference Purpose

Determine what the user wants to preserve:

- Character identity
- Art style
- Pose
- Composition
- Color palette
- Proportions
- Clothing
- Materials
- Animation
- Lighting

A reference may represent only one of these aspects.

Do not assume that every reference characteristic
must be reproduced.

## 3. Analysis Passes

### Pass A: Global Composition

Analyze:
- Subject count
- Subject placement
- Perspective
- Facing direction
- Visual hierarchy
- Negative space

### Pass B: Silhouette

Analyze:
- Outer contour
- Primary masses
- Body proportions
- Distinctive shapes
- Visible appendages

### Pass C: Structural Analysis

Analyze:
- Component relationships
- Attachment points
- Pose
- Overlap
- Occlusion
- Material boundaries

### Pass D: Color Analysis

Analyze:
- Dominant colors
- Accent colors
- Shadow groups
- Highlight groups
- Saturation
- Contrast

When pixel sampling is available, extract actual
colors instead of estimating color values.

### Pass E: Lighting

Analyze:
- Main light direction
- Shadow placement
- Highlight placement
- Material response
- Contrast hierarchy

### Pass F: Pixel Technique

Analyze:
- Pixel cluster size
- Outline treatment
- Detail density
- Dithering
- Anti-aliasing
- Color transitions

## 4. Feature Classification

Classify reference characteristics as:

- Must preserve
- Should preserve
- May reinterpret
- Must change
- Unknown

Classification must follow user intent.

## 5. Multiple References

When multiple references exist:

- Assign a purpose to each reference.
- Identify conflicting characteristics.
- Resolve conflicts using user priorities.
- Do not combine all reference features blindly.

## 6. Resolution Adaptation

When translating high-resolution artwork
into low-resolution pixel art:

- Preserve recognizable primary forms.
- Preserve important identity features.
- Simplify insignificant details.
- Rebalance proportions when necessary.
- Avoid blindly reproducing every source detail.

## 7. Evidence and Confidence

Distinguish between:

- Directly observed characteristics
- Measured characteristics
- Inferred characteristics
- Uncertain characteristics

Never invent hidden or unobservable details.

## 8. Output

Produce:

- Reference summary
- Visual feature inventory
- Shape decomposition
- Proportion analysis
- Color analysis
- Spatial relationships
- Preservation requirements
- Transformation requirements
- Confidence and uncertainty
