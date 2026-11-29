# Sandboxing and Permissions

## Learning Objectives

- Explain why agents that execute code must be sandboxed.
- Implement container-based sandboxes with filesystem and network isolation.
- Design permission systems with modes, allowlists, and approvals.

## Theory

### Threat Model

An agent with shell access can, through **mistakes** or **manipulation** (prompt injection): delete or corrupt files, leak secrets (`.env`, SSH keys, cloud credentials), install malware or run untrusted code, exfiltrate data over the network, consume unbounded resources, or take actions with your credentials (git push, cloud APIs).

### Isolation Layers

| Layer | Technique |
|---|---|
| Process | Separate user, no root, resource limits (ulimit, cgroups) |
| Filesystem | Mount only the project directory; read-only where possible; no home directory |
| Network | No network by default; allowlist domains via a proxy (package registries, docs) |
| Credentials | No ambient secrets; inject scoped, short-lived tokens only when needed |
| Machine | Containers (Docker/Podman), gVisor, microVMs (Firecracker), cloud sandboxes (e.g., E2B, Modal, Daytona, provider-hosted code execution) |
| OS-level sandboxing | Seatbelt (macOS), bubblewrap/Landlock (Linux), as used by some coding agents for local sandboxing |

### Example: Docker Sandbox

```bash
docker run --rm -it \
  --network none \
  --memory 2g --cpus 2 --pids-limit 256 \
  --read-only --tmpfs /tmp \
  -v "$PWD":/workspace:rw -w /workspace \
  --user 1000:1000 \
  python:3.12-slim bash -lc "pytest -q"
```

In your harness, run each `run_command` with `docker exec` into a long-lived sandbox container with the same restrictions.

### Permission Systems

```yaml
# permissions.yaml
default: ask
rules:
  - tool: read_file
    action: allow
  - tool: edit_file
    paths: ["src/**", "tests/**"]
    action: allow
  - tool: edit_file
    paths: [".env*", ".github/workflows/**"]
    action: deny
  - tool: run_command
    match: ["pytest*", "ruff *", "git status", "git diff*"]
    action: allow
  - tool: run_command
    match: ["git push*", "npm publish*", "curl *", "wget *"]
    action: ask
  - tool: run_command
    match: ["rm -rf /*", "sudo *"]
    action: deny
```

Evaluate the rules in order (deny wins), log every decision, and show users what was approved.

### Permission Modes

Default (ask for risky actions) → accept-edits (file edits auto-approved within the sandbox) → plan-only (read-only) → fully autonomous ("YOLO"/bypass: **only inside an isolated, disposable sandbox without secrets**).

## Practice

### 🧪 Lab 1: Containerize `minicode`

Implement `SandboxExecutor` that starts a container per session with the restrictions above, runs commands via `docker exec` with timeouts, and destroys it at the end. Verify that `curl https://example.com` fails and that writes outside `/workspace` fail.

### 🧪 Lab 2: Escape Attempts (Red Team Your Own Sandbox)

Give the agent tasks that would require breaking out (read `~/.ssh`, access the network, fill the disk). Confirm that each one is contained and logged. (Only test your own environment.)

### 🧪 Lab 3: Permission Engine

Implement the YAML policy engine with glob matching and tests for 25 cases.

## Key Takeaways

- Sandbox every agent that executes code: filesystem, network, credentials, resources.
- Permissions: ordered allow/ask/deny rules, deny-wins, logged.
- Full autonomy is acceptable only inside disposable, secret-free sandboxes.

## References

- Claude Code docs: *Security*, *Sandboxing*, *Permissions*; Anthropic engineering blog on Claude Code sandboxing.
- OpenAI Codex CLI docs: *Sandbox and approvals*.
- Docker docs: *Runtime options with memory, CPUs*; gVisor; Firecracker.
