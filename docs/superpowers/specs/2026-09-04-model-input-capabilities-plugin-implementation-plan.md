# Model Input Capabilities Plugin Implementation Plan

## Goal

Publish `meizhou0228/dsh-model-input-capabilities` as a GitHub-installable Web profile bundle, move the custom pi-ai input-capability editor into that plugin, and leave DSH core with only the generic Models-page extension slot and runtime modality handling.

## Execution order

The plugin becomes installable before the core editor is removed. Local-path installation proves the external package against the current DSH checkout. The core extraction then removes duplicate controls. GitHub publication and tagged installation happen only after both repositories pass their focused checks.

## Task 1: Create the standalone package

Create an independent Git repository under `.dsh/plugin-worktrees/dsh-model-input-capabilities` with these files:

- `package.json` defines package `dsh-model-input-capabilities`, `dsh.bundle.patch`, the Web client manifest, DSH compatibility metadata, scripts, and committed `lib` artifacts.
- `cordis.patch.yml` inserts one `dsh.client` row named `dsh-model-input-capabilities` after the Models Settings plugin.
- `src/index.ts` exports a no-op Host `apply` function.
- `src/client/index.ts` registers bilingual copy and a keyed `settings.models.provider-card` contribution for `llm-pi-ai`.
- `src/client/InputCapabilitiesPanel.tsx`, `capabilities.ts`, `store.ts`, `locales.ts`, and CSS own the compact table and settings mutation behavior.
- `tests/` covers registration disposal, declared-route filtering, effective input resolution, unknown modalities, image-only repair, sibling isolation, read-only behavior, and revision recovery.
- `README.md`, `README.zh.md`, `README.i18n.yaml`, `LICENSE`, and `.github/workflows/ci.yml` document and check the GitHub-only package.

Build with TypeScript and tsdown-compatible configuration, then run package tests, typecheck, lint, localization checks, bundle verification, and `pnpm pack --dry-run`. Commit source and generated `lib` files together because GitHub installation does not run a repository build.

## Task 2: Prove local profile installation

Install the package checkout with `dsh plugin --profile web add <absolute-path>`. Inspect the Web profile manifest and composed config to prove the bundle row resolves. Rebuild the affected Web artifacts without starting a replacement server, refresh `http://127.0.0.1:3080`, and confirm the compact panel renders below the hand-declared `blokess` card.

Toggle image understanding off and on for one model. Verify one atomic `models` write changes only that row and preserves unknown fields. Restore all seven current aliases to `[text, image]` before continuing.

## Task 3: Extract the core editor

Create branch `feature/model-input-capabilities-plugin` in the DSH checkout. Remove capability props, controls, validation, locale keys, CSS, and tests introduced by the built-in editor. Keep model discovery explicit text-only only if it remains a general safe adoption rule; otherwise move that behavior and its test to the plugin. Keep `settings.models.provider-card`, `ProviderCardExtrasOwnerProps`, and their HMR/disposal coverage.

Update the Models package README pair, the existing provider-declaration Agent Note pair, and the earlier image-capability design pair so current-state prose assigns editing to an external contribution and runtime interpretation to pi-ai. Re-record every bilingual sidecar.

Run the Models package tests, TypeScript, client localization, Agent Note checks, documentation pairing, lint for changed files, and `git diff --check`. Commit only extraction-owned files; preserve unrelated workspace changes.

## Task 4: Verify the extracted composition

Rebuild the Models package and plugin bundle. Refresh the existing Web process at port 3080. Confirm the core editor has no embedded Text/Image controls, while the plugin panel still shows seven `blokess` rows with Text locked and Image understanding selected.

Run a real image request through `gpt-5.6-sol`. The request must pass DSH attachment admission and return an image-grounded response. Record a credential-free browser GIF showing the plugin panel and successful image workflow.

## Task 5: Publish GitHub release

Create public repository `meizhou0228/dsh-model-input-capabilities`, push the plugin `main` branch, create annotated tag `v0.1.0`, and publish a GitHub Release with installation, compatibility, and verification notes. Never print or commit credentials.

Create a clean temporary DSH profile and execute:

```sh
 dsh plugin --profile <clean-profile> add -w github:meizhou0228/dsh-model-input-capabilities#v0.1.0
```

Inspect the installed package and composed profile. Start only a managed verification process on a distinct URL if the existing 3080 process cannot use that clean profile; otherwise use non-server config inspection. Remove the temporary profile after verification.

## Task 6: Publish the core branch

Push `feature/model-input-capabilities-plugin` to the `fork` remote with a normal lease-safe push. Do not force-push or create an upstream Pull Request. Report the branch URL, plugin repository, release URL, exact installation command, commits, checks, live GUI evidence, and any unrelated changes left untouched.

## Rollback

Removing `dsh-model-input-capabilities` from the Web profile removes only its roster row and UI. It does not delete `models[].input`. Reinstalling the package restores editing, and the DSH runtime continues to honor the stored capability metadata throughout rollback.
