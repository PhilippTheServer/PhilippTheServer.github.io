---
layout: post
title: "GitGentic: Six Weeks from Contract to Daily Driver"
subtitle: "Six gates an agent had to pass, a build machine I froze, and the measurement I still owe myself."
date: 2027-01-01 12:00:00 +0100
tags: [rust, agents, api-design, architecture, frontend, testing, ci-cd]
description: "GitGentic went from a mock server to the forge I work in: six agent gates, a frozen build machine, a GitHub sync test, and the measurement still missing."
---

## What I had before this phase {#given}

My infrastructure work sits in a dozen private repositories: Ansible playbooks that configure the machines in my house, manifests that a cluster reconciles on every push, a Jenkins plugin, a health-and-diet tool with its own MCP server, and a vault of notes I write by hand. I have not reviewed most of that code line by line for two years. An agent session on my build machine clones the repository, reads the failing check, writes a branch, answers the review comments and opens the pull request; I read the diff in a browser, ask for one change and merge. That arrangement is not exotic any more, and it worked well enough that I stopped noticing it.

What I kept noticing was the host underneath it. GitHub's interface is organized around screens: endpoints exist because a page needs them, pagination exists because a person scrolls, and permissions are a grid of repository roles that only make sense to someone holding a session open in a tab. An agent can use every bit of it, and it uses all of that as a human-shaped interface with a keyboard bolted on. When a small model asked for a repository by name in one call and by identifier in the next, or fetched twenty pages to answer "what is blocked right now", the conclusion was not that the model was hopeless. It was that the interface assumed a reader who already knew the product.

[GitGentic]({{ '/posts/gitgentic-one-operation-catalog-four-interfaces/' | relative_url }}) is my own answer to that: a forge I host at home, where one Rust crate defines every operation once and the REST API, the MCP tools, the command-line client and the browser UI are generated from that definition. That article covers how the four surfaces are produced from one catalog; this one is about building it — the six gates, the parts I moved onto it, the machine I froze along the way, and the claim I still have not measured.

Where things stood when this phase started is worth being blunt about. The contract was finished and merged over many small pull requests. A mock server answered every operation with the example written into its own definition. Tests passed, formatting passed, the generated TypeScript client compiled. And no instance of the thing had ever run against a real database, my own repositories were still on GitHub, and the evidence behind "designed for small models" was a self-test rather than a model run. Everything real about the project was a schema and a promise.

## Six things an agent has to be able to do {#asked}

I never aimed at GitHub parity. A forge that an agent can drive without help is a far smaller product than GitHub, and a smaller product is one I can actually finish. What I wrote down instead were gates: scenarios phrased as something an agent must accomplish, each one runnable by a stranger who has never seen the repository. That phrasing matters more than it looks. An endpoint list tells you when you have written code; a gate tells you when the thing works.

| Gate | What has to happen |
| --- | --- |
| Contracts | The contract, its mock, its migrations, a typed UI shell and a twenty-task mock harness exist. |
| Repositories and users | An agent with only MCP access creates a repository, commits three files and reads them back. A browser and a search crawler can read it; an unauthorized caller cannot tell a private repository apart from one that does not exist. |
| Issues and events | An agent receives an assignment, asks a question inside the issue, and receives the reply a human types in a browser. |
| Pull requests | An agent carries an issue through a branch, a review and requested changes to a merge the server permits. |
| Checks and releases | Jenkins finds a failing pull request, the agent reads the failure, fixes it and merges on green; a webhook job publishes an artifact and a release. |
| Search, SSH and import | Existing repositories import with their history, and a backup restores into a clean forge. |

Three constraints had to survive the whole build, and in the end they were harder than any gate. No surface could get a private capability or a different permission model: if my browser may merge a pull request, an MCP connection may merge it under the same role checks. The frontend had to be good enough that I stop opening GitHub, which for a project I run alone is an expensive requirement I insisted on anyway. And small models had to stay inside the design test instead of becoming something I would "optimize later", which is how agent tooling usually ends up designed for the largest model in the room.

The plan's own estimate was 38 cumulative weeks. The gates closed in an ordered run instead: three weeks in, my own work moved onto the forge; six weeks in, the forge is where I work and GitHub is the thing I sync to.

## Why four generated surfaces drift {#context}

