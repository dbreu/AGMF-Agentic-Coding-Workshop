# AGMF Agentic Coding Workshop

This repository contains the OpenCode configuration and the essential shell commands for the AGMF Agentic Coding Workshop, so you can set everything up without having to adjust the configuration by hand.

## Prerequisites

- Linux or MacOS with a terminal
- Windows: WSL (Windows Subsystem for Linux) is recommended — for a native-Windows setup without any command line, see [Setup (Windows)](#setup-windows)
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

2. Get the workshop files:

   Open <https://github.com/dbreu/AGMF-Agentic-Coding-Workshop> in a browser, click the **Code** button on the right and choose **Download ZIP**. Extract the ZIP file and open the extracted folder — that is your project folder.

3. Create the OpenCode configuration directory and copy the provided configuration into it:

   ```bash
   mkdir -p ~/.config/opencode
   cp opencode.json ~/.config/opencode/opencode.json
   ```

   We save the configuration before installing OpenCode in the next step, because the Sauron provider (and the workshop model) only shows up once this configuration is in place.

4. Install OpenCode:

   Download OpenCode from the [official website](https://opencode.ai/docs) — the *Desktop* section lists a build for every platform with the matching download and install instructions.

5. Start OpenCode and open your folder:

   You can either start OpenCode directly from the terminal with the command `opencode`, or open the desktop app.

   - **Terminal:** first navigate to the folder you want the agent to work in (e.g. `cd AGMF-Agentic-Coding-Workshop`), and then type `opencode` — so that OpenCode runs in that folder and works directly on the files of that folder.
   - **Desktop app (not available in WSL):** open the OpenCode app from the start menu (it is simply called **OpenCode** there) and under **Projekt** choose the folder you want the agent to work in — then it works directly on the files of that folder. The `AGMF-Agentic-Coding-Workshop` folder shown in the screenshot is just an example.

   The home screen should now look like this:

   ![The OpenCode home screen. The red boxes mark the selected model and the current folder.](Opencode.svg)

   **Important:** the **selected model** (red box on the left) must show the workshop model `Qwen 3.8 27B` with **Sauron** as the provider — if the provider is anything else, OpenCode will send your requests to the wrong LLM service. Also make sure the **current folder** (red box on the right) is the folder you want the agent to work in. If the model is missing, check that the configuration from step 3 (`~/.config/opencode/opencode.json`) exists and that the API key from step 1 is set.

## Setup (Windows)

WSL (Windows Subsystem for Linux) is still the recommended way to run OpenCode on Windows — inside WSL, the Linux setup above works without any changes. If you would rather work natively on Windows, the following steps get you set up **without the command line and without Git**: everything happens in a browser and in the file explorer.

1. Get the workshop files:

   Open <https://github.com/dbreu/AGMF-Agentic-Coding-Workshop> in a browser, click the **Code** button on the right and choose **Download ZIP**. Extract the ZIP file (right-click → **Extract All**) and open the extracted folder — that is your project folder.

2. Copy the configuration to the right place:

   Open the file explorer (press the Windows key + `E`) and paste `%USERPROFILE%\.config` into the address bar, then press Enter. The `.config` folder is hidden by default, but typing the path directly works; if a folder does not exist yet, create it with **New → Folder**. Inside it, create the `opencode` folder and copy `opencode.json` from the project folder into it.

   We copy the configuration before installing OpenCode in the next step, because the Sauron provider (and the workshop model) only shows up once this configuration is in place. Note that OpenCode does not use `%APPDATA%` here — the config folder is `.config` under your user profile.

3. Add your personal API key directly into the copied configuration:

   Right-click the `opencode.json` in `…\.config\opencode\` and choose **Open with → Notepad**. Replace `{env:SAURON_LITELLM_KEY}` with your key, so the line reads `"apiKey": "YOUR_API_KEY"`. This works because `apiKey` is a plain string field — the `{env:...}` syntax is only there to reference an environment variable (see [Config → Variables](https://opencode.ai/docs/config#variables)). Save the file (Ctrl+S) and close Notepad.

4. Install OpenCode:

   Download the OpenCode desktop app for Windows from the [official website](https://opencode.ai/docs) (*Desktop* section: `opencode-desktop-win-x64.exe`, or `opencode-desktop-win-arm64.exe` for ARM machines) and install it like any other program.

5. Start OpenCode and open the project folder:

   Start OpenCode from the start menu and under **Projekt** choose the folder you want the agent to work in (the `AGMF-Agentic-Coding-Workshop` folder in the screenshot is just an example) — then it works directly on the files of that folder.

   The home screen should now look like this:

   ![The OpenCode home screen. The red boxes mark the selected model and the current folder.](Opencode.svg)

   **Important:** the **selected model** (red box on the left) must show the workshop model `Qwen 3.8 27B` with **Sauron** as the provider — if the provider is anything else, OpenCode will send your requests to the wrong LLM service. Also make sure the **current folder** (red box on the right) is the folder you want the agent to work in. If the model is missing, check that the configuration from step 2 (`%USERPROFILE%\.config\opencode\opencode.json`) exists and that the key from step 3 is set.

## Files

- `opencode.json` – OpenCode configuration for the Sauron provider and the workshop model.
- `commands.sh` – a short collection of the basic setup commands.
- `Opencode.svg` – screenshot of the OpenCode home screen; the red boxes mark the selected model and the current folder.

## Notes

- The key is persisted in `~/.bashrc` or `~/.zshrc` (Linux/MacOS) or directly in the copied configuration file (native Windows), so it is also available in new terminals. If your key changes, adjust the corresponding line or the file.
- Keep your API key confidential. Never commit your key to the repository — the `opencode.json` in the repository only contains the `{env:SAURON_LITELLM_KEY}` placeholder; your key belongs in the local copy (`~/.config/opencode/opencode.json` or `%USERPROFILE%\.config\opencode\opencode.json`).
- If you want to adjust the configuration, edit `opencode.json` in the repository and copy it to `~/.config/opencode/opencode.json` again (on native Windows: `%USERPROFILE%\.config\opencode\opencode.json`).
