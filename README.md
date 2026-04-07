---

# qrun

**A lightweight, multi-language CLI tool designed to simplify the workflow of compiling and executing code.**

`qrun` handles the boilerplate commands for you, allowing you to focus on writing code rather than remembering compiler flags and execution syntax.

---

### Key Features

* **Multi-Language Support**: Automatically detects and handles **C**, **C++**, **Python**, and **Go**.
* **Performance Tracking**: Built-in execution timer to measure your code's performance in milliseconds.
* **Automatic Cleanup**: Optionally removes binary files after execution to keep your workspace clean.
* **Customizable Settings**: Persistent configuration for compiler flags and cleanup preferences via a built-in menu.
* **Minimalist Design**: Clean, color-coded terminal output for better readability.

---

### Installation

#### **Arch Linux (AUR)**
The easiest way to install on Arch is via the AUR:
```bash
yay -S qrun-code-git
```

#### **Manual Installation**
For other distributions, clone the repository and link the script:
```bash
git clone https://github.com/YOUR_USERNAME/qrun.git
cd qrun
chmod +x qrun.sh
sudo ln -s $(pwd)/qrun.sh /usr/bin/qrun
```

---

### 💻 Usage

Run any supported file using the following syntax:
```bash
qrun <filename> [additional_flags]
```

| Language | Extension | Example Command |
| :--- | :--- | :--- |
| **C** | `.c` | `qrun main.c` |
| **C++** | `.cpp`, `.cc` | `qrun algorithm.cpp -O3` |
| **Python** | `.py` | `qrun script.py` |
| **Go** | `.go` | `qrun app.go` |

#### **Configuration**
To toggle settings or change default GCC flags, use:
```bash
qrun --settings
```

---

### 🛠 Requirements

Ensure you have the necessary tools installed for the languages you use:
* `gcc` / `g++`
* `python3`
* `go`

---

### License

This project is licensed under the [MIT License](LICENSE).

---

> **Note:** Replace `YOUR_USERNAME` in the installation links with your actual GitHub username before saving.
