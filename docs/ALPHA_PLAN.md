# Velvgram 0.1 Alpha — draft plan

## Goal
Create a small, buildable personal desktop client fork based on AyuGram Desktop. The first milestone is a working fork, not a feature-complete replacement.

## Before implementation
- Inspect the current AyuGram repository, stable release/tag, license, and build instructions.
- Pick a revision only after confirming its build requirements and compatibility with the development environment.
- Record the upstream URL, tag/commit, and any local patches in `docs/UPSTREAM.md`.
- Build the unmodified upstream before changing code.

## Proposed scope
- Minimal Velvgram/Vgram branding in user-facing product strings and assets where appropriate.
- Preserve all required copyright, license, attribution, and upstream references.
- Keep Telegram's existing settings and behavior available.
- Add a distinct Velvgram settings area for fork-specific options.
- Reuse AyuGram's existing Ghost Mode implementation for presence-related options; avoid networking rewrites.
- Consider one small optional feature (e.g. compose character counter) only after the baseline builds.

## Explicitly out of scope
- Plugin system or scripting runtime.
- Rewriting networking or account/session logic.
- Large-scale UI redesign or full theme editor.
- Broad feature additions before the first reliable build.

## Milestones
1. Upstream chosen and clean build verified.
2. Branding changes isolated and build verified.
3. Settings organization implemented and build verified.
4. One small feature added behind a setting, if feasible.
5. Document build steps, known issues, and license/attribution obligations.

## Working rules
- Keep changes small and reviewable; separate them into focused commits.
- Avoid changing upstream behavior unless the alpha scope requires it.
- If a build or test cannot be run, state that clearly rather than claiming success.
