# 🛠 Getting Started with passgen

Welcome to **passgen** — a secure command-line password generator built for sysadmins and automation workflows.

This page will help you install the tool, run your first commands, and understand how to integrate it into your workflow.

---

## 📦 Download & Install

Download the precompiled binary from the [Releases](https://github.com/SilentPuck/passgen/releases) section.

```bash
wget https://github.com/SilentPuck/passgen/releases/download/v1.1/passgen
chmod +x passgen
```

No compilation, no dependencies — just download and run.

---

## 🧪 First commands

```bash
./passgen -n 16 -l -d -s
```
Generates one 16-character password using letters, digits, and symbols.

```bash
./passgen -n 12 -l -d -c 3
```
Generates 3 passwords, each 12 characters long.

```bash
./passgen -n 20 -l -s -o new_user.txt
```
Saves the password to `new_user.txt`.

```bash
./passgen --secure-delete new_user.txt
```
Securely deletes the file after use.

---

## 🛠 Scripting Example

```bash
#!/bin/bash
PASS=$(./passgen -n 20 -l -d -s --silent)
echo "Generated: $PASS"
```

Use this in provisioning scripts, cron jobs, or remote tooling.

---

## 🧹 Notes

- You must use at least one of `-l`, `-d`, `-s`
- Use `--auto-name` to avoid manual filenames
- `--silent` suppresses terminal output
- All operations are fully offline

---

📘 Continue with:

- [CLI Reference](https://github.com/SilentPuck/passgen/wiki/CLI-Reference)
- [Admin Use Cases](https://github.com/SilentPuck/passgen/wiki/Admin-Use-Cases)