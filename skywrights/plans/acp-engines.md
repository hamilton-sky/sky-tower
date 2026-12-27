# Phase 2: an ACP agent host, and workflow nodes on Claude and Codex through it

## The choice that matters most

Sky Tower gets **one long-lived agent host**, `tower-agent-host`, that is the ACP client for every agent session. It is
not a one-shot command per spawn. A session can then be watched live, steered, resumed and stopped, which the later
phases need (the Chief as a chat, the Chief spawning single agents, the live floor view). In this phase the host only
runs workflow nodes on two new engines, `claude-acp` and `codex-acp`. Today's `claude` and `codex` engines, Studio's
terminal tabs and the terminal Chief stay as they are.

shammai asked on 2026-12-24 and 2026-12-27 whether Sky Tower can use ACP for Claude and Codex, asked on 2026-12-28 for
the whole system: one always-open Chief chat that runs headless workflows (controllable at any point) and spawns and
controls interactive agents, like Claude Code agent teams or Kiro Crew; every agent works through the blackboard and
its outcome lands on the board. Design and phases:
https://claude.ai/artifact/73et18YDfyraLP2oqKmXDy. Screens: https://claude.ai/artifact/E7iFNPXxnH59zN5UsLUAXA. The blackboard rule (shammai, 2026-12-28): each agent does its job and posts
its outcome on the board, agents never address each other, and only the orchestrator talks to agents. The board
notifies the orchestrator, which wakes or spawns the agent that picks the outcome up. The orchestrator is the automatic
controller (FSM and question router) for routine handoffs plus the Chief for judgment calls. This
file is phase 2 of six. Nothing here is approved until this pull request is merged.

## Goal

A workflow node (planner, builder, reviewer, tester, goal-loop task) can run on `claude-acp` or `codex-acp`. It works
like today's run, and Sky Tower also sees every tool call as it happens, refuses a write outside the task's files while
it happens, sends the prompt with no length limit, and bills tokens and cost from one result shape for both engines.

## How it works

1. The supervisor emits `TERMINAL_SPAWN` as today. A spawn whose engine ends in `-acp` is claimed by the agent host;
   Studio and `tower-pty-host` leave it alone.
2. The host starts the pinned adapter (`claude-agent-acp` or `codex-acp`) in its own process group, opens a session in
   the project root with the model and an unattended mode, and sends the prompt over ACP.
3. Every message, tool call, plan and usage update goes to the server as an event on the run, so Studio's run tab and
   later the floor view show it live.
4. The host answers each permission request by rule: inside the task's `files` yes, outside them or outside the root no.
   A refusal is named in the result and goes back as feedback.
5. At the end the host posts the result to `POST /runner/terminal/result` like any spawn (session id, cost, tokens with
   the cache split, outcome), and the agent's own `AGENT_DONE` stays the semantic result.

## Done when

1. Against the SDK's fake agent, the host runs a session to the end and posts one result with outcome, usage and session
   id. A refused or failed turn posts `outcome: failed`. Test: `pytest tests/acp_engine/test_agent_host_session.py`
2. A write outside the task's `files`, or outside the root, is refused while it happens and named in the result. A task
   with no `files` allows the root only. Test: `pytest tests/acp_engine/test_acp_permissions.py`
3. The result parser reads cost and tokens, cache reads and writes apart, for both engines. An empty or garbled result
   gives zeros, not an error. Test: `pytest tests/acp_engine/test_acp_parse.py`
4. `SKY_TOWER_RUN_TOKEN` reaches the agent's shell tool and appears in no event, log line or result.
   Test: `pytest tests/acp_engine/test_acp_run_token.py`
5. An abort stops the session and kills the adapter and the Claude or Codex process under it within 10 seconds, on macOS
   and Linux. A host restart marks its open sessions failed instead of leaving runs waiting.
   Test: `pytest tests/acp_engine/test_acp_kill.py`
6. Only the agent host claims `-acp` spawns, and only Studio or `tower-pty-host` claims the rest. With no agent host
   running, an `-acp` run fails at start with a clear message. Test: `pytest tests/acp_engine/test_spawn_routing.py`
7. The engines are in `adapters.yaml`, `_KNOWN_ADAPTERS` and the generated `adapters.gen.ts`, and the pickers show them.
   Test: `python scripts/check_adapters.py` and `cd studio && npm test -- adapters`