The design risk of a generated interface is not bugs. It is drift. If the REST layer and the MCP layer disagree about what a field means, nothing crashes: one caller gets the right answer and the other gets a plausible one, and the disagreement survives review because each file looks fine on its own. A forge with four surfaces multiplies that by four, and agents are exactly the callers who will quietly rely on whichever interpretation they happened to read first.

So the repository is thick with rules whose entire purpose is to make drift impossible to write down. An operation is defined once and every surface iterates that registry, so nobody may hand-write a route or a CLI flag for one endpoint. All decisions — permissions, validation, state transitions, which actions a caller is allowed to perform next — live in a core crate; the surfaces translate and may not decide, the storage adapters do input and output and may not decide either. The rest is enforcement rather than taste: the contract crate may not do input/output at all, HTML rendering crates are banned outright with a build test that checks the ban, and `unsafe` is forbidden across the workspace.

Two rules do most of the actual work. The first is provenance: a field, an enum value or an error code has to come from the plan or from a written decision, and an inferred shape must be marked as inferred. Open questions live in a table as numbered rows, and the instruction attached to them is to stop and get a decision rather than pick a shape that looks reasonable. The second is that every operation carries at least two examples which must survive a round trip through the serializer. That sounds like documentation hygiene until an example refuses to deserialize, at which point it is a test of whether the types describe the wire format at all.

The cost shows up in the tree. In the checkout I build from today, the plan has grown from 648 lines to 1,231; the registry holds 160 operations where it held 142; `docs/decisions/` holds ten written answers to questions an agent would otherwise re-litigate every time it works in the dark. Those documents are not ceremony. They are the reason an agent working on my forge at three in the morning invents slightly less than it otherwise would.

One more device belongs here, because it is the part of this project I keep promising you numbers about: an evaluation matrix of 40 scenarios across three models and three surfaces, 360 runs, meant to measure success rate, tool calls, tokens and how a caller recovers from a refused call. Every argument I make about interfaces for small models is borrowed from that matrix until it has been run.

## Closing the gates {#solving}

### An audit before the first table

The first real piece of work was not a feature but a comparison. Phase 0 had produced an initial PostgreSQL schema, and putting that schema next to the plan turned up errors no mock could ever see. The enum for kinds of actor had forgotten the `system` kind, and the enum for an author's relationship to a repository had invented three values that exist in neither GitHub's vocabulary nor my own documentation, including one called `mannequin`.

A mock validates shape. It cannot tell you that a value is invented, only that everyone agrees on it. So the habit started there: before a concept reaches a table, a person reads the plan and the schema side by side, and the fix goes in as an append-only migration with the change explicitly authorized rather than quietly widened.

Getting a server to actually start took several merges — pinning the build to a pinned toolchain, wiring startup to a database, then dispatching a real request through the core — and the last of them needed seven local checks green before anyone was allowed to merge. The distance between "a handler returns its example" and "a handler ran against a database" turned out to be worth all of that. The repository's public-visibility gate is a good example of why: it passes only if a browser and a crawler get exactly the documented HTML for a public repository, and if an unauthorized caller gets a response identical to the one for a repository that does not exist. That is a security property you can only claim by testing it as an equality rather than as an absence of visible leakage.

### The gate that decides whether this is usable

Of the six, the one I cared about most was the conversation gate: an agent gets an assignment, asks a question inside the issue, and receives a reply from a human who typed it into a browser. Everything else is plumbing beside it. A forge where an agent can read and write but never hear back is a tool that has to be babysat, and babysitting is the exact cost I was trying to remove. Passing it meant durable events, an inbox, and correlating a browser session with a client that polls, because an agent that is not allowed to poll needs the server to tell it something changed.

The pull request gate proved that branching, review and requested changes can carry an issue to a permitted merge — with one caveat I want to keep visible rather than bury: the "agent" in that fixture was scripted. It proves the forge permits the workflow, not that a model can drive it, and those two claims are not interchangeable. The checks gate put Jenkins in front of the forge, with a branch-source plugin discovering pull requests and both the webhook and the multibranch path running nightly. The last gate closed the loop that a self-hosted tool lives or dies on: import a GitHub repository with its history, back the forge up, restore it into an empty one, and check that the result is the same forge.

