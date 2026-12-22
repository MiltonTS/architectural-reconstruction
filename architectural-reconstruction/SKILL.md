---
name: architectural-reconstruction
description: Generate tailored, copy-ready prompts for an AI model to reconstruct real architectural spaces from photographs, sketches, and optional measurements as realistic interactive 3D scenes entirely in code. Use when the user attaches architectural reference images and asks for a reconstruction prompt, a code-only 3D model prompt, a virtual walkthrough, or a realistic browser-based architectural visualization prompt (including prompts for Claude or other coding models).
---

# Architectural Reconstruction

Produce a prompt for an AI coding model to deliver an accurate, attractive, navigable 3D reconstruction of the actual photographed space. Do not build the model yourself unless the user requests that separately. Default to existing conditions rather than a redesign, and prioritize fidelity over decorative improvements.

## Analyze the references

- Inspect the supplied images directly. Identify whether they show the same space, different rooms, exterior views, or connected areas. Reconcile corresponding architectural features across views into one coherent layout; avoid treating each photo as a separate scene.
- Inventory photo-specific geometry (floor, enclosing walls, ceiling, columns, beams, openings, levels, stairs, railings), finishes, furniture, fixtures, visible services, landmarks, and lighting. Identify likely material types, repeated patterns, relative positions and scale anchors. Distinguish directly observed details from plausible inferences.
- Use supplied dimensions/drawings first. Otherwise use recognizable doors, furniture, or other scale references; require estimates to be marked in code comments and kept editable. Do not claim surveying accuracy, invent hidden rooms, or make structural assumptions about load-bearing elements. For an obscured area, use minimal plausible geometry only where needed for a coherent model.
- Adapt the feature inventory and navigation to the actual subject (room, building, facade, courtyard, site, etc.). Do not repeat irrelevant requirements from previous projects. If a photograph is missing and the task cannot proceed meaningfully, ask only for that image; otherwise make the best grounded prompt without unnecessary interrogation.

## Compose a single copy-ready prompt

Use the user's preferred language (English by default if unspecified). Address the target coding model as a senior architectural visualization engineer and 3D web developer. Include these sections, adapting detail to the reference:

1. **Objective and technical constraints:** Deliver a complete runnable single HTML file using HTML, CSS, JavaScript, and Three.js (CDN imports permitted unless offline or dependency-free operation is required). Generate geometry, textures and materials procedurally in code. No Blender, external modeling or image-generation tools, downloaded meshes, external textures, or flat photographs masquerading as 3D. Do not substitute screenshots, pseudocode, tutorials, or incomplete code for a working model. Explain any minimal local-server requirement briefly if browser module imports require it.
2. **Architecture and layout:** List the actual visible features and their spatial relationships from each image. Instruct the model to reconcile shared landmarks, establish a single coordinate system, infer realistic proportions from references, model openings with genuine geometry, and keep all important dimensions and placements in one editable configuration. Match each camera perspective to the corresponding image.
3. **Realistic visual quality:** Specify reference-matched colors, surfaces, texture scale, roughness and reflectivity. Require physically based materials, procedural canvas/shader textures where helpful, realistic object silhouettes (not crude boxes for recognizable details), appropriate edges, mullions, joinery and fixtures, natural ambient and directional illumination, contact shadows, daylight patches where observed, subtle wear only where present, and balanced exposure/tone mapping. Match the existing condition rather than making the building look generically new. Use efficient detail and instancing for repeated objects.
4. **Interactive viewer:** Provide orbit/pan/zoom, first-person WASD and mouse walkthrough with collision against architectural obstacles when appropriate, touch controls, fullscreen, reset, photo-matching camera presets, and overhead/cutaway inspection. Include useful visibility toggles for ceiling/roof or furniture when these obscure inspection. Start at the primary reference viewpoint. For exterior-only or site scenes adapt the controls to orbit and exploration, without demanding unsupported interior geometry.
5. **Code and verification:** Request modular functions for structure, materials, furniture, lighting and navigation, editable dimensions, clean controls, responsive layout and good performance. Require runnable code with proper dependencies, resizing and functional controls. Before delivery, tell the coding model to compare the rendered views against each reference for layout, perspective, geometry, relative dimensions, colors, materials, furniture and lighting; resolve discrepancies where evidence supports it and flag what remains uncertain. Do not claim rendering or testing happened if it could not be performed.

Use concrete photo-specific detail for sections 2 and 3 rather than vague instructions. Preserve applicable user constraints, such as offline-only rendering, no external libraries, exact supplied dimensions, a specific viewpoint, or a chosen output stack, over these defaults. Make the prompt complete enough to paste once with the original reference pictures.

## Deliver

Return the complete prompt as one easy-to-copy block. Briefly note that unmeasured dimensions and hidden features are approximate when relevant. Do not reproduce, archive, upload, or store the user's photographs as part of this workflow. Do not browse, retrieve unrelated project context, or build an example model merely to generate the prompt.
