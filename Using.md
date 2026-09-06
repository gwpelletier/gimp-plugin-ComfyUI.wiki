# Using the Plug-in

The plug-in is registered under `Filters > ComfyUI` in GIMP. It keeps the
source image intact and inserts generated results as new layers by default.

## Generate an image

1. Open the source image in GIMP.
2. Choose **Filters > ComfyUI > Generate...**.
3. Select a compatible API-format workflow and checkpoint.
4. Enter the prompt and adjust the available workflow parameters.
5. Choose the output mode, then click **Generate**.
6. Review the generated result in GIMP or the selected export destination.

The plug-in uploads the source image to the configured ComfyUI server, queues
the workflow, reports progress when available, and downloads validated results.
The source image is not overwritten by the default result-layer behavior.

## Use the AI Eraser

The AI Eraser uses GIMP Quick Mask to identify the object to remove.

1. Open an image in GIMP.
2. Enable Quick Mask with `Shift+Q`.
3. Paint over the object to remove with the normal GIMP brush. Paint over the
   background that should remain untouched.
4. Disable Quick Mask with `Shift+Q` so the painted area becomes the active
   selection.
5. Choose **Filters > ComfyUI > AI Eraser...**.
6. Confirm the inpainting workflow, checkpoint, and output mode.
7. Click **Generate** and review the new result layer.

Brush strokes remain local. The image and selection are sent to ComfyUI only
when **Generate** is committed. The workflow must provide a compatible mask
input, such as `workflows/sdxl-inpainting-api.json`.

## Output modes

Use the output mode offered by the selected procedure to choose how results are
returned:

- **New layer** keeps the source image and places the result above it for easy
  comparison and further editing.
- **New image** opens the generated result separately from the source.
- **Export directory** writes the result to a selected directory using a safe,
  collision-resistant filename.

Generated layers include metadata when available. Older layers without the
`comfy-data-v1` metadata parasite remain readable.

## Workflow selection

Use API-format workflow files from the repository's `workflows/` directory or
workflow files registered in the plug-in. UI-format ComfyUI exports are not
accepted. A workflow that uses custom nodes will work only when those nodes and
their required inputs are installed on the configured ComfyUI server.

If generation fails, first confirm the ComfyUI URL, checkpoint, node names,
resource values, and workflow format. See [[ComfyUI Compatibility|ComfyUI-Compatibility]]
for endpoint behavior and known protocol cautions.