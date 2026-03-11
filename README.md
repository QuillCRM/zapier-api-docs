# QuillCRM Pro Zapier API Docs

## Connection

### Website URL

- `{{connection.websiteUrl}}/`

All API requests are sent as `POST` to the WordPress site's home URL. The plugin intercepts requests that contain `quillcrm_zapier_action` in the JSON body.

### Authentication

All requests must include `api_key` in the JSON request body.

### Request Format

Every request is a `POST` with a JSON body containing at minimum:

```json
{
  "quillcrm_zapier_action": "<action_name>",
  "api_key": "{{connection.apiKey}}"
}
```

The `quillcrm_zapier_action` field determines which handler processes the request.

---

## Verify API Key

Verify that an API key is valid. This action runs **before** the general authentication check, so it can be used to test credentials during connection setup.

**Action:** `verify_api_key`

**Request Body**

```json
{
  "quillcrm_zapier_action": "verify_api_key",
  "api_key": "{{connection.apiKey}}"
}
```

**Success Response**

```json
{
  "message": "API key is valid.",
  "site_name": "My WordPress Site",
  "site_url": "https://example.com",
  "version": "1.0.0"
}
```

---

## Auth Test

Verify that the API key is valid (requires passing the general auth check first).

**Action:** `test_authentication`

**Request Body**

```json
{
  "quillcrm_zapier_action": "test_authentication",
  "api_key": "{{connection.apiKey}}"
}
```

**Success Response**

```json
{
  "message": "Authentication successful!",
  "site_name": "My WordPress Site",
  "site_url": "https://example.com",
  "version": "1.0.0"
}
```

---

## Webhooks

QuillCRM Pro supports attaching and detaching webhooks for contact and deal events.

### Supported Trigger Types

**Contact Triggers**

| Trigger Type | Description |
|---|---|
| `contact_subscribed` | New contact subscribed |
| `contact_unsubscribed` | Contact unsubscribed |
| `contact_updated` | Contact updated |
| `contact_tags_applied` | Tags applied to contact |
| `contact_tags_removed` | Tags removed from contact |
| `contact_lists_applied` | Contact added to lists |
| `contact_lists_removed` | Contact removed from lists |

**Deal Triggers**

| Trigger Type | Description |
|---|---|
| `deal_created` | New deal created |
| `deal_owner_changed` | Deal owner changed |
| `deal_stage_changed` | Deal stage changed |
| `deal_value_changed` | Deal value changed |

---

### Attach Webhook

**Action:** `subscribe`

**Request Body**

```json
{
  "quillcrm_zapier_action": "subscribe",
  "api_key": "{{connection.apiKey}}",
  "hook_url": "{{webhook.url}}",
  "zap_id": "{{bundle.meta.zap.id}}",
  "trigger_type": "<trigger_type>"
}
```

**Optional Filters**

Depending on the trigger type, you can include additional filters:

- `tag_ids` (array) — for `contact_tags_applied` / `contact_tags_removed`
- `list_ids` (array) — for `contact_lists_applied` / `contact_lists_removed`
- `pipeline_id` (integer) — for deal triggers
- `stage_id` (integer) — for deal triggers
- `owner_id` (integer) — for deal triggers

**Example (Contact Tags Applied)**

```json
{
  "quillcrm_zapier_action": "subscribe",
  "api_key": "{{connection.apiKey}}",
  "hook_url": "{{webhook.url}}",
  "zap_id": "{{bundle.meta.zap.id}}",
  "trigger_type": "contact_tags_applied",
  "tag_ids": [1, 2, 3]
}
```

**Example (Deal Stage Changed)**

```json
{
  "quillcrm_zapier_action": "subscribe",
  "api_key": "{{connection.apiKey}}",
  "hook_url": "{{webhook.url}}",
  "zap_id": "{{bundle.meta.zap.id}}",
  "trigger_type": "deal_stage_changed",
  "pipeline_id": 1,
  "stage_id": 2
}
```

**Success Response**

```json
{
  "webhook_id": "uuid-string",
  "message": "Webhook subscribed successfully."
}
```

If the `zap_id` matches an existing webhook, the webhook is updated instead:

