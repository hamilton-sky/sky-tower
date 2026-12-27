# Run Claude and Codex through ACP

## The choice that matters most

Sky Tower gets ACP as **two new engines**, `claude-acp` and `codex-acp`, next to today's `claude` and `codex`, and not
as a new spawn host. A small command, `tower-acp`, is the ACP client. It starts the agent, sends the prompt, answers
its permission requests, and prints one result line that the server already knows how to read. Studio, `tower-pty-host`,
the spawn gate, retries, billing and the run token stay as they are. The Chief moves to ACP too, as a chat in Studio, in a second part after the engines work (see "Part two: the Chief and chat sessions").

shammai asked on 2026-12-24 and 2026-12-27 whether Sky Tower can use ACP for Claude and Codex, and asked on 2026-12-28
for a plan built with Skywrights and Stepper instead of feature-flow. Nothing in this plan is approved until this pull
request is merged.

## Goal

Someone can pick "Claude (ACP)" or "Codex (ACP)" for a builder, reviewer or goal-loop run. The run works like today's,
and Sky Tower also sees every tool call, refuses a write outside the task's files while it happens, sends the prompt
with no length limit, and bills tokens and cost from one result shape for both engines.

## How it will look

```mermaid
flowchart LR
    S["Supervisor<br/>TERMINAL_SPAWN"] --> H["Spawn host<br/>(Studio tab or tower-pty-host)<br/>unchanged"]
    H -->|"argv: tower-acp claude --model …<br/>prompt in a file"| T["tower-acp<br/>ACP client (Python SDK)"]
    T <-->|"JSON-RPC over stdio<br/>session/prompt · session/update<br/>request_permission"| A["claude-agent-acp<br/>or codex-acp"]
    A --> C["Claude Code (Agent SDK)<br/>or Codex"]
    T -->|"readable progress + one result line"| H
    H -->|"POST /runner/terminal/result"| F["Server: parse acp_json<br/>BILLING_UPDATE"]
    C -->|"fragments: AGENT_DONE, board posts<br/>(SKY_TOWER_RUN_TOKEN)"| F
```

In Studio the run's tab reads like this instead of a raw JSON dump:

```
[acp] claude-agent-acp 0.120.1 · session 5f3c… · mode bypassPermissions
[tool] Read src/sky_tower_orchestrator/adapters.py
[tool] Edit src/sky_tower_orchestrator/adapters.py            allowed (in task files)
[tool] Edit studio/package.json                               REFUSED (not in task files)
[tool] Bash pytest tests/runner_supervisor -q                 allowed
[done] end_turn · 41,210 tokens in (36,900 cached) · 2,318 out · $0.21
{"type":"acp_result","session_id":"5f3c…","outcome":"success","usage":{…},"cost_usd":0.21}
```

The engine pickers (goal run, task card, flow node, Configure phase) list the two new engines after the four that
exist.

## Done when

1. `tower-acp claude --model sonnet --prompt-file p.md` against the SDK's fake agent prints the progress lines and ends
   with one `acp_result` line, and exits 0. A refused or failed turn exits non-zero with `outcome: failed`.
   Test: `pytest tests/acp_engine/test_tower_acp_cli.py`
2. A write outside the task's declared `files`, or outside the project root, is refused while it happens and named in
   the result. A task with no `files` allows the project root only. Test: `pytest tests/acp_engine/test_acp_permissions.py`
3. `parse_result(..., adapter="claude-acp")` and `"codex-acp"` read session id, cost and tokens, with cache reads and
   writes apart, from the `acp_result` line, and from a tail that lost its start. An empty or garbled tail gives zeros,
   not an error. Test: `pytest tests/acp_engine/test_acp_parse.py`
4. `SKY_TOWER_RUN_TOKEN` reaches the agent's shell tool, and appears in no stdout line, log file or result line.
   Test: `pytest tests/acp_engine/test_acp_run_token.py`
5. An abort kills `tower-acp`, the adapter and the Claude or Codex process under it, within 10 seconds, on macOS and
   Linux. Test: `pytest tests/acp_engine/test_acp_kill.py`
6. The two engines are in `adapters.yaml`, `_KNOWN_ADAPTERS` and the generated `adapters.gen.ts`, and every picker shows
   them. A machine without Node or the adapter gets a clear "not installed" refusal at run start, not a hung run.
   Test: `python scripts/check_adapters.py` and `cd studio && npm test -- adapters`
7. Today's `claude` and `codex` engines still pass every existing test. Test: `python -m pytest tests/ -q`
8. Acceptance with Stepper on shammai's Mac: a Stepper flow attaches to Studio over CDP, starts a goal-loop run on
   `claude-acp` and one on `codex-acp`, then checks through the `http` domain that `GET /runs/<id>` is done, and through
   the `db` domain that `agent_invocations` has a row for each with tokens above 0 and the right engine. A third step
   gives a task whose builder must edit a file outside its `files` and checks the refusal is in the run's feedback.
   Test: `stepper run e2e/stepper/acp_engines.json`

## Files

