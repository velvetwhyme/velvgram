# Velvgram

**Velvgram (Vgram)** — personal desktop Telegram client fork, planned to be based on AyuGram Desktop.

> Status: early planning / 0.1 Alpha preparation. No application source code has been imported yet.

## Initial direction

- Keep the first alpha small and buildable.
- Use AyuGram Desktop as the likely upstream base; verify the selected revision and build before making changes.
- Preserve upstream license notices, attribution, and required Telegram/AyuGram references.
- Separate original Telegram settings from Velvgram-specific options where practical.
- Reuse existing Ghost Mode behavior rather than redesigning networking.
- Defer plugins and large customization systems.

## First-alpha scope (draft)

1. Establish and document the upstream revision.
2. Apply minimal Velvgram naming/branding changes without altering required notices or identifiers unnecessarily.
3. Organize settings into Telegram and Velvgram sections, keeping existing behavior intact.
4. Add at most one small opt-in feature after the base builds reliably.

## Development notes

See [`docs/ALPHA_PLAN.md`](docs/ALPHA_PLAN.md) for the initial scope and [`docs/UPSTREAM.md`](docs/UPSTREAM.md) for upstream selection notes.

## License

The project has not yet imported upstream source. Licensing and notices for the eventual fork must follow the selected upstream revision and its dependencies. Do not remove or replace upstream license files or attribution.
