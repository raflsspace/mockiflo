# Dynamic Response Synthesizer

> Create dynamic, context-aware mock endpoints with rule-based matching, template expressions, and latency simulation.

The Mock Engine allows teams to simulate complete backend services before APIs are built, or replace unstable third-party dependencies during integration tests. Test expressions interactively anytime in the [Dynamic Response Playground](https://mockiflo.com/tools/dynamic-response).

---

## ⚡ Key Capabilities

### 1. Selective Route Interception
You do not need to mock an entire backend at once. Define mock rules for specific endpoints (e.g., `POST /v1/checkout`), while allowing all other paths to pass through directly to your local service via reverse tunnel.

### 2. Dynamic Generators & Context Variables
Synthesize realistic responses instead of static strings. Template expressions use `{{ ... }}` syntax and support built-in generators, request context variables, and string helpers:

#### Built-in Generators
- `{{ $uuid }}` — Generates a standard UUID v4.
- `{{ $timestamp }}` — Generates the current UNIX epoch timestamp.
- `{{ $time('%Y-%m-%d %H:%M:%S') }}` — Formats the current UTC timestamp using `strftime` patterns.
- `{{ $random_int(1000, 9999) }}` — Generates a random integer within an inclusive `[min, max]` range.
- `{{ $random_str(12) }}` — Generates a random alphanumeric string of length `N`.

#### Request Context Interpolation
- `{{ req.body.<field> }}` — Extracts fields from incoming JSON request bodies (supports nested paths such as `{{ req.body.customer.email }}` and array slicing such as `{{ req.body.tags[0:2] }}`).
- `{{ req.headers.<name> }}` — Echoes incoming HTTP request headers back into the response (e.g., `{{ req.headers.authorization }}`).
- `{{ req.query.<param> }}` — Injects URL query parameter values directly into payload fields (e.g., `{{ req.query.search }}`).

#### String Transformation Helpers
- `{{ $upper(req.body.name) }}` — Converts a string value to uppercase.
- `{{ $lower(req.headers.authorization) }}` — Converts a string value to lowercase.
- `{{ $split(req.body.name, ' ')[0] }}` — Splits a string by delimiter and accesses the item at the given index.

#### Type-Aware JSON Interpolation
- Wrap expressions in double quotes (`"{{ $uuid }}"`) to render a JSON string.
- Omit surrounding quotes (`{{ $random_int(100000, 999999) }}` or `{{ req.body.active }}`) to preserve native JSON types (numbers, booleans, arrays, or `null`).

### 3. Latency & Fault Injection
Evaluate client timeout handling and resilience by simulating imperfect network conditions:
- **Fixed Delay**: Add a deterministic delay (e.g., `500ms`, `2500ms`) to any rule.
- **Error Status Simulation**: Return custom HTTP error codes (`400`, `401`, `429 Too Many Requests`, `500 Internal Server Error`) with corresponding problem details payloads.

---

## 🧪 Example Response Template

```json
{
  "trace_id": "{{ $uuid }}",
  "api_key": "{{ $random_str(12) }}",
  "created_at": "{{ $time('%Y-%m-%d %H:%M:%S') }}",
  "order_code": "INV-{{ $random_int(1000, 9999) }}",
  "order_id": {{ $random_int(100000, 999999) }},
  "is_active": {{ req.body.active }},
  "user_score": {{ req.body.score }},
  "customer": {
    "full_name": "{{ req.body.name }}",
    "upper_name": "{{ $upper(req.body.name) }}",
    "first_name": "{{ $split(req.body.name, ' ')[0] }}",
    "email": "{{ req.body.email }}"
  },
  "auth_token": "{{ req.headers.authorization }}",
  "search_filter": "{{ req.query.search }}",
  "top_tags": {{ req.body.tags[0:2] }}
}
```

---

## 📋 Rule Matching Precedence

When an inbound request hits a workspace:
1. **Exact Path & Method Match**: Rules with strict path and HTTP method equality take highest precedence.
2. **Wildcard / Prefix Match**: Rules defined with wildcards (e.g., `/api/v1/users/*`) evaluate next.
3. **Fallback to Tunnel / Default 404**: If no mock rule matches and an active CLI tunnel is connected, the request is dispatched to your local machine. If no tunnel is active, the workspace returns standard default mock responses.

---

[← Back to README](../../README.md) • [Try Dynamic Playground](https://mockiflo.com/tools/dynamic-response) • [Web Docs](https://mockiflo.com/docs)
