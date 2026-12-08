# Using Heystack with an AI agent or a script

Heystack has an API and a command line tool that an AI coding agent (or any script) can use to see what is going on
and to deploy a branch to your own machine, without ever getting your password or the power to change your setup.

## What you can give an agent

An access token has one of three levels. Create it in **Settings, API tokens** (`/settings?tab=tokens`) and choose the smallest
level that does the job:

| Level | Can | Cannot |
|---|---|---|
| **Read only** | Look at everything: projects, git state, releases, status, whether each deployment step passed, ask a question | Change anything, start anything. See what a deployment printed or the commands of script steps (see *Extra permissions*) |
| **Read and deploy** | Also start a deployment (or a pull) and refresh checks, for projects that allow it | Change settings, steps or secrets; force-resync, roll back, create tokens |
| **Full access** | Everything you can do | (this is for your own command line, not for an agent) |

### Extra permissions

Under the level you can switch on extra permissions, one by one. They are for an agent that needs to do a little more
than deploy, without handing it full access. **Full access already includes all of them**, and a token made without
extras can do exactly what it could before.

| Permission | Lets the token | Careful |
|---|---|---|
| **Edit projects** (`projects:write`) | Create and change projects, including their folder on this machine, and their stacks, ports and hosting links | It cannot delete a project, and it cannot change whether tokens may deploy a project (that stays your decision) |
| **Edit runbook steps (shell access)** (`runbook:write`) | Add, change, delete and reorder the steps a deployment runs, change a repository's address, and connect, change or disconnect a repository's Git Sync | **A script step is a shell command that runs on your machine.** A token with this can run any command there. Give it only to a tool you would trust with a login on that machine |
| **See deployment output and script commands** (`logs:read`) | Read what each deployment step printed (`stdout`, `stderr`) and the commands of script steps | Build output can contain secrets. Without it, a token still sees whether each step passed, how long it took and its exit code |
| **Run saved commands (on this machine)** (`commands:run`) | Run the commands you saved in **Settings, Commands** against a project, through the API or MCP, and follow them to the end | **A saved command runs on your machine**, as the user Heystack runs as. Only saved commands: the agent cannot send its own shell text. A command saved with *Ask before running* is refused unless the token has full access. Off by default |

A token without `logs:read` gets runs and steps with the output and commands left out. Before this permission existed,
**Read only** and **Read and deploy** tokens could see them: if an agent needs the output, create a new token with **See
deployment output and script commands** ticked and replace the old one.

A token with deploy access can deploy a project only after you have allowed it, because a deployment runs the
project's runbook, which runs commands on your machine:

- for one project: open the project, **Settings** tab, **Access tokens may deploy this project**, choose *Allow*; or
- for every project: **Settings, General, Agent access**, choose *Every project, except those that forbid it*.

A refused request answers `403` with a sentence that says what to change.

## Set it up (five minutes)

1. In Heystack, **Settings, API tokens** (`/settings?tab=tokens`), create a token named for the agent, level **Read and deploy**. Copy it now; it
   is shown once.
2. Allow the project as described above.
3. Give the agent two things: the address of your Heystack API (for example `https://heystack-api.example.com`, or
   `http://localhost:3001` on the same machine) and the token. Keep the token out of the code: put it in an
   environment variable.

```
export HEYSTACK=http://localhost:3001      # your Heystack API address
export TOKEN=hsk_...                       # the token you just created
```

## The loop, with curl

Every answer is JSON shaped `{ "data": ..., "error": null, "meta": ... }`; on a problem `data` is `null` and `error`
says what is wrong.

**1. Which projects are there, and what is deployed where?**

```
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/projects
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/git-status
```

Each project has `gitSyncConfigs`: one entry per repository that deploys to this machine, with its `id`,
`watchBranch` and whether it is `enabled`. The `id` is what you deploy.

**2. Deploy it** (the call waits until the deployment has finished, which can take minutes):

```
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}' \
  $HEYSTACK/runbook/CONFIG_ID/deploy
```

The answer is `{ "success": true|false, "output": "...", "error": "...", "deploymentRunId": "..." }`.

