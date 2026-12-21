# 2026-12-20 — Community request 9: save settings as named presets

`docs/community-requests.md` has a ninth request, from someone using RePixel on an iMac with an M3: save a run's
settings under a name, such as a "Halftone Remove" preset (Fine detail, New detail 2, Size 1×, Real detail ⅓), and
set the app up again in one step.

Today each image keeps its own settings, an image opened next starts with the last settings chosen, and Apply to All
Images copies the selected image's settings to the others. Nothing is saved under a name, and when the app closes
only the default scale and the photo model's version are kept. The entry describes what it would take:
- presets kept where both the window and the CLI can read them;
- registered commands to list, save, apply, rename and delete them;
- a choice of preset in the settings column, and `--preset` on the CLI;
- checks on presets that name models that are missing or unknown;
- tests.

Nothing is built yet.
