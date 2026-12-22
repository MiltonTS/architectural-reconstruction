# Architectural Reconstruction

Turn reference photos of a real architectural space into a realistic, interactive 3D model that runs in a web browser — without Blender or other 3D modelling software.

This repository contains a reusable **ChatGPT skill**. Its job is to analyze your images and write a detailed prompt tailored to the space. You then give that prompt and the same images to **Claude Code** to generate the actual 3D model.

```text
Your photos → ChatGPT skill → customized prompt → Claude Code → interactive HTML model
```

## 1. Install the skill in ChatGPT (one time)

1. Open [the skill file](architectural-reconstruction/SKILL.md) and download the raw `SKILL.md` file.
2. Open ChatGPT. In the sidebar, go to **Plugins → Skills → Add → Upload from your computer** and select the file. Complete the installation if prompted.
3. Look for **Architectural Reconstruction** in your installed skills.

Alternatively, download this repository using **Code → Download ZIP**, extract it, and use the inner `architectural-reconstruction` folder if your importer requires a skill folder or archive. This includes the optional display metadata and icon.

If your ChatGPT account does not have the Skills feature, attach `SKILL.md` to a regular chat instead and ask ChatGPT to follow its instructions for that conversation. This does not permanently install the skill.

## 2. Generate your reconstruction prompt in ChatGPT

Take two or more photos from different angles and attach them to a new ChatGPT conversation. Include any floor plans or known dimensions if you have them.

Send this message:

> Use the Architectural Reconstruction skill to generate a detailed, code-only interactive 3D reconstruction prompt for Claude Code based on these reference photos. Keep it faithful to the existing space and prioritize realistic visuals.

ChatGPT will analyze the images and give you a complete, copy-ready prompt that describes the layout, geometry, materials, lighting, model controls and technical requirements. It should **generate the prompt, not build the model**.

You can also explicitly select the skill with `@architectural-reconstruction` where skill mentions are available.

## 3. Build the 3D model with Claude Code

You need [Claude Code](https://code.claude.com/docs/en/overview) installed and signed in.

1. Create a new project folder on your computer, for example `room-reconstruction`.
2. Put the same reference photos in that folder. Name them something recognizable, such as `reference-01.jpg` and `reference-02.jpg`.
3. Open Claude Code in the project folder. If using its command-line interface, open a terminal in the folder and run `claude`.
4. Paste the entire prompt that ChatGPT generated. Add the following at the beginning, adjusting filenames as needed:

   > Read reference-01.jpg and reference-02.jpg from this project folder first. Use both photos as visual references. Save the working reconstruction as index.html and verify that the viewer and navigation work.

   You can also provide the images directly through Claude Code's supported image input methods.
5. Let Claude Code write the model. When it finishes, open the generated `index.html` in a browser.

If the model's browser imports require a local web server and you already have Python installed, open a terminal in the output folder and run:

```sh
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser. Stop the server with Ctrl+C when finished. On Windows, use `py` instead of `python` if that is how Python is installed.

## What the model can include

- **Interactive walkthrough:** first-person movement, orbit, zoom, pan and touch controls.
- **Architectural inspection:** reference-camera presets, overhead views, ceiling and furniture toggles.
- **Realistic rendering:** custom procedural geometry, detailed materials, textures, shadows and daylight.
- **Editable measurements:** dimensions and object positions centralized in a configuration object.

The default target is a single runnable HTML file with JavaScript and Three.js. A CDN dependency may require internet access, but the geometry and textures are created in code; no downloaded models, exterior modelling programs or image generation are required.

## Getting better results

- Photograph overlapping features from different angles, including corners, doors, columns and windows.
- Supply actual measurements whenever possible. A single known wall width, door height or ceiling height can improve the scale considerably.
- Ask Claude Code to compare its camera presets against your photographs and correct visible discrepancies.
- For renovation options, first establish the existing conditions and then ask for an alternative model or material variations.

**Important:** This is visual reconstruction, not photogrammetry or a measured survey. Dimensions, unseen areas and geometry inferred from photographs are estimates unless verified against measurements. Do not use the resulting visualization as construction-ready documentation.

## Skill files

- [SKILL.md](architectural-reconstruction/SKILL.md) — the actual reconstruction prompt-generation instructions.
- `architectural-reconstruction/agents/openai.yaml` — optional skill display metadata.
- `architectural-reconstruction/assets/icon.svg` — optional skill icon.

No sample client photographs or private project data are included.

## Official guides

- [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- [Claude Code: working with images](https://code.claude.com/docs/en/common-workflows#work-with-images)