**3. Read what happened**, step by step (each step's output too, if the token has *See deployment output and script commands*):

```
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/runbook/runs/RUN_ID
curl -s -H "Authorization: Bearer $TOKEN" "$HEYSTACK/runbook/runs/recent?limit=5"
```

A run has a `status` (`QUEUED`, `RUNNING`, `SUCCESS`, `FAILED`, `SKIPPED`), the commit, a `note` when it did not run
as asked, and `stepRuns` with each step's status, duration, `stdout` and `stderr`. If the project has an HTTP check
step (the page must answer with the right status and text), a failing check is the step that says so.

**4. Ask whether it is up**: `GET /status/overview` (uptime and incidents) and `GET /health/summary` (what needs
attention).

The full list of routes an agent needs, with what each one needs, is at `GET $HEYSTACK/openapi.json` (OpenAPI 3.1).

## The public API (`/api/v1`)

A calmer, versioned alternative to the routes above for runs. It needs sign-in to be switched on (`HEYSTACK_AUTH=on`, see
the installation guide); otherwise `/api/v1` answers `404` and the log says why. Every answer is
`{ "data": ..., "error": null, "meta": ... }`; when something is wrong `error` is one sentence and a rejected input
lists its problems in `meta.issues`. Ids are opaque strings: copy them, do not parse them.

```
# runs of one project that failed, newest first (read access is enough)
curl -s -H "Authorization: Bearer $TOKEN" "$HEYSTACK/api/v1/runs?projectId=PROJECT_ID&status=FAILED&pageSize=5"

# one run with how each step went (no output)
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/runs/RUN_ID

# what the steps printed: needs the "See deployment output and script commands" permission
curl -s -H "Authorization: Bearer $TOKEN" "$HEYSTACK/api/v1/runs/RUN_ID/logs?tail=40"
curl -s -H "Authorization: Bearer $TOKEN" "$HEYSTACK/api/v1/runs/RUN_ID/logs?stepId=STEP_ID"

# is the machine fit for heavy work? status is ok, warning, critical or unknown (read access is enough)
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/host/health

# start a run of a runbook (deploy access, and the project must allow it); send {}
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}' \
  $HEYSTACK/api/v1/runbooks/RUNBOOK_ID/runs
```

A **runbook** is what deploys one repository of a project: its id is `gitSyncConfigs[].id` in `GET /projects`. Starting a
run answers `202` at once, for example `{ "runId": "...", "outcome": "started", "statusUrl": "/api/v1/runs/..." }`;
poll `statusUrl` until `status` is `SUCCESS`, `FAILED` or `SKIPPED`. `outcome` says how it was queued: `started`,
`waiting` (another run of the same folder is going; yours follows) or `replaced-waiting` (a run that was still waiting
was replaced by yours and ended `SKIPPED`). Only the newest waiting request runs, exactly as for pushes. A runbook with
no steps still gives you a run (it is a plain `git pull`).

### Projects and runbooks

```
# find a project and the runbook to start (needs read access)
curl -s -H "Authorization: Bearer $TOKEN" "$HEYSTACK/api/v1/projects?q=myapp"
# -> data[0].runbooks = [{ "id": "RUNBOOK_ID", "repository": "...", "watchBranch": "dev", "enabled": true, "stepCount": 4 }]

# the steps of that runbook, in order
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/runbooks/RUNBOOK_ID

# what Heystack would suggest for it (install, build, migrate, restart, health check), with a reason each; writes nothing.
# The health check uses the project's own address (another runbook's check, a checked address, or its first port); a project
# with no port gets none, and "notes" says so. A script step's command is included only with "See deployment output and script commands".
curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/runbooks/RUNBOOK_ID/suggested-steps

# change a project (needs the "Edit projects" permission); send only what changes, null clears a field
curl -s -X PATCH -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"description":"New text","pinned":true}' $HEYSTACK/api/v1/projects/PROJECT_ID

# add a health check last, move steps, remove one (needs "Edit runbook steps (shell access)")
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"type":"HEALTH_CHECK","label":"Site answers","healthCheckUrl":"http://localhost:3000/health"}' \
  $HEYSTACK/api/v1/runbooks/RUNBOOK_ID/steps
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"steps":["STEP_ID_2","STEP_ID_1","STEP_ID_3"]}' $HEYSTACK/api/v1/runbooks/RUNBOOK_ID/steps/order
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/runbooks/RUNBOOK_ID/steps/STEP_ID
```

Mind these:

- **Editing steps is shell access.** A `SCRIPT` step is a command that runs on your machine when the runbook runs.
  Give **Edit runbook steps** only to an agent you trust like a person with a login there.
- A token without **See deployment output and script commands** sees the steps but not their commands, also in the
  answer to a call that changed them.
- Send only the fields you know: an unknown field is
  a `400`, so a typo does not silently do nothing. Put facts in their own fields, not in `notes`: the folder in `sourcePath`, then the whole lists of stacks, ports, repositories and hosting with `set_project_*` (read the project first, send the full list and its `versions` token as `expected`; an empty list removes everything). `PUT .../steps/order` needs every step id exactly once.
- A runbook's `enabled` only says whether a push or polling starts a run by itself. You can start a run of a switched-off
  runbook, just as the **Deploy Now** button can.
- Whether tokens may deploy a project (`allowAgentDeploy`) cannot be changed by an agent token, even one that can edit
  projects: that stays your decision.

If the run belongs to Heystack itself, it restarts Heystack while it runs. The `202` has already been sent and the run
id still works afterwards, so keep polling and ignore a few failed requests. The run list shows who started a run:
`trigger` is `API` and `triggeredBy` the token's name.

Paging: `page` from 1 and `pageSize` from 1 to 100 (default 20); `meta` gives `total`, `page`, `pageSize` and `pages`.
A value outside the limits is a `400`.

## Claude Code and other MCP clients (`/mcp`)

Heystack speaks the Model Context Protocol, so an agent can use it as a set of tools instead of writing `curl` calls.
It needs sign-in to be switched on (`HEYSTACK_AUTH=on`); otherwise `/mcp` answers `404` and the log says why.

```
claude mcp add --transport http heystack https://heystack.example.com/mcp \
  --header "Authorization: Bearer hsk_..."
```

Use the address Heystack answers at (`http://localhost:3001` on the same machine) and a token from **Settings,
Account**. Check with `claude mcp list`, or ask the agent "which Heystack tools do you have?".

**The agent only sees what its token allows.** Create the token for the job:

| The agent should | Token | Tools it gets |
|---|---|---|
| Look at projects, runbooks and runs | **Read only** | `list_projects`, `get_project`, `get_runbook`, `suggest_runbook_steps`, `get_run`, `list_runs`, `get_served_url`, `get_host_health`, `list_host_processes`, `list_host_events`, `list_host_alerts`, `get_host_metrics`, `get_host_timeline` |
| Ship a branch and see why it failed | **Read and deploy** + *See deployment output and script commands* | the above, `deploy_and_verify`, `start_run`, `get_run_logs` |
| Also start, stop or restart a project's processes (for example to save memory), and save pm2's list | **Read and deploy** | `start_project`, `stop_project`, `restart_project`, `save_pm2_list` |
| Also keep project records up to date | add *Edit projects* | `create_project`, `update_project`, `set_project_stacks`, `set_project_ports`, `set_project_hosting` (and `set_project_repositories` with *Edit runbook steps*) |
| Also change what a deployment runs, and connect Git Sync | add *Edit runbook steps (shell access)* | `get_git_sync` (read), `connect_git_sync`, `update_git_sync`, `disconnect_git_sync`, `set_runbook_steps`, `add_runbook_step`, `update_runbook_step`, `delete_runbook_step`, `reorder_runbook_steps` |
| Also run your saved commands (tests, a cache clear, a log rotation) | add *Run saved commands (on this machine)*, and *See deployment output* to read what they printed | `list_commands` and `get_command_run` (read, every token has them), `run_command` |

**Make the agent ask before it changes anything.** Every tool that changes something should be set to *ask* in your agent's
permission settings, so you see each call before it runs: `start_run`, `deploy_and_verify`, `start_project`, `stop_project`, `restart_project`, `save_pm2_list`,
`create_project`, `update_project`, `set_project_stacks`, `set_project_ports`, `set_project_hosting`, `set_project_repositories`, `connect_git_sync`, `update_git_sync`, `disconnect_git_sync`, `set_runbook_steps`, `add_runbook_step`, `update_runbook_step`, `delete_runbook_step`, `reorder_runbook_steps`, `run_command`.
In Claude Code, with the server added as `heystack`, that is in `.claude/settings.json`:

```json
{ "permissions": { "ask": ["mcp__heystack__start_run", "mcp__heystack__deploy_and_verify", "mcp__heystack__start_project", "mcp__heystack__stop_project", "mcp__heystack__restart_project", "mcp__heystack__save_pm2_list", "mcp__heystack__create_project", "mcp__heystack__update_project", "mcp__heystack__set_project_stacks", "mcp__heystack__set_project_ports", "mcp__heystack__set_project_hosting", "mcp__heystack__set_project_repositories", "mcp__heystack__connect_git_sync", "mcp__heystack__update_git_sync", "mcp__heystack__disconnect_git_sync", "mcp__heystack__set_runbook_steps", "mcp__heystack__add_runbook_step", "mcp__heystack__update_runbook_step", "mcp__heystack__delete_runbook_step", "mcp__heystack__reorder_runbook_steps", "mcp__heystack__run_command"] } }
```

**Stopping a project** (`stop_project`) is on purpose and not downtime: it shows *Stopped (manual)* with your note and the
token's name, sends no alert, and `start_project` brings it back (it shows Running once its checks pass). A project that is
not served on this machine (hosted elsewhere, no local copy) is refused with a sentence; `process` limits the call to one pm2
process. A project whose runbooks name no process is controlled through the pm2 programs matched to it by folder or port
(`runtime.inferred` in `get_project`), with the same permission. All three need the project to allow deploying with a token, like `start_run`. `runtime.by` says who put a project
in its state (your token's name, `external` for a start or stop outside Heystack, `pm2` when pm2 or the machine restarted)
and `runtime.via` which Heystack feature did it (`mcp` for these tools). Heystack never stops a program it did not start: one
started by hand with pm2 is adopted (Running, `by: "external"`); do not stop it to "fix" that.

The last row is **shell access** to your machine: a script step is a command Heystack runs there. Give it only to an
agent you would trust with a login. Deploying still needs the project to allow it (**Settings** tab of the project, or
**Settings, General, Agent access**), and whether tokens may deploy a project is never something an agent can change.

**Setup advice.** `get_host_health` (and `GET /api/v1/host/health`) also has a `setup` list: a line each for how the machine is set up in a way that makes a freeze or a blind spot likely (no swap or zram, no access to the journal, cloudflared without metrics, low free space for Heystack's data, many dev apps running), with what to do. It is low severity and never changes `status`; mention it to the person when it is relevant. You cannot fix it from here (the commands are for the owner to run), and a check the owner dismissed is not listed.

**Where is a branch served?** `get_served_url` (or `GET /api/v1/projects/{projectId}/served?branch=dev`) gives the address to open. Each entry in `entries` has a `url`, a `kind` (`local-dev`: the branch Heystack deploys and serves on this machine; `production`: a site hosted on Vercel or GitHub Pages), the `branch`, the `commit` currently served (the last successful deployment, a full SHA) and `runtime` (RUNNING, STOPPED, DOWN, STARTING, DEPLOYING or NOT_SERVED, with a reason; empty for a hosted site). A stopped project still gives its url, with state STOPPED and `howToServe` (`start_project`); a down one points at `get_run_logs`. `behindHead` appears, with both SHAs, when the served commit is not the branch head Git Sync last fetched: the newest commit is not deployed yet, and `start_run` deploys it. Leave `branch` out to list every address of the project. When nothing is served the answer is not an error: `served` is false and `notServed.howToServe` says what to do (for example `start_run` on the runbook). It asks GitHub for nothing, so `commit` is what was deployed, not necessarily what is on GitHub. Per-branch previews and waking a sleeping project do not exist yet.

**Check the machine first.** `get_host_health` (or `GET /api/v1/host/health`) says whether the machine is fit for heavy work. `ok`: go ahead. `warning`: use less parallelism (fewer workers, one build at a time) or wait a few minutes and ask again. `critical`: do not start heavy work; wait, ask again in a minute or two and tell the person if it does not clear. `unknown`: health cannot be measured on this machine (a container, host metrics switched off, or nothing sampled yet); proceed normally. `start_run` also answers with a short `host` line, so a deployment never starts blind. `alerts` in the answer lists what Heystack is warning about right now (low memory, memory pressure, a hung task, SD card errors, a flapping network link...), when it started and, for memory, the biggest processes at that moment; an alert keeps the status up until it has cleared.

**See what happened.** `list_host_events` lists what the machine recorded in a window (`range` such as `24h`, or `from` and `to` as ISO times): network link changes, watchdog resets, hung tasks, SD card errors, out-of-memory kills, memory pressure, disk I/O errors, filesystems remounted read-only, thermal throttling, bursts of Cloudflare tunnel reconnects (`tunnel_reconnects`), failed requests through the tunnel (`tunnel_probe_failed`) and boots, with counts and a severity each (as the owner set it). `list_host_alerts` lists the early-warning alerts, active and cleared. Both say in `unavailable` what could not be read: an empty list then means "not measured", not "nothing happened". Events at the same time are not proof that one caused the other.

**See what happened, in order.** `get_host_timeline` with `from` and `to` (ISO times in UTC, up to 30 days apart) merges the gaps in sampling, the excursions (memory, disk, heat), the events, the alerts and the deployments that were running into one list in time order, each with a sentence and a `link` to the Host page at that moment; a deployment's `data.runId` is what `get_run` takes. Start here for "what happened at 7 pm?" or "why did it freeze?", then look closer with `get_host_metrics`. A gap means the host was likely unresponsive or down (or Heystack was not running), not that nothing happened; its `data.cause` says which: `heystack_restart` (Heystack itself restarted, a deploy or a restart, and the host was likely fine), `host_restart` (the machine restarted) or `unknown`. An excursion lists what `coincidedWith` it, ranked by overlap (a deployment step, a pm2 restart, an out-of-memory kill that names a program, marked `direct`): say "coincided with", never "caused", unless it is direct.

**See the numbers.** `get_host_metrics` summarises what the sampler recorded: name up to six `series` (for example `memAvailableBytes`, `psiMemSome`, `swapUsedBytes`, `tempC`; per device `busyPct`, `readAwaitMs`, `rxErrorsPerSec`) and a window (`range` such as `24h`, or `from` and `to`). Each answer has min, avg, max, last, when the peak was, a trend, and `missing` and `longestGap` where nothing was recorded (a gap means the sampler was not running or the machine was stuck, not that the value was zero). Read the summary first. A wrong series name is refused with the list of valid names.

**See what is using the memory.** `list_host_processes` (or `GET /api/v1/host/processes?top=20&range=24h`) lists the programs that use the machine's memory, biggest first: pm2 apps by name and the project they belong to (not just "node"), VS Code server, Claude Code and what it started, browsers, PostgreSQL, Docker and system processes. Names and numbers only, never command lines or paths, and nothing is stopped: you cannot stop a program from here, so tell the user what you found. `pssMb` (shared memory split between the processes sharing it) is the figure to compare; `trend.growing` is true when a program's memory mostly keeps rising over the range, which is how to spot a leak; `suspect` says why something may be left over (its folder is gone, an orphaned browser or test worker). Call it when `get_host_health` says warning or critical because of memory.

**A deploy can finish "deployed, but not healthy".** A runbook can have post-deploy readiness and smoke checks (HTTP only). When the steps worked but the app then fails one, the run's `status` is `DEPLOYED_UNHEALTHY` (not `SUCCESS`, and not `FAILED`: the code is out, the app is not answering as expected). `get_run` (and `GET /api/v1/runs/{runId}`) then has `checks`: every check with its `status` (`PASSED`, `FAILED`, or `SKIPPED` when readiness failed first), what it `expected`, the `httpStatus` and the exact `error` (for example `ECONNREFUSED ... (asked 30 times over 60 s)`, or `HTTP 200 but the page does not contain "Welcome"`). Treat it as a failed deploy: tell the person which check failed, and do not report the work as done. `finished` is true for it, and `get_run_logs` shows the steps' output (the checks are not steps). `checks` is null for a runbook without checks. You cannot change the checks from here (they are set in the web app, `get_runbook` shows them).

**Deploy and check in one call.** `deploy_and_verify` with `projectId` and `branch` (for example `dev`) starts the run of the runbook that watches that branch, waits up to `wait_seconds` (0 to 45, default 45, never longer: calls go through Cloudflare, which cuts a request at about 100 seconds), and answers with `status` (`success`, `failed`, `deployed_unhealthy`, `skipped` or `running`), `runId`, `servedUrl`, `commit`, `failedChecks` (each post-deploy check that failed, with what it expected and the exact error), `failedStep`, `logTail` (the end of the failing step's output; only with the *See deployment output* permission, and only when the run did not succeed) and `next`. A branch no runbook watches is refused with the branches Heystack serves (there are no per-branch previews). If the run has not finished when the wait ends, `status` is `running`: call `deploy_and_verify` again with the same `runId` (it follows that run and starts nothing) or `get_run` with `wait_seconds`. It needs the same access as `start_run` (deploy, and a project that allows deploying with a token), uses the same queue (one run per folder, the newest request wins, an older waiting run ends `skipped`), and is on the list of tools to ask about. For Heystack's own deployment, which restarts Heystack, a call that fails meanwhile is repeated with the `runId` a few seconds later.

**The recommended loop** (the same as the *Copy agent instructions* button on each project page gives, for a repository's `CLAUDE.md` or `AGENTS.md`): work on a feature branch (before heavy test runs or builds call `get_host_health`); merge to the branch Heystack watches (for example `dev`) and push; call `deploy_and_verify` with `projectId` and `branch`, and if `status` is `running` call it again with the same `runId`; on `success` open `servedUrl` in a browser tool if you have one and check the change; on `deployed_unhealthy` or `failed` read `failedChecks`, `failedStep` and `logTail` (or `get_run_logs`), fix on a feature branch, merge and repeat. Stop and tell the person if the same check fails after two fixes. The repository's `docs/agent-workflow.md` has the loop with the token and *ask* rules.

The same loop in separate calls, as an agent without `deploy_and_verify` does it: `list_projects` to find the runbook id, `start_run` with that id (answers at
once), then `get_run` with `wait_seconds: 45` (the most it waits; a larger value is treated as 45, which keeps the call inside an agent's tool timeout of about 60 seconds) until `finished` is true, then `get_run_logs` if it failed. If the run is
Heystack's own deployment, Heystack restarts while it runs and the waiting request may fail: ask again a few seconds
later. When a tool is refused the agent gets the same plain sentence as the `/api/v1` routes give, for example which
permission to add.

**Through a Cloudflare Tunnel:** route the path `/mcp` to the API port, and if Cloudflare Access protects the address add
a policy for `/mcp` with the action *Bypass* (Heystack's own token protects it), or give the agent a Cloudflare service
token with two more `--header` flags (`CF-Access-Client-Id` and `CF-Access-Client-Secret`). The installing guide has the
steps.

**Run a saved command.** `list_commands` with a `projectId` lists the commands the project gets (from your command library), each with
`run`: whether this token could start it now and, if not, why. `run_command` with `projectId` and `commandId` starts it and answers at once
with a `runId`; `get_command_run` with that `runId` and `wait_seconds` (up to 60) waits until `finished` is true and gives `status`, `exitCode`
and, with *See deployment output*, the `output`. There is no way to send shell text: only what you saved runs. A command you saved with
*Ask before running* is refused unless the token has full access, so a person checks those. Each start is in the project's history under
the token's name. Over `/api/v1`: `GET /api/v1/projects/PROJECT_ID/commands`, `POST /api/v1/projects/PROJECT_ID/commands/COMMAND_ID/runs`
(send `{}`), `GET /api/v1/command-runs/RUN_ID?wait_seconds=60` and `GET /api/v1/command-runs/RUN_ID/output`.

## Keep the inventory up to date from your repository

Heystack's **inventory** is a map of the accounts, resources and credentials your projects depend on (a Vercel team, a database, an
API key by name and where its value lives), and of how they connect. An agent working in a repository can read that map before it
creates anything, and keep it up to date as it works, so nothing is made twice and "what breaks if I rotate this key?" has an answer.
Heystack never stores a secret value: only names and where each value is kept.

**Set it up (about five minutes):**

1. In Heystack, **Settings, API tokens** (`/settings?tab=tokens`), create a token for the agent. Level **Read only** is enough; tick the two extra permissions
   **Read the inventory** and **Add to the inventory**. (Add **Edit projects** if the agent should also keep the project's own details
   up to date. Both inventory permissions are off by default, because the inventory holds login emails and costs.)
2. Add Heystack to the agent as an MCP server, as in the section above.
3. Open the project in Heystack, its **Stack** tab, and press **Copy inventory instructions**. Paste the text into the
   repository's `CLAUDE.md` or `AGENTS.md`. (If your browser will not copy, because Heystack is open on a plain `http://` address, the text is
   shown for you to select and copy.)
4. Ask the agent "which accounts and keys does this project use?". It calls `get_project_stack` with the project's id from the text and
   answers from the inventory.

**What the pasted text tells the agent** (about 20 lines, with the project's Heystack id filled in):

- **Before** it creates an account, a key or a service: look at what is already linked (`get_project_stack`) and search for the name
  (`search_inventory`), and use what exists. `search_inventory` also finds a credential by the environment variable it is kept as;
  with `project` in `types` it lists every project that uses a match ("where is `SUPABASE_URL` used?"), and it can filter by provider,
  kind, state, credentials expiring soon and things with no link.
- **After** it creates or finds one: log it (`log_account`, `log_resource`, `log_credential`; they are safe to repeat) and link it to
  the project with `link_items`: a credential the project reads is `consumes` (with the variable it reads it as), one it creates for
  other projects is `issues`, a resource it runs on is `deployed_to`, another project it needs is `depends_on`. A service on your own
  network goes in a resource's `address` (a host and port such as `192.168.1.20:11434`).
- **Before** it rotates, moves or removes something: `find_dependents` lists what depends on it and where each value has to be updated.
- **Never** put a secret value in chat, a commit, a note or any Heystack field. It records the credential's name and *where* the value is
  kept. Heystack also refuses text that looks like a key.

**What the text does not contain:** your inventory. It has the project's id and the tool names and nothing else, so it is safe in a
repository that is public; the accounts, key names and addresses stay in Heystack and the agent reads them with its token.

**Dates.** `log_resource` and `log_credential` also take dates as `YYYY-MM-DD`: a credential's `expiresOn`, `rotateEveryDays` and
`reauthBy`, a domain's or certificate's `expiresOn`, a subscription's `renewsOn` and a bank link's `reauthBy` (Plaid, SimpleFIN).
Heystack warns before each one; `heystack expiring` lists what is coming up.

**What the agent can and cannot do.** With these permissions it can add and link; it cannot delete or archive. Everything it adds is
marked **added by agent** in the inventory, so you can review it (and the project's history says which token did it). To see each
change before it happens, set the logging and linking tools to *ask* in your agent's permission settings: `log_account`,
`log_resource`, `log_credential` and `link_items`.

## The same with the command line

Install is part of the Heystack package (`heystack`). Point it at your Heystack once, and use `--json` so the output is
easy to read by a program:

```
heystack config set-url http://localhost:3001
export HEYSTACK_TOKEN=hsk_...

heystack list --json
heystack git my-api --json
heystack deploy my-api --json      # waits; the exit code is 0 only when the deployment succeeded
heystack runs my-api --limit 5 --json
```

If a project has more than one Git Sync (for example one per repository), say which with `--repo docs` or
`--branch dev`; `heystack deploy` never guesses.

## Are my backups fine?

Heystack can watch backups and scheduled jobs ([JOBS.md](JOBS.md)). A read-only token is enough to ask:

```
heystack jobs --json               # every job: status, last success, size, which projects it covers
heystack jobs --check              # exit code 1 when a job failed or is overdue
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" http://localhost:3001/jobs
```

`status` is `OK`, `FAILED`, `OVERDUE` or `UNKNOWN` (waiting for a first run), with `statusDetail` in words. Creating or
changing a job, and *check now* (which can run a command), need full access. A script reports a job's result with the
job's own token, not an access token.

## Is the machine fine?

```
heystack host --json       # disks, watched drives, temperature, restart needed, each with a sentence
heystack host --check      # exit code 1 when something needs attention
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" http://localhost:3001/host
```

A read-only token is enough. `severity` is `ok`, `warn`, `crit` or `info` (a restart that is needed, or updates waiting, is
information); `failing` says whether the condition is wrong. Changing what is watched needs full access.

To see a trend rather than the moment (memory pressure building, an SD card stalling, a network interface that stopped
receiving), ask for the history. Both calls need only a read-only token:

```
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" "http://localhost:3001/host/metrics?range=6h&series=memAvailableMin,psiMemFullMax,busyPctMax,tempCMax"
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" "http://localhost:3001/host/events?range=24h"
```

`/host/metrics` answers with `t` (times, epoch seconds) and one list of numbers per value, the same length, with `null`
where nothing was recorded; `host` has the machine-wide values, `devices` the SD card, disks and network interfaces.
`range` is `1h`, `6h`, `24h` (default), `7d` or `30d`. `/host/events` lists link changes, restarts and, where Heystack may
read the system logs, watchdog resets, kernel hung-task and SD card errors and out-of-memory kills; check `logs` before
reading "no events" as "nothing happened".

## Are my processes fine?

```
heystack processes --json    # what runs under pm2 and systemd, and what is wrong with each, with a sentence
heystack processes --check   # exit code 1 when a process keeps restarting, points at missing files or has a runaway log
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" http://localhost:3001/processes
```

A read-only token is enough to look. Restarting, stopping or emptying the logs of a pm2 process
(`POST /processes/{name}/restart`, `/stop`, `/flush-logs`) and changing what is watched need full access.

**Will it come back after a pm2 restart?** pm2 brings back, after a pm2 restart or a reboot, only what its saved list
(`dump.pm2`, written by `pm2 save`) holds. A program started by hand and never saved does not come back. `list_host_processes`
(and `GET /api/v1/host/processes`) has `pm2Save`: `unsaved` (running, but not in the saved list or saved stopped: it would not
come back), `stoppedButSaved` (stopped, but a restart would start it again), `plan` (what a save would add, remove and change)
and `dumpState` (`ok`, `missing`: nothing was ever saved, `unreadable`: see `problem`). pm2 modules (`pm2 install`, such as
pm2-logrotate) are listed in `modules`, never in `unsaved`: pm2 restores them from its module configuration, and `pm2 save`
does not list them. After you start a program with pm2 by
hand, or when `unsaved` is not empty, tell the user, and with their agreement call `save_pm2_list` with a project id (deploy
access, and the project must allow deploying with a token; it saves every program pm2 runs, not only that project's, and is
recorded in the project's history). By hand: `heystack pm2-save --dry-run`, then `heystack pm2-save`.

## Is it a good moment to restart?

```
heystack ready --json      # { safe, blockers, restartNeeded }
heystack ready && sudo reboot
curl -H "Authorization: Bearer $HEYSTACK_TOKEN" http://localhost:3001/host/readiness
```

`safe` is false while a deployment or a PR check is running or queued or Heystack is running a job check; `blockers` says which. The exit
code of `heystack ready` is 1 when it is not safe. Heystack never restarts the machine, and cannot see a backup or another
program that runs outside Heystack. A read-only token is enough.

## Let Heystack tell the agent (events)

Instead of asking again and again, add a **webhook** channel in **Settings, General, Notifications**. Heystack then
sends a JSON message when a deployment fails or succeeds and when a project goes down or comes back. Every request
carries the header `X-Heystack-Signature: sha256=<hex>`, the HMAC-SHA256 of the request body made with the channel's
secret, so the receiver can check it came from your Heystack:

```
import { createHmac, timingSafeEqual } from "node:crypto";

function isFromHeystack(rawBody, signatureHeader, secret) {
  const expected = "sha256=" + createHmac("sha256", secret).update(rawBody).digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader ?? "");
  return a.length === b.length && timingSafeEqual(a, b);
}
```

The body has `event` (`DEPLOY_SUCCEEDED`, `DEPLOY_FAILED`, `PROJECT_DOWN`, `PROJECT_RECOVERED`), `project`, `title`,
`message`, `link` and `detail`.

## A paragraph to give your agent

> You may use Heystack to deploy and to look at the result. Heystack's address is in `$HEYSTACK` and your token in
> `$TOKEN` (send it as `Authorization: Bearer $TOKEN`). After you have merged a change into the dev branch, find the
> project with `GET /projects`, deploy it with `POST /runbook/{gitSyncConfigId}/deploy` (body `{}`), and read the run
> with `GET /runbook/runs/{id}`. A deployment is finished when `status` is `SUCCESS` or `FAILED`. If it failed, read the
> failing step's `stderr` and fix the cause; do not retry the same thing more than twice. You cannot change Heystack's
> settings, and you must not try to.

## Good to know

- Starting a deployment can run build and install commands on your machine. Allow it only for projects where you are
  comfortable with that, and prefer **Read only** for anything that only needs to look. Think twice before ticking
  **Edit runbook steps (shell access)**.
- Tokens do not expire by themselves. Revoke a token in **Settings, API tokens** (`/settings?tab=tokens`) when the agent is retired; it stops
  working at once.
- Heystack never sends anything outside your network unless you set up a channel or an integration yourself.
