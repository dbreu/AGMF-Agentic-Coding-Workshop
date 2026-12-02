# AGMF Agentic Coding Workshop

This repository contains the OpenCode configuration and the essential shell commands for the AGMF Agentic Coding Workshop, so you can set everything up without having to adjust the configuration by hand.

## Prerequisites

- Linux or MacOS with a terminal
- 💩 Windows: use WSL (Windows Subsystem for Linux)
- Git (to clone this repository)
- An API key for the Sauron/LiteLLM service (the service is accessible from anywhere, so this is all you need)

## Setup

1. First, persist your personal API key in your shell configuration:

   **Linux (bash):**

   ```bash
   echo 'export SAURON_LITELLM_KEY="YOUR_API_KEY"' >> ~/.bashrc
   source ~/.bashrc
   ```

   **MacOS (zsh):**

   ```bash
   echo 'export SAURON_LITELLM_KEY="YOUR_API_KEY"' >> ~/.zshrc
   source ~/.zshrc
   ```

   Replace `YOUR_API_KEY` with your key. MacOS uses `zsh` by default, so the key goes into `~/.zshrc` there. The OpenCode configuration reads the key from the environment variable `SAURON_LITELLM_KEY`. Make sure to set the variable before installing and starting OpenCode.

2. Clone this repository and change into the directory:

   ```bash
   git clone https://github.com/dbreu/AGMF-Agentic-Coding-Workshop.git
   cd AGMF-Agentic-Coding-Workshop
   ```

3. Create the OpenCode configuration directory and copy the provided configuration into it:

   ```bash
   mkdir -p ~/.config/opencode
   cp opencode.json ~/.config/opencode/opencode.json
   ```

   We save the configuration before installing OpenCode in the next step, because the Sauron provider (and the workshop model) only shows up once this configuration is in place.

   **Windows (native):** without WSL the folder is located at `%USERPROFILE%\.config\opencode` (e.g. `C:\Users\<name>\.config\opencode`) — OpenCode does not use `%APPDATA%` there. Inside WSL the Linux path from above applies unchanged.

4. Install OpenCode:

   ```bash
   curl -fsSL https://opencode.ai/v2/install | bash
   ```

   **Alternative:** instead of the curl one-liner, you can also download OpenCode directly from the [official website](https://opencode.ai/docs) — the *CLI* section lists a standalone binary for every platform.

   Once OpenCode is running, you can also configure it from within the terminal interface — the official [TUI guide](https://opencode.ai/docs/cli/tui) explains the interface and its commands.

5. Start OpenCode **from inside the project folder** (i.e. make sure `pwd` shows the `AGMF-Agentic-Coding-Workshop` directory first):

   ```bash
   opencode
   ```

   Starting it there means OpenCode works directly on the files of this project.

   The home screen should now look like this:

   ![The OpenCode home screen. The red boxes mark the selected model and the current folder.](Opencode.svg)

   **Important:** make sure the **selected model** (red box on the left) is the workshop model `Qwen 3.8 27B` via the Sauron provider, and that the **current folder** (red box on the right) is this project. If the model is missing, check that the configuration from step 3 (`~/.config/opencode/opencode.json`) exists and that the API key from step 1 is set.

## Getting around in the terminal

OpenCode runs in the folder where you start it, so it helps to know a few basic commands for moving between folders:

| Command | What it does |
| ------- | ------------ |
| `pwd` | Show the folder you are currently in |
| `ls` | List the files and folders of the current folder |
| `cd <folder>` | Change into a folder, e.g. `cd AGMF-Agentic-Coding-Workshop` |
| `cd ..` | Go up one folder |
| `cd ~` | Go back to your home folder |

**Tip (Linux/MacOS):** most file managers can open a terminal directly in a folder. Right-click (MacOS: `Control` + click) on an empty area inside the folder and choose **"Open Terminal Here"** (Linux, e.g. GNOME Files/Dolphin) or **"New Terminal at Folder"** (MacOS, under *Services*). You then land exactly in that folder and can start `opencode` there without typing `cd` first.

## Files

- `opencode.json` – OpenCode configuration for the Sauron provider and the workshop model.
- `commands.sh` – a short collection of the basic setup commands.
- `Opencode.svg` – screenshot of the OpenCode home screen; the red boxes mark the selected model and the current folder.

## Notes

- The key is persisted in `~/.bashrc` or `~/.zshrc`, so it is also available in new terminals. If your key changes, adjust the corresponding line in the file.
- Keep your API key confidential. Do not put it into `opencode.json` and do not commit it to the repository.
- If you want to adjust the configuration, edit `opencode.json` in the repository and copy it to `~/.config/opencode/opencode.json` again.
