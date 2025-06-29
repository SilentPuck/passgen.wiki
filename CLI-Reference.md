# 📘 CLI Reference — passgen

This page contains the complete reference of command-line options supported by `passgen`.

Each flag is designed to be **script-friendly**, **POSIX-compliant**, and safe for offline usage.

---

## 🔧 Core Flags

```
  -n <number>        Password length (minimum: 8)
```

Specifies the length of each password.

---

```
  -c <number>        Number of passwords to generate (default: 1)
```

How many passwords to generate in a single run.

---

```
  -l                 Use letters (a-z, A-Z)
  -d                 Use digits (0-9)
  -s                 Use special characters (!@#$...)
```

Choose one or more character classes. At least one must be specified.

---

## 📝 Output Options

```
  -o <filename>      Save output to a specific file
```

Saves the generated passwords to the given filename.

---

```
  --auto-name        Automatically generate a filename based on timestamp
```

Creates a file like `passgen_20250629_114200.txt`

---

```
  --silent           Suppress output to terminal (for scripting)
```

Use in cron jobs, provisioning scripts, or quiet mode.

---

## 🧹 Post-Generation Actions

```
  --remove <file>    Delete the specified file
```

Removes a file by name. Useful for manual cleanup.

---

```
  --secure-delete <file>
```

Overwrites file contents before deletion (shred-like behavior).

---

## 🧪 Meta Flags

```
  --help             Show usage info
  --version          Print version information
```

Displays help or version string.

---

## ✅ Examples

```bash
./passgen -n 16 -l -d -s
```

Standard mixed-character password.

```bash
./passgen -n 12 -l -d -c 3 --auto-name
```

Generate 3 passwords and save to auto-named file.

```bash
./passgen --secure-delete old_admin_pw.txt
```

Shred-like secure file deletion.

---

passgen is designed to work entirely offline.\
For advanced usage patterns, see the [Admin Use Cases](https://github.com/SilentPuck/passgen/wiki/Admin-Use-Cases).