```json
{
  "webhook_id": "uuid-string",
  "message": "Webhook updated successfully."
}
```

---

### Detach Webhook

**Action:** `unsubscribe`

**Request Body**

```json
{
  "quillcrm_zapier_action": "unsubscribe",
  "api_key": "{{connection.apiKey}}",
  "webhook_id": "{{webhook.id}}",
  "zap_id": "{{bundle.meta.zap.id}}"
}
```

- `webhook_id` is the primary identifier.
- `zap_id` is accepted as a fallback if `webhook_id` is not provided.
- At least one of `webhook_id` or `zap_id` must be provided.

---

### List Webhooks

**Action:** `get_webhooks`

**Request Body**

```json
{
  "quillcrm_zapier_action": "get_webhooks",
  "api_key": "{{connection.apiKey}}"
}
```

**Response**

```json
{
  "success": true,
  "data": [
    {
      "webhook_id": "uuid-string",
      "hook_url": "https://hooks.zapier.com/...",
      "trigger_type": "contact_subscribed",
      "zap_id": "zap-123",
      "created_at": "2026-01-15 10:30:00",
      "updated_at": "2026-01-15 10:30:00"
    }
  ]
}
```

---

### Polling

**Action:** `polling`

**Request Body**

```json
{
  "quillcrm_zapier_action": "polling",
  "api_key": "{{connection.apiKey}}",
  "trigger_type": "<trigger_type>"
}
```

`trigger_type` must be one of the supported trigger types listed above. Returns sample data for the given trigger type.

---

## Reference Endpoints

These actions return data used to populate dropdowns and filters in Zapier. All return a wrapped `{success, data}` response.

### Get Pipelines

**Action:** `get_pipelines`

```json
{
  "quillcrm_zapier_action": "get_pipelines",
  "api_key": "{{connection.apiKey}}"
}
```

**Response**

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Sales Pipeline" }
  ]
}
```

### Get Stages

**Action:** `get_stages`

```json
{
  "quillcrm_zapier_action": "get_stages",
  "api_key": "{{connection.apiKey}}",
  "pipeline_id": 1
}
```

**Response**

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Qualification", "pipeline_id": 1, "win_probability": 10 },
    { "id": 2, "name": "Proposal", "pipeline_id": 1, "win_probability": 50 }
  ]
}
```

### Get Owners

**Action:** `get_owners`

```json
{
  "quillcrm_zapier_action": "get_owners",
  "api_key": "{{connection.apiKey}}"
}
```

**Response**

```json
{
  "success": true,
  "data": [
    { "id": 1, "display_name": "John Doe", "email": "john@example.com" }
  ]
}
```

### Get Lists

**Action:** `get_lists`

```json
{
  "quillcrm_zapier_action": "get_lists",
  "api_key": "{{connection.apiKey}}"
}
```

**Response**

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Newsletter" }
  ]
}
```

### Get Tags

**Action:** `get_tags`

```json
{
  "quillcrm_zapier_action": "get_tags",
  "api_key": "{{connection.apiKey}}"
}
```

**Response**

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "VIP" }
  ]
}
```

---

## Contact Actions

All contact actions return a flat JSON response (no `{success, data}` wrapper).

### Create Contact

**Action:** `create_contact`

**Request Body**

```json
{
  "quillcrm_zapier_action": "create_contact",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "phone": "+1234567890",
  "whatsapp_phone": "+1234567890",
  "address_1": "123 Main St",
  "address_2": "Suite 100",
  "city": "New York",
  "state": "NY",
  "country": "US",
  "zip": "10001",
  "email_status": "subscribed",
  "sms_status": "subscribed",
  "whatsapp_status": "subscribed",
  "source": "zapier",
  "tag_ids": [1, 2],
  "list_ids": [1]
}
```

**Success Response**

```json
{
  "id": 123,
  "email": "jane@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "phone": "+1234567890",
  "whatsapp_phone": "+1234567890",
  "address_1": "123 Main St",
  "address_2": "Suite 100",
  "city": "New York",
  "state": "NY",
  "country": "US",
  "zip": "10001",
  "source": "zapier",
  "email_status": "subscribed",
  "sms_status": "subscribed",
  "whatsapp_status": "subscribed",
  "tags": [
    { "id": 1, "name": "VIP" }
  ],
  "lists": [
    { "id": 1, "name": "Newsletter" }
  ],
  "created_at": "2026-01-15 10:30:00",
  "updated_at": "2026-01-15 10:30:00",
  "contact_url": "https://example.com/wp-admin/admin.php?page=quillcrm&path=contacts/123"
}
```

