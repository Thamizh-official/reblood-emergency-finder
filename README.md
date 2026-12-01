# ReBlood Emergency Finder — Rapid Donor Grid

A lightweight, single-screen **Emergency Donor Locator** snapshot designed for instant blood-type availability checks and rapid SOS dispatch triggers with zero external runtime dependencies.

---

## Overview

Unlike full-backend dispatch consoles, `reblood-emergency-finder` is an ultra-lightweight static web interface backed by a minimal Node.js HTTP server (`serve.js`). It presents a high-contrast emergency status grid showing active donor counts across critical blood groups within a `15 km` response radius.

### Tracked Blood Groups (`index.html`)

| Blood Group | Displayed Donor Pool | Dispatch Priority |
| :--- | :--- | :--- |
| **O- Negative** | 14 Active Donors | Universal red-cell donor — **Broadcast SOS Alert** |
| **A+ Positive** | 48 Active Donors | Regional blood bank supply — **View Donors Nearby** |
| **B+ Positive** | 36 Active Donors | City general hub inventory — **View Donors Nearby** |
| **AB- Negative** | 6 Active Donors | Rare type alert — **Broadcast SOS Alert** |

---

## Files

```text
reblood-emergency-finder/
├── index.html          # Self-contained dark emergency donor grid UI
├── serve.js            # Zero-dependency Node.js static HTTP server (default port 8008)
├── run.bat             # Windows launcher (sets PORT=8008 and opens browser)
└── RUN_ON_ANY_PC.bat   # Portable Windows launcher
```

---

## Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8008` | Port bound on `0.0.0.0` by `serve.js` |

---

## Launch

### Windows

```bat
run.bat
```

### Node.js CLI

```bash
node serve.js
```

Open **`http://127.0.0.1:8008`** in any modern browser.
