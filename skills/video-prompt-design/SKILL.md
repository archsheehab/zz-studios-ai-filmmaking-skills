---
name: video-prompt-design
description: Writes and refines structured prompts for AI video generation, including subject identity, action, camera, environment, lighting, motion, timing, and continuity constraints. Use when a user asks for a video-generation prompt or a controlled video edit.
---

# Video Prompt Design

## Purpose

Turn a creative direction into a concise, unambiguous video prompt. Prioritize observable actions, temporal order, and continuity over adjective-heavy descriptions.

## Workflow

1. **Determine the task.** Is this text-to-video, image-to-video, video editing, character replacement, object replacement, or shot extension?
2. **Identify references.** Record which reference controls identity, wardrobe, environment, pose, camera, or style. Never assume one reference controls everything.
3. **Lock invariants.** List what must remain unchanged: action, timing, framing, camera movement, background, other performers, props, lighting, or edit rhythm.
4. **Describe the timeline.** State what happens first, next, and last. Use concrete verbs and visible physical actions.
5. **Specify camera behavior.** Include shot size, angle, movement, lens impression, and focus only where relevant.
6. **Specify visual treatment.** Describe lighting, color, atmosphere, and texture without contradictory style labels.
7. **Add constraints.** State what must not change, what must not appear, and which reference has authority for each element.
8. **Compress.** Remove repeated adjectives and vague instructions. Keep the final prompt direct and executable.

## Prompt structure

Use only the sections needed:
- Task and reference mapping
- Subject and identity
- Action and timing
- Camera and composition
- Environment and lighting
- Motion and performance
- Continuity locks
- Exclusions

## Replacement and editing rules

- Clearly identify the one element being replaced.
- Explicitly preserve all non-target elements.
- Do not ask the model to recreate a reference image if the task is to edit an existing video.
- Preserve original timing, choreography, expressions, and camera movement unless the user requests changes.
- Avoid identity claims beyond what the user has supplied as reference instructions.
- If references conflict, ask which reference takes priority.

## Quality check

The final prompt should answer:
- What changes?
- What stays exactly the same?
- Which reference controls the changed element?
- What happens over time?
- How does the camera behave?
- What visual defects should be avoided?

## Example request

"Replace only the central performer using the supplied character reference. Preserve every other person, the original dance, timing, expressions, camera movement, lighting, and background. Write one concise video-edit prompt."
