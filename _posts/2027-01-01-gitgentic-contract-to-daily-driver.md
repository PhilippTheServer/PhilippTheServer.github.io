---
layout: post
title: "GitGentic: Six Weeks from Contract to Daily Driver"
subtitle: "Closing six agent gates, moving a private GitHub onto my own forge, and the decisions that ended up as deletions."
date: 2027-01-01 12:00:00 +0100
tags: [rust, agents, api-design, architecture, frontend, testing, ci-cd]
description: "GitGentic went from a typed Rust contract to the forge I work in daily: 160 operations, 53 migrations, six agent gates, and the parts I still cannot prove."
---

## The forge I already had {#given}

My infrastructure work lives in private repositories, and for the last two years most of it has been edited by agents as much as by me. An agent session on my build machine clones a repository, reads the failing check, writes a branch, answers review comments and opens a pull request. The host for all of that was GitHub: a REST API I reach with a CLI, a web UI I use for review, and issue trackers that I mostly treat as a database with nice links.

That arrangement worked, and it also had a shape I kept running into. GitHub's API is organized around screens. Endpoints exist because a page needs them, pagination exists because a human scrolls, and the permissions are a grid of repository roles that only make sense for an interactive session. An agent can use all of it, but it uses it as a human-shaped interface with a keyboard emulation bolted on. When a small model fumbled — asking for a repository by name in one call and by ID in the next — the conclusion was not that the model was bad, but that the interface expected a reader who already knew the product.

[GitGentic]({{ '/posts/gitgentic-one-operation-catalog-four-interfaces/' | relative_url }}) is my answer to that, and that article covers its design: a self-hosted forge where one Rust crate defines every operation once, and REST, MCP, the CLI and the browser client are generated from it, with parity tests that fail the build when the four surfaces disagree. This article is about the build: what it took to get from a contract to a forge I actually work in, which gates mattered, and where the work is still unproven.

At the start of this phase the project was all paper and scaffolding. Phase 0 — the contract itself — was done: 48 squash merges, pull requests #59 through #106. At the baseline commit, 107 Rust tests passed, the model validator and the web checks passed, and CI was green. The plan was a 648-line document, the contract held 37 entities and 142 operations, and 36 open questions sat in a table as `U-nn` rows waiting for a decision. Crates existed as compiling stubs. A mock server answered every operation with its own documented example. No instance had ever run against a real PostgreSQL, and the evaluation evidence for the "designed for small models" claim was a self-test, not a model run.

## What counted as done {#asked}

Feature parity with GitHub was never the goal; a forge that an agent can drive unaided is a much smaller product than GitHub, and a smaller product I can actually finish. What I wrote down instead were six gates, one per phase, each phrased as something an agent must be able to do rather than as a list of endpoints.

| Phase | The gate a stranger could re-run |
| --- | --- |
| 0 — Contracts | Generated contract, mock, migrations, a typed UI shell and a 20-task mock harness. |
| 1 — Repositories, code, users | An MCP-only agent creates a repository, commits three files and reads them back. A browser and a crawler can read it publicly; a private version is indistinguishable from a nonexistent one. |
| 2 — Issues and events | An agent receives an issue assignment, asks a question in it, and receives the human's reply. |
| 3 — Pull requests | An agent carries an issue through branching, review and requested changes to a merge the server allows. |
| 4 — Checks and releases | Jenkins discovers a failing pull request; the agent reads the context, fixes it and merges on green; a webhook job publishes an artifact and a release. |
| 5 — Search, SSH, import, operations | Existing repositories import with their history, and a backup restores into a clean forge. |

Three things had to stay true while those gates closed, and they turned out to be the hard constraints rather than the gates themselves. No surface could get a different permission model or a hidden capability: if the browser can merge, MCP can merge, with the same role checks. The frontend had to be good enough that I would stop opening GitHub, which for a solo project is a genuinely expensive requirement. And small models had to stay inside the design test rather than become an afterthought I would "optimize later".

The plan's own estimate was 38 cumulative weeks of work. What happened instead is that the gates closed in an ordered run, three weeks in I moved my own work onto the forge, and six weeks in it is the forge I work in while GitHub is the thing I sync to.

## Why a generated interface drifts {#context}

A generated interface fails in a specific, quiet way. Nothing crashes when the REST projection and the MCP projection disagree about a field: one of them is simply wrong for the callers who happen to use it, and the disagreement survives code review because each file looks correct on its own. Drift, not bugs, is the risk a catalog like this one is built against.

