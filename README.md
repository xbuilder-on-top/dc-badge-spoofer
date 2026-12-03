# DC Badge Spoofer

A Python-based Discord profile and activity toolkit.

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-black?style=for-the-badge)
![Developer](https://img.shields.io/badge/Developer-xbuilder--on--top-blueviolet?style=for-the-badge)

**Developed by [xbuilder-on-top](https://github.com/xbuilder-on-top)**

</div>

---

## Overview

DC Badge Spoofer is a Python project containing separate modules for Discord-related profile and activity functionality.

The project uses a simple command-line interface and keeps its scripts organized for easier use and maintenance.

## Features

- **Game Module** – Game-related activity functionality.
- **Streaming Module** – Streaming-related functionality.
- **Python-Based** – Built using Python.
- **Modular Structure** – Separate scripts for individual functions.
- **Simple Interface** – Runs directly from the terminal.
- **Easy Setup** – Dependencies managed through `requirements.txt`.

## Project Modules

| File | Description |
|---|---|
| `games.py` | Game-related functionality |
| `stream.py` | Streaming-related functionality |
| `main.py` | Main application entry point, if included |
| `requirements.txt` | Project dependencies |

## Requirements

- Python 3.10 or newer
- Windows or Linux
- Internet connection for online functionality

## Installation

**1. Install Python**

Download Python from the official website:

https://www.python.org/downloads/

Verify your installation:

```bash
python --version
```

**2. Download the project**

Download and extract the project files to your preferred directory.

**3. Open the project directory**

Open a terminal in the extracted folder.

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Run a module**

Game module:

```bash
python games.py
```

Streaming module:

```bash
python stream.py
```

## Usage

Launch the module you want to use from the project directory.

```bash
python games.py
```

or

```bash
python stream.py
```

Follow the instructions displayed in the terminal.

Available functionality depends on the implementation of each module.

## Project Structure

```text
DC-Badge-Spoofer/
│
├── main.py
├── games.py
├── stream.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── assets/
    └── images/
```

*Adjust the structure to match the actual files included in your release.*

## Security

A few things to keep in mind:

- Never share your Discord authorization token.
- Never expose browser session cookies.
- Do not upload private credentials or configuration files.
- Avoid unofficial account automation.
- Use supported Discord authentication methods.
- Review dependencies before installing them.

**DC Badge Spoofer should not require users to provide their Discord password, authorization token, or browser session cookies.**

## Troubleshooting

| Problem | Solution |
|---|---|
| Python not recognized | Install Python and configure PATH |
| Missing dependencies | Run `pip install -r requirements.txt` |
| Module not found | Check the project directory |
| Script not starting | Check the terminal error |
| Permission denied | Check folder permissions |

If a problem persists, check the error message and verify that your Python installation is working correctly.

## 🔐 Authentication & Credentials

Some versions of DC Badge Spoofer may interact with browser-based services.

### Discord Authorization Token
Discord authorization tokens are sensitive account credentials. Never share them with anyone or upload them to GitHub.

For supported integrations, use Discord's official OAuth2 authentication.

### Cloudflare Cookie (`cf_clearance`)
`cf_clearance` is a browser cookie used by Cloudflare security checks.

- It is associated with your browser session.
- It should remain private.
- Do not share or publish it.
- Never send it to unknown third-party services.

### Security Notice

Keep all authentication information private. Never commit credentials, cookies, or session files to a public repository. 

## Disclaimer

DC Badge Spoofer is an independent project developed by **xbuilder-on-top**.

- This project is not affiliated with, endorsed by, or sponsored by Discord Inc.
- Discord controls its own badge eligibility and account features.
- This project does not guarantee badge upgrades or account benefits.
- Users are responsible for complying with Discord's Terms of Service.

---

<div align="center">

### DC BADGE SPOOFER

**Built by [xbuilder-on-top](https://github.com/xbuilder-on-top)**

*Python-powered. Simple by design.*

`© 2026 xbuilder-on-top`

</div>