# Quant AI with Terraform

Provider setup, versions, Pulumi names and import IDs are in `quant-iac`. This file shows the AI
resources together. Checked against `quantcdn/quant` v5.19.1 (validated with `terraform validate`);
`response_format` needs v5.25.0 or later.

## Resources

| Resource | Manages |
|---|---|
| `quant_ai_agent` | A custom agent (`name`, `description`, `model_id`, `system_prompt` required) |
| `quant_ai_agent_overlay` | An organisation overlay on a platform agent |
| `quant_ai_custom_tool` | A custom tool (`name`, `description`, `edge_function_code`, `input_schema` as `jsonencode(...)`) |
| `quant_ai_skill` | A skill (`name`, `content`, `trigger_condition`) |
| `quant_ai_vector_collection` | A collection (`name`, `embedding_model`) |
| `quant_ai_vector_document` | Documents in a collection (`documents` list) |
| `quant_ai_governance` | The organisation's governance and spend limits (one per organisation) |
| `quant_ai_auto_mode` | The organisation's auto-mode setting (one per organisation; v5.20.0 or later). See [Auto mode](#auto-mode) |

## Example

```hcl
provider "quant" {
  bearer       = var.quant_api_token
  organization = "example-org"
  base_url     = "https://dash.quantgov.cloud"   # QuantGov only; bare host, no /api/v2
}

resource "quant_ai_vector_collection" "faq" {
  name            = "support-faq"
  description     = "Support FAQ"
  embedding_model = var.embedding_model_id   # from GET /models?feature=embeddings; cannot change later
}

resource "quant_ai_vector_document" "faq" {
  collection_id = quant_ai_vector_collection.faq.collection_id
  documents = [
    {
      key      = "faq-returns"
      content  = "You can return items within 30 days of delivery."
      metadata = { title = "Returns FAQ", tags = ["faq"] }
    }
  ]
}

resource "quant_ai_skill" "returns" {
  name              = "returns-policy"
  description       = "Explains the returns policy."
  trigger_condition = "The user asks about returns or refunds."
  content           = file("${path.module}/skills/returns.md")
}

resource "quant_ai_custom_tool" "lookup_order" {
  name        = "lookup_order"          # lowercase letters, digits, underscores only
  description = "Look up an order by its number."
  input_schema = jsonencode({
    type       = "object"
    properties = { order_number = { type = "string" } }
    required   = ["order_number"]
  })
  edge_function_code = file("${path.module}/tools/lookup_order.js")
  timeout_seconds    = 10                # 5 to 300
}

resource "quant_ai_agent" "support" {
  name                = "Support agent"
  description         = "Answers customer questions."
  model_id            = var.chat_model_id   # from GET /models?feature=chat; must support tool use
  system_prompt       = "You are a helpful support agent. Use lookup_order for order questions."
  assigned_skills     = [quant_ai_skill.returns.skill_id]
  allowed_tools       = [quant_ai_custom_tool.lookup_order.name]
  allowed_collections = [quant_ai_vector_collection.faq.collection_id]
  guardrail_preset    = "official"
  filter_policies     = [var.pii_filter_policy_id]    # an existing filter policy ID
  mcp_servers = [
    { server = "github", tools = ["search_issues"] },  # only these tools
    { server = "docs" },                                # every tool the server allows
  ]
}

# An agent for orchestration runs: each item gets a structured result (v5.25.0 or later).
resource "quant_ai_agent" "classifier" {
  name          = "Ticket classifier"
  description   = "Scores each ticket in an orchestration run."
  model_id      = var.chat_model_id
  system_prompt = "Classify the ticket and score its urgency."
  response_format = jsonencode({
    type = "json"
    jsonSchema = {
      type       = "object"
      required   = ["category", "urgency"]
      properties = { category = { type = "string" }, urgency = { type = "number" } }
    }
  })
}

resource "quant_ai_agent_overlay" "platform" {
  agent_id             = var.platform_agent_id  # from GET /agents: an agent with isGlobal true
  system_prompt_append = "Follow the team's Go style guide."
  long_context         = true
  mcp_servers          = [{ server = "github" }]
}

resource "quant_ai_governance" "org" {
  ai_enabled   = true
  model_policy = "unrestricted"
  spend_limits = {
    monthly_budget_cents      = 65000   # US cents (USD 650); budgets are not in AUD
    warning_threshold_percent = 80
  }
}
```