### Two rules that ended in deletions

The rule that took me longest to accept is that prose never closes an issue. Only an explicit, stored closing link does, and whoever merges has to already be allowed to close every issue those links point at, or the merge refuses before it does anything at all. I wanted `Closes #421` in a pull request body to work the way it does on GitHub, and what changed my mind was picturing the failure: an agent writes that sentence into a description it composed from a summary of a conversation it half-misread, and a merge silently closes someone else's open problem. That is data loss with a friendly face, and no amount of careful prompting prevents it.

The other deletion was bigger. GitGentic used to be able to create a commit through the API, and the browser had a file editor. Both are gone. The API, the CLI and MCP manage the forge; they do not write code. Code goes through Git over HTTPS or SSH, as it does everywhere else. Removing them was a breaking change inside a versioned API and needed a recorded owner decision before a single line moved, and it settled an argument that had been circling for weeks. A forge that lets an agent patch a file with a JSON call has forgotten that history, blame and review belong to Git and not to the thing that hosts it.

### Moving my own work onto the forge

The cutover was where the project stopped being a project. Before moving anything, pinned SSH checked the commit sitting at the head of each branch, and a bridge commit reproduced the tree of the last release built on the old host so the two were provably the same content. A recovery package — Git bundles plus the original tracker export — was restored in a test, and the restore reproduced all 383 references in the application repository and all seven in the plugin repository. Only then did the old repositories and the temporary archives get deleted.

Using my own forge to build my own forge then produced feedback I could not have reasoned out in advance, because the same agents that write the code now file the issues and squash-merge the pull requests. Assignees are actor identifiers, not handles, and an agent that assumes otherwise gets a validation error rather than a silent mismatch. Merging requires naming the commit the head is expected to be, so a pull request whose head moved during review is refused instead of merged blind. There is deliberately no operation that deletes a branch: you delete it with Git, which is the rule about code going through Git applied to the forge's own maintenance. Hooks in every clone block any commit or push aimed at the default branch, and merges are squash-only, because a history an agent can rewrite is a history nobody can audit afterwards.

What parity means here was measured rather than asserted. The merge methods were verified by looking at the topology of the commits that came out, not by trusting the API's report that a merge succeeded. Losing a role inside one live connection was tested next to a sibling permission that must not change. And the things that had not been proven were written down as not proven, which I would recommend to anyone building agent tooling: a system whose agents cannot say which of their claims they actually checked is worse than a system with fewer features.

### The day I froze my build machine

I made the same mistake twice, which is the plain way to describe it. Three continuous-integration jobs ran in parallel on my build machine, next to agent development stacks that each hold a compiler and a test database, on a machine with 16 GB of memory. Memory filled, the virtual machine froze, and work stopped. The runners came off that machine the same week and CI moved to ordinary hosted runners behind a single repository variable that every workflow reads, so no workflow file had to be edited to move them back later.

Two consequences are worth keeping in mind if you copy this. Live model evaluations became a manual trigger only, and a hook test fails the build if the scheduled trigger ever comes back, because a nightly model run on hosted runners is a bill I did not agree to. And hosted jobs are slower and colder than the cached self-hosted ones I had: about 25 seconds for the static checks, 13 minutes 45 seconds for the Rust job, 11 minutes 5 seconds for the browser tests, roughly 25 minutes of runner time per pull request on a private repository.

The incident that taught me more than the memory exhaustion: a pull request merged with failing Rust and browser checks and left the main branch red, because a new entry in an account menu broke a test that asserted the old menu. The fix was to the test's expectation, not to the rule. A gate is only a gate if something refuses to let you step over it, and mine could be stepped over by a merge that nobody re-checked.

### Screens good enough that GitHub stays closed

I asked for the frontend to be finished twice, which is a fair description of how frontend work goes on a project like this. The first round landed as seven rollouts in a single day — the missing screens, a screen for everything a browser session may call, commit lists, bounded diffs, labels, activity feeds, short commit links that resolve to real commits, inline review comments inside the diff — and the entry bundle was 19.98 kB gzipped. The second round was a rework: a grouped side menu, restructured settings for accounts and organizations, notifications that say what they are about, and the import of a whole GitHub organization in the same change, at 20.55 kB gzipped.

