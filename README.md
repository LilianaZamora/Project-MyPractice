# Git & GitHub Workshop - Basic Commands

A quick reference for the basic Git configuration commands covered in this practice.

---

## Requirements

- Git installed on your machine

---

## Commands

### Check Git version
```bash
git --version
```
Verifies that Git is installed and shows the current version.

---

### Initialize a repository
```bash
git init
```
Creates a new local Git repository in the current folder.

---

### Configure your identity
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```
Sets your name and email for all commits on this machine.

---

### Verify your configuration
```bash
git config --global --list
```
Displays the current global Git configuration.

---

## Notes

- `--global` applies the configuration to all projects on your machine.
- The `.git` folder created by `git init` stores the entire project history.
