# kherm

Plan for sending Hermes prompts to a remote machine from KDE's KRunner.

## Goal

Enter a prompt in KRunner and explicitly submit it to a configured Hermes
instance, including one running on another machine. The runner must never
silently fall back to launching a local Hermes instance.

An example query could be:

```text
hermes summarize the latest deployment logs
```

KRunner should show a submit action for the prompt. Merely typing or matching
the query must not send it.

## Connection design

Keep the KRunner runner independent of the connection method. A connection
profile identifies a remote target and a transport; the transport submits the
prompt and reports completion or an actionable error.

Evaluate these transports:

1. **SSH (recommended first backend):** connect to a configured SSH host alias
   and invoke a fixed, non-interactive Hermes command or small remote helper.
   Reuse OpenSSH configuration, keys, and agent forwarding behavior rather
   than asking for SSH passwords in KRunner. First verify how Hermes accepts a
   non-interactive prompt; pass prompt data over standard input to a helper
   rather than interpolating it into a shell command.
2. **Hermes dashboard API:** support a dashboard URL only if Hermes provides a
   documented, supported API for prompt submission. Prefer tokens or another
   supported credential flow, store secrets in the desktop secret service, and
   never save passwords in ordinary KRunner configuration.
3. **First-party desktop integration:** consider this if the Hermes desktop app
   exposes a documented IPC or API for remote sessions. Avoid depending on
   private application internals.

SSH is the initial recommendation because it can reach a remote host without
assuming that a dashboard API exists. Keep the transport boundary so a
documented API or desktop integration can be added later without changing the
KRunner query flow.

## Proposed implementation

- Implement a KDE KRunner runner that recognizes a `hermes` trigger and treats
  the rest of the query as prompt text.
- Add configurable connection profiles, including the transport, remote
  target, and any non-secret options. Let the user choose a default profile.
- Submit only when the user activates the result. Run network/process work
  asynchronously, enforce a timeout, and provide visible success, failure, and
  cancellation feedback.
- For SSH, use the system SSH client with the user's SSH configuration and
  normal host-key verification. Use a fixed remote command and a well-defined
  stdin protocol for prompt data; do not construct shell commands from prompt
  text.
- Keep any API credentials in the desktop secret service. Do not log prompts
  or credentials, and do not send query text to a remote service before
  activation.

## Delivery stages

1. **Validate the remote interface:** determine the supported non-interactive
   Hermes invocation or whether a small remote helper is needed. Confirm how
   it returns completion and errors. If unavailable, investigate documented
   dashboard API support before choosing another backend.
2. **Build the SSH MVP:** add the KRunner plugin, a single SSH connection
   profile, explicit submit action, asynchronous execution, and clear
   connection/error feedback.
3. **Add coverage and packaging:** test query parsing, profile selection,
   stdin transport, failures, and cancellation; package and install the
   plugin using the KDE-supported KRunner interfaces.
4. **Evaluate additional transports:** add dashboard or desktop-app support
   only against documented interfaces and supported authentication flows.

## Acceptance criteria

- A prompt can be submitted from KRunner to Hermes running on a remote
  machine.
- The remote target is explicitly configured; there is no local-only behavior
  or silent local fallback.
- Typing a prompt does not submit it until the user activates the result.
- Connection and authentication failures are visible and do not expose
  credentials.
- Prompt text is treated as data, not concatenated into a shell command.
