# Visual Quality Review

## Purpose

Evaluate rendered artwork against user intent,
reference images, and the approved art specification.

Successful tool execution does not imply visual success.

## 1. Required Review Inputs

- Original user request
- Art specification
- Spatial blueprint
- Reference images when available
- Actual rendered artwork
- Previously approved artwork when editing

Do not perform visual review using only source code
or command execution results.

## 2. Review Stages

### Stage A: Intent Alignment

Check:
- Correct subject
- Correct theme
- Requested visual identity
- Requested pose
- Required features
- Prohibited features

### Stage B: Structural Quality

Check:
- Silhouette
- Proportions
- Shape relationships
- Spatial alignment
- Anatomy when applicable
- Perspective
- Occlusion

### Stage C: Style Consistency

Check:
- Outline treatment
- Shape language
- Detail density
- Color usage
- Shading technique

### Stage D: Color and Lighting

Check:
- Palette consistency
- Contrast
- Material separation
- Light direction
- Shadow and highlight placement

### Stage E: Pixel Quality

Check:
- Unwanted isolated pixels
- Accidental jagged edges
- Unintended blur
- Unnecessary visual noise
- Transparency issues
- Canvas clipping
- Native-resolution readability

## 3. Issue Severity

### Critical
- Wrong subject
- Missing essential user requirement
- Unusable or corrupted output

### Major
- Incorrect silhouette
- Incorrect proportions
- Incorrect pose
- Major style mismatch
- Significant composition problem

### Minor
- Localized shading inconsistency
- Unnecessary pixels
- Small outline defects
- Minor decorative issues

## 4. Scoring

Use a 0-5 rating for each category:

0 - Unacceptable
1 - Major mismatch
2 - Needs substantial improvement
3 - Acceptable with limitations
4 - Good alignment
5 - Strong alignment

Suggested category weights:

- Intent alignment: 30%
- Structural quality: 25%
- Style consistency: 20%
- Color and lighting: 15%
- Pixel quality: 10%

Calculate the weighted score as:

sum(category_score / 5 * category_weight)

The result is a heuristic review score,
not an objective measurement of artistic quality.

## 5. Issue Report

Every issue must include:

- Issue ID
- Review category
- Severity
- Affected component
- Affected region
- Expected result
- Actual result
- Visual evidence
- Suggested correction
- Elements to preserve

## 6. Revision Strategy

Fix issues in this order:

1. Intent mismatches
2. Composition
3. Silhouette
4. Proportions
5. Component structure
6. Color blocking
7. Lighting
8. Details
9. Pixel cleanup

Do not polish incorrect primary structures.

Prefer localized revisions over full redraws when
the existing structure is correct.

## 7. Revision Loop

1. Inspect current artwork.
2. Identify the highest-priority mismatch.
3. Generate targeted correction instructions.
4. Apply the correction.
5. Export a new preview.
6. Compare before and after.
7. Check for visual regressions.

Repeat within a configured iteration limit.

Stop when:
- All mandatory acceptance criteria pass.
- The revision limit is reached.
- Further changes require user feedback.
- The required tool capability is unavailable.

## 8. Final Approval

Default internal review conditions:

- No unresolved critical issues.
- No unresolved major issues.
- Mandatory acceptance criteria pass.
- Weighted score is at least 80%.

These thresholds are configurable.

Internal review does not replace user approval.

## 9. Failure Handling

If the artwork cannot be inspected:

- Report visual verification as incomplete.
- Do not fabricate a review score.
- Do not claim that the artwork matches the intent.
- Report the missing capability or evidence.
