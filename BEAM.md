# Beam

Beam is Prism-OS's package engine. This repository is a pinned fork of
AerynOS's OS tools — `moss` (package and system state manager) and `boulder`
(package builder) — pinned at upstream commit `d9c7d289` (v0.26.10).
[UPSTREAM.md](UPSTREAM.md) indexes the upstream project at that pin.

## The two stages

- **Beam Core (shipped):** in Prism-OS today, the `beam` commands wrap the
  system package manager, with btrfs snapshots and undo underneath.
- **Beam Store (M7, this fork):** the fork becomes the engine under the same
  commands. The user-facing interface does not change when the engine swaps.

## Milestones

- **B0 Fork & pin** — done. Fork created, pin recorded, upstream indexed.
- **B1 Build & baseline** — done. Workspace test baseline: 162 passed /
  0 failed / 1 ignored; lint clean per upstream's own definitions; release
  builds verified.
- **B2 Beam CLI parity** — map Beam Core's interface (install / search /
  plan / undo / doctor, `--json` everywhere, agent policy) onto the engine,
  via an adapter, so Beam's commands stay stable across the swap.
- **B3 .deb-to-stone converter** — build-server converter with sandboxed
  install scripts and a container fallback for packages that won't convert.
- **B4 Core store** — content-addressed store, atomic /usr swap, saved
  states + undo, stateless /usr, file-level updates.
- **B5 Bundles & channels** — bundles as the default install unit; a
  curated, batched Prism update channel.
- **B6 Beam-only features** — OS branches, per-agent layers, package
  permissions (Landlock), proof of origin (`beam why <file>`).
- **B7 Gate & switch** — the M7 gate: *replaces apt under Beam with every
  earlier test still passing*, plus a proven upstream-sync procedure
  (pin, test, then sync — never sync blind).

M7 work starts once Prism-OS's M4 milestone passes; until then the fork
takes small, self-contained fixes (the broken-pipe and state-info fixes in
PRs #4–#6 are the pattern).

## Rules of this fork

- **Beam work stays in this fork.** Upstream does not accept
  AI-authored contributions; nothing from here is submitted upstream as-is.
- **No tree-wide renames.** Crates, modules, and the `moss`/`boulder`
  binaries keep their upstream names until a change is substantial enough
  to justify the upstream-sync cost, decided per change. MPL-2.0 license
  headers and REUSE metadata stay untouched.
- **The owner merges.** Every change is reviewed by the project owner and
  lands on `main` only through that review.
- **Sandbox experiments:** when running `moss` by hand, always pass
  `-D <sandbox-root>`. Without it, moss operates on the host system.

## License

MPL-2.0, as upstream. Changes to upstream's own files remain MPL-2.0 and
are published in this repository.