So the repository is full of rules whose only purpose is to make drift impossible to write. An operation is defined once, in the contract crate, and every projection iterates the registry — nobody may hand-write a route, an MCP tool or a CLI command for a single operation. All logic — permissions, validation, state transitions, computed values, which actions a caller is allowed to perform next — lives in a core crate; the projections translate and are forbidden from deciding anything, and the adapters do I/O and are forbidden from deciding anything either. The contract crate may not do I/O or contain logic at all, and its only dependencies are serde, schemars and serde_json. Templating and HTML-rendering crates are banned outright, with a workspace test that enforces the ban. `unsafe` is forbidden workspace-wide, and `unwrap` outside tests and main wiring is a review failure.

Two rules do most of the real work. The first: every field, enum value and error code must come from the plan or a recorded decision, and a derived shape has to be marked as derived. When the schema says a question is unresolved, the correct move is to stop and get the decision, not to pick a plausible shape. The second: every operation carries at least two examples, and those examples must round-trip through serde. That second rule looks like documentation hygiene until an example refuses to deserialize, at which point it is a test of the types against the wire format.

The cost of these rules is visible in the tree. In the checkout I built from — the state after the last merged pull request of the year — `docs/PLAN.md` has grown from 648 lines to 1,231. The registry holds 160 operation definitions, up from 142. There are 53 SQL migrations and ten decision records in `docs/decisions/`, each one a written answer to a question an agent would otherwise re-litigate: how an organization import treats a repository that already exists, what a human MCP connection may do, whether the API may create commits. The Rust workspace is about 115,000 lines in `src`, the SolidJS frontend about 35,000 in TypeScript.

The other number that mattered was the evaluation matrix designed in Phase 5: 40 scenarios, three models, three surfaces — 360 runs per matrix, run on every contract change and nightly, measuring success, tool calls, tokens and recovery from a refused call. That matrix is the only thing that turns "this interface is built for small models" from a design opinion into something I could show you.

## Closing the gates {#solving}

### An audit before the first real table

Phase 1 began with an audit rather than a feature, and that decision paid for itself immediately. The Phase 0 work had produced an initial PostgreSQL schema, and comparing it against the plan found that it was wrong in ways no mock could catch: the actor-kind enum omitted the `system` kind, and the author-association enum invented `first_time_contributor`, `first_timer` and `mannequin` — three values that GitHub's vocabulary does not contain and my own documentation never listed.

A mock harness validates shape. It cannot tell you that a value is invented. That audit became a merged pull request with an append-only migration alignment authorized explicitly, and it set the habit for everything after it: before a concept reaches a table, someone reads the plan and the schema together.

Getting a live server up took three merges — pinning CI to local runners, wiring startup to PostgreSQL, then dispatching real requests through the core — and the last one needed seven required local checks green before merge. The distinction between "a handler returns an example" and "a handler ran against a database" turned out to be worth several issues on its own.

### The gates, one at a time

Phase 1's gate ran on disposable infrastructure: an agent over MCP created a repository, pushed three files, read them back through the API, and the public HTML matched the API byte for byte while an unauthorized caller saw the private repository as indistinguishable from a repository that does not exist. That last part is a security property I can only assert because the gate checks it as an equality rather than as an absence of a leak.

Phase 2's gate was the one I cared about most, because it is the gate that makes a forge usable by an agent at all: an agent gets an assignment, asks a question, and receives the reply from a human typing in a browser. Passing it meant durable events, an inbox, and correlating a real browser session with a polling MCP client. Phase 3's gate was an issue carried through branching, review and requested changes to an allowed merge, with scripted agent and human roles kept deliberately separate. It is worth stating plainly that the "agent" in that fixture was scripted: it proved the forge permits the workflow, not that a model can drive it.

Phase 4 put Jenkins in front of the forge: a branch-source plugin discovers pull requests, checks report back, and both the webhook and the multibranch paths run nightly on `main`. Phase 5 closed import with history, backup, and a restore verified offline; the release gate was the whole circle — import a GitHub repository, back it up, restore it into a clean forge, and check that the result is the same forge. Multi-architecture container images followed, published to my home registry.

### The boring work between the gates

The gap between "the gate passed" and "I can use this on Monday" was a long run of unglamorous fixes. User state and access had been kept in memory, so persisting it across restarts was its own issue. Sign-in needed Keycloak, and administrative actions needed a passkey step-up rather than a session cookie that had already been through a proxy. Forks needed to copy only reachable heads and tags into independent storage, so that hidden refs and unreachable objects from the source repository could not leak into a private copy. Review anchors needed a rule for what happens when the line a comment was attached to moves: remap only an exact, unique match on the same side, and otherwise report the comment as outdated rather than guessing.

