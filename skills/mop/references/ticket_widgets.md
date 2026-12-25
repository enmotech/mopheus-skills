# Interactive decision widgets

Use the `--widgets` flag on `mop ticket comment add` to post interactive decisions. The workspace must have the `widget` feature enabled. Check it with `mop feature check widget`. Use plain Markdown choices if the feature is off.

## Post a comment with widgets

Pass every widget configuration in one JSON array. Supply a non-empty Markdown body separately.

```bash
mop ticket comment add "$ticket_id" --widgets '[
  {"v":"1","id":"w_deploy_strategy","type":"single-select","label":"选择发布策略","props":{"options":[{"value":"canary","label":"金丝雀发布 (10%)"},{"value":"blue_green","label":"蓝绿部署 (全量切流)"}]}},
  {"v":"1","id":"w_confirm_release","type":"confirm-action","label":"确认发布","props":{"actions":[{"intent":"positive","label":"确认"},{"intent":"negative","label":"取消"}]}}
]' --content-stdin <<'EOF'
请选定发布策略，然后确认是否继续。
EOF
```

On Windows, pass the Markdown body via `--content-file <path>`. On `INVALID_WIDGET_SPEC`, fix the reported array item and field before retrying.

The comment JSON returns the configurations in `widgets`, alongside the Markdown `content`. New comments without widgets return `"widgets": []`. Legacy comments omit the field. The `--widgets` flag is available on `ticket comment add`. Comment edits preserve the stored widget configurations.

If `mop ticket comment add --help` lacks `--widgets`, submit each widget JSON object as a Markdown code fence with language `widget` and omit the flag. The server stores the extracted widgets alongside the remaining body.

## Widget configurations

Each object contains the following fields.

- `v` is the schema version string `"1"`.
- `id` is a unique identifier within the ticket.
- `type` is `"single-select"`, `"multi-select"`, or `"confirm-action"`.
- `label` is the question or title shown on the card.
- `props` contains the type-specific fields.

The Web UI adds a custom instruction input to all three widget types. Define the business choices and approval actions and leave custom feedback to the built-in input.

### Single select (`single-select`)

Use single select for mutually exclusive decisions such as choosing an execution plan.

```json
{
  "v": "1",
  "id": "w_plan_choice",
  "type": "single-select",
  "label": "选择执行方案",
  "props": {
    "options": [
      {
        "value": "plan_a",
        "label": "方案 A (推荐)",
        "description": "在线热迁移，无服务中断",
        "intent": "positive"
      },
      {
        "value": "plan_b",
        "label": "方案 B (维护窗口)",
        "description": "停机重建索引，耗时 10 分钟",
        "intent": "danger"
      }
    ],
    "default": "plan_a"
  }
}
```

Use the following properties.

- `options` is a required array of option objects.
  - `value` is a required string that identifies the selected option.
  - `label` is the required display text.
  - `description` is optional text shown with the option.
  - `intent` is optional. Use `"positive"`, `"danger"`, or `"neutral"`.
- `default` is an optional string with the default option value.

### Multi select (`multi-select`)

Use multi select to choose one or more targets.

```json
{
  "v": "1",
  "id": "w_services_choice",
  "type": "multi-select",
  "label": "选择目标服务",
  "props": {
    "options": [
      { "value": "auth-svc", "label": "Auth Token Service" },
      { "value": "gateway-svc", "label": "API Gateway Service" },
      { "value": "worker-queue", "label": "Async Worker Queue" }
    ],
    "minSelected": 1,
    "maxSelected": 2
  }
}
```

Use the following properties.

- `options` is a required array with the same option fields as single select.
- `minSelected` is an optional integer for the minimum number of selections.
- `maxSelected` is an optional integer for the maximum number of selections.
- `default` is an optional string array of default option values.

### Confirm action (`confirm-action`)

Use confirm action to request approval.

```json
{
  "v": "1",
  "id": "w_confirm_deploy",
  "type": "confirm-action",
  "label": "确认发布生产环境",
  "props": {
    "description": "变更将执行生产 DDL 结构调整，请确认维护窗口放行。",
    "actions": [
      { "intent": "positive", "label": "确认执行" },
      { "intent": "negative", "label": "终止操作" }
    ]
  }
}
```

Use the following properties.

- `description` is optional text shown above the action buttons.
- `actions` is an array of action buttons.
  - `intent` is `"positive"` for approval or `"negative"` for rejection.
  - `label` is the button text.

## Read decision receipts

Mopheus locks widgets when members submit their decisions and posts a receipt comment. Run `mop ticket comment list "$ticket_id" --output json` to find the receipt. Match the JSON event by `widgetId` and use its `value` and any `intent` to determine the decision.