If a contact with the given email already exists, it is updated instead of created.

---

### Add Tags to Contact

**Action:** `add_tags`

**Request Body**

```json
{
  "quillcrm_zapier_action": "add_tags",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "tag_ids": [1, 2]
}
```

---

### Remove Tags from Contact

**Action:** `remove_tags`

**Request Body**

```json
{
  "quillcrm_zapier_action": "remove_tags",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "tag_ids": [1, 2]
}
```

---

### Add Contact to Lists

**Action:** `add_to_lists`

**Request Body**

```json
{
  "quillcrm_zapier_action": "add_to_lists",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "list_ids": [1, 3]
}
```

---

### Remove Contact from Lists

**Action:** `remove_from_lists`

**Request Body**

```json
{
  "quillcrm_zapier_action": "remove_from_lists",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "list_ids": [1, 3]
}
```

---

### Change Contact Status

**Action:** `change_status`

**Request Body**

```json
{
  "quillcrm_zapier_action": "change_status",
  "api_key": "{{connection.apiKey}}",
  "email": "jane@example.com",
  "status_type": "email_status",
  "status": "subscribed"
}
```

**`status_type`** options: `email_status`, `sms_status`, `whatsapp_status`

**`status`** options: `subscribed`, `unsubscribed`, `blocked`

---

## Deal Actions

All deal actions return a flat JSON response (no `{success, data}` wrapper).

### Create Deal

**Action:** `add_deal`

**Request Body**

```json
{
  "quillcrm_zapier_action": "add_deal",
  "api_key": "{{connection.apiKey}}",
  "title": "New Deal",
  "email": "jane@example.com",
  "pipeline_id": 1,
  "stage_id": 1,
  "value": 5000,
  "owner_id": 1,
  "priority": "high",
  "expected_close_date": "2026-03-15",
  "source": "zapier"
}
```

If `stage_id` is omitted, the first stage in the pipeline (by sort order) is used. If `source` is omitted, defaults to `"zapier"`.

**Success Response**

```json
{
  "id": 456,
  "title": "New Deal",
  "value": 5000,
  "currency": "USD",
  "status": "open",
  "priority": "high",
  "probability": 25,
  "expected_close_date": "2026-03-15",
  "source": "zapier",
  "lost_reason": "",
  "contact_id": 123,
  "contact_email": "jane@example.com",
  "contact_name": "Jane Doe",
  "pipeline_id": 1,
  "pipeline_name": "Sales Pipeline",
  "stage_id": 1,
  "stage_name": "Qualification",
  "owner_id": 1,
  "owner_name": "John Doe",
  "created_at": "2026-03-01 12:00:00",
  "updated_at": "2026-03-01 12:00:00",
  "deal_url": "https://example.com/wp-admin/admin.php?page=quillcrm&path=deals/456"
}
```

---

### Update Deal Title

**Action:** `update_deal_title`

**Request Body**

```json
{
  "quillcrm_zapier_action": "update_deal_title",
  "api_key": "{{connection.apiKey}}",
  "deal_id": 456,
  "title": "Updated Deal Title"
}
```

---

### Update Deal Value

**Action:** `update_deal_value`

**Request Body**

```json
{
  "quillcrm_zapier_action": "update_deal_value",
  "api_key": "{{connection.apiKey}}",
  "deal_id": 456,
  "value": 7500
}
```

---

### Update Deal Owner

**Action:** `update_deal_owner`

**Request Body**

```json
{
  "quillcrm_zapier_action": "update_deal_owner",
  "api_key": "{{connection.apiKey}}",
  "deal_id": 456,
  "owner_id": 2
}
```

---

### Update Deal Stage

**Action:** `update_deal_stage`

**Request Body**

