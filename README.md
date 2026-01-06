<div align="center">

![C Looks Like Turbo C Banner](https://i.postimg.cc/rsN8WwbC/github-header-banner.png)

# C Looks Like Turbo C

[![C89](https://img.shields.io/badge/C-89-blue.svg)](https://en.wikipedia.org/wiki/ANSI_C)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](https://github.com/gioahumada/CLooksLikeTurboC)
[![VS Code](https://img.shields.io/badge/VS%20Code-1.60+-blue.svg)](https://code.visualstudio.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

A VS Code development environment that replicates the constraints and style of **Turbo C**, compatible with **Windows**, **macOS**, and **Linux**.

[Features](#features) •
[Installation](#project-installation) •
[Usage](#usage) •
[Documentation](#turbo-c-rules) •
[Contributing](#contributing)

</div>

---

## Features

<table>
<tr>
<td width="50%">

### Technical Features

- **C89 Standard** - ANSI C standard like Turbo C
- **Strict Compilation** - `-Werror` flag enabled
- **Variable Declaration** - Only at the beginning of functions
- **Block Comments Only** - No `//` comments allowed

</td>
<td width="50%">

### Modern Development

- **Cross-Platform** - Windows, macOS, and Linux
- **VS Code Integration** - Ready-to-use configuration
- **One-Click Run** - Integrated play button
- **Auto Validation** - Real-time error detection

</td>
</tr>
</table>

---

## Prerequisites

<details>
<summary><b>Windows</b></summary>

<br>

Install **MinGW-w64** or **MSYS2**:

### Option 1: MSYS2 (Recommended)
1. Download MSYS2 from: https://www.msys2.org/
2. Install and open **MSYS2 UCRT64**
3. Run:
   ```bash
   pacman -S mingw-w64-ucrt-x86_64-gcc
   ```
4. Add to your PATH: `C:\msys64\ucrt64\bin`

### Option 2: MinGW-w64
1. Download from: https://sourceforge.net/projects/mingw-w64/
2. Install and add to your PATH

**Verify installation:**
```cmd
gcc --version
```

</details>

<details>
<summary><b>macOS</b></summary>

<br>

Install **Xcode Command Line Tools**:

```bash
xcode-select --install
```

Or install **Homebrew** and then GCC:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install gcc
```

**Verify installation:**
```bash
clang --version
# or
gcc --version
```

</details>

<details>
<summary><b>Linux</b></summary>

<br>

### Ubuntu/Debian:
```bash
sudo apt update
sudo apt install build-essential
```

### Fedora/RHEL:
```bash
sudo dnf install gcc
```

### Arch Linux:
```bash
sudo pacman -S base-devel
```

**Verify installation:**
```bash
gcc --version
```

</details>

---

## Project Installation

### 1. Clone the repository

```bash
git clone https://github.com/gioahumada/CLooksLikeTurboC.git
cd CLooksLikeTurboC
```

### 2. Open in VS Code

```bash
code .
```

### 3. Install recommended extension

When you open the project, VS Code will display a notification about recommended extensions.

Click **"Install All"** or install manually:

1. `Ctrl + Shift + X` (Windows/Linux) or `Cmd + Shift + X` (macOS)
2. Search for: **"Code Runner"**
3. Install the extension by **Jun Han**

---

## Usage

### Option 1: Play Button (Recommended)

```
1. Open the src/main.c file
2. Click the ▶ button in the top-right corner
3. The code will compile and run automatically
```

### Option 2: Keyboard Shortcut

| System | Shortcut |
|---------|-------|
| Windows/Linux | `Ctrl + Shift + B` |
| macOS | `Cmd + Shift + B` |

### Option 3: Terminal Menu

```
Terminal → Run Build Task... → Select "Build and Run"
```

---

## Compiler Configuration

<details>
<summary><b>Windows (MinGW)</b></summary>

<br>

If you use MinGW instead of Clang, update `.vscode/settings.json`:

```json
"code-runner.executorMap": {
  "c": "cd $dir && mkdir -p ../build && gcc -std=c89 -Werror -Wall -Wextra -Wdeclaration-after-statement -o ../build/$fileNameWithoutExt.exe $fileName && ../build/$fileNameWithoutExt.exe"
}
```

And in `.vscode/tasks.json`, replace `clang` with `gcc`.

</details>

<details>
<summary><b>macOS/Linux (Clang/GCC)</b></summary>

<br>

The default configuration uses `clang`, but you can switch to `gcc` if preferred:

In `.vscode/settings.json` and `.vscode/tasks.json`, replace `clang` with `gcc`.

</details>

---

## Turbo C Rules

This project **REJECTS** modern code:

<table>
<tr>
<td width="50%">

### NOT Allowed

```c
int main(void)
{
    /* Declaration in for loop */
    for (int i = 0; i < 5; i++)  /* ERROR */
    {
        printf("%d\n", i);
    }
    
    /* Modern comments */
    // This comment causes error  /* ERROR */
    
    /* Variable after code */
    printf("Hello");
    int x = 5;  /* ERROR */
    
    return 0;
}
```

</td>
<td width="50%">

### Correct Code (Turbo C Style)

```c
int main(void)
{
    int i;  /* All declarations at beginning */
    int x;
    
    /* Only block comments */
    for (i = 0; i < 5; i++)
    {
        x = i * 2;
        printf("%d\n", x);
    }
    
    return 0;
}
```

</td>
</tr>
</table>

---

## Project Structure

```
CLooksLikeTurboC/
├── .vscode/
│   ├── extensions.json   # Recommended extensions
│   ├── settings.json     # C89 configuration + Code Runner
│   └── tasks.json        # Build tasks
├── src/
│   └── main.c            # Your code here
├── build/                # Compiled executables (auto-generated)
└── README.md
```

---

## Available Tasks

The project includes 3 tasks in `tasks.json`:

| Task | Description | Manual Command |
|-------|-------------|----------------|
| **Turbo C style check** | Only validates syntax without compiling | `clang -std=c89 -Werror -Wall -Wextra -Wdeclaration-after-statement -fsyntax-only src/main.c` |
| **Compile Turbo C** | Compiles the program without running | `clang -std=c89 -Werror -Wall -Wextra -Wdeclaration-after-statement -o build/main src/main.c` |
| **Build and Run** | Compiles and runs automatically | `mkdir -p build && clang -std=c89 -Werror -Wall -Wextra -Wdeclaration-after-statement -o build/main src/main.c && ./build/main` |

---

## Troubleshooting

<details>
<summary><b>Windows: <code>clang: command not found</code></b></summary>

<br>

Install MinGW and change `clang` to `gcc` in the configuration (see "Compiler Configuration" section).

</details>

<details>
<summary><b>macOS: <code>xcrun: error: invalid active developer path</code></b></summary>

<br>

Install Xcode Command Line Tools:
```bash
xcode-select --install
```

</details>

<details>
<summary><b>Linux: <code>gcc: command not found</code></b></summary>

<br>

Install build-essential:
```bash
sudo apt install build-essential  # Ubuntu/Debian
```

</details>

<details>
<summary><b>Play button doesn't appear</b></summary>

<br>

1. Verify that Code Runner is installed
2. Open a `.c` file
3. Reload VS Code: `Ctrl/Cmd + Shift + P` → "Reload Window"

</details>

<details>
<summary><b>Code compiles but has warnings</b></summary>

<br>

This **SHOULD NOT happen**. The `-Werror` flag converts warnings into errors. If you see warnings, verify the configuration is correct.

</details>

---

## Compiler Flags Explained

| Flag | Description |
|------|-------------|
| `-std=c89` | Uses the C89 standard (like Turbo C) |
| `-Werror` | Converts warnings into errors |
| `-Wall` | Enables all common warnings |
| `-Wextra` | Additional warnings |
| `-Wdeclaration-after-statement` | Error if variables are declared after code |
| `-fsyntax-only` | Only checks syntax (doesn't compile) |

---

## Contributing

Contributions are welcome! Follow these steps:

1. Fork the project
2. Create a branch: `git checkout -b feature/new-feature`
3. Commit: `git commit -m 'Add new feature'`
4. Push: `git push origin feature/new-feature`
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## Acknowledgments

- Inspired by **Turbo C** by Borland
- Thanks to the VS Code community
- **Code Runner** extension by Jun Han

---

<div align="center">

**Made for Turbo C enthusiasts**

[![GitHub stars](https://img.shields.io/github/stars/gioahumada/CLooksLikeTurboC?style=social)](https://github.com/gioahumada/CLooksLikeTurboC/starers)
[![GitHub forks](https://img.shields.io/github/forks/gioahumada/CLooksLikeTurboC?style=social)](https://github.com/gioahumada/CLooksLikeTurboC/network/members)

</div>
