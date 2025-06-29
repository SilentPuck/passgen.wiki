# 🧠 Philosophy — passgen

## Why binary-only?

`passgen` is built for environments where **control, predictability, and trust** matter more than code readability or open contribution.

Source code is not published intentionally. Here's why.

---

## 🔒 1. No source = tighter control

- No risk of compromised mirrors or forks
- No dependency on user-side build environments
- The binary you run is the binary that was tested and signed

---

## 🧱 2. Hardened, static binaries

- Built with sanitizers and safety in mind (ASan, UBSan, Valgrind)
- Fully static — no dynamic linking surprises
- Designed to be dropped into any system and just work

---

## 📦 3. Works offline, always

- passgen makes no outbound connections
- No phone-home, no telemetry, no “check for updates”
- Ideal for air-gapped systems, provisioning vaults, or paranoid environments

---

## 🛠️ 4. Built for sysadmins, not mass consumers

- CLI interface only — no GUIs, no fluff
- You control what happens, where, and how
- Designed to work well in scripts, shells, cron, init systems

---

## 🧠 5. Trust = testing, not hype

passgen doesn't promise security through obscurity.  
It builds **trust through testing and transparency of process**:

- Every commit runs CI
- Memory safety is enforced at build-time
- Binary is signed and checksumed

---

## 👁️ This is intentional minimalism

- No update check
- No analytics
- No feature bloat

Because what works — doesn't need to grow. It needs to hold.

---

🕶️ SilentPuck tools are for people who know what they want.  
Not for everyone — by design.