```json
{
  "quillcrm_zapier_action": "update_deal_stage",
  "api_key": "{{connection.apiKey}}",
  "deal_id": 456,
  "stage_id": 3,
  "pipeline_id": 1
}
```

`pipeline_id` is optional — if omitted, the deal's current pipeline is used.

---

## Webhook Payload Format

When a trigger fires, QuillCRM sends a POST request to the registered `hook_url` with the following structure.

### Headers

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `QuillCRM-Zapier/1.0` |
| `X-QuillCRM-Trigger` | e.g. `contact.contact_subscribed`, `deal.deal_created` |

### Contact Payload

```json
{
  "id": 123,
  "hash_id": "abc123...",
  "email": "jane@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "phone": "+1234567890",
  "whatsapp_phone": "+1234567890",
  "address_1": "123 Main St",
  "address_2": "Suite 100",
  "city": "New York",
  "state": "NY",
  "country": "US",
  "zip": "10001",
  "source": "form",
  "email_status": "subscribed",
  "sms_status": "subscribed",
  "whatsapp_status": "subscribed",
  "tags": [
    { "id": 1, "name": "VIP" }
  ],
  "lists": [
    { "id": 1, "name": "Newsletter" }
  ],
  "trigger_type": "contact_subscribed",
  "created_at": "2026-01-15 10:30:00",
  "updated_at": "2026-02-20 14:00:00",
  "contact_url": "https://example.com/wp-admin/admin.php?page=quillcrm&path=contacts/123",
  "_zapier": {
    "webhook_id": "uuid-string",
    "name": "My Webhook",
    "sent_at": "2026-02-24 12:00:00",
    "zap_id": "zap-123"
  }
}
```

**Additional fields for tag triggers** (`contact_tags_applied`, `contact_tags_removed`):

```json
{
  "tags_applied": [
    { "id": 1, "name": "VIP" }
  ],
  "tags_removed": [
    { "id": 2, "name": "Old Tag" }
  ]
}
```

**Additional fields for list triggers** (`contact_lists_applied`, `contact_lists_removed`):

```json
{
  "lists_applied": [
    { "id": 1, "name": "Newsletter" }
  ],
  "lists_removed": [
    { "id": 2, "name": "Old List" }
  ]
}
```

### Deal Payload

```json
{
  "id": 456,
  "title": "New Deal",
  "value": 5000,
  "currency": "USD",
  "status": "open",
  "priority": "high",
  "probability": 75,
  "expected_close_date": "2026-04-01",
  "source": "website",
  "lost_reason": "",
  "contact_id": 123,
  "contact_email": "jane@example.com",
  "contact_name": "Jane Doe",
  "pipeline_id": 1,
  "pipeline_name": "Sales Pipeline",
  "stage_id": 1,
  "stage_name": "Qualification",
  "owner_id": 1,
  "owner_name": "John Doe",
  "trigger_type": "deal_created",
  "created_at": "2026-01-15 10:30:00",
  "updated_at": "2026-02-20 14:00:00",
  "deal_url": "https://example.com/wp-admin/admin.php?page=quillcrm&path=deals/456",
  "_zapier": {
    "webhook_id": "uuid-string",
    "name": "My Webhook",
    "sent_at": "2026-02-24 12:00:00",
    "zap_id": "zap-123"
  }
}
```

**Additional fields for change triggers:**

For `deal_stage_changed`:

- `old_stage_id` / `new_stage_id`
- `old_stage_name` / `new_stage_name`

For `deal_value_changed`:

- `old_value` / `new_value`

For `deal_owner_changed`:

- `old_owner_id` / `new_owner_id`
- `old_owner_name` / `new_owner_name`

---

## Error Responses

All endpoints return errors as flat JSON:

### Authentication Error

```json
{
  "message": "Invalid api key."
}
```

HTTP status: `401`

### Validation Error

```json
{
  "message": "Missing hook_url."
}
```

HTTP status: `422`

### Action Handler Error

```json
{
  "success": false,
  "code": "not_found",
  "message": "No contact found with email \"jane@example.com\"."
}
```

HTTP status: `400` (bad request), `404` (not found), `500` (server error)

### Unknown Action

```json
{
  "message": "Unknown action."
}
```

HTTP status: `422`
