# 💻 VS Code Cheatsheet

Visual Studio Code is a free source-code editor made by Microsoft for Windows, Linux and macOS. It includes support for debugging, embedded Git control, syntax highlighting, intelligent code completion, snippets, and code refactoring.

---

## 🚀 Getting Started

### Installation & Setup

```bash
# Windows: Download from https://code.visualstudio.com/
# macOS: Download .dmg or use Homebrew
brew install --cask visual-studio-code

# Linux (Ubuntu/Debian)
sudo snap install code --classic
# or download .deb package from website
```

### First Time Setup

1. **Install Extensions for your stack**
2. **Configure settings** (File → Preferences → Settings or `Ctrl+,`)
3. **Set up keybindings** (File → Preferences → Keyboard Shortcuts or `Ctrl+K Ctrl+S`)
4. **Customize theme** (File → Preferences → Color Theme or `Ctrl+K Ctrl+T`)

---

## ⌨️ Essential Shortcuts

### Navigation & Editing

| Shortcut | Description | Platform |
|----------|-------------|----------|
| `Ctrl+P` | Quick file open | Win/Linux |
| `Ctrl+Shift+P` | Command Palette | Win/Linux |
| `Ctrl+,` | Settings | Win/Linux |
| `Ctrl+K Ctrl+S` | Keyboard shortcuts | Win/Linux |
| `Ctrl+G` | Go to line | Win/Linux |
| `Ctrl+Shift+O` | Go to symbol in file | Win/Linux |
| `Ctrl+T` | Go to symbol in workspace | Win/Linux |
| `F12` | Go to definition | Win/Linux |
| `Shift+F12` | Peek definition | Win/Linux |
| `Ctrl+F12` | Go to implementation | Win/Linux |
| `Shift+Alt+F12` | Peek implementation | Win/Linux |
| `Ctrl+Shift+F12` | Go to references | Win/Linux |

### Editing Shortcuts

| Shortcut | Description | Platform |
|----------|-------------|----------|
| `Ctrl+X` | Cut line | Win/Linux |
| `Ctrl+C` | Copy line | Win/Linux |
| `Alt+↑/↓` | Move line up/down | Win/Linux |
| `Shift+Alt+↑/↓` | Copy line up/down | Win/Linux |
| `Ctrl+/` | Toggle line comment | Win/Linux |
| `Ctrl+K Ctrl+C` | Add line comment | Win/Linux |
| `Ctrl+K Ctrl+U` | Remove line comment | Win/Linux |
| `Shift+Alt+A` | Toggle block comment | Win/Linux |
| `Ctrl+D` | Select next match | Win/Linux |
| `Ctrl+U` | Undo last cursor operation | Win/Linux |

### Multi-cursor & Selection

| Shortcut | Description | Platform |
|----------|-------------|----------|
| `Alt+Click` | Add cursor below | Win/Linux |
| `Ctrl+Alt+↑/↓` | Add cursor above/below | Win/Linux |
| `Ctrl+L` | Select current line | Win/Linux |
| `Ctrl+Shift+L` | Select all occurrences | Win/Linux |
| `Ctrl+I` | Select current line | Win/Linux |
| `Ctrl+Shift+Space` | Trigger suggestions | Win/Linux |

---

## 🛠️ Extensions

### Must-Have Extensions

| Extension | Description | Command |
|-----------|-------------|---------|
| **Prettier - Code formatter** | Code formatting | `ext install esbenp.prettier-vscode` |
| **ESLint** | JavaScript linting | `ext install dbaeumer.vscode-eslint` |
| **Python** | Python language support | `ext install ms-python.python` |
| **Live Server** | Local development server | `ext install ritwickdey.LiveServer` |
| **GitLens** | Git supercharged | `ext install eamodio.gitlens` |
| **Bracket Pair Colorizer** | Colorized brackets | `ext install coenraads.bracket-pair-colorizer` |
| **Remote - SSH** | SSH development | `ext install ms-vscode-remote.remote-ssh` |
| **Docker** | Docker integration | `ext install ms-azuretools.vscode-docker` |
| **Thunder Client** | API testing | `ext install rangav.vscode-thunder-client` |
| **Material Icon Theme** | Icon themes | `ext install pkief.material-icon-theme` |

### Language-Specific Extensions

| Language | Extension | Features |
|----------|-----------|----------|
| **JavaScript/TypeScript** | `ms-vscode.vscode-typescript-next` | JavaScript/TypeScript support |
| **React** | `dsznajder.es7-react-js-snippets` | React snippets |
| **Vue** | `octref.vetur` | Vue.js support |
| **Python** | `ms-python.python` | IntelliSense, debugging |
| **Go** | `golang.go` | Go language support |
| **Rust** | `rust-lang.rust-analyzer` | Rust language server |
| **C++** | `ms-vscode.cpptools` | C/C++ IntelliSense |
| **Java** | `redhat.java` | Java language support |

---

## 🐛 Debugging

### Debug Shortcuts

| Shortcut | Description | Platform |
|----------|-------------|----------|
| `F5` | Start/Continue debugging | Win/Linux |
| `Shift+F5` | Stop debugging | Win/Linux |
| `F9` | Toggle breakpoint | Win/Linux |
| `F10` | Step over | Win/Linux |
| `F11` | Step into | Win/Linux |
| `Shift+F11` | Step out | Win/Linux |
| `Ctrl+Shift+F5` | Restart debugging | Win/Linux |