The rule that makes that pace possible is the one that makes the frontend boring: the client only draws. It renders facts and the actions the server already decided are permitted, it has no private endpoints and no business rules of its own, and when a screen needs something it cannot display, the fix is to add it to the API instead of computing it in the browser. A client with no decisions to make is small, fast, and unlikely to contradict the server, and it is also why seven frontend changes could land in one day without colliding.

The organization import shows the design rules earning their keep. It accepts GitHub's own organization URL as well as the short form, stores one normalized shape, and states once in the job's own messages what the token could actually read — no token at all, private repositories listed with both counts, or nothing listed plus what the token would need. It does not probe for that answer; it reads it out of GitHub's listing response, which was my agent's choice and is recorded as such. And a repeated import now reports a repository that already exists as already present rather than as a failure, with that state living on the per-item record instead of on the job, because a job that cannot distinguish "nothing to do" from "something went wrong" is useless to anyone retrying it.

## The rules that ended up as code {#solution}

All of the above sounds abstract until you look at one entry and count what it produces. This is the definition of creating an invitation, an operation that gained retry safety at the very end of the run:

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

Twelve lines of constants produce the REST route, the MCP tool, the CLI subcommand, the OpenAPI path, the generated client method and the browser form, because every surface walks the same registry. The flattened options are where the idempotency key lives, shared by every write rather than reinvented per endpoint, so a client that retries after a dropped connection creates one invitation instead of three. That is the difference between a forge an agent may drive unsupervised and one it may not, and it arrived as a small change on the last day rather than as a design insight.

The same holds for the rules with teeth. "Prose never closes an issue" is a paragraph in a decision record and a guard in the merge path. "GitHub wins when the same branch changed on both sides" is a sentence someone wrote down and a branch in the sync worker. "The API does not write code" is two deleted features and a migration. A rule that exists in exactly one place, and that every surface reads from that place, has nowhere to drift.

The development loop is the part of this that a reader could actually copy, and it is where the frozen machine is encoded as a script instead of as advice on a wiki page. Each feature gets its own Git worktree and its own compiler target inside one shared cache, and the cache is what holds the lock that keeps parallel builds from filling the machine again:

```bash
# one incremental build, against its own disposable PostgreSQL created before the run
GITGENTIC_DEV_CACHE=$HOME/scratch/gitgentic/cargo \
GITGENTIC_DOCKER_PATH_MAP=$HOME/$USER \
  sh scripts/dev-cargo.sh 'cargo test -p gitgentic-core'

# the full gate before a pull request may be opened
sh scripts/dev-cargo.sh 'cargo xtask all --check'
```

Substitute your own scratch directory and user name; what matters is the shared cache and the pinned toolchain image, not the particular paths. When free space drops under 25 GB the script throws away the longest-unused target of another worktree, since one target grows to about 11 GB and a deleted one only costs a rebuild. Writing happens in parallel — one branch, one worktree per feature — while builds, the local stack and the test database stay strictly one at a time. The measured price of that discipline is unimpressive in the good way: the full gate, formatting, linting, the build, workspace tests against a live server with the CLI checked against it, a restore round trip and the generator checks, ran cold in 324 seconds with 494 tests passing and none failing.

The local stack is the other half of the loop, and it is what makes interface work possible in an agent environment with no browser and no passkeys:

```bash
export GITGENTIC_DEV_DIR=$HOME/scratch/gitgentic/stack
export GITGENTIC_SERVER_BIN=$HOME/scratch/gitgentic/cargo/target/debug/gitgentic-server
sh scripts/dev-stack.sh up    # PostgreSQL 18, the server, the dev web server
sh scripts/dev-stack.sh seed  # accounts plus 20 repositories of awkward test data
```

Passkeys cannot be enrolled from an embedded browser panel, so the seed registers an account through the public API, verifies it with the token written to a local mail file, and inserts a session row containing the hash of a random secret stored in a file readable only by its owner. Sessions load only at startup, so the seed restarts the server. The sign-in shortcut is a dev-server plugin that exists only when an environment variable points at that session file, and the merged change checks that the production bundle contains no trace of it. A convenience that leaks into a build is a vulnerability with a ticket number attached, so the check travels with the merge.

