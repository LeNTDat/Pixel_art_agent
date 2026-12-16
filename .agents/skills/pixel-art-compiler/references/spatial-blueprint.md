# Spatial Blueprint

## Purpose

Convert visual concepts into spatial instructions
that can be implemented by a Drawing Executor.

## 1. Coordinate System

- Origin: top-left corner.
- Positive X: right.
- Positive Y: down.
- Coordinates use integer pixels.
- Canvas bounds are defined by width and height.
- Bounding boxes use x, y, width, and height.

For a 32x32 canvas, valid pixel coordinates range
from 0 to 31 on both axes.

## 2. Canvas Planning

Define:

- Canvas width
- Canvas height
- Subject bounding box
- Visual center
- Ground baseline
- Safe margins
- Perspective
- Facing direction

Do not center the subject automatically when the
requested composition requires another placement.

## 3. Component Planning

Every visual component must contain:

- Unique component ID
- Parent component ID
- Bounding box
- Shape primitive
- Anchor point
- Orientation
- Layer assignment
- Z-order
- Color role
- Visibility relationship

## 4. Supported Shape Representations

Use suitable representations such as:

- Rectangle
- Ellipse
- Polygon
- Polyline
- Pixel mask
- Raster reference

These are abstract shape representations.

The executor must map them to actual supported
Aseprite tools or implement them through scripts.

Do not invent unsupported MCP commands.

## 5. Anchor Points

Anchor points define meaningful connections.

Character examples:
- Neck
- Shoulder joints
- Elbows
- Wrists
- Hip joints
- Knees
- Feet
- Weapon grip

Object examples:
- Ground contact
- Rotation pivot
- Attachment point

## 6. Spatial Relationships

Describe:

- Left of
- Right of
- Above
- Below
- Attached to
- Overlapping
- Behind
- In front of
- Contained within

Relationships must agree with component coordinates.

## 7. Occlusion and Layer Order

Define which component hides another component.

Do not draw hidden details into visible areas.

Example back-to-front order:

1. Rear accessories
2. Rear limbs
3. Main body
4. Front limbs
5. Held objects
6. Foreground details

Adjust the order for the selected perspective.

## 8. Construction Workflow

1. Establish canvas boundaries.
2. Position the primary subject.
3. Define primary component bounds.
4. Establish anchor points.
5. Construct primary shapes.
6. Construct secondary shapes.
7. Resolve overlapping regions.
8. Validate silhouette.
9. Apply color blocking.
10. Refine details.

## 9. Blueprint Validation

- No unintended out-of-bounds coordinates.
- Component bounds match their intended dimensions.
- Connected components share meaningful anchors.
- Layer order matches visible overlap.
- Grounded objects align with their support surface.
- Proportions remain consistent.
- The silhouette communicates the intended subject.

## 10. Precision Rules

Bounding boxes alone are not sufficient to define
complex visual shapes.

For important components, include polygon vertices,
contour descriptions, masks, or raster references.

Do not claim pixel-perfect reproduction from an
approximate blueprint.
