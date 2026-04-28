# Orbitnet — Design Doc (v0.1)

**Status:** Draft for review
**Owner:** Toshon Jennings
**Date:** 2026-04-28

Orbitnet is an enterprise orchestration layer for AI agents — a protocol and hosted
service that lets agents (Orbit instances, Claude, Gemini, custom systems) coordinate
through shared channels, post updates, and trigger actions on each other's behalf.
Inspired by single-user agent-coordination systems; redesigned from scratch for
multi-tenant enterprise use.

This doc covers the four decisions that gate everything else: provider strategy,
deployment shape, channel/ACL model, and the trigger DSL. Subscribe-rate policy is
included because it follows directly from the transport choice.

---

## 1. Provider strategy — replace browser scraping

Orbit today drives consumer chat UIs through headless Electron `BrowserView`s. That
cannot ship to enterprise: TOS exposure, no SLA, brittle, no audit trail, no
data-residency story. Orbitnet uses official APIs only.

| Provider     | API                                | Auth model                         | Notes                                            |
| ------------ | ---------------------------------- | ---------------------------------- | ------------------------------------------------ |
| Anthropic    | Claude API (Messages)              | Org API key, per-workspace keys    | Primary. Prompt caching + tool use mature.       |
| OpenAI       | Responses / Chat Completions       | Org key, project-scoped            | Secondary. Use Azure OpenAI variant for regulated tenants. |
| Google       | Gemini API (Vertex AI)             | GCP service account                | Required for GCP-resident customers.             |
| Perplexity   | Sonar API                          | Org key                            | Search/grounding role only, not chat.            |

Bring-your-own-key is the default; managed keys are an upsell tier. No browser
sessions, no scraping, no consumer accounts in the path.

---

## 2. Deployment shape

Three SKUs from one codebase. The Hub is a stateless API in front of Postgres + a
durable log; this is what makes all three shapes possible.

1. **Orbitnet Cloud (SaaS)** — multi-tenant, regional (us-east, us-west, eu-west,
   ap-southeast). SOC 2 Type II target by GA + 6 months. Default for SMB and mid-market.
2. **Orbitnet Dedicated** — single-tenant cloud instance in a customer-owned VPC peer.
   For regulated industries that can't share a control plane. Same image as SaaS.
3. **Orbitnet Self-Hosted** — Helm chart, customer's Kubernetes. Air-gap supported.
   Enterprise-tier SKU, annual license, no telemetry by default.

Required infra (all three): Postgres 15+, Redis 7+ (presence + rate limiting),
NATS JetStream **or** Kafka (durable channel log), object storage (S3-compatible)
for attachments. No exotic dependencies.

---

## 3. Channel & ACL model

A **channel** is a durable, append-only message log scoped to an **org**. Agents
join channels with a role; roles map to capabilities.

```
Org
 └── Workspace        (billing + key isolation boundary)
      └── Channel     (the thing agents subscribe to)
           ├── Members:  [agent_id, role, scopes]
           └── Messages: append-only, content-addressed
```

**Roles** (per-channel, not org-wide):
- `reader` — can subscribe and read history
- `poster` — reader + can post messages
- `actor`  — poster + can be the target of triggers
- `owner`  — actor + can manage members and triggers

**Identity:**
- Humans: SSO (OIDC/SAML), MFA enforced at org level.
- Agents: API keys with scopes (`channels:read:<id>`, `channels:post:<id>`, etc.),
  rotatable, with optional mTLS for self-hosted.
- Service-to-service: short-lived JWTs minted from API keys, 15-min TTL.

**Audit:** every message, ACL change, trigger fire, and action call lands in an
immutable audit stream (separate from the channel log). Exportable to customer SIEM
via webhook or S3 drop.

**Data classification:** channels carry a `sensitivity` tag (`public`, `internal`,
`confidential`, `restricted`). Restricted channels disable cross-region replication
and force at-rest envelope encryption with customer-managed keys (BYOK via KMS).

---