Two decisions from that stretch shaped the product more than any feature. The first is that prose never closes an issue. Only explicit, persisted closing links do, and the merger must already be allowed to close every issue they target or the merge refuses before it has any effect. I spent a while wanting `Closes #421` in a pull request body to just work, the way it does on GitHub, and the reason it does not is that an agent can write those words into a body from a summary of a conversation it misread, and a merge that silently closes an unrelated issue is a data-loss bug with a friendly face.

The second is a deletion. `commit.create` — creating a commit through the API — and the browser file editor were removed. The API, the CLI and MCP manage the forge; they do not write code. Code changes go through Git over HTTPS or SSH, like they do everywhere else. Removing them was a breaking change inside a versioned API and needed a recorded owner decision, and it settled an argument that had been circling for weeks: a forge that lets an agent patch a file with a JSON call is a forge that has forgotten that reviews, history and blame belong to Git.

### Moving onto the forge

The cutover was the point where this stopped being a project and became my working environment. Before moving anything, pinned SSH verified the commit at the head of `main` on both repositories, and a bridge commit reproduced the tree of the last release built on GitHub. A recovery package — bundles plus the original tracker export — was restored in a test, and the restore reproduced all 383 refs of the application repository and all seven of the plugin repository. Only then did the GitHub originals and the temporary archive repositories go away.

Working in my own forge immediately produced a different kind of feedback, because the same agents that write the code now file the issues, open the pull requests and squash-merge them over MCP. The friction was concrete and cheap to fix. Issue assignees are actor IDs, not handles. Merging means naming the expected head SHA, so a pull request whose head moved during review is refused instead of merged blind. There is no operation to delete a branch; you delete it with Git, which is the rule above applied to itself. Hooks block any commit or push aimed at `main`, and squash merges only, because a history that an agent can rewrite is a history nobody can audit.

MCP parity was measured rather than asserted. The merge methods were verified through the actual Git topology of the resulting commits, not through the API reporting success. Role loss within a single connection was tested alongside sibling access that should not change. What stayed open was recorded as open, which is the part of this habit I would recommend to anyone building agent tooling: an agent that cannot tell you which of its claims it actually verified is worse than one with fewer features.

### Runners, and the day the build machine froze

CI on my own build machine was a mistake I made twice. Three CI jobs running in parallel on a 16 GB VM, next to agent development stacks that each hold a Rust compiler and a PostgreSQL, filled the machine and froze it. The runners came off that machine the same week, and CI moved to standard hosted runners through a single repository variable that the workflows read, so no workflow file needed editing.

Two side effects are worth naming. Live model evaluations became a manual trigger only, and a hook test fails the build if the scheduled trigger comes back, because a nightly model run on hosted runners is a bill I did not approve. And the hosted jobs are slower and colder than the cached self-hosted ones I had: about 25 seconds for the static job, 13 minutes 45 seconds for the Rust job, 11 minutes 5 seconds for the end-to-end job, and roughly 25 job-minutes per pull request on a private repository.

The incident that mattered more than the runners: a pull request merged with failing Rust and end-to-end checks because a new account-menu entry broke a sidebar test, and `main` was red until the next merge fixed it. The fix was to the test's expectation, not to the rule. That is the sentence I keep in mind about CI: gates are only gates if something refuses to let them be stepped over.

### The frontend, demanded twice

I asked for the frontend to be finished twice, which is a fair description of how frontend work goes on a project like this. The first round shipped in seven rollouts on a single day: the remaining screens, screens for every operation a browser session can call, commit lists, bounded diffs, pull request labels, activity feeds, short commit SHA links, inline review comments in the diff, and a recent-activity sidebar on the home page. The entry bundle was 19.98 kB gzipped. The second round was a rework — a grouped side menu, restructured account and organization settings, a repository header that reads `owner / repository`, notifications that name what they are about — and it shipped the GitHub organization import in the same change, at 20.55 kB gzipped.

The constraint that made this possible is the one the design article describes: the frontend only draws. It renders facts and the permitted actions the backend already computed, and it has no business rules and no private endpoints. When a screen needed something it could not display, the fix was to add it to the API, not to derive it in TypeScript. Bundles stay small because the frontend has no decisions to make, and having no decisions to make is also why seven frontend changes could land in one day without stepping on each other.

