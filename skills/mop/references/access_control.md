<!-- Generated from server/pkg/prompt/command_references/access_control.md via `make sync-cli-docs`. Do not edit directly. -->

# RBAC Roles, Role Assignments & Private Resource Access Control

Use these commands to inspect and manage workspace RBAC roles, member/agent role assignments, and private agent or runtime visibility grants.

> **Hard Safety Boundary (Host-Only Writes):** All role and resource grant mutation commands (`role create|update|delete`, `workspace member role add|remove|set|bulk-reassign`, `agent role add|remove|set`, `agent access grant|revoke`, `runtime access grant|revoke`) are **host-only and strictly forbidden inside Mopheus agent tasks**.
> - CLI rejects task invocations immediately with `AGENT_COMMAND_FORBIDDEN`.
> - Backend API rejects task tokens (`moc_task_*`) with HTTP `403 RBAC_MUTATION_HUMAN_ONLY` before scope checks.
> - Inside an agent task, run only read-only inspection commands (`role list|get|scopes`, `workspace member access get`, `workspace member role list`, `agent role list`, `agent access get`, `runtime access get`) and report the recommended commands to a human workspace Owner/Admin. Do NOT retry or attempt to bypass the restriction.

## Three-Layer Permission Mental Model

1. **Workspace RBAC Roles & Scopes (Functional Permissions)**:
   - Built-in member roles provide baselines: `Observer` already includes `tickets:write`, `comments:write`, and `files:write`, and only lacks `agents:execute` to invoke agents.
   - Each scope requires an explicit ownership rule: `<scope>=<self_only|workspace_visible>`.
     - `self_only`: applies only to resources owned by or explicitly granted to the actor.
     - `workspace_visible` applies to workspace-visible resources and is required by `assets:credentials:use`. `assets:grant` supports both rules.
   - `assets:credentials:write` accepts both rules and defaults to `self_only`.
   - Run `mop role scopes --output json` to query the target server's authoritative scope catalog.
2. **Additive Role Bindings (Member / Agent → Roles)**:
   - Backend `PUT .../roles` replaces ALL roles. Always prefer incremental `add` / `remove` over `set` so you do not accidentally drop a member's base role (such as `Observer` or `Member`).
   - Destructive and full-replacement commands (`role delete`, `workspace member role set`, `workspace member role bulk-reassign`, `agent role set`, `agent access revoke`) require `--yes` in non-interactive shells or fail with `CONFIRMATION_REQUIRED`.
3. **Private Resource Visibility Grants (Agent / Runtime → Member or Custom Role)**:
   - Private agents and runtimes require an explicit Member Grant or Role Grant even when the caller holds `agents:execute`.
   - When an agent runs on behalf of a human member, effective permissions are the intersection `Executor ∩ Origin`.

## ID Distinction Reference

Do NOT mix `workspace_member.id` and `userId`:

| Parameter | Required ID | How to Resolve |
| --- | --- | --- |
| `workspace member access get <member-id>` | `workspace_member.id` (`id` field) | `mop workspace member list --output json` → `.id` |
| `workspace member role list\|add\|remove\|set <member-id>` | `workspace_member.id` (`id` field) | `mop workspace member list --output json` → `.id` |
| `agent/runtime access grant --type member --grantee-id <id>` | `userId` | `mop workspace member list --output json` → `.userId` |
| `agent/runtime access grant --type role --grantee-id <id>` | Custom `roleId` | `mop role list --output json` → `.roles[].id` |

## Standard Least-Privilege Playbook

Example: grant an existing `Observer` member access to one private agent without exposing other agents or overwriting their `Observer` role.

```bash
# 1. Inspect authoritative scope catalog and target member's workspace_member.id
mop role scopes --output json
mop workspace member list --output json

# 2. Create a minimal custom role with explicit self_only ownership rule (host-only)
mop role create \
  --name "Blog Writer User" \
  --description "Allow executing specifically granted private Blog Writer agent" \
  --scope agents:execute=self_only \
  --output json

# 3. Incrementally add the role while preserving the member's existing Observer role (host-only)
mop workspace member role add <member-id> --role-id <role-id> --output json

# 4. Bind the private agent to the custom role via Role Grant (host-only)
mop agent access grant <agent-id> --type role --grantee-id <role-id> --output json

# 5. Read back both sides to verify effective access
mop workspace member access get <member-id> --output json
mop agent access get <agent-id> --output json
```

## Command Summary

- `mop role list [--page N] [--per-page N] [--full-id] --output json`
- `mop role get <role-id> --output json`
- `mop role scopes --output json`
- `mop role create --name <name> [--description <text>] [--scope <scope>=<self_only|workspace_visible>...] --output json` *(host-only)*
- `mop role update <role-id> [--name <name>] [--description <text>] [--scope ... | --clear-scopes] --output json` *(host-only; omitting both preserves existing scopes)*
- `mop role delete <role-id> --yes --output json` *(host-only)*
- `mop workspace member access get <member-id> --output json`
- `mop workspace member role list <member-id> --output json`
- `mop workspace member role add|remove <member-id> --role-id <uuid>... --output json` *(host-only; `remove` refuses removing the last role)*
- `mop workspace member role set <member-id> --role-id <uuid>... --yes --output json` *(host-only)*
- `mop workspace member role bulk-reassign --from-role-id <uuid> --to-role-id <uuid> --yes --output json` *(host-only)*
- `mop agent role list <agent-id> --output json`
- `mop agent role add|remove <agent-id> --role-id <uuid>... --output json` *(host-only)*
- `mop agent role set <agent-id> --role-id <uuid>... --yes --output json` *(host-only)*
- `mop agent access get <agent-id> --output json`
- `mop agent access grant <agent-id> --type <member|role> --grantee-id <uuid> --output json` *(host-only)*
- `mop agent access revoke <agent-id> <grant-id> --yes --output json` *(host-only)*
- `mop runtime access grant|revoke ...` *(host-only)*
