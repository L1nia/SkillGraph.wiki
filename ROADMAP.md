**English** | [[Русский|ROADMAP-ru]]

# SkillGraph — roadmap and next-version context

## AI client connections

Integration must not be tightly coupled to Cursor. The MCP server remains a
provider-neutral core, while configuration for each client is implemented as a
separate adapter.

Planned adapters:

- Codex — the basic connection and write tools are implemented;
- Cursor;
- Claude Desktop and Claude Code;
- VS Code / GitHub Copilot when MCP support is available;
- other local and remote MCP clients;
- manual generation of a ready-to-use configuration for an unknown client.

In the future, the application should display the list of clients, their
connection status, configuration path, and the result of a test
`resolve_task_context` call. Adding a new client must not change the registry,
graph, or skill formats.

## Remote registries

Version 0.8 provides two read adapters: GitHub/GitLab and an arbitrary HTTPS
server returning a SkillGraph registry, an array of skills, `items` with
Markdown in the `content` field, or a single Markdown document. A repository is
not cloned, and tokens are used for one request only and are never stored in the
registry. See `REMOTE-SOURCES.md` in the main repository for details.

Next steps for remote sources:

1. preview changes before applying them;
2. provide an explicit conflict strategy: keep local, accept remote, or create
   a new version;
3. use ETag- or commit-based updates to fetch only changed documents;
4. store credentials securely through Windows Credential Manager;
5. support OAuth for GitHub/GitLab and OpenID Connect-compatible servers;
6. add a push adapter only after receiving separate user permission;
7. provide MongoDB/CouchDB adapters through the same source contract.

## Agent-oriented environment

The goal is to give each agent its own role and skill set without duplicating
skills or coupling the core to a specific model. An agent stores references to
the shared registry, and SkillGraph builds the allowed task context for it.

### Implemented in 0.9

- an `agents` collection in `registry-v2` with safe migration of existing
  registries;
- agent profiles with name, role, provider, color, status, description, and
  permissions;
- agent root skills as references to the shared registry in `follow-registry`
  mode;
- manual skill assignment through a dialog and drag-and-drop from the
  navigator;
- agent assignment to projects without copying skills;
- a dedicated **Agents** section with **Profiles** and **Route** modes;
- horizontal project lanes from task to result, with each agent's allowed skill
  chain.

Automatic task-text routing, the `resolve_agent_context` MCP tool, handoff, and
auditing were implemented as the next part of the 0.9 work.

### Implemented in the 0.9 continuation (items 6–10)

- `resolve_agent_context` combines project and agent roots and validates the
  assignment, read permission, and remote-source trust policy;
- a recommendation-only task router evaluates role, keywords, priority, and
  skill relevance, shows confidence and an explanation, but does not launch an
  agent;
- a `handoff` entity and UI for transferring the task, result, open questions,
  and used skills between assigned agents;
- local restrictions: agent permissions, a project allowlist derived from
  assignments, and blocking untrusted remote skills by default;
- a local audit log containing the agent, project, action, skills, context
  resolution duration, and context size;
- MCP tools `route_agent_task`, `create_agent_handoff`, `list_agent_audit`, and
  `record_agent_outcome`.

### Implemented in the 0.9 continuation (items 11–12)

- one runtime contract for Codex, Cursor, Claude, Copilot, local, and other
  clients without changing the agent, project, or skill model;
- a capability matrix that is read-only by default and checks agent permissions
  separately before write operations;
- a **Runtime** screen and the `list_agent_runtimes` MCP tool for viewing
  adapters;
- an **Evaluation** screen for local comparison of task execution with and
  without a SkillGraph chain by success, usefulness, and duration;
- MCP tools `record_agent_evaluation` and `list_agent_evaluations`;
- evaluation records do not require storage of the original user prompt.

The next level of development includes capability tokens for each AI client,
client-side confirmation for dangerous write calls, parallel handoff branches,
and automated execution of reproducible task suites.

### Runtime and audit refinements in 1.0

- all supported client connections receive the calling-provider identifier via
  `--client-provider`;
- `agent.provider` is checked before `resolve_agent_context` and
  `record_agent_outcome`: Codex cannot execute a Cursor profile and vice versa;
- Task Manager runs through any provider assigned in its own profile and creates
  cross-provider plans and handoffs without being coupled to Codex;
- `list_agent_handoffs` acts as the incoming queue for a target runtime;
- resolving the target runtime context automatically accepts a pending handoff,
  while recording an outcome completes it automatically;
- the routing, context, handoff, and result audit is created automatically by
  MCP and stores the assigned, calling, and actual provider;
- connecting MCP is not treated as launching an external application: Cursor
  executes a task only when Cursor itself requests its queue and context.

### Implemented: hybrid autonomous runs (version remains 1.0)

- a Task Manager from any provider creates a persistent run and a plan of
  dependent subtasks;
- Codex, Cursor, Claude, Copilot, local, and custom providers register separate
  runtime sessions, receive only tasks for their provider, and claim them with a
  lease token;
- parallel read/review stages are allowed, while writes to one project are
  protected by a single project-write lease;
- the **Execution** tab displays a horizontal agent swimlane graph,
  dependencies, progress, the current stage, and connected runtime state;
- pause, resume, cancellation, retry after failure, and safe requeue after lease
  expiration are supported;
- the queue, results, and artifacts are restored after desktop and MCP restarts;
  a project with an unfinished run cannot be deleted;
- desktop and MCP use a shared inter-process lock and registry revision to avoid
  overwriting each other's newer changes.

The next step is a dedicated worker loop or activation command for Codex and
Cursor, configurable confirmation policies for write tasks, and queue-limit
management from the UI.

### Stage 1. Agent model

- add an `agents` collection to `registry-v2`;
- define stable `id`, display name, role, provider, description, status, and
  root-skill list fields;
- store assignments as skill ID references in `follow-registry` mode;
- allow one skill to serve multiple agents without copying it;
- provide a migration that keeps existing registries valid.

Definition of done: an agent can be created and deleted without changing
skills, and a skill version update is automatically visible to every assigned
agent.

### Stage 2. Agent workspace UI

- add a dedicated **Agents** section to the navigator;
- show an agent card with its role, assigned root skills, and allowed dependency
  chain;
- support drag-and-drop of a skill onto an agent and between agents;
- provide **available to agent**, **shared**, and **conflicting** filters;
- color graph nodes by agent without duplicating nodes;
- support bulk assignment and unassignment with confirmation.

Definition of done: before connecting an AI client, a user can understand which
instructions each agent will receive.

### Stage 3. Agent context resolution

- add a `resolve_agent_context` MCP tool;
- accept agent ID, task, project, and active files as input;
- order context as project skills → agent skills → dependencies →
  recommendations;
- detect conflicting rules, cycles, and unavailable versions;
- enforce a context limit and produce short summaries for chains that do not
  fit;
- return `requiredOrder`, selection reasons, and full text only for genuinely
  required skills.

Definition of done: the same request for different agents produces different,
explainable, and reproducible chains.

### Stage 4. Task routing

- match tasks to agents by tags, role, and skill graph;
- provide recommendation mode without automatic launch;
- show confidence and explain why an agent was selected;
- allow a manual user override;
- provide a fallback agent and block routing while conflicts remain unresolved.

Definition of done: SkillGraph recommends an executor but does not launch an
agent or transmit data without explicit user configuration.

### Stage 5. Collaboration and context handoff

- define a `handoff` containing source agent, target agent, task, result, open
  questions, and used skills;
- represent sequential and parallel stages as a graph;
- prevent cyclic task transfers;
- maintain a shared decision log and artifact references;
- allow another provider to continue a task without copying the registry.

Definition of done: another agent can continue the work with only the allowed
context, a verifiable history, and current skill versions.

### Stage 6. Permissions and security

- give agents separate read, create, modify, link, and delete permissions;
- keep remote registries read-only by default;
- confirm dangerous MCP tools on the AI-client side;
- define project, source, and data-type allowlists for each agent;
- audit every change with agent, client, and source information;
- protect against instructions received from an untrusted remote skill.

Definition of done: assigning a skill never expands agent permissions
automatically.

### Stage 7. Observability and quality evaluation

- log which agent, project, and skill set were used;
- record context-resolution duration and transferred instruction size;
- record task success and a manual usefulness rating for skills;
- detect unused, duplicate, and conflicting skills;
- compare results with and without a chain without storing sensitive user
  requests by default.

Definition of done: a user can understand why an agent received a skill and
whether that skill improved the result.

### Stage 8. Provider-neutral runtime

- define one agent-adapter contract over MCP;
- provide Codex and Cursor as the first implementations;
- add Claude, Copilot, and local models as independent adapters;
- check capabilities before exposing write tools;
- enable remote runtimes only after authentication, encryption, and explicit
  session-lifetime controls are available.

Definition of done: adding a new AI client does not require changes to the
agent, skill, project, or graph formats.
