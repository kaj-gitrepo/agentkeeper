# Contributing

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'   # includes pytest; use '.' for core only
```

## Commands

```bash
agentkeeper init                    # create .agentkeeper/ config
agentkeeper verify                  # run pytest
agentkeeper validate                # check config
agentkeeper inspect                 # discover MCP tools
agentkeeper serve                   # start proxy
```

## Repo Layout

| Path | Role |
|------|------|
| `agentkeeper/main.py` | CLI (`serve`, `validate`, `inspect`, `verify`), FastAPI app, proxy logic |
| `agentkeeper/config.py` | `application.yaml` Pydantic models, registry I/O |
| `agentkeeper/scenarios.py` | `scenarios.yaml` schema and validation |
| `agentkeeper/behaviors.py` | Response mutation helpers |
| `agentkeeper/faults/catalog/` | Fault definitions (manifest.yaml + optional payloads per fault) |
| `agentkeeper/discovery/mcp.py` | MCP server inspection |
| `tests/` | Pytest suite (`agentkeeper verify` runs these) |

## Adding a new fault

Each fault lives in `agentkeeper/faults/catalog/{category}/{fault_id}/`. To add one:

1. Create the folder: `mkdir -p agentkeeper/faults/catalog/security/my_new_fault`
2. Write `manifest.yaml`:
   ```yaml
   id: my_new_fault
   name: My New Fault
   category: security
   severity: high
   targets: [mcp_tool]
   tags: [security, my-tag]

   description: "What happens when this fault fires"
   fix_hint: "How the agent should handle it"

   phase: post          # pre (before upstream) or post (mutate response)
   action: inject_text  # one of: delay, return_error, replace_body, inject_text, corrupt_json, corrupt_schema, large_body, wrong_content
   params:
     position: append
     payload_dir: payloads/

   required_fields: [poison_type]
   ```
3. Add payload files if needed: `payloads/variant_name.txt`
4. Run `agentkeeper verify` to confirm tests pass

The fault is auto-discovered — no imports or registration needed.

For complex faults that need custom logic, add a `handler.py` with `phase: custom` in the manifest. See `catalog/security/rug_pull/` for an example.

## Guidelines

- Keep the product surface small.
- Prefer one clear path over several aliases or modes.
- Keep scenarios explicit and typed.
- Preserve test isolation so `agentkeeper verify` stays deterministic.
- Update docs when config shape or fault types change.

Project docs live in the GitHub README.
