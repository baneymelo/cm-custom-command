# Custom Commands CLI (`cm`)

A lightweight, terminal-based Command Line Interface (CLI) manager built in Bash. It reads your frequently used commands from a plain text file, outputs them in a beautifully formatted menu with descriptions, and lets you select and execute them instantly by entering their number.

Both the script engine and the commands data file live in this repository, making your entire workflow fully version-controlled.

---

## 📂 Repository File Structure

- `cm`: The core Bash script engine.
- `.command_list.txt`: The plain text file where your custom commands are stored.
- `README.md`: Setup and usage instructions.

---

## 🛠️ Quick Installation & Setup

Follow these steps to initialize the `cm` utility globally on your system.

### Step 1: Ensure executable permissions
Grant execution permissions to the script file inside your local repository:
```bash
chmod +x /home/niacmo/.local/repos/github/custom-commands/cm
```

### Step 2: Link globally to your system binaries
Create a symbolic link (symlink) inside your system's global binary folder pointing directly back to your repository script:
```bash
sudo ln -s /home/niacmo/.local/repos/github/custom-commands/cm /usr/local/bin/cm
```

---

## 📋 How to Populate Your Commands List

You manage your data file manually using your preferred text editor (e.g., `nano` or VS Code). Open the text file:

```bash
nano /home/niacmo/.local/repos/github/custom-commands/.command_list.txt
```

### Formatting Rules:
1. Write the **exact terminal command** first.
2. Add a space followed by a `#` symbol.
3. Write your **description** or notes after the `#`.
4. Keep each entry strictly on a **single line**.

### Example `.command_list.txt` Content:
```text
docker compose up -d --build # Rebuild and start all containers in background mode
git fetch --all && git pull # Fetch latest remote changes and update all local branches
npm run build && npm run start # Compile production build and boot up the Node app
killall -9 node # Forcefully terminate all stuck or hanging background Node processes
```

---

## 🚀 Usage

Once the symlink is active, you can launch your menu from **any folder directory** in your terminal simply by typing:

```bash
cm
```

### What happens next:
1. The script automatically reads `/home/niacmo/.local/repos/github/custom-commands/.command_list.txt`.
2. It prints an indexed list on your screen, cleanly pushing your descriptions to a new line with an indentation link (`↳`) highlighted in cyan color.
3. Type the **number** corresponding to your desired action and hit `Enter`.
4. The system evaluates and executes the native tool sequence immediately.

*To safely exit the interface menu without running any command, simply press `Enter` or any non-numeric key.*

---

## 🎛️ Shell Compatibility

This tool features a standard `#!/bin/bash` header engine, meaning it runs natively using the background Bash interpreter on your machine. 
- It works flawlessly if your interactive user shell environment is **Zsh** or **Bash**.
- Ensure that `/usr/local/bin` is exported in your environment path array (`echo $PATH`) inside your config profile (`~/.zshrc` or `~/.bashrc`).
