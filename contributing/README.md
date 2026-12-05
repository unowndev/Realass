# Contributing

README-only contribution guide. Back to [root README](../README.md).

---

## Principles

- Keep documentation **README-only** (`.md` files named `README.md` or template docs). Organized app/media/config assets live under `assets/`; no untrusted binaries.
- Link, don’t duplicate. Shared guide + per-device overrides.
- No invented device steps or exploit details.
- No untrusted sources; no secrets; no personal data.
- Mark status honestly; default `unknown`.
- Include source + date.
- Include verification + rollback.
- Match exact Realme config.
- Include **safety warnings + general disclaimer + post-root safety precautions** at repository level, individual device/guide level, and template level.
- No warranty; no responsibility; no liability; no indemnity; not legal advice; only owned/authorized Realme; no untrusted sources; no one should rely on disclaimer; no warranty/indemnity.

---

## Add a Realme device

1. Copy [devices/_template/README.md](../devices/_template/README.md) to `devices/<MODEL>/README.md`.
2. Fill exact model + RMX + codename + region + SoC + Android + patch + kernel + firmware + bootloader + current root.
3. Choose `shared` or `per-device`.
4. Link [Shared temporary-root guide](../guides/temporary-root/README.md).
5. Add only per-device overrides.
6. Add compatibility row in [docs/compatibility/README.md](../docs/compatibility/README.md).
7. Use `unknown` until verified.
8. Add source + last verified.

## Add a method guide

1. Copy [templates/guide/README.md](../templates/guide/README.md).
2. Create `guides/<method>/README.md`.
3. Link upstream source; don’t commit binaries.
4. Document compatibility, prerequisites, verification, rollback, known incompatible.
5. Link from [guides/README.md](../guides/README.md) and root README if needed.

## Add a resource

1. Copy [templates/resource/README.md](../templates/resource/README.md).
2. Add to [resources/README.md](../resources/README.md).
3. Include source, date, license, relevance, safety.

## Verify

- `unknown` → `untested` → `reported` → `partial` → `verified`.
- `verified` requires exact config + source + rollback verified.
- `not-temporary` is not compatible.
- `not-supported` for known incompatible.

## Style

- GitHub-Flavored Markdown.
- Relative links.
- Tables for matrices.
- `<details>` TOC like Best-README-Template.
- Back-to-top links optional.
- No non-README assets required.
