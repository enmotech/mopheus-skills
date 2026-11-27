# Messaging, Inbox & Attachments

| User Goal | Command |
| --- | --- |
| List unread inbox notifications | `mop inbox list --unread --output json --compact` |
| List chat sessions | `mop chat list --output json --compact` |
| Read messages in a chat session | `mop chat message "$session_id" --output json --compact` |
| List channel installations & sessions | `mop channel list --output json --compact` and `mop channel chat "$installation_id" --output json --compact` |
| List users bound to a channel installation | `mop channel bindings "$installation_id" --output json --compact` |
| List ticket attachments | `mop attachment list --ticket "$ticket_id" --output json --compact` |
| Download an attachment | `mop attachment download "$attachment_id" --output-dir "$output_dir"` |

## Operational Guardrails

- **Inbox**: Listing notifications must not alter read state. Only run `mop inbox read "$notification_id"`, `mop inbox read-all`, or `mop inbox archive "$notification_id"` when explicitly requested.
- **External Channels**: Before sending outbound messages, verify the target installation, session, or bound user against live `channel list` / `channel chat` / `channel bindings` output.
  - `mop channel send`: pass `--session "$session_id"` for an existing chat session, or `--installation "$installation_id" --user "$user_id"` for a bound private recipient; use `--content-file` or `--content-stdin` for multi-line bodies.
  - Inside an agent task bound to an external channel, inspect `mop chat history --help`, `mop chat thread --help`, and `mop chat send-channel --help`.
- **SMTP Email**: Check `mop email config --help` and `mop email send --help`. Use `--body-file` for HTML or long bodies, and pass `--local` only when the user explicitly chooses local profile SMTP over workspace SMTP. Verify recipients, subject, body, and attachments before sending; if delivery status is ambiguous after a timeout, verify before retrying.