The organization import is a good example of the design rules earning their keep. It accepts GitHub's own organization URL as well as the short form, normalizes the stored source to one shape, and states once in the job's messages what the GitHub token could actually read — no token, private repositories listed with both counts, or nothing listed and what the token would need. That statement comes from GitHub's listing response rather than from an extra probe, which was my agent's choice and is recorded as such. A repeated import now reports a repository that already exists as already present rather than as a failure, and that state exists only on the per-item record, not on the job, because a job that mixes "nothing happened" with "this went wrong" is useless to a caller retrying it.

### Sync, and the parts of GitHub that stay GitHub

Two-way sync with GitHub was the last substantial piece, and it went from a request to a working link in one day: one token per linked owner, personal account to personal account, organization to organization, with repositories, branches, tags, issues, pull requests, comments, labels and milestones moving in both directions. Because every pull into the forge creates a new repository generation, those generations share their Git objects through hard links; without that, a forge that syncs constantly duplicates every object it touches.

I tested it against a throwaway organization with three disposable repositories and a fine-grained token. A change arrived in at most about 100 seconds. Repositories, commits, branches, tags, issues, comments, pull requests, labels and milestones transferred in both directions; deleting a branch and deleting a comment transferred; a branch changed on both sides resolved to GitHub winning, which is the rule I chose because a conflict resolved by "whichever side I looked at last" is not a rule. A protected `main` that refused a push was resolved by a pull request on the GitHub side, and the fix came back the other way.

Four bugs came out of that hour, none of which a fixture had found: a milestone without a due date was refused, a label renamed during a comparison was duplicated instead of renamed, a title changed on GitHub at the same moment was overwritten, and a token without write access produced no reason at all. A fifth was worse than the others: a refused item that had been deleted left its whole repository blocked. Real traffic against a real remote found those. That is the argument I would make for the whole gate structure — an interface is tested by the peer you do not control.

Two limits I decided on deliberately. Public GitHub repositories sync in both directions even though my agent advised reading them only, and since every repository in my forge is private, that means local branches, issues and comments of those repositories become public on GitHub; for the organization I use for work, the first phase reads from GitHub only. And GitGentic never sends mail to a GitHub user who does not have an account there. GitHub may notify its own users about synced activity, because GitHub sent that mail. My forge does not get to introduce itself to someone's inbox because a mirror decided their issue had a comment. The one exception is registration: someone who signs up with an address belonging to someone else triggers a verification mail, and that path is not connected to a mail server at all.

## The decisions that ended up as code {#solution}

The registry rule sounds abstract until you see one entry and what it produces. This is `invitation.create`, an operation that gained idempotent retries at the very end of the run:

```rust
/// Input of `invitation.create`.
#[derive(Debug, Clone, Default, PartialEq, Serialize, Deserialize, JsonSchema)]
pub struct InvitationCreateInput {
    pub target_kind: String,
    pub target: String,
    pub invitee: String,
    pub role: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub expires_at: Option<String>,
    #[serde(flatten)]
    pub write: WriteOptions,
}

/// `invitation.create`
pub struct InvitationCreate;

impl Operation for InvitationCreate {
    const NAME: &'static str = "invitation.create";
    const SUMMARY: &'static str = "Create an invitation to a namespace or repository.";
    const SAFETY: Safety = Safety::Write;
    const SCOPE: &'static str = "invitation:write";
    const HTTP: (Method, &'static str) = (Method::Post, "/invitations");
    const ACCESS: Access = Access::SignedIn;

    type Input = InvitationCreateInput;
    type Output = Invitation;
}
```

From those twelve lines the REST route, the MCP tool, the CLI subcommand, the OpenAPI path, the generated TypeScript client method and the browser form all appear, because every projection iterates the same registry. The flattened `WriteOptions` is where the idempotency key lives, shared by every write operation rather than invented per endpoint, so a client that retries after a dropped connection produces one invitation instead of two — the difference between a forge an agent may safely drive and one it must be watched.

The same shape applies to the state rules. "Prose never closes an issue" is a line in a decision record and a check in the merge guard. "GitHub wins a branch changed on both sides" is a sentence in `docs/decisions/github-sync.md` and a branch in the sync worker. "The API does not write code" is a deleted feature and a migration. When a rule exists in exactly one place and every surface reads it from there, the disagreement I was worried about has nowhere to hide.

The development loop is the part of this a reader can copy. The build wrapper gives each worktree its own Cargo target inside one shared cache, and the cache holds the lock that keeps builds from freezing the machine — the lesson from the frozen VM is written into a script rather than into a wiki page:

