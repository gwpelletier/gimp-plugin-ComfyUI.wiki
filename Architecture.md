# Architecture

The plug-in keeps GIMP concerns at the application boundary so the ComfyUI
client and workflow code can be tested with a normal Python interpreter.

## Boundaries

| Area | Owner | Responsibility |
| --- | --- | --- |
| GIMP entry point | `src/gimp_comfyui.py` | Register procedures and connect GIMP to the plug-in. |
| GIMP UI and images | `src/comfyui_plugin/gimp_ui.py`, `gimp_image.py` | Dialogs, image/layer operations, progress, cancellation, and result insertion. |
| ComfyUI protocol | `src/comfyui_plugin/client.py`, `websocket.py` | HTTP and WebSocket requests, response parsing, and protocol errors. |
| Workflow transformation | `src/comfyui_plugin/workflow.py` | Load API-format workflows and prepare parameters without GIMP or network imports. |
| Generation coordination | `src/comfyui_plugin/generation.py`, `batch.py` | Run work away from the GIMP UI thread and coordinate results. |
| Persistence and export | `storage.py`, `export.py`, `resources.py` | User settings, workflow data, resources, and validated output files. |

## Runtime rules

- Keep `gi`, GIMP, and GTK imports at the GIMP-facing boundary.
- Keep network and long-running generation work out of the GIMP main thread.
- Keep workflow transformation independently testable.
- Treat configured endpoints as the only destinations for image data and
  credentials.
- Add local fake-server tests when changing the ComfyUI protocol.

## Generation path

1. GIMP invokes the registered procedure with the source image and user
   options.
2. The plug-in exports the input and applies the selected workflow parameters.
3. The client validates available nodes and resources, uploads the input, and
   queues the API-format workflow.
4. Progress arrives through WebSocket events when available, with REST polling
   as the completion fallback.
5. Generated images are downloaded, validated, and inserted into GIMP or
   exported according to the selected output mode.

Generated layers store JSON metadata in the versioned `comfy-data-v1` parasite.
Readers must tolerate older layers where that parasite is absent.