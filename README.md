# Dev Environment Setup

Personal checklist and setup guide for this Windows development machine. Use it after a fresh install, on a new PC, or when you want to confirm everything is still in place.

**Repository:** [riccardobaldini573-png/README.md-](https://github.com/riccardobaldini573-png/README.md-)

---

## Quick status

| Tool | Purpose | Install | Verify |
|------|---------|---------|--------|
| **Cursor IDE** | AI-native code editor | [cursor.com](https://cursor.com) | Open Cursor → Help → About |
| **Codex** | OpenAI coding agent (in Cursor / CLI) | Via Cursor or OpenAI tooling | Available in Cursor agent picker |
| **Claude Code** | Anthropic CLI coding agent | `npm install -g @anthropic-ai/claude-code` | `claude --version` |
| **Node.js (LTS)** | JavaScript runtime | `winget install OpenJS.NodeJS.LTS --source winget` | `node --version` |
| **npm** | Node package manager | Bundled with Node.js | `npm --version` |
| **Git** | Version control | `winget install Git.Git --source winget` | `git --version` |
| **winget** | Windows package manager | Pre-installed on Windows 11 | `winget --version` |

### Optional (not installed yet)

| Tool | Purpose | Install |
|------|---------|---------|
| **GitHub CLI (`gh`)** | PRs, issues, API from terminal | `winget install GitHub.cli --source winget` |
| **Python** | Scripts, ML, tooling | `winget install Python.Python.3.12 --source winget` |
| **Docker Desktop** | Containers | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) |
| **WSL2** | Linux environment on Windows | `wsl --install` |

---

## Fresh machine setup (Windows)

Run these in **PowerShell** (as a normal user; installers may prompt for admin).

### 1. Package manager

`winget` should already be available. If a source fails, pin to the `winget` source:

```powershell
winget --version
```

### 2. Git

```powershell
winget install Git.Git --source winget --accept-package-agreements --accept-source-agreements
```

Restart the terminal, then configure your identity (once):

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 3. Node.js (LTS)

```powershell
winget install OpenJS.NodeJS.LTS --source winget --accept-package-agreements --accept-source-agreements
```

Restart the terminal, then verify:

```powershell
node --version
npm --version
```

### 4. Claude Code

```powershell
npm install -g @anthropic-ai/claude-code
claude --version
```

Sign in before first use:

```powershell
claude auth login
```

### 5. Cursor IDE

1. Download from [https://cursor.com](https://cursor.com)
2. Install and sign in
3. Enable agents / Codex as needed in Cursor settings

### 6. Clone this checklist repo

```powershell
git clone https://github.com/riccardobaldini573-png/README.md-.git dev-environment
cd dev-environment
```

---

## Verify everything (one script)

After restarting the terminal so `PATH` is updated:

```powershell
$tools = @(
  @{ Name = "node";   Args = "--version" },
  @{ Name = "npm";    Args = "--version" },
  @{ Name = "git";    Args = "--version" },
  @{ Name = "claude"; Args = "--version" },
  @{ Name = "winget"; Args = "--version" }
)

foreach ($t in $tools) {
  try {
    $out = & $t.Name @($t.Args) 2>&1 | Select-Object -First 1
    Write-Host ("OK  {0,-8} {1}" -f $t.Name, $out) -ForegroundColor Green
  } catch {
    Write-Host ("MISSING {0}" -f $t.Name) -ForegroundColor Red
  }
}
```

---

## Authentication checklist

| Service | How to sign in |
|---------|----------------|
| **Claude Code** | `claude auth login` (browser) or set `ANTHROPIC_API_KEY` |
| **Cursor** | Sign in inside the app (subscription / API keys in Settings) |
| **GitHub** | `gh auth login` after installing GitHub CLI, or HTTPS + credential manager with `git` |
| **OpenAI (Codex)** | OpenAI account / API key in Cursor or Codex CLI settings |

Check Claude Code status anytime:

```powershell
claude auth status
```

---

## Daily usage

| Task | Command / action |
|------|------------------|
| Start Claude Code (interactive) | `claude` |
| One-shot prompt (non-interactive) | `claude -p "your prompt here"` |
| Open Cursor | Start from Start menu or `cursor .` in a project folder |
| Update Claude Code | `claude update` or `npm update -g @anthropic-ai/claude-code` |
| Update Node packages globally | `npm update -g` |

---

## Machine notes

| Item | Value |
|------|--------|
| OS | Windows 10/11 |
| Shell | PowerShell |
| Node.js | v24.16.0 (LTS via winget) |
| Claude Code | v2.1.159 |
| Git | v2.54.0 |
| Last updated | 2026-06-02 |

---

## Maintenance

- **Restart the terminal** (or Cursor) after installing tools so `PATH` picks up new binaries.
- Re-run the [verify script](#verify-everything-one-script) after any install.
- Update this README when you add or remove tools (commit and push to GitHub).

```powershell
git add README.md
git commit -m "Update dev environment checklist"
git push
```

---

## License

Personal notes — use and adapt as you like.
