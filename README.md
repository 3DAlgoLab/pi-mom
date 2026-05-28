# pi-mom

Native Pi extension for [MOM (Memory Oriented Machine)](https://github.com/momhq/mom).

Registers MOM's MCP tools directly as native Pi tools — `mom_recall`, `mom_status`, `mom_record`, and more — so the LLM can call them without going through the generic MCP gateway.

Also packages MOM's user-invocable skills:

- `/mom-status` — check MOM health and vault state
- `/mom-recall <query>` — search persistent memory
- `/mom-project` — bind the current directory to a MOM project id for scoped memory
- `/mom-wrap-up` — review and curate draft memories

## Installation

```bash
pi install git:github.com/3DAlgoLab/pi-mom
```

Or let `mom init` handle it automatically when it detects Pi in your project.

## Requirements

- [Pi coding agent](https://pi.dev) installed
- [MOM](https://github.com/momhq/mom) installed and on PATH
- Run `mom init` to create the global vault (`~/.mom/config.yaml`)

## How it works

On Pi startup, the extension spawns `mom serve mcp` as a stdio child process, speaks MCP JSON-RPC, lists all tools MOM advertises, and registers each one as a native Pi tool. New tools added to MOM appear automatically on the next Pi session — no extension update needed.

## Automatic Memory Capture

MOM captures memories automatically via a **watcher daemon** that monitors Pi's session transcripts. The workflow:

1. **Bind your project:** Run `/mom-project` (or `mom project bind --id <id>`) to create `.mom-project.yaml` in your project root. This tells the watcher which project to associate with.
2. **Watcher activates:** After binding, `mom init` (or the daemon auto-registration) starts watching Pi's transcript directory. Check with `mom status` — you should see `watcher: active`.
3. **Drafts accumulate:** While you work, each Pi turn is captured as a *draft* memory tagged with your project id.
4. **Curate:** Run `/mom-wrap-up` to review drafts and promote worthwhile ones to permanent memories.

Without a project binding, the watcher stays inactive and no memories are captured automatically.

## Changelog (from original)

Forked from [vmarinogg/pi-packages — pi-mom](https://github.com/vmarinogg/pi-packages/tree/main/pi-mom). Changes:

- **Fixed import path** — `@mariozechner/pi-coding-agent` → `@earendil-works/pi-coding-agent` (original was stale and wouldn't load)
- **Auto project binding** — extension creates `.mom-project.yaml` on startup if missing, using the folder basename as the id (no manual `mom project bind` needed)
- **Removed `.mcp.json` dependency** — falls back to `mom serve mcp` directly instead of requiring a config file
- **Updated package metadata** — author, repository, and homepage pointing to this repo

## Related

- [MOM](https://github.com/momhq/mom) — the memory engine
- [Original pi-mom](https://github.com/vmarinogg/pi-packages/tree/main/pi-mom) — upstream by vmarinogg
