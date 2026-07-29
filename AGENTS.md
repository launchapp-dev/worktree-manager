# Animus ecosystem agent guide

This workspace contains many repositories in the Animus ecosystem. Treat this file as the root operating guide for Codex agents. A more deeply nested `AGENTS.md`, when present, adds repository-specific instructions.

## Mission and scope

Make changes against the real system of record and finish them with evidence. For Portal stability work, stay within Animus core, `animus-launchapp`, and the plugins or images the Portal actually executes. Do not widen a Portal task into an audit of unrelated plugins, Arena, Desktop, or Console unless the task explicitly includes them.

The usual production path is:

`Animus board -> queue -> daemon -> workflow runner -> Railway environment plugin -> ephemeral run node`

The public Portal is a separate application boundary around the daemon:

`browser/MCP client -> Portal auth proxy -> loopback Animus HTTP/GraphQL transports -> daemon/plugins`

The Portal container has a last-known-good runtime activator. Runtime components and run-node images are immutable release inputs; source changes alone do not make a production fix live.

## Workspace layout

Repositories live under `repos/<repo>/`:

```text
repos/<repo>/
  .bare/       bare clone; never edit files here
  worktrees/   feature and main worktrees
  versions/    release-line worktrees, when the repository uses them
```

Rules:

- Work only in a real worktree. Never edit `.bare/`.
- Before editing, run `git status -sb`, inspect the branch, fetch the target branch, and verify the merge base. A directory named `main` is not proof that it is current.
- Preserve every pre-existing change. Never use `git reset --hard`, `git checkout --`, broad cleanup, or `git add -A` to make a mixed worktree convenient.
- Prefer a new, narrowly named worktree/branch from the current `origin/main` for each fix.
- Inspect the repository's scripts and CI workflow before inventing build or release commands.
- Use `rg`/`rg --files` for discovery.

Important repositories for Portal execution:

- `animus-cli`: kernel, daemon, CLI, protocol-facing runtime behavior.
- `animus-protocol`: shared protocol contracts.
- `animus-workflow-runner-default`: workflow execution, resume, phase, and teardown behavior.
- `animus-environment-railway`: Railway service lifecycle and relay integration.
- `animus-backend-upstream`: Portal plugin plus versioned ephemeral run-node images.
- `animus-launchapp`: public Portal, auth proxy, runtime lock/release, deployment startup.
- `animus-postgres`: Portal's consolidated durable config/subject/chat/queue/journal backend.
- Provider, transport, storage, subject, and GitHub MCP repositories only when the Portal's pinned runtime actually depends on them.

## The Animus board is authoritative

Tasks and requirements live in the production Animus Portal, not in this root repository's legacy `tasks/` files. Use the connected Animus Portal tools when available. Tool prefixes can change, so discover the installed `animus_portal_*` surface rather than copying an old prefix from `CLAUDE.md`.

For stability work:

1. Read the full requirement and task, including acceptance criteria, dependencies, linked runs, repository fields, and existing evidence.
2. Confirm the issue is still reproducible or that authoritative code/runtime evidence still shows the gap.
3. Move a task to `in-progress` only when work actually begins.
4. Add exact PR, commit, tag, digest, deployment, workflow, and live-test evidence.
5. Mark a task `done` only when its acceptance criteria are proven at the scope they claim. A merged PR is not production evidence.
6. Keep requirements open while any required task or deployed acceptance criterion remains unproven.

Paginate board and workflow listings. A first page is not a complete audit.

## Dispatch versus direct workflow execution

Normal task dispatch goes through the queue. With the connected Portal tool, enqueue the native task ID, for example `TASK-123`. With the remote CLI, use a qualified subject:

```bash
scripts/animus-railway queue enqueue --subject-id task:TASK-123
```

Do not substitute a direct `workflow run` for queue dispatch when validating the product's leasing/dispatch path. Direct workflow execution must also work and should be tested when its own contract is in scope, but it proves a different entry path.

Subject identity has two forms:

- native database ID: `TASK-123`
- qualified wire/queue ID: `task:TASK-123`

