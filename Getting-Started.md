# Getting Started

## Requirements

- GIMP 3.0 or newer, with the supported release target currently GIMP 3.2.4.
- A reachable ComfyUI installation. The validated compatibility baseline is
  ComfyUI 0.34.0.
- A ComfyUI checkpoint and workflow whose nodes are installed on that server.

## Install from a release archive

1. Download the latest `gimp-comfyui-<version>.zip` from the repository's
   [Releases](https://github.com/gwpelletier/gimp-plugin-ComfyUI/releases).
2. Extract the archive so the `gimp-comfyui` directory remains intact.
3. Copy that directory to GIMP's per-user plug-in directory:

   - Linux: `~/.config/GIMP/<version>/plug-ins/`
   - macOS: `~/Library/Application Support/GIMP/<version>/plug-ins/`
   - Windows: `%APPDATA%/GIMP/<version>/plug-ins/`

4. Ensure `gimp-comfyui/gimp-comfyui.py` is executable on Linux and macOS.
5. Restart GIMP.

The repository also provides `python scripts/install.py` for installing a local
build. Set `GIMP_PLUGIN_DIR` for a custom destination, or set
`GIMP_CONFIG_DIR` and `GIMP_VERSION` when testing another GIMP 3 installation.

## Configure ComfyUI

Open the plug-in from GIMP's ComfyUI menu and enter the URL of the ComfyUI
instance you configured. Do not use an endpoint unless you intentionally
configured it; the plug-in does not send images or credentials to arbitrary
servers.

The selected workflow must be an API-format JSON node map. Custom-node
workflows work only when every referenced node and input is available on the
configured ComfyUI instance.

Once the plug-in is installed and configured, see [[Using]] for the standard
generation and AI Eraser workflows.

## First troubleshooting checks

- Confirm ComfyUI is reachable from the same machine running GIMP.
- Confirm the checkpoint name and workflow resource names match ComfyUI.
- Check that the workflow was exported in API format, not UI format.
- Use the development health flow or ComfyUI's own interface to verify the
  server before debugging image generation.