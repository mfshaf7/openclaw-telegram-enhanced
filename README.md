# openclaw-telegram-enhanced

`openclaw-telegram-enhanced` is the canonical Telegram channel plugin source
for this workspace.

It exists because some behavior belongs at the channel layer, not in OpenClaw
core and not in domain plugins such as `host-control`.

## What This Repository Owns

This repository owns Telegram-specific behavior such as:

- delivery shaping
- button-driven approval UX
- staged and local media delivery behavior
- deterministic Telegram-side routing helpers
- Telegram integration hooks for domain plugins
- read-only Telegram operator commands that expose product-safe platform
  troubleshooting inventory

It does not own:

- host policy or allowed-root enforcement
- Windows or WSL bridge behavior
- environment promotion or deployment approval

## Architecture At A Glance

```mermaid
flowchart LR
    User[Telegram user]
    Plugin[openclaw-telegram-enhanced]
    Gateway[OpenClaw runtime]
    Domain[Domain plugin such as host-control]

    User --> Plugin --> Gateway --> Domain
```

This repository owns the Telegram transport and UX layer. Domain plugins own
domain logic. The host bridge owns host enforcement.

## Current Workflow Role

1. Telegram behavior changes land here first.
2. The active runtime composition path stages this repo through
   `openclaw-runtime-distribution`.
3. Small Telegram-only stage fixes may also be rehearsed through a separate
   stage-only Telegram overlay artifact path owned by
   `platform-engineering` plus `openclaw-runtime-distribution`.
4. `platform-engineering` pins the resulting source SHA and digest for the
   governed environment.
5. Stage verifies real Telegram behavior before anything is promoted to prod.

## Audit And Visibility

Telegram behavior is mostly evidenced through packaging, logs, and real runtime
checks rather than a dedicated metrics surface.

- package and repo validation:
  - `npm run test:standalone` includes approval actions and callback size limits
  - `npm run test:bundle` requires the matching OpenClaw source tree, SDK and shared test helpers
  - `npm run validate:repo-docs`
  - `npm run validate:governance-docs`
  - `npm run validate:change-record-requirement`
  - `npm pack` when packaging metadata matters
- runtime evidence:
  - gateway logs
  - real Telegram reply and delivery behavior
  - staged media send behavior
  - approval and callback handling

If Telegram delivery or approval behavior changes, docs and stage verification
steps should change with it.

Security-significant or production-impacting source changes should also leave a
short evidence record under
[`docs/records/change-records/`](docs/records/change-records/README.md). When
the change should feed `security-architecture` automation, include structured
`security_evidence` front matter so the cross-repo security index can harvest
it directly.

## Security References

- [`security-architecture/docs/architecture/components/openclaw-telegram-channel/README.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/components/openclaw-telegram-channel/README.md)
- [`security-architecture/docs/architecture/products/openclaw/data-flow-and-boundaries.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/products/openclaw/data-flow-and-boundaries.md)
- [`security-architecture/docs/architecture/domains/ai-and-agentic.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/domains/ai-and-agentic.md)
- [`security-architecture/docs/reviews/security-review-checklist.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/reviews/security-review-checklist.md)
- [`security-architecture/docs/reviews/components/2026-04-18-openclaw-telegram-channel-security-baseline.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/reviews/components/2026-04-18-openclaw-telegram-channel-security-baseline.md)

## Published Interface Contract

This repository publishes the host-control Telegram routing seam for downstream
repos in:

- `contracts/interface-manifest.json`

Validate it with:

```bash
npm run test:host-control-contract
```

`openclaw-runtime-distribution` should consume this published contract instead
of grepping private router source text.

For host-control recovery requests, the Telegram layer must also preserve the
explicit target-bridge selection behavior. When stage and prod share a recovery
token, recovery requests need `targetProfile` or `bridgeUrl` so the host side
does not guess the wrong profile.

## Relationship To The Build Path

This repository is the canonical source.

The current governed stage/prod image path stages it through
`openclaw-runtime-distribution`. It should not be treated as a copied source
tree inside other repos.

Operational rule:

- if the bundled Telegram runtime is patched directly in a live container, the
  same change must be backported here and then carried through the governed
  build path before the deployment is considered reproducible

## Start Here

Read in this order:

1. [docs/operator-commands.md](docs/operator-commands.md)
2. [docs/architecture.md](docs/architecture.md)
3. [docs/install.md](docs/install.md)
4. [docs/configuration.md](docs/configuration.md)
5. security review surfaces:
   - [`security-architecture/docs/architecture/components/openclaw-telegram-channel/README.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/components/openclaw-telegram-channel/README.md)
   - [`security-architecture/docs/architecture/products/openclaw/data-flow-and-boundaries.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/products/openclaw/data-flow-and-boundaries.md)
   - [`security-architecture/docs/architecture/domains/ai-and-agentic.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/architecture/domains/ai-and-agentic.md)
   - [`security-architecture/docs/reviews/security-review-checklist.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/reviews/security-review-checklist.md)
   - [`security-architecture/docs/reviews/components/2026-04-18-openclaw-telegram-channel-security-baseline.md`](https://github.com/mfshaf7/security-architecture/blob/main/docs/reviews/components/2026-04-18-openclaw-telegram-channel-security-baseline.md)

## Relationship To Other Repositories

- `openclaw-host-bridge`
  - host enforcement and audit
- `openclaw-runtime-distribution`
  - active gateway composition path plus the packaged `host-control-openclaw-plugin` seam
- `platform-engineering`
  - environment approval and promotion
- `security-architecture`
  - Telegram threat boundary, AI-driven behavior review criteria, and review
    evidence scope
