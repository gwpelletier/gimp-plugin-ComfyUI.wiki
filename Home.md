# GIMP ComfyUI Plug-in

The GIMP ComfyUI plug-in submits images and workflows to a configured ComfyUI
server, then returns generated results to GIMP or an export directory.

## Start here

- [[Getting Started|Getting-Started]]: install the plug-in and configure ComfyUI.
- [[Using]]: generate images, use the AI Eraser, and choose output modes.
- [[Architecture]]: understand the GIMP, workflow, and client boundaries.
- [[Development]]: run unit, integration, and packaging checks.
- [[Release and Branching|Release-and-Branching]]: follow the contribution and release workflow.
- [[ComfyUI Compatibility|ComfyUI-Compatibility]]: check supported endpoints and known cautions.

## Current baseline

| Component | Validated baseline |
| --- | --- |
| GIMP | 3.2.4 release validation target |
| ComfyUI | 0.34.0 |
| Python | 3.10 minimum; 3.12 development target |
| Runtime dependencies | Standard library plus GIMP-provided `gi` bindings |

The plug-in uses ComfyUI API-format workflow node maps. UI-format workflow
exports are rejected locally. Live generation and GIMP flows are opt-in during
development because they require configured external services and, for some
flows, GPU resources.

## Project links

- [Source repository](https://github.com/gwpelletier/gimp-plugin-ComfyUI)
- [Issue tracker](https://github.com/gwpelletier/gimp-plugin-ComfyUI/issues)
- [Pull requests](https://github.com/gwpelletier/gimp-plugin-ComfyUI/pulls)