Persist and pass qualified IDs at generic subject boundaries. Strip only the expected built-in kind when a task- or requirement-specific API compares a native ID. Never accept a different kind merely because the suffix matches.

After enqueueing, prove all of the following rather than stopping at `leased`:

- one queue item resolves to one canonical workflow/journal row;
- the expected workflow definition and subject are bound;
- a node is created only when the workflow requires one;
- phases advance and transcripts remain available across reconnects/restarts;
- completion or explicit cancellation performs exactly the intended cleanup.

## Failed nodes and cleanup

Failed coding nodes may intentionally remain when they can contain unpushed work. Do not call this a leak and do not purge them automatically. Before cancellation, teardown, or deletion:

1. Resolve the exact workflow, handle, Railway service, deployment, and task.
2. Determine whether the workspace contains unpublished changes.
3. Preserve useful work and evidence.
4. Act only on the exact authorized target.

Completed durable runs and explicitly cancelled runs should tear down according to their contract. Cleanup/purge work is a separate operational lane; do not mix it into an unrelated stability release.

## Railway production access

Use the checked-in helper from the workspace root:

```bash
scripts/animus-railway daemon health --json
scripts/animus-railway daemon status --json
scripts/animus-railway plugin list --json
scripts/animus-railway queue list --json
scripts/animus-railway workflow get <RUN_ID> --json
scripts/animus-railway --shell ps -eo user,pid,ppid,args
```

Defaults:

- project: `3044f3cf-b099-4778-88c2-95f48e4aa14d`
- service: `animus-launchapp`
- environment: `production`
- runtime CLI: `/data/runtime/current/bin/animus`

Override them only with `ANIMUS_RAILWAY_PROJECT`, `ANIMUS_RAILWAY_SERVICE`, `ANIMUS_RAILWAY_ENVIRONMENT`, or `ANIMUS_REMOTE_BIN` for an exact known target.

The helper runs Animus and shell commands as `appuser`. This is mandatory for normal operations: bare `railway ssh` commonly starts as root, and root-owned files under the persistent state caused production `core-state.json: Permission denied` failures. Use `--root` only for a narrowly justified command that genuinely needs it. Never perform recursive ownership or permission changes until the exact affected paths and desired owner are proven.

Useful paths in the Portal service:

- `/app`: deployed image content; ephemeral and replaced on deploy.
- `/data/runtime/current`: selected immutable runtime.
- `/data/animus-state`: durable Portal/Animus state.
- `/data/animus-state/runs/<run-id>/events.jsonl`: local run events when present.
- `/data/animus-state/relay`: durable Railway relay authorization state.

Use read-only inspection first. Do not print the full environment, Railway variables, credential files, secret-store contents, OAuth tokens, database URLs, private keys, or bootstrap payloads into logs or chat.

Railway SSH enters the service environment, but plugin processes do not inherit that environment wholesale. The plugin host intentionally passes only manifest-authorized variables or wrapper-provided values. Ephemeral run nodes receive an explicit boot payload and the minimum execution credentials; they are not copies of the Portal and should not contain all Portal plugins or the full parent environment. Fix a missing variable at its declared `env_required`, wrapper, secret, or bootstrap boundary—never by forwarding every environment variable.

## Credential boundaries

Keep these identities distinct:

- a developer's local Claude/Codex login;
- the Portal container's durable subscription login;
- API-style provider credentials such as OpenRouter/Anthropic tokens;
- the credentials explicitly injected into an ephemeral run node;
- GitHub App installation credentials versus a user `gh` token.

A successful local `/login` does not authenticate an ephemeral node. Node bootstrap must materialize the exact provider login before the bridge starts. Diagnose presence and ownership without revealing credential contents.

## Portal validation

In an `animus-launchapp` worktree, install from lockfiles and run the checks represented by `.github/workflows/ci.yml`:

```bash
npm --prefix server ci
npm --prefix server test
npm --prefix server run typecheck
npm --prefix server run build
deploy/readiness.test.sh
deploy/secret-import.test.sh
deploy/smoke-enqueue.test.sh
python3 -m unittest discover -s deploy/script-seeds/tests -p 'test_*.py'
node --test scripts/runtime-release-lock.test.mjs
node scripts/check-runtime-release-readiness.mjs --require-ready
npm --prefix web ci
npm --prefix web run test:security
npm --prefix web run build
```

For a coordinated runtime release, also run:

```bash
node scripts/verify-runtime-release-inputs.mjs
```

That command downloads immutable release assets and verifies both archive and inner-binary digests. A readiness JSON result without external verification is insufficient for publication.

## Safe release order

Use this order for every production runtime change:

1. Reproduce/root-cause and add focused regression coverage in the owning component.
2. Run focused and full component tests, formatting/linting, and platform-relevant builds.
3. Open a narrowly scoped PR; wait for required CI; verify the exact head before merge.
4. Merge, create a new write-once semantic tag on the exact merge commit, and wait for the release workflow.
5. Verify the public artifact/release and independently record its immutable hashes or OCI digest.
6. Update every coordinated Portal pin. Runner pins normally span `.animus/plugins.lock`, `animus.toml`, `runtime/release-components.v1.json`, and rollout documentation. Run-node image pins span `.github/workflows/publish-runtime-release.yml` and `deploy/start.sh`.
7. Run the complete Portal checks and runtime input verifier, then PR/review/merge the Portal change.
8. Tag a new write-once `runtime-vN` on the exact Portal merge. Require deterministic assembly, parser validation, activation smoke, signing, signature verification, and immutable publication.
9. Deploy/activate that exact release; verify desired and active manifest digests and component versions.
10. Run a production canary through the real entry path. For restart stability, restart during an active phase and prove same workflow, same environment handle, no duplicate node, continuous transcript, and correct terminal teardown.
11. Attach evidence and only then close the relevant board tasks/requirements.

Never retag, overwrite a package/image tag, publish from an unmerged branch, pin a mutable image tag in production, or release a broad staged rollback merely because it builds.

## Node-image releases

The production run-node image is released from `animus-backend-upstream`. Every new tag must have a version-specific overlay and verifier, such as:

```text
node-image/Dockerfile.vX.Y.Z-overlay
node-image/verify-vX.Y.Z.sh
```

Build and verify `linux/amd64`, preserve the reviewed bootstrap/bridge, bind the exact runner release and hashes, check OCI source labels, test strict malformed-actor rejection plus allowed compatibility behavior, and verify daemon boot. Publication must be write-once and the final Portal pin must use the registry digest, not `:vX.Y.Z`.

## Production proof and diagnosis

Prefer authoritative layers in this order:

1. board subject and queue record;
2. journal/workflow row and phases;
3. transcript/events for the exact attempt;
4. environment handle and Railway service/deployment;
5. deployed runtime health, manifest, and component versions;
6. source/PR/release provenance.

Do not infer success from a momentary UI state, an absent local run directory, a green source test, or a merged PR. The Portal workflow UI should be backed by the durable journal; filesystem run logs are supplemental and may be pruned.

For a production failure, capture the exact error and IDs before changing anything. Distinguish task formulation, queue/leasing, runner validation, provider authentication, node bootstrap, relay transport, Portal projection, and UI rendering. They are separate fault domains.

## GitHub and deployment discipline

- Inspect `git status -sb` and the full diff before staging.
- Stage explicit paths.
- Include root cause, user impact, tests, and release/deployment implications in the PR.
- Use `gh`/the connected GitHub app to inspect checks and logs; do not merge a pending or failing head.
- Match the merged head when merging where supported.
- Treat a main-branch Railway deployment and a signed runtime release as different gates. Verify both.
- Production pause, cancel, queue drop, SQL writes, variable changes, redeploys, and service deletion mutate shared state. Resolve exact targets and stay within explicit user authorization.

## Handoff standard

Leave the next agent a concise evidence trail containing:

- task/requirement IDs and their actual status;
- owning repository and worktree;
- root cause and invariants preserved;
- commits, PRs, merge commits, tags, artifact hashes/digests;
- tests and CI run IDs;
- deployed runtime/deployment IDs and live checks;
- exact remaining gate or blocker;
- any retained node/workspace that must not be deleted.

Do not say “fixed” when only source is merged, “deployed” when only a release exists, or “done” while live acceptance evidence is missing.