Notes:

- One `quant_ai_governance` exists per organisation. It replaces the whole configuration, so
  include every setting you want to keep.
- Changing `embedding_model` means a new collection. Plan the replacement and upload the
  documents again.
- `quant_ai_agent_overlay` changes a platform agent for your organisation (`agent_id`,
  `system_prompt_append`, `additional_tools`, `disabled_tools`, `model_id`, `long_context`,
  `reasoning_effort`, `filter_policies`, `mcp_servers`, and so on).
- An overlay apply changes only the attributes in your configuration. The provider reads the
  stored overlay first and sends back every other field, so settings made in the dashboard or
  the API stay. Destroy deletes the whole overlay.
- **Warning:** provider versions before v5.18.0 replace the whole overlay on each apply, and
  delete the settings that the configuration does not set. Use v5.18.0 or later.
- On `quant_ai_agent` and `quant_ai_agent_overlay`, an attribute that you remove from the
  configuration keeps its stored value. To clear a list, set it to `[]`. `mcp_servers = []`
  removes every attachment.
- `response_format` on `quant_ai_agent` is a JSON string: use `jsonencode(...)`. The type must
  be `"json"`, and unknown keys are refused. Unlike the other attributes, removing it from the
  configuration removes the format from the agent. Key order and spacing make no diff.
- In `mcp_servers`, `server` is a registered server name. Leave out `tools` to allow every tool
  the server allows; `tools = []` allows none.
- If someone changes `mcp_servers` or `filter_policies` in the dashboard, the next plan shows
  the change as drift (v5.19.1 or later for `quant_ai_agent`).
- Workflows, triggers and sessions stay in the dashboard or API. Register MCP servers and
  create filter policies there too; Terraform attaches them by name or ID.

## Auto mode

`quant_ai_auto_mode` manages the organisation's auto-mode setting (provider `quantcdn/quant`
v5.20.0 or later). There is one per organisation. What the fields mean, the role lists and the
eligibility rules: [api.md](api.md#auto-mode).

```hcl
resource "quant_ai_auto_mode" "this" {
  enabled                  = true
  orchestrator_model       = "ORCHESTRATOR_MODEL_ID"
  watcher_interval_minutes = 5
  enforcement              = "default"
  autonomous_default       = false
  group = {
    roles = {
      fast     = ["FAST_MODEL_ID"]
      standard = ["STANDARD_MODEL_ID"]
      deep     = ["DEEP_MODEL_ID"]
    }
  }

  depends_on = [quant_ai_governance.org]
}
```

Replace the placeholders with IDs from `GET /models` (or the dashboard list) for your platform;
on QuantGov only Australian-resident models are eligible.

| Argument | Notes |
|---|---|
| `enabled`, `orchestrator_model`, `watcher_interval_minutes`, `enforcement`, `autonomous_default`, `group.roles` | As in the API (`orchestrator_model` is required when `enabled` is true) |
| `max_parallel_tasks` | Optional, 1 to 16. Leave out for no limit |
| `organisation` | Optional organisation machine name; defaults to the provider's. Changing it replaces the resource |
| `group.revision`, `updated_at`, `updated_by` | Computed |

- Apply `quant_ai_governance` first, with `depends_on`. Auto mode cannot be saved before the
  organisation has governance settings.
- If the organisation already has an auto-mode setting, a create fails with a hint to import.
  Import it with `terraform import quant_ai_auto_mode.this <organisation>`.
- If someone saves auto mode in the dashboard, the stored revision changes and the next apply can
  fail with a revision conflict. Refresh, then apply again. `terraform apply` refreshes first;
  Pulumi needs `pulumi up --refresh`.
- Removing `max_parallel_tasks` or `orchestrator_model` from the configuration keeps the last
  stored value. Set a new value to change it.
- Destroy resets the setting to not configured.

Pulumi: `quant.AiAutoMode` (type token `quant:index:AiAutoMode`) with the same fields in camelCase
(`orchestratorModel`, `watcherIntervalMinutes`, `maxParallelTasks`, `autonomousDefault`,
`group.roles.fast`, `.standard`, `.deep`). Import with
`pulumi import quant:index:AiAutoMode <name> <organisation>`.
