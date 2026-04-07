qrun
A lightweight, multi-language CLI tool designed to simplify the workflow of compiling and executing code across different programming languages. qrun handles the boilerplate commands for you, allowing you to focus on writing code.

Key Features
Multi-Language Support: Automatically detects and handles C, C++, Python, and Go.

Performance Tracking: Built-in execution timer to measure your code's performance in milliseconds.

Automatic Cleanup: Optionally removes binary files after execution to keep your workspace clean.

Customizable: Persistent settings for compiler flags (e.g., GCC/G++ flags) and cleanup preferences.

Minimalist Design: Clean, color-coded terminal output without unnecessary clutter.

Installation
Arch Linux (AUR)
If you are using Arch Linux, you can install it directly from the AUR:

Bash
yay -S qrun-code-git
Manual Installation
For other Linux distributions, clone the repository and make the script executable:

Bash
git clone https://github.com/YOUR_USERNAME/qrun.git
cd qrun
chmod +x qrun.sh
sudo ln -s $(pwd)/qrun.sh /usr/bin/qrun
Usage
Running a script or source file is as simple as:

Bash
qrun <filename> [additional_flags]
Examples
C: qrun main.c

C++: qrun algorithm.cpp -O3

Python: qrun script.py

Go: qrun app.go

Configuration
You can access the settings menu to toggle automatic cleanup or change default compiler flags:

Bash
qrun --settings
Requirements
The tool requires the following compilers/interpreters based on your needs:

gcc / g++ (for C and C++)

python3 (for Python)

go (for Go)

License
This project is licensed under the MIT License. See the LICENSE file for more details.