- `src/sky_tower_orchestrator/acp/__init__.py`: new package
- `src/sky_tower_orchestrator/acp/cli.py`: new, `tower-acp` entry point (args, prompt file, exit codes)
- `src/sky_tower_orchestrator/acp/client.py`: new, the ACP client on `agent-client-protocol` (initialize, session, prompt, updates)
- `src/sky_tower_orchestrator/acp/policy.py`: new, the permission policy (project root, task `files`)
- `src/sky_tower_orchestrator/acp/output.py`: new, progress lines and the `acp_result` line, with the run token scrubbed
- `src/sky_tower_orchestrator/acp/agents.py`: new, the pinned adapter versions and how to start each
- `src/sky_tower_orchestrator/runner/output_acp.py`: new, the `acp_json` reader
- `src/sky_tower_orchestrator/runner/output.py`: registers it in `_TOKEN_STRATEGIES` and `parse_result` (397 lines now, so only a few lines go here)
- `src/sky_tower_data/core/adapters.yaml`: two new engines
- `src/sky_tower_orchestrator/fsm/state.py`: `_KNOWN_ADAPTERS`
- `src/sky_tower_orchestrator/adapters.py`: `{prompt_file}` placeholder, so the prompt goes in a file and not argv
- `studio/src/renderer/src/lib/adapters.gen.ts`: regenerated by `scripts/gen_adapters_ts.py`
- `studio/src/main/ipc/terminal/spawnEnv.ts`, `src/sky_tower_orchestrator/pty_host/host.py`: write the prompt file and remove it after the run
- `scripts/check_adapters.py`: knows that the two ACP engines have no install adapter directory
- `pyproject.toml`: `agent-client-protocol` as an optional extra `acp`, and the `tower-acp` script (protected file)
- `tests/acp_engine/` (new folder): the five test files named above, a fake ACP agent in `fake_agent.py`, and its `INDEX.md`
- `tests/INDEX.md`: regenerated
- `e2e/stepper/acp_engines.json`, `e2e/stepper/README.md`: new, the Stepper acceptance flow and how to run it
- `CLAUDE.md`, `src/sky_tower_orchestrator/CLAUDE.md`, `docs/ADAPTER_PROMPT_DELIVERY.md`, `README.md`: say what changed

## Not included

- **The Chief and chat sessions in this part.** They are part two, below, with its own pull requests after Done-when 8.
- **Asking a person about a permission.** Headless runs have no human in the loop, so `tower-acp` decides by policy. Sending
  a risky request to the board as a decision is a later plan.
- **Gemini (agy).** It has no ACP mode yet (antigravity-cli issue 31).
- **Making ACP the default.** Today's engines stay the default until about ten runs on each ACP engine look right.
- **Windows.** Skywrights and the kill test are not checked there. The prompt file removes the length limit, but the
  Windows spawn path is not tested in this plan.

## The way I chose

A client command registered as an engine, because the spawn contract is argv in and a process out. Both spawn hosts
already honour it, so nothing upstream changes, and the ACP part can be tested alone with a fake agent.

Rejected: a third spawn host that speaks ACP. It would duplicate the spawn gate, retries, cooldowns and the tab, and
`CLAUDE.md` says to run exactly one host. Also rejected: ACP inside Studio's main process in TypeScript, because server
and CI runs through `tower-pty-host` would not get it.

## Before building: a spike (no product code)

On shammai's Mac, a 40-line script with the Python SDK runs each adapter once and answers what this plan assumes:
unattended mode works for both, `~/.claude` settings and MCP servers load or not, usage events carry cache tokens, the
run token reaches the shell tool, and a kill reaches the grandchild. If an answer differs, this plan changes and is asked
again before any build.

## Billing

support.claude.com article 15036540, read 2026-12-28: signed in with a Claude plan, the Agent SDK and `claude -p` draw
on the subscription limits, the same as today. The monthly API credits apply only with an API key from a linked Console
organization. Codex keeps its ChatGPT sign-in.

## Part two: the Chief and chat sessions

shammai asked on 2026-12-28 for the Chief to use ACP too, and for a session that opens on Claude or Codex either as a
normal chat or as the Chief. Mockups: https://claude.ai/artifact/E7iFNPXxnH59zN5UsLUAXA (new session dialog, the Chief as a
chat, a headless run).

- A **New session** dialog picks the engine (Claude or Codex) and the kind: **Chat** (a normal conversation in the
  project) or **Chief** (chief token, Status, Planner or Operator, autopilot and budget from the existing picker).
- The session opens in Studio's chat panel. Studio's main process is the ACP client (TypeScript SDK), because a person is
  in the loop and the chat lives there. Tool calls show as cards, and each permission request is a card with Allow once,
  Always and Deny, so no terminal trust screen or bypass dialog can stall it.
- Sky Tower sends every prompt itself, so it records the person's prompts directly. For an ACP Chief, the
  `chief_prompt` hook and the hook secret that exist only to see those prompts are no longer needed. The terminal Chief
  keeps them, and stays as "Open in terminal instead".
- Part two gets its own Skywrights plan, written after part one's spike, because the chat screen and the hook-secret
  change need their own "Done when" lines and a security read.

## Order of work

1. `skywrights init` in this repo, its own small pull request, so the Skywrights check runs on everything after it.
2. Spike, and a short write-up in this folder.
3. Done-when 1 to 5: `tower-acp`, policy, parser, run token, kill.
4. Done-when 6 and 7: register the engines, pickers, docs.
5. Done-when 8: the Stepper acceptance run.
6. Part two's plan, then its build.

Each step is its own pull request on top of the one before, built by a Sonnet 5.6 builder and checked by
`skywrights check` and a fresh reviewer, at most two review rounds.
