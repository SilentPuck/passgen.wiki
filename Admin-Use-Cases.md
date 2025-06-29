# 🧰 Admin Use Cases — passgen

This page highlights practical examples of how system administrators can use `passgen` in real-world workflows.

---

## 🔐 1. Create strong passwords for user provisioning

```bash
./passgen -n 20 -l -d -s -c 5 -o users_temp.txt
```

Generates 5 passwords, each 20 characters long, and saves them to `users_temp.txt`.

---

## 📦 2. Auto-named output for temporary credentials

```bash
./passgen -n 16 -l -d --auto-name
```

Useful when generating credentials for short-term access or test accounts. File is named based on timestamp.

---

## 🧹 3. Cleanup scripts with secure-delete

```bash
./passgen --secure-delete temp_admin.txt
```

Automatically shred a password file after deployment.

---

## 🧪 4. Use in scripted provisioning (e.g. cloud-init, Ansible)

```bash
PASSWORD=$(./passgen -n 18 -l -d -s --silent)
echo "admin:$PASSWORD" | chpasswd
```

Integrate directly with user creation pipelines.

---

## 💡 Tip

Use `--silent` in any script or tool where output must be piped or processed without cluttering the terminal.

---

passgen fits into environments where passwords must be generated on the fly, securely and without dependencies.