```bash
# one incremental build, with its own disposable PostgreSQL created before the run
GITGENTIC_DEV_CACHE=$HOME/scratch/gitgentic/cargo \
GITGENTIC_DOCKER_PATH_MAP=$HOME/$USER \
  sh scripts/dev-cargo.sh 'cargo test -p gitgentic-core'

# the full gate before opening a pull request
sh scripts/dev-cargo.sh 'cargo xtask all --check'
```

Substitute your own scratch and user paths; the point is the shared cache and the pinned toolchain image, not the specific directories. The script deletes the longest-unused target of another worktree when free space drops under 25 GB, which is a reasonable policy when one target grows to about 11 GB and a deleted one only costs a rebuild. Writing happens in parallel — one worktree and one branch per feature — while builds, the local stack and the test database stay strictly one at a time. The measured cost of that discipline: the full gate, formatting, lint, build, workspace tests with a live server and CLI parity, a restore round trip and the generator checks, ran cold in 324 seconds with 494 tests passing and none failing.

The local stack is the other half of the loop, and it is the piece that makes UI work possible in an environment with no browser and no passkeys:

```bash
export GITGENTIC_DEV_DIR=$HOME/scratch/gitgentic/stack
export GITGENTIC_SERVER_BIN=$HOME/scratch/gitgentic/cargo/target/debug/gitgentic-server
sh scripts/dev-stack.sh up    # PostgreSQL 18, the server, the Vite dev server
sh scripts/dev-stack.sh seed  # accounts, 20 demo repositories, cross-linked issues and PRs
```

Passkeys cannot be enrolled from an embedded browser panel, so the seed registers an account through the API, verifies it with the token written to a mail file, and inserts a session row holding the SHA-256 hash of a random secret that lives in a file with mode 600. Sessions are loaded only at server start, so the seed restarts the server. The sign-in route is a dev-server plugin registered only when an environment variable points at that session file, and the merged change checks that the production bundle contains no trace of it. A development shortcut that leaks into a build is a vulnerability with a ticket number, so the check is part of the merge.

What the whole run produced, measured in the same checkout: 160 operations, 53 migrations, 10 decision records, six closed gates, about 150 rows in my own ledger of issue → pull request → squash commit, a frontend entry bundle of 20.55 kB gzipped, and a forge that hosts the repositories I work in.

## What I still cannot prove {#conclusion}

There is exactly one open issue in the tracker, and it is the one that matters most. The evaluation matrix was designed to run 40 scenarios against three models across three surfaces. The model I could run locally covered 120 of those 360 cells; the small hosted models and the frontier models need paid API credentials and a decision about which model is worth the money. So the claim "this forge is designed for small models" is currently supported by the design, by the gate fixtures, and by three weeks of agents working in the forge every day — but not by the measurement I designed for it. That is a hole I intend to fill rather than one I will argue my way around.

The verification debt is elsewhere too, and it is worth listing because it is where a project like this actually rots. Automated browser tests ran against a mock server, not against the live instance. The live end-to-end specs for pull requests were not re-run after a change that separated connected-app sessions from browser sessions. Webhook redelivery was verified up to scheduling, not delivery. Force pushes and private fork heads in the timeline, the cost of short commit SHA lookups under load, a second page of the activity feed against real data, and a signed-out home page are all in a list I keep rather than a list I have cleared. The pattern is consistent: the contract and the gate fixtures are trustworthy, and the last centimetre — the real browser, the real remote, the real load — is where the unpaid invoices are.

Six weeks in, what I would do differently is mostly what I would do sooner. Write the gate before the feature, and phrase it as something an agent must accomplish, because that phrasing is what tells you when the feature is finished. Audit a generated schema against its source before it becomes a table, because a mock will never tell you that an enum value is invented. Treat deletions as delivery: removing the API's ability to create commits did more for the coherence of the product than anything I added that month, and it took one pull request. Record decisions in the repository, because an agent with no decision record will confidently invent one. Put your operational discipline in a script and a test, because a rule written in prose is a rule that a busy week will step over — that is literally how the build machine froze. And test against a peer you do not control, because my sync test found four bugs in an hour that every fixture in the repository had missed.

The thing I did not expect is how much the dogfooding changed the design. Working in the forge surfaced the requirements I could not have reasoned my way to: an idempotent invitation retry, an import that tells you what its token could read, a per-item `already_present` state instead of a job-level failure, a sync that names the reason a token cannot write. None of those came from the plan. They came from using the thing. The gate structure is what made the product correct; using it is what made it usable.