### Launch Configuration (launch.json)

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        },
        {
            "name": "Node.js: Current File",
            "type": "node",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        },
        {
            "name": "Launch Chrome",
            "type": "chrome",
            "request": "launch",
            "url": "http://localhost:3000",
            "webRoot": "${workspaceFolder}"
        }
    ]
}
```

---

## 🎨 Customization

### Settings (settings.json)

```json
{
    // Editor
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.insertSpaces": true,
    "editor.wordWrap": "on",
    "editor.minimap.enabled": false,
    "editor.rulers": [80, 120],

    // Appearance
    "workbench.colorTheme": "Material Theme Darker",
    "workbench.iconTheme": "material-icon-theme",
    "workbench.startupEditor": "none",

    // Files
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    "files.exclude": {
        "**/.git": true,
        "**/node_modules": true,
        "**/dist": true
    },

    // Terminal
    "terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
    "terminal.integrated.fontSize": 14,

    // Python
    "python.defaultInterpreterPath": "/usr/bin/python3",
    "python.linting.enabled": true,
    "python.formatting.provider": "black"
}
```

### Custom Snippets

```json
{
    "React Function Component": {
        "prefix": "rfc",
        "body": [
            "import React from 'react';",
            "",
            "const ${1:ComponentName} = () => {",
            "  return (",
            "    <div>",
            "      $2",
            "    </div>",
            "  );",
            "};",
            "",
            "export default ${1:ComponentName};"
        ]
    }
}
```

---

## 📁 File Management

| Command | Description | Shortcut |
|---------|-------------|----------|
| **Explorer** | Toggle file explorer | `Ctrl+Shift+E` |
| **Search** | Search in files | `Ctrl+Shift+F` |
| **Source Control** | Toggle Git panel | `Ctrl+Shift+G` |
| **Run** | Toggle run panel | `Ctrl+Shift+D` |
| **Extensions** | Toggle extensions panel | `Ctrl+Shift+X` |
| **Problems** | Toggle problems panel | `Ctrl+Shift+M` |
| **Output** | Toggle output panel | `Ctrl+Shift+U` |
| **Terminal** | Toggle terminal | `Ctrl+\`` |
| **New File** | Create new file | `Ctrl+N` |
| **Save** | Save current file | `Ctrl+S` |
| **Save All** | Save all files | `Ctrl+K S` |
| **Close File** | Close current file | `Ctrl+W` |
| **Close Folder** | Close folder | `Ctrl+K F` |

### Search & Replace

| Feature | Description | Shortcut |
|---------|-------------|----------|
| **Find** | Find in current file | `Ctrl+F` |
| **Replace** | Replace in current file | `Ctrl+H` |
| **Find in Files** | Find across all files | `Ctrl+Shift+F` |
| **Replace in Files** | Replace across all files | `Ctrl+Shift+H` |
| **Next Match** | Go to next match | `F3` |
| **Previous Match** | Go to previous match | `Shift+F3` |
| **Toggle Case** | Toggle case sensitivity | `Alt+C` |
| **Toggle Whole Word** | Toggle whole word search | `Alt+W` |
| **Toggle Regex** | Toggle regex search | `Alt+R` |

---

## 💡 Advanced Features

### Tasks (tasks.json)

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "npm: build",
            "type": "npm",
            "script": "build",
            "group": {
                "kind": "build",
                "isDefault": true
            }
        },
        {
            "label": "Run tests",
            "type": "shell",
            "command": "npm test",
            "group": "test"
        }
    ]
}
```

### Integrated Terminal Features

| Feature | Description |
|---------|-------------|
| **Multiple terminals** | Create multiple terminal instances |
| **Split terminals** | Split terminal horizontally/vertically |
| **Command history** | Access command history with arrow keys |
| **Run selected text** | Execute selected code in terminal |
| **Configure profiles** | Set up different shell profiles |

### Remote Development

- **Remote SSH**: Connect to remote servers via SSH
- **Dev Containers**: Develop inside Docker containers
- **WSL**: Develop in Windows Subsystem for Linux
- **GitHub Codespaces**: Cloud-hosted development environments

---

## 📚 Resources

| Resource | Description |
|----------|-------------|
| [VS Code Official Docs](https://code.visualstudio.com/docs) | Comprehensive official documentation |
| [VS Code YouTube Channel](https://www.youtube.com/c/VisualStudioCode) | Official tutorials and tips |
| [VS Code Keyboard Shortcuts](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-linux.pdf) | Complete shortcut reference |
| [Awesome VS Code](https://github.com/viatsko/awesome-vscode) | Curated list of awesome VS Code resources |
| [VS Code Tips & Tricks](https://code.visualstudio.com/docs/getstarted/tips-and-tricks) | Productivity tips |
| [VS Code Extension Marketplace](https://marketplace.visualstudio.com/) | Browse and install extensions |
| [VS Code API](https://code.visualstudio.com/api) | Learn to build extensions |
| [Dev Container Specs](https://containers.dev/) | Development container specifications |

---