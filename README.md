# MCP Server Permission & Supply-Chain Guide

A practical, platform-agnostic guide for deciding whether to connect a
third-party Model Context Protocol (MCP) server to an AI client. Use it
**before installing or enabling a server**, then repeat the review when its
version, permissions, tools, or operator changes.

An MCP server exposes capabilities such as tools, resources, and prompts to a
client. A server may receive information the client sends to it and may act
with the permissions and credentials it is given. Treat both the server and
its responses as untrusted until reviewed: a useful tool is not necessarily a
safe tool.

## Quick start

1. Define the job the server must do and the minimum data and actions it needs.
2. Identify exactly what will run or which remote service will receive requests.
   Record the source, publisher, version or image digest, transport, and client
   configuration. Do not run an installation command merely to inspect it.
3. Work through the checks below. Inspect documentation, source and configuration
   where available, and ask the operator for missing evidence. Mark unknowns
   explicitly; a marketplace listing or a high download count is not proof of safety.
4. If a trial is safe, test in isolation with restricted access and non-sensitive
   data. Record what you observe; do not use production access just to evaluate it.
5. Copy the [audit template](#audit-template), record evidence and the decision,
   and get the appropriate owner to approve any accepted risks before production
   use. Monitor and revisit access; disconnect the server if its behavior or
   scope is unexpected.

**Decision rule:** Do not connect a server if its identity, requested access, or
data handling cannot be understood, or if its permissions exceed the intended
job without an approved mitigation. “Unknown” is not a pass.

## Understand the transport

| Transport | Where the server runs | Main risks and checks |
| --- | --- | --- |
| Local **stdio** | A process launched by the client on your machine or in your environment; messages use standard input/output. | The launch command can execute code with the process user's privileges. Review the executable, arguments, working directory, environment, dependencies and any container mounts. Limit OS permissions and network access where possible; stdio does **not** make a process sandboxed. |
| Remote **HTTP** (including Streamable HTTP and older HTTP+SSE) | A service reached over a network. HTTP+SSE is an older transport; some clients still use it. | Your requests and tool data cross a network to an operator. Verify the exact endpoint, operator, TLS, authentication, authorization, redirects, data retention and downstream providers. Restrict outbound access where practical. |

Both transports can expose sensitive data or perform unwanted actions. A local
server can call remote APIs; a remote server can receive credentials or data
through requests. A container or TLS alone does not establish trust.

## Vet the server

### 1. Identity and supply chain

- [ ] Confirm the publisher and operator through an independent, trusted source.
      Check that repository, package, image and endpoint names match; look for
      impersonation or unexpected ownership changes.
- [ ] Find the source and license, release history, maintainers, security contact
      and vulnerability disclosure process. Review known advisories for the server
      and relevant dependencies. Lack of public source or a security process is a
      risk to assess, not proof of compromise.
- [ ] Inspect installation and launch instructions before running them, including
      scripts, package lifecycle hooks, container entrypoints and commands fetched
      from the internet. Prefer a trusted registry and a pinned version or image
      digest; verify signatures or checksums against a trusted publisher when
      available. Pinning improves reproducibility but does not prove safety.
- [ ] Review dependencies and update practices, including who can publish updates.
      Avoid unreviewed automatic upgrades; re-review changes before updating.

### 2. Permissions and capabilities

- [ ] Inventory the tools, resources and prompts exposed by the server, including
      destructive actions, writes, execution, network access and whether tool
      definitions can change. Compare them with the intended job.
- [ ] For filesystem access, record the actual paths and read/write permissions.
      Prefer a dedicated directory with only necessary files; avoid home directories,
      credential stores, unrelated projects and broad host mounts. Enforce limits
      using OS or container controls, not just a prompt to the model.
- [ ] For APIs, record the account, endpoints, scopes and actions. Use a dedicated
      identity with the narrowest permissions and shortest practical lifetime;
      prefer read-only access when writes are unnecessary. Verify whether the
      server can create, delete or share data beyond the stated task.
- [ ] Check client approval settings for tool calls, especially writes, execution
      and external requests. Approval is a useful safeguard, not a substitute for
      access controls. Verify which arguments and destination will be visible
      before approving.

### 3. Credentials and data

- [ ] List every credential and data category the server can access or receive.
      Check how secrets are supplied, stored, transmitted and rotated; avoid
      embedding them in commands, source, images or configuration committed to
      version control. Environment variables can also be inherited, logged or
      exposed to the process: provide only what is needed.
- [ ] Check logs, error reports, telemetry and subprocesses for possible credential
      or data leakage. Do not paste secrets into the audit record, screenshots,
      prompts or issue reports. Use a secret manager where supported.
- [ ] For remote services, verify who can access submitted data, retention and
      deletion policies, training or secondary use, and any subcontractors or
      onward transfers. Ensure this is appropriate for the data classification.
- [ ] Treat tool output, resource content and tool descriptions as untrusted:
      they can contain instructions intended to manipulate the client or cause
      data exfiltration. Do not let retrieved content override user instructions
      or justify granting extra permissions.

### 4. Trial, operate and retire

- [ ] Test in an isolated environment with a dedicated low-privilege account,
      test data and restricted network/filesystem access where possible. Observe
      requested tool calls, files changed and network destinations. A clean
      trial does not guarantee future safety.
- [ ] Record the approved version, permissions, owner and review date. Monitor
      relevant logs and alerts without storing secrets; re-review on updates,
      permission changes, new tools, operator changes or incidents.
- [ ] Know how to disable the server, revoke its tokens, remove its configuration
      and investigate or rotate exposed credentials. If compromise is suspected,
      disconnect it and follow your incident-response process.

## Audit template

Copy this section for each server and version. Record links or references as
evidence, not credentials or sensitive data. Use **Pass**, **Fail**, **Unknown**
or **Not applicable** for each check; explain why an item is not applicable.

### Server and intended use

- Server name and purpose:
- Publisher and operator:
- Source/package/image and exact version or digest:
- Client and environment:
- Transport and launch command **or** remote endpoint (omit secrets):
- Data classifications and intended users:
- Reviewer, owner and review date:

### Findings

| Check | Status | Evidence, risk or mitigation |
| --- | --- | --- |
| Publisher, operator and source verified | | |
| Release, dependencies, advisories and install/launch reviewed | | |
| Tools, resources and prompts inventoried | | |
| Filesystem paths and read/write access minimized | | |
| API identity, scopes and actions minimized | | |
| Credentials, logs and telemetry reviewed for leakage | | |
| Network destinations and remote data handling reviewed | | |
| Tool-call approvals and untrusted output risks assessed | | |
| Restricted trial and observed behavior reviewed | | |
| Monitoring, update review and revocation plan established | | |

### Decision

- Decision: **Approve / Approve with conditions / Reject / Defer**
- Unresolved failures or unknowns, conditions and compensating controls:
- Risk owner and approval:
- Review trigger or next review date:
- Revocation and incident contact or procedure:

Approval applies only to the recorded version, configuration and use. Do not
approve with conditions unless the owner accepts the residual risk and the
conditions are enforceable and tracked.

## Further reading

- [MCP documentation](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP security best practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- [MCP transports](https://modelcontextprotocol.io/specification/draft/basic/transports)