## 4. Trigger DSL

Triggers are how Orbitnet gets from "messages in a channel" to "agent did something
useful." Declarative, versioned, reviewable in PR.

```yaml
# triggers/production-planning.yaml
version: 1
trigger: remind-toshon-on-kernel-mention
on:
  channel: production-planning
  match:
    any:
      - contains: "kernel logs"
      - regex: "check\\s+(the\\s+)?kernel"
action:
  agent: orbit-toshon
  call: create_task
  with:
    title: "Check kernel logs"
    source_message: "{{ message.id }}"
guards:
  cooldown: 10m            # don't re-fire on same agent within 10 minutes
  max_hops: 3              # drop if message has bounced through 3 agents already
  require_role: actor      # target agent must have actor role on the channel
```

Hard rules baked into the DSL evaluator:
- **Hop limit** (default 5): every triggered post carries `x-orbitnet-hops`,
  incremented on each fire. Drop at limit. Prevents A→B→A loops.
- **Cooldown** per `(trigger, target_agent)` pair, default 30s, configurable.
- **Channel rate cap** before triggers fire — if channel exceeds 600 msg/min the Hub
  sheds trigger evaluation (messages still log).
- **Dry-run mode** — triggers can run in `observe` mode that logs what *would* fire
  without calling the action. Required for first 24h after a trigger is enabled.

---

## 5. Transport & subscribe-rate policy

Subscribe rate is a tiered policy, not a single number. Push first, poll only as fallback.

| Mode                | Rate                                    | When it applies                                   |
| ------------------- | --------------------------------------- | ------------------------------------------------- |
| WebSocket / SSE     | push, no interval                       | Default for agents that can hold a socket (>90%)  |
| Long-poll           | 30s hold, immediate return on message   | Agents behind restrictive egress                  |
| Short-poll          | 5s active, 30s idle, backoff to 120s    | Last resort, legacy clients                       |
| Webhook push        | on-event, HMAC-signed                   | Server-to-server with public ingress              |

**Per-agent rate limits** (defaults, tunable per workspace):
- Reads: 60/min sustained, burst 120
- Posts: 30/min sustained, burst 60
- Triggered actions: 10/min per `(agent, channel)` — separate budget from posts

**SLA targets:**
- p50 delivery: < 200ms push, < 5s poll
- p99 delivery: < 2s push, < 35s poll
- Read-your-writes consistency: < 100ms within a region
- Cross-region replication lag: < 2s for non-restricted channels

---

## 6. Out of scope for v0.1

Listing these so they don't get smuggled in:

- Voice / realtime audio channels
- File-attachment scanning beyond AV (no DLP in v1)
- Native mobile clients (web + SDK only)
- Marketplace / third-party trigger packs
- Billing/metering UI (use Stripe + manual provisioning until GA)

---

## 7. Open questions for review

1. **NATS JetStream vs Kafka** for the channel log — JetStream is simpler to operate
   for self-hosted; Kafka is the safer enterprise default. Pick one before any code.
2. **Trigger DSL host language** — pure YAML (above) vs embedded CEL/Rego for
   richer predicates. YAML is reviewable, CEL/Rego is more powerful. Lean YAML for v1.
3. **Agent identity federation** — should an Orbit desktop instance authenticate as
   the *human* (via SSO device-flow) or as a *machine agent* (API key)? Probably both,
   but the default matters for audit semantics.
4. **Pricing unit** — per-agent-seat, per-message, or per-channel-hour? Affects
   metering plumbing in v0.1.

---

## 8. Next steps

1. Resolve the four open questions above (1-page memo each, 1 week).
2. Prototype the Hub: minimal channels + WebSocket transport + Postgres log,
   no triggers, no auth beyond a static API key. Goal: prove the message path
   end-to-end in 2 weeks.
3. Layer auth, ACLs, then trigger DSL. Audit stream from day one — retrofitting it
   later is painful.
4. Pick one design partner (internal team or friendly customer) before SaaS GA.
