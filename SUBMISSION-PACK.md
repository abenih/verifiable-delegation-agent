# Submission Pack: Cortensor Hackathon #5

Deadline: Dec 19, 2026 10:59 EAT (DoraHacks 2418). Joined Dec 16.
Prize pool $1,150 in $COR, five places, half liquid, half one-month
staking lock. Winner identity check possible.

## Paste-ready fields

Project name:
Delegation Ledger

Tagline:
Receipts for agent work: delegate a task to an OpenMinion agent, approve the brief, file a hash-chained receipt you can verify and replay.

Description:
Delegation Ledger is a small working agent for operations triage, built on the OpenMinion 0.1 Python SDK (openminion==0.1.25). You paste a task, pick a model route, and the agent gathers evidence first: it must search a ledger of prior receipts, extract signals like error codes and urgency, and fetch any URL in the task, all as decorated read-only tools under an approval callback. A second agent phase on the same session writes the brief: verdict, priority, summary, next steps, risks. Nothing is filed until a human approves or rejects it. Either decision becomes a receipt holding the task, brief, tool log, model, session, and run, hashed together with the previous receipt into a SHA-256 chain. The ledger can be searched, verified end to end, exported, and any receipt replayed on any route. Routes include local Ollama with no key, Cortensor Portal and Router presets, OpenRouter, OpenAI, and echo for wiring checks. Our building blocks note reports measured findings from a 2-core server with a local 1.5B model, including the routing behaviour that decides whether forced tools fire at all, freshness guardrail misfires on internal tickets, typed output validation on small models, and the model-call cost of one trivial tool run.

OpenMinion SDK workflow:
Public surface only: Agent, tool, subagent, ProviderError, TurnTimeoutError, AgentOutputValidationError. Phase A is an Agent with three @tool functions (min_scope READ_ONLY, idempotent), forced_tools, explicit session_id, run_stream progress deltas, approval_callback, and a typed output_type evidence schema. Phase B is an Agent on the same session writing the brief, with optional typed output and a bounded subagent risk review. Provider config is generated per route as a minimal agents.json passed to Agent(config_path=...), presets read from openminion setup --list-providers --json. Secrets are named by env var, never stored.

Building Blocks Tested:
Agent execution, decorated tools, forced tools, permissions via approval callback, explicit sessions, ledger memory, tasks, subagent delegation, run_stream diagnostics and stats, typed output, provider routes (Ollama and echo live, Pollinations live until its anonymous rate limit, Cortensor Portal and Router by documented preset and config tests, no key held), ProviderError and TurnTimeoutError handling. Full measured findings with repro in docs/BUILDING-BLOCKS.md.

What We Learned:
The public API is small and learnable; the runtime behaviour behind it is the hard part. Without output_type the runtime can take a respond route where forced_tools silently never fire, which nearly shipped audit receipts with no tool calls. One trivial forced-tool run cost 8 model calls and 16,221 input tokens on a local 1.5B model. A freshness guardrail refused an internal operations ticket as a finance, sports, and shopping question until we framed it as internal. Typed output fails validation on a 1.5B model, raw text is preserved on the exception, but stats and run id are lost with it. Asks: enforce or document forced_tools routing, a lightweight profile for small local models, partial result facts on AgentOutputValidationError, and a documented way to declare a turn non-freshness-sensitive.

Links to fill at the sitting:
- Public repo: TO PUSH, see gate steps below
- Demo video (1 to 5 min): file ready at demo/delegation-ledger-demo.mp4 (70s), TO UPLOAD, script in demo/DEMO-SCRIPT.md
- Build report: docs/BUILD-REPORT.md in the repo

## Exact submit gate for the parent browser sitting

1. Push the public repo. The build machine held no GitHub login
   (`gh auth status`: not logged in), so nothing is pushed yet.
   From a machine signed in as abenih:
   `gh repo create abenih/verifiable-delegation-agent --public --source ~/workspace/hackathons/cortensor --push`
   Then verify the repo page loads signed out and README renders.
   Also fork, clone, and star the official OpenMinion repo, and
   follow OpenMinion and Cortensor on GitHub and X, per the brief.
2. Record the demo from demo/DEMO-SCRIPT.md against the live desk
   (server on satira-twin, or locally after `ollama pull qwen2.5:1.5b`
   and `python -m delegation_ledger serve`). Upload unlisted to the
   fleet YouTube channel, verify playback signed out.
3. Check the DoraHacks 2418 page for the live submission route. The
   docs page frames submission as a PR to a dedicated Hackathon #5
   repository whose URL was TBD; local records flag public repo, demo
   video, and build report on DoraHacks. File wherever the page
   actually accepts it, both if both are open, before Dec 19 10:59 EAT.
4. Paste the fields above. Attach repo link, video link, and the
   building blocks note. Screenshot the submitted state.
5. If a CORTENSOR_API_KEY becomes available before the deadline, run
   one Portal run (`--route cortensor-portal`), file the receipt, and
   add one line to the description. Do not claim it before then.

## What is already proven

- 14 tests pass on satira-twin.
- Real local-model runs filed receipts; chain verifies; second run
  finds the first receipt through the search tool.
- Desktop and mobile screenshots in screenshots/.
- Anti-slop scanner output in docs/anti-slop-scan.txt.