The last piece, two-way sync with GitHub, is where the build met a peer I do not control. One token per linked pair — my personal account to its GitHub counterpart, each organization to its mirror — moving repositories, branches, tags, issues, pull requests, comments, labels and milestones in both directions, with repository generations sharing their Git objects through hard links because every merge creates a new generation and a forge that syncs constantly would otherwise duplicate every object it touches.

I tested it against a throwaway organization with three disposable repositories and a fine-grained token. A change arrived in at most about 100 seconds, in both directions, and by the end branches and tags matched on both sides. A branch changed on both sides resolved to GitHub winning, which is the rule I chose rather than the rule I would have liked, because "whichever side I noticed last" is not a rule. A protected default branch that refused a push was resolved by opening a pull request on GitHub, and the fix came back the other way on its own.

That hour of real traffic found four bugs no fixture had found: a milestone without a due date was refused outright, a label renamed during a comparison was duplicated instead of renamed, a title changed on GitHub at the same moment was overwritten, and a token without write access produced no reason at all. A fifth was worse than the rest, because a refused item that had meanwhile been deleted left its entire repository blocked. I would also flag the decision I took against my agent's advice: public GitHub repositories sync in both directions even though every repository in my forge is private, so local branches and comments on those repositories become public. For the organization I use for paid work, the first phase reads from GitHub only. And GitGentic never sends mail to a GitHub user who has no account here; GitHub may notify its own users about synced activity because GitHub sent that mail, and my forge does not get to introduce itself to a stranger's inbox because a mirror decided their issue had a comment. Releases, reviews, reactions, assignees and repository settings are not synced at all, which is a limit I would rather state now than discover later.

Running it in anger found the rest. A deploy of the forge cut external health checks for about 17 seconds while migrations ran. Another deploy came up with broken web and API routes because a file permission on a proxy configuration did not survive the rollout. Neither is an architectural lesson; both are the reason I keep a written list of what has not been checked.

## What I still cannot prove {#conclusion}

The evaluation matrix designed at the start of this project has not been run in the form it was designed. Forty scenarios against three models across three surfaces is 360 runs; the model I can host locally covers 120 of those cells, and the small hosted models and the frontier models need paid credentials and a decision about which ones are worth the money. So the claim at the centre of GitGentic — that an interface built from one catalog is measurably better for small models than a human-shaped one — is currently supported by the design, by the gate fixtures, and by six weeks of agents working in the forge every day. It is not supported by the measurement I designed for it. That is a hole I intend to fill rather than argue around, and I would rather say it here than have you find it later.

The rest of the debt is smaller but worth listing, because this is where a project like this actually rots. The automated browser tests ran against a mock server rather than against the live instance. The live end-to-end tests for pull requests were not re-run after a change that separated application sessions from browser sessions. Webhook redelivery was verified up to the point where a delivery is scheduled, not to the point where it arrives. Force pushes and private fork heads in timelines, the cost of resolving short commit links under load, a second page of an activity feed against real data and a signed-out home page are all items on a list I keep rather than a list I have cleared. The pattern is consistent enough to state plainly: the contract and the gates are trustworthy, and the last centimetre — a real browser, a real remote, real load — is where the unpaid invoices sit.

If I did it again, most of what I would change is ordering rather than effort. Write the gate before the feature and phrase it as something an agent must accomplish, because that phrasing is what tells you when you are finished instead of what tells you that you are busy. Compare a generated schema against its source before it becomes a table, because a mock will happily agree with an invented value. Treat a deletion as delivery: removing the API's ability to create commits did more for the coherence of the product than anything I added that month, and it cost one pull request. Write decisions down in the repository, because an agent with no decision record will confidently make one for you. Put operational discipline into a script and a test, because a rule that lives only in prose is a rule that a busy week steps over — that is literally how my build machine froze. And test against a peer you do not control, because an hour against a real remote found four bugs that every fixture in the repository had missed.

Six weeks in, the part I did not expect is how much using the thing changed what it needed. The idempotent invitation retry, an import that reports what its token could read, a per-item "already present" state instead of a job that mixes success with nothing-to-do, a sync that tells you why a token cannot write: none of those came from the plan. They came from running the forge on my own repositories, with agents merging into it and my own Ansible playbooks living inside it. The gates are what made it correct. Using it is what made it usable, and I would not have found the second half by designing harder.
