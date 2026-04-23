# 🌳 Tree Setup – Instant Project Scaffolding from a Tree Diagram

[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows%20(WSL)-lightgrey)](https://)
[![Code style](https://img.shields.io/badge/code%20style-PEP%208-brightgreen)](https://peps.python.org/pep-0008/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> **Parse a visual tree diagram – create all folders and empty files instantly.**  
> Perfect for scaffolding projects from `tree` output, documentation mockups, or your own ASCII/Unicode art.

---

## ✨ Features

- 📁 **Creates full directory hierarchies** – from a simple text tree
- 📄 **Generates empty files** (like `touch`) with parent directories
- 🧹 **Ignores inline comments** – anything inside `( )` is stripped
- 🧠 **Smart parsing** – handles `├──`, `└──`, `│`, and spaces
- 🚫 **Optional exclusion** – skip build dirs like `target/` (one line to uncomment)
- 🧪 **Zero dependencies** – uses only Python standard library
- 💻 **Cross‑platform** – Linux, macOS, Windows (WSL / Git Bash)

---

## 🚀 Quick Start

```bash
# 1. Get the script
curl -O https://raw.githubusercontent.com/yourname/tree_setup/main/tree_setup.py
chmod +x tree_setup.py

# 2. Pipe your tree directly into it
./tree_setup.py <<'EOF'
my-project/
├── src/
│   ├── main.rs
│   └── lib.rs
├── Cargo.toml
└── README.md
EOF
