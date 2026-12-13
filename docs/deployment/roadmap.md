# Roadmap & Deployment

> Architectural vision, recently shipped milestones, and upcoming releases for MockiFlo.

---

## ✅ Recently Shipped

- **[Text Compare & Payload Diff](https://mockiflo.com/tools/text-compare)**  
  Side-by-side Git-style visual comparison for API responses, JSON configurations, and text payloads—running 100% locally in the browser.
- **[Dynamic Response Playground](https://mockiflo.com/tools/dynamic-response)**  
  Interactive template synthesizer to build and validate dynamic mock rules (`{{ $uuid }}`, `{{ $timestamp }}`, `req.body.*`, etc.) before deploying.
- **[Payload Formatter](https://mockiflo.com/tools/payload-formatter)**  
  Zero-ad, browser-local JSON & XML beautifier, minifier, and validator.

---

## 🚀 Active Roadmap

### 1. cURL to Dynamic Mock & Schema Generator *(In Progress)*
- Paste any `cURL` command to automatically extract query parameters, headers, and request payloads.
- Auto-scaffold matching JSON response templates and mock rules in one click.

### 2. OpenAPI 3.1 & Postman Auto-Generation *(Queued)*
- Drag-and-drop OpenAPI (`openapi.json` / `swagger.yaml`) or Postman collection uploads to auto-scaffold complete workspace mock routes.
- Stateful endpoint schemas and dynamic Faker generators with 1-click execution.

### 3. Outbound Webhook Replay & Scheduled Resend *(Specification)*
- Replay captured or failed third-party webhooks (Stripe, GitHub, Shopify, etc.) directly to your `localhost` daemon or another target URL.
- Support for modified headers, payload overrides, and signature emulation.

---

## 🏗️ Architecture Overview

```text
               ┌───────────────────────┐
               │    Inbound Traffic    │
               │ (*.mockiflo.com:443)  │
               └───────────┬───────────┘
                           │
                           ▼
               ┌───────────────────────┐
               │  Edge Routing Gateway │
               │     (Axum / Rust)     │
               └─────┬───────────┬─────┘
                     │           │
     [Dynamic Mock]  │           │  [Tunnel Session]
                     ▼           ▼
         ┌───────────────┐   ┌───────────────────────────┐
         │  Mock Engine  │   │ Tunnel Service Registry   │
         │ (Synthesizer) │   │ (Duplex WebSocket Router) │
         └───────┬───────┘   └─────────────┬─────────────┘
                 │                         │
                 │                         ▼
                 │               ┌───────────────────┐
                 │               │   MockiFlo CLI    │
                 │               │  (Developer PC)   │
                 │               └─────────┬─────────┘
                 │                         │
                 │                         ▼
                 │               ┌───────────────────┐
                 │               │ localhost:<PORT>  │
                 │               └───────────────────┘
                 │
                 ▼
         ┌───────────────────────────────────────────────┐
         │             NATS Messaging Plane              │
         │ (KV Cache • Pub/Sub Events • Console SSE Hub) │
         └───────────────────────────────────────────────┘
```

---

## 📦 Deployment Models

- **[Managed Cloud](https://mockiflo.com)**: Zero-configuration multi-tenant cloud workspaces hosted on high-performance edge infrastructure.
- **Self-Hosted (Planned)**: Single-binary and Docker Compose deployments allowing internal enterprise teams to run MockiFlo behind corporate firewalls.

---

[← Back to README](../../README.md) • [Web Docs](https://mockiflo.com/docs)
