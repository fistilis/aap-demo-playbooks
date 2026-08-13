# aap-demo-playbooks

Playbooks used by the **Enterprise AI Ops** demo (`demo-enterprise-ai-ops.md`) in the
ANSTRAT-1891 (Abbenay) workstream. These back the AAP job templates that Claude Code
launches during the demo.

## `rolling_openssh_update.yml`

A realistic zero-downtime rolling security update of `openssh-server`:

- `serial: 1` — one host at a time across the fleet
- pre-check → back up `sshd_config` → update package → restart `sshd` → post-verify
- `max_fail_percentage: 0` — a failed health gate halts the rollout
- restart and health-gate are skipped in check mode, so a dry run is clean

**Demo usage:** the *Rolling OpenSSH Update* job template runs this as a **Check
(dry-run)** job limited to `localhost`, so it reports what would change without
modifying any host. To use it for real, set the template to **Run** and remove the
`localhost` limit so it targets the fleet groups (e.g. `production`, `webservers`).
