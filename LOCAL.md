# ARTEX — local operator notes (private)

This is a from-checkout build running on this Mac, private/loopback only.
Everything here is specific to this machine and this checkout.

- **URL:** http://127.0.0.1:8787
- **Login user:** `ARTEX` (fixed)
- **Password:** `artex-local-d5b2b145`
- **LLM:** Venice `deepseek-v4-1-flash-1017-uncensored` (OpenAI-compatible, configured in `.env`)
- **Scope:** bound to `127.0.0.1` only — not reachable from the network or the internet.

The stack is three containers (`artex`, `artex-runner`, `postgres`) and they MUST always
be driven with the **desktop overlay** (`-f docker-compose.desktop.yml`). On macOS the
plain file makes the `artex` container crash-loop in the isolation self-test; the overlay
swaps the bind mounts for named volumes. Use the same `-f` pair for every command.

## Start

```sh
cd ~/_ReposOC/ARTEX
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

Open http://127.0.0.1:8787 and log in as `ARTEX`.

## Stop / restart

```sh
cd ~/_ReposOC/ARTEX
docker compose -f docker-compose.yml -f docker-compose.desktop.yml down      # stop
docker compose -f docker-compose.yml -f docker-compose.desktop.yml restart artex
```

`down` keeps the named volumes (database, keys, data). To wipe everything and start fresh,
add `-v` to `down` — that also destroys the admin password and all tasks.

## Status / logs

```sh
cd ~/_ReposOC/ARTEX
docker compose -f docker-compose.yml -f docker-compose.desktop.yml ps
docker compose -f docker-compose.yml -f docker-compose.desktop.yml logs -f artex
```

Health without a session: `curl -s http://127.0.0.1:8787/api/health` → `{"ok":true}`.

## Reset the password

```sh
cd ~/_ReposOC/ARTEX
./reset-password.sh -m docker -p 'a-new-password-at-least-12-chars'
docker compose -f docker-compose.yml -f docker-compose.desktop.yml restart artex
```

The running process reads the password version only at startup, so the restart is required.

## First-run / re-setup

The one-time setup token is only needed while no password is set. It prints at startup:

```sh
docker compose -f docker-compose.yml -f docker-compose.desktop.yml logs artex | grep "Setup token"
```

## Changing the model

Edit `.env` (`ARTEX_LLM_MODEL`, `OPENAI_API_KEY`, `ARTEX_LLM_BASE_URL`) and
`docker compose ... up -d artex` to apply, or configure it in **System → LLM** in the UI.
Budget knobs (`ARTEX_TASK_BUDGET_TOKENS` / `_TURNS`) also live in `.env`.

## Safety

- Loopback only. Keep it that way (the FBI found 1,600+ exposed ARTEX consoles).
- The agent runs real scanners (`nmap`, `nuclei`, `sqlmap`, `ffuf`, `bbot`, …) with real
  egress and can follow prompt injection from a target. Treat it as untrusted tooling.
- Secrets in `.env` are plaintext and gitignored. `data/`, `keys/` likewise.
- No cloud key in the browser: the Venice key is in `.env` only.

## Updating

`git pull` then rebuild with the same `-f` pair plus `--build`:

```sh
git pull
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d --build
```