8. Today's engines pass every existing test. Test: `python -m pytest tests/ -q`
9. Stepper on shammai's Mac: a flow attaches to Studio over CDP, starts a goal-loop run on each ACP engine, checks
   through `http` that `GET /runs/<id>` is done and through `db` that `agent_invocations` has a row for each with tokens
   above 0, and checks that a task told to edit a file outside its `files` shows the refusal in its feedback.
   Test: `stepper run e2e/stepper/acp_engines.json`

## Files

- `src/sky_tower_orchestrator/agent_host/__init__.py`, `cli.py`: new, the `tower-agent-host` entry point
- `src/sky_tower_orchestrator/agent_host/host.py`: new, subscribes to the server and claims `-acp` spawns (same pattern as `pty_host/host.py`)
- `src/sky_tower_orchestrator/agent_host/session.py`: new, one ACP session on `agent-client-protocol`
- `src/sky_tower_orchestrator/agent_host/policy.py`: new, the permission rules
- `src/sky_tower_orchestrator/agent_host/events.py`: new, session updates to run events, run token scrubbed
- `src/sky_tower_orchestrator/agent_host/agents.py`: new, pinned adapter versions and how to start each
- `src/sky_tower_orchestrator/pty_host/host.py`, `studio/src/main/ipc/terminal.ts`: skip `-acp` spawns
- `src/sky_tower_orchestrator/runner/output_acp.py`: new, the result reader
- `src/sky_tower_orchestrator/runner/output.py`: registers it in `_TOKEN_STRATEGIES` and `parse_result` (397 lines, only a few added)
- `src/sky_tower_orchestrator/http_server/blueprints/runner/acp_events.py`: new, receives the host's live events for a run
- `src/sky_tower_data/core/adapters.yaml`, `src/sky_tower_orchestrator/fsm/state.py`: the two engines
- `studio/src/renderer/src/lib/adapters.gen.ts`: regenerated by `scripts/gen_adapters_ts.py`
- `scripts/check_adapters.py`: the ACP engines have no install adapter directory
- `pyproject.toml`: optional extra `acp` with `agent-client-protocol`, and the `tower-agent-host` script (protected file)
- `tests/acp_engine/`: new folder with the six test files above, `fake_agent.py` and its `INDEX.md`; `tests/INDEX.md` regenerated
- `e2e/stepper/acp_engines.json`, `e2e/stepper/README.md`: new, the Stepper acceptance flow
- `CLAUDE.md`, `src/sky_tower_orchestrator/CLAUDE.md`, `docs/ADAPTER_PROMPT_DELIVERY.md`, `README.md`: say what changed

## Not included

- **Board tools over ACP** (phase 3). Agents keep today's fragments and curl with the run token.
- **The Chief as a chat** (phase 4), **the Chief spawning and steering single agents** (phase 5), **the floor view** (phase 6).
- **Asking a person about a permission.** Workflow nodes have no human in the loop.
- **Gemini (agy).** No ACP mode yet (antigravity-cli issue 31).
- **Making ACP the default.** Today's engines stay the default until about ten runs on each ACP engine look right.
- **Windows.** Not tested in this phase.

## The way I chose

A long-lived host that claims spawns, like `tower-pty-host`, because later phases need sessions that live past one
prompt (steering, resume, a chat), and because one process that owns sessions lets Studio, the browser and a phone all
just watch, as Microsoft's Agent Host Protocol does over ACP.

Rejected: a one-shot `tower-acp` command per spawn (this plan's first draft). It is simpler for this phase but every
later phase would replace it. Also rejected: ACP inside Studio's main process, because server and CI runs would not get it.

## Before building: phase 1, a spike (no product code)

On shammai's Mac, a short script with the Python SDK runs each adapter once and answers what this plan assumes:
unattended mode works for both, `~/.claude` settings and MCP servers load or not, usage events carry cache tokens, the
run token reaches the shell tool, steering and resume work, and a kill reaches the grandchild. If an answer differs,
this plan changes and is asked again before any build.

## Billing

support.claude.com article 15036540, read 2026-12-28: signed in with a Claude plan, the Agent SDK and `claude -p` draw
on the subscription limits, the same as today. Codex keeps its ChatGPT sign-in.

## Order of work

1. `skywrights init` in this repo, its own small pull request.
2. The spike and a short write-up in this folder.
3. Done-when 1 to 6: the host, sessions, rules, parser, run token, kill, routing.
4. Done-when 7 and 8: engines, pickers, docs.
5. Done-when 9: the Stepper acceptance run.

Each step is its own pull request on top of the one before, built by a Sonnet 5.6 builder and checked by
`skywrights check` and a fresh reviewer, at most two review rounds.
