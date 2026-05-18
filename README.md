# Custom Commands CLI (`cm`)

A lightweight, terminal-based Command Line Interface (CLI) manager powered by `fzf` (Fuzzy Finder). It reads your frequently used commands from a csv file, outputs them in a clean, searchable menu, and lets you execute them instantly using your arrow keys.

Both the script engine and the commands data file live in this repository, making your entire workflow fully version-controlled.

---

## 📂 Repository File Structure

- `cm`: The core Bash script engine utilizing `fzf`.
- `.commands_list.csv`: The csv file where your custom commands are stored.

---

## 🛠️ Quick Installation & Setup

Follow these steps once to initialize the `cm` utility globally on your system.

### Step 1: Install `fzf` (Prerequisite)
This tool requires **`fzf`** to power its interactive arrow-key menu interface. Install it via your package manager:

```bash
brew install fzf
```

### Step 2: Ensure executable permissions
Grant execution permissions to the script file inside your local repository:
```bash
chmod +x /home/niacmo/.local/repos/github/custom-commands/cm
```

### Step 3: Link globally to your system binaries
Create a symbolic link (symlink) inside your system's global binary folder pointing directly back to your repository script:
```bash
sudo ln -s /home/niacmo/.local/repos/github/custom-commands/cm /usr/local/bin/cm
```

---

## 📋 How to Populate Your Commands List


```bash
nvim /home/niacmo/.local/repos/github/custom-commands/.commands_list.csv
```

### Formatting Rules:
1. Write the **exact terminal command** first.
2. Add a space followed by a `#` symbol.
3. Write your **description** or notes after the `#`.
4. Keep each entry strictly on a **single line**.

### Example `.commands_list.csv` Content:
```csv
cmd,description
docker compose up -d --build,Rebuild and start all containers in background mode
git fetch --all && git pull,Fetch latest remote changes and update all local branches
npm run build && npm run start,Compile production build and boot up the Node app
killall -9 node,Forcefully terminate all stuck or hanging background Node processes
```

---

## 🚀 Usage

Once the installation steps are done, you can launch your menu from **any folder directory** in your terminal simply by typing:

```bash
cm
```

### Navigation Shortcuts:
- **`Arrow-Up` / `Arrow-Down`**: Scroll fluidly through the available command options.
- **Interactive Search**: Type any characters directly into the prompt line to perform lightning-fast searching across your list on the fly.
- **`Enter`**: Instantly fire up and execute the selected command.
- **`Escape` (Esc)**: Safely close down the running CLI layout without running anything.

---

## 🎛️ Shell Compatibility

This tool features a standard `#!/bin/bash` header engine, meaning it runs natively using the background Bash interpreter on your machine. 
- It works flawlessly if your interactive user shell environment is **Zsh** or **Bash**.
- Ensure that `/usr/local/bin` is exported in your environment path array (`echo $PATH`) inside your config profile (`~/.zshrc` or `~/.bashrc`).
