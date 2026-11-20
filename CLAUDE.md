# CLAUDE.md - Project Guide for anydev

## Project Overview

anydev is a portable, self-contained Docker-based development environment that provides browser-accessible VS Code (via code-server) with PHP 8.4, Node.js 24.x, and Python 3 pre-installed. It targets PHP/Drupal development on Windows WSL2 + Docker.

## Repository Structure

```
anydev/
├── CLAUDE.md                    # This file
├── README.md                    # Project overview and setup instructions
├── Dockerfile                   # Multi-layer image based on codercom/code-server
├── docker-compose.yml           # Service config (ports, volumes, env vars)
├── docker-compose.override.yml.example  # Template for per-machine extra mounts
├── .env.example                 # Environment variable template (committed)
├── .dockerignore                # Build context filtering
├── entrypoint.sh                # Container startup (home remap, dnsmasq, git config, Claude config sync, env persistence)
├── lando-wrapper.sh             # Lando path-translation wrapper (see Lando section)
├── extensions.txt               # Declarative VS Code extension list
├── .gitignore                   # Ignores .env, docker-compose.override.yml, logs/, .claude/settings.local.json
├── config/
│   └── settings.json            # VS Code settings (bind-mounted into container)
├── src/                         # Helper scripts; bind-mounted to /home/coder/src and on PATH
├── claude-config/               # Portable Claude Code customizations (tracked in repo)
│   ├── commands/                # Slash commands (symlinked into ~/.claude/commands/)
│   ├── agents/                  # Custom agent definitions (symlinked into ~/.claude/agents/)
│   ├── settings.json            # Base settings: hooks, plugins, model (no permissions)
│   └── default_mcp.json         # MCP server definitions
└── docs/
    ├── product_requirements.md  # Functional & non-functional requirements
    └── implementation_plan.md   # Detailed implementation specs, gotchas
```

## Key Architecture Decisions

