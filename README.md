# MockiFlo

> **Intercept & Mock HTTP Traffic Instantly**

[Web Console](https://mockiflo.com) • [Documentation](https://mockiflo.com/docs) • [Pricing](https://mockiflo.com/pricing) • [Dynamic Playground](https://mockiflo.com/tools/dynamic-response) • [Text Compare](https://mockiflo.com/tools/text-compare)

A lightweight developer utility to inspect live HTTP traffic, debug webhooks, tunnel requests to `localhost`, and synthesize realistic mock responses without configuration friction.

- **Zero Friction:** Launch a Guest Workspace in one click—no login or credit card required.
- **Privacy by Design:** Live traffic is streamed strictly in-memory over SSE and is never written to a database or disk.

<!-- TODO: Replace with a clean Live Console screenshot or 15-second demo GIF -->
<!-- ![MockiFlo Live Console](docs/assets/console-preview.png) -->

---

## ⚡ Quick Installation (CLI Companion)

Install the standalone MockiFlo CLI companion tool directly via your terminal:

### macOS & Linux
```bash
curl -fsSL https://raw.githubusercontent.com/raflsspace/mockiflo/main/install.sh | bash
```

### Windows (PowerShell)
```powershell
irm https://raw.githubusercontent.com/raflsspace/mockiflo/main/install.ps1 | iex
```

> **Manual Downloads:** Standalone pre-compiled binaries are also available directly on [GitHub Releases](https://github.com/raflsspace/mockiflo/releases/latest).

---

## 🚀 Quickstart

### 1. Authenticate CLI
Get your workspace token from the [MockiFlo Web Console](https://mockiflo.com), then run:
```bash
mockiflo login <YOUR_WORKSPACE_TOKEN>
```
*Credentials are stored locally in `~/.mockiflo/config.json`.*

### 2. Start Reverse Tunnel
Expose your local development port to your MockiFlo subdomain:
```bash
mockiflo tunnel 5000 -s <subdomain>
```
All inbound requests to `https://<subdomain>.mockiflo.com` will be forwarded directly to `http://127.0.0.1:5000` over a duplex WebSocket connection.

---

## ⚡ Core Capabilities

MockiFlo bridges cloud workspace mocking with local environment debugging through six core pillars:

- **[Live Traffic Telemetry](docs/capabilities/live-console.md)**  
  Inbound requests appear immediately on your console via Server-Sent Events (SSE), complete with headers, query parameters, latency markers, and foldable JSON/XML payload inspection.

- **[Dynamic Response Synthesizer](docs/capabilities/mock-engine.md)**  
  Simulate realistic payloads dynamically with `{{ $uuid }}`, `{{ $timestamp }}`, `{{ $random_int(...) }}`, string transformations, and context variables (`req.body.*`, `req.headers.*`, `req.query.*`) extracted directly from incoming requests.

- **Latency & Timeout Verification**  
  Inject precise millisecond or second delays to evaluate slow dependencies, edge timeouts, and client cancellation behaviors during integration testing.

- **Isolated Workspaces**  
  Quick ephemeral environments clean up automatically after testing, while persistent workspaces keep mock rules active across multi-member teams.

- **[Local Reverse Tunneling (CLI)](docs/capabilities/tunnel/README.md)**  
  Bridge any local service port directly to your cloud subdomain via duplex WebSockets. Receive live webhooks and test frontend calls without port-forwarding or exposing public IPs.

- **Selective Route Interception**  
  Override specific API paths with cloud mock responses while forwarding the rest to your local backend. Seamlessly test unreleased microservices without mocking your entire stack.

---

## 🛠️ Built-in Tools

All browser-based utilities run 100% locally with zero ads and zero server uploads:

- **[MockiFlo CLI (`mockiflo`)](docs/tools/cli-reference.md)**  
  Native companion CLI providing persistent authentication (`mockiflo login`) and instant reverse tunneling (`mockiflo tunnel <PORT>`).
- **[Dynamic Response Playground](https://mockiflo.com/tools/dynamic-response)**  
  Interactive template synthesizer to test mock schemas, variables, and generative payloads before saving rules.
- **[Payload Formatter](https://mockiflo.com/tools/payload-formatter)**  
  Instant JSON & XML beautifier, minifier, and payload validator.
- **[Text Compare](https://mockiflo.com/tools/text-compare)**  
  Side-by-side Git-style diff tool for comparing API responses, JSON configs, and text payloads.

---

## 🔮 Next in Development

Features actively being developed for upcoming releases:

- [ ] **cURL to Dynamic Mock & Schema Generator** *(In Progress)*
- [ ] **OpenAPI 3.1 & Postman Auto-Generation** *(Queued)*
- [ ] **Outbound Webhook Replay & Scheduled Resend** *(Specification)*

For detailed architectural notes and release milestones, see [Roadmap & Deployment](docs/deployment/roadmap.md).

---

## 📚 Documentation Index

Explore detailed guides and reference material:

- **Web Portal**: [Official Documentation](https://mockiflo.com/docs) • [Plans & Pricing](https://mockiflo.com/pricing)
- **Tunneling & CLI**: [Reverse Tunnel Guide](docs/capabilities/tunnel/README.md) • [CLI Reference](docs/tools/cli-reference.md)
- **Mocking**: [Mock Engine & Dynamic Rules](docs/capabilities/mock-engine.md)
- **Monitoring**: [Live Traffic Console](docs/capabilities/live-console.md)
- **Project Roadmap**: [Development Milestones](docs/deployment/roadmap.md)

---

## 💬 Support, Feedback & Legal

- **Bug Reports & Feature Requests**: [Open a GitHub Issue](https://github.com/raflsspace/mockiflo/issues)
- **Support & Security Inquiries**: [support@mockiflo.com](mailto:support@mockiflo.com)
- **Legal**: [Terms of Service](https://mockiflo.com/terms) • [Privacy Policy](https://mockiflo.com/privacy)