- **Non-root container user:** `coder` at UID/GID matching host (default 1000)
- **Base image:** `codercom/code-server:latest` (Debian 12 / bookworm)
- **Extension management:** Build-time install from `extensions.txt` + named volume for persistence
- **SSH access:** `~/.ssh` bind-mounted read-write into the container (allows known_hosts updates; passphrase prompts go through the mounted directory)
- **Settings:** `config/settings.json` bind-mounted, changes in VS Code write back to repo
- **Secrets via `.env`:** Gitignored; `.env.example` committed as template
- **Docker socket:** `/var/run/docker.sock` always mounted; `DOCKER_GID` build arg sets group membership so `coder` can use it without sudo
- **Lando interop:** Full Lando CLI available inside the container via `lando-wrapper.sh` (see below)
- **Node versions:** System Node (NodeSource, `NODE_MAJOR`) hosts the global tools; nvm is installed in `/home/coder/.nvm` and sourced from `~/.bashrc` for per-project switching. Global tools are installed as root without an npm prefix so they don't conflict with nvm
- **Acquia credentials:** `~/.acquia` is always mounted read-only by `docker-compose.yml`, so it must exist on the host
- **PATH additions:** `/home/coder/src` (this repo's `src/`, bind-mounted) and `$HOME/.lando/bin` (expanded at shell start, so it follows the `HOST_HOME_DIR` remap)
- **GitHub token:** `.env`'s `GITHUB_TOKEN` is passed in as `GH_TOKEN` (what `gh` reads) and persisted to `~/.docker-env` under that name
- **Composer:** installed via the official installer after verifying its SHA-384 against `composer.github.io/installer.sig`
- **dnsmasq for `*.lndo.site`:** `entrypoint.sh` starts a dnsmasq instance that resolves `*.lndo.site` to the Docker host gateway, so Lando development URLs are reachable from inside the container
- **Environment persistence:** `entrypoint.sh` writes Docker env vars to `~/.docker-env`, which is sourced from `~/.bashrc`. This ensures environment variables are available in Code Server's integrated terminal (which spawns new bash sessions that don't inherit PID 1's environment)
- **npm cache volume:** A named `npm-cache` volume persists npm's cache across container restarts
- **Claude Code:** Installed globally (`@anthropic-ai/claude-code`); `~/.claude` bind-mounted from host for credential passthrough; the container sets `CLAUDE_CONFIG_DIR=/home/coder/.claude` so `.claude.json` lives inside that directory mount rather than as a single-file mount (single-file bind mounts break on Docker Desktop/WSL2 when the host rewrites the file — see README). `entrypoint.sh` seeds `~/.claude/.claude.json` from `~/.claude/backups/` on first start. Portable customizations in `claude-config/` (see below)

## Lando Integration

Lando CLI is installed in the container as `@lando/core` (npm). A path-translation wrapper (`lando-wrapper.sh`) sits in front of the real binary at `/usr/local/bin/lando.real`.

**The path problem:** Lando registers project roots at host paths (e.g., `/home/ian/code/myproject`). Inside the container, the `coder` user's home is `/home/coder`, so those same files are at `/home/coder/code/myproject`. Without translation, two things break:
1. Lando can't match the CWD to its project registry (wrong prefix)
2. Lando calls `os.homedir()` to find `~/.lando` and to write Docker Compose bind-mount paths. Inside the container that returns `/home/coder/...`, but Docker daemon runs on the host where `/home/coder/...` doesn't exist — causing "is a directory" OCI errors when starting containers.

**The solution (two parts):**

*Part 1 — Home directory remapping:* `entrypoint.sh` runs as root, reads `HOST_HOME_DIR` (e.g. `/home/ian`), and calls `usermod -d "${HOST_HOME_DIR}" coder` to change coder's home in `/etc/passwd`. It then creates `${HOST_HOME_DIR}` and symlinks all dotfiles from `/home/coder/` into it. This makes `os.homedir()` (Node.js, gosu, etc.) return the host path, so all generated Docker Compose files use valid host-side paths.

*Part 2 — CWD translation:* `lando-wrapper.sh` translates the CWD from `/home/coder/code/*` to `$HOST_CODE_DIR/*` before calling `lando.real`, so Lando finds the correct project in its registry.

Supporting requirements in `docker-compose.yml`:
1. `~/.lando:/home/coder/.lando` — shares the host's Lando config, cache, and certificates
2. `${HOST_CODE_DIR}:${HOST_CODE_DIR}` — mounts the code dir at its host path so translated CWD paths resolve inside the container
3. `HOST_CODE_DIR` env var — used by the wrapper for CWD translation
4. `HOST_HOME_DIR` env var — used by the entrypoint for the home symlink and `HOME` override

## Claude Code Customizations

The `claude-config/` directory holds portable Claude Code configuration that travels with the repo. At container startup, `entrypoint.sh` syncs these into `~/.claude/`:

- **`commands/`** and **`agents/`** — symlinked into `~/.claude/commands/` and `~/.claude/agents/`. Because they're symlinks, edits inside the container write back to the repo directory (and are visible via `git diff`).
- **`default_mcp.json`** — symlinked into `~/.claude/default_mcp.json`.
- **`settings.json`** — merged into `~/.claude/settings.json`. The repo version provides hooks, model, and plugin config. The `permissions` block from the existing `~/.claude/settings.json` is preserved (these are machine-specific path grants that accumulate as you approve tool use).

**Adding a new command or agent:** Create the file in `claude-config/commands/` or `claude-config/agents/`, commit, and it will be available on any machine running this container.

**Changing hooks or plugins:** Edit `claude-config/settings.json`. The change applies on next container restart.

**Machine-specific overrides:** `~/.claude/settings.local.json` is never touched by the merge and remains local. Use it for per-machine MCP servers or permissions.

## Installed Tools (beyond the base image)

| Tool | Install method | Available as |
|------|---------------|--------------|
| PHP 8.4 + extensions | apt (Ondrej Sury Debian repo) | `php`, `php8.4` |
| Composer | Official installer | `composer` |
| PHPUnit (global fallback) | phar from phar.phpunit.de (`PHPUNIT_MAJOR`) | `phpunit` |
| Node.js 24 LTS | NodeSource apt repo | `node`, `npm` |
| yarn | `npm install -g` | `yarn` |
| bun | Official installer (bun.sh) | `bun`, `bunx` |
| nvm | Official install script (`NVM_VERSION`) | `nvm` (interactive shells) |
| Playwright + Chromium | `npm install -g playwright` + `playwright install --with-deps chromium` | `playwright` (browsers in `/opt/pw-browsers`) |
| Python 3 + pip + venv | apt | `python3`, `pip3` |
| uv | Official installer (astral.sh) | `uv`, `uvx` |
| GitHub CLI | Official apt repo | `gh` |
| Docker CLI + Compose plugin | Official Docker apt repo | `docker`, `docker compose` |
| Drush Launcher | phar download | `drush` |
| Lando CLI | `npm install -g @lando/core` | `lando` (via wrapper) |
| Claude Code | `npm install -g @anthropic-ai/claude-code` | `claude` |
| dnsmasq + iproute2 | apt | dnsmasq service (resolves `*.lndo.site` to host gateway) |

## Build & Run

```sh
cp .env.example .env             # Fill in your values
docker compose build             # Build the image
docker compose up -d             # Start in background
docker compose down              # Stop
```

Build args: `USER_UID`, `USER_GID`, `DOCKER_GID`, `PHP_VERSION` (default 8.4), `PHPUNIT_MAJOR` (default 13; must be compatible with `PHP_VERSION`), `NODE_MAJOR` (default 24), `LANDO_VERSION` (default 3.26.9)

## Important Gotchas

1. Extensions must be installed as `coder` user, not root
2. Pre-create parent directory before bind-mounting `settings.json`
3. `HOST_CODE_DIR` must be set correctly — the Lando wrapper depends on it for path translation
3a. `HOST_HOME_DIR` must be set correctly — the entrypoint uses it for home directory remapping and Lando path resolution
4. UID mismatch between host and container causes file permission issues
5. Named volume can shadow rebuilt extensions — delete volume to refresh
6. Base image is Debian (bookworm), not Ubuntu — use correct PHP PPA (Ondrej Sury)
7. Composer global packages installed as root won't appear on coder's PATH
8. Use `docker compose` (space, plugin form), not legacy `docker-compose`
9. `DOCKER_GID` must match the host Docker socket GID (`stat -c '%g' /var/run/docker.sock`)
10. Never bind-mount a single file that the host rewrites atomically (e.g. `~/.claude.json`) — Docker Desktop/WSL2 pins the mount to the inode at container-create time, and later `docker compose up` fails with an OCI "error mounting ... no such file or directory". Mount the containing directory instead
11. PHP version is referenced in two places: `PHP_VERSION` build arg (runtime) and `intelephense.environment.phpVersion` in `config/settings.json` (IntelliSense). Keep them in sync

## Development Conventions

- Default branch: `main`
- No CI pipeline configured
- No test suite — this is a container configuration project
- Keep secrets out of the image and repo; use `.env` for all credentials
