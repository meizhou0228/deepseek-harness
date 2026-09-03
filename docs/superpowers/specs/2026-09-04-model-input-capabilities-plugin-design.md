# Model Input Capabilities Plugin Design

English | [中文](2026-09-04-model-input-capabilities-plugin-design.zh.md)

## Objective

Extract custom pi-ai model input-capability editing from the built-in Models form into an independently installable Web client plugin. Publish the plugin from `meizhou0228/dsh-model-input-capabilities` and keep DSH responsible for generic extension slots, model metadata resolution, and attachment admission.

## Scope

The plugin manages every hand-declared pi-ai route whose provider directory entry has `settingsNs: 'llm-pi-ai'` and `declared: true`. It never infers image support from provider ids or model names. Installed catalog routes keep capabilities owned by their adapters.

The first release edits text and image input. Text remains required for DSH conversations. Image understanding is optional per model. Unknown modality strings survive every edit so a newer adapter can add capabilities without waiting for a plugin update.

## Architecture

The plugin registers one keyed contribution under `settings.models.provider-card` with `entryKey: 'llm-pi-ai'`. The Models page supplies the current provider directory entry, and the contribution renders only for a hand-declared route. The panel lives below that provider card instead of duplicating the built-in provider editor or creating a second Settings section.

The browser plugin injects `slots`, `locale`, `remote`, `settingsScope`, and the renderer dependencies required by the slot contribution. A no-op Host entry gives the package a standard DSH client-plugin loader. The bundle patch inserts that package into the Web client roster, so profile installation activates both the patch layer and browser implementation.

## Data and interaction

The compact panel lists model ids in rows with Text and Image understanding columns. Text is selected and locked for valid rows. Image understanding is editable. Changes remain in a local draft until the user selects Save capabilities, which writes one atomic model-array update.

The panel reads the namespace mirror and resolves the route through `provider.settingsPath`. A model-level non-empty `input` list wins. Otherwise the panel displays the route's effective `defaultInput`. Editing materializes an explicit model-level list: enabling image writes `text`, `image`, and unknown modalities; disabling image writes `text` and unknown modalities.

An inherited or stored image-only row displays Text as unselected and blocks saving. Selecting Text repairs the row. Read-only, disconnected, or unavailable settings disable editing. Each write includes the namespace revision; a conflict preserves the draft and asks the user to reload instead of overwriting newer configuration.

The plugin declares metadata only. Session admission continues to reject an attached image when the selected resolved model lacks `image`, and the upstream provider remains responsible for accepting the declared modality.

## Package and distribution

The public repository root is an installable package named `dsh-model-input-capabilities`. It contains `package.json`, `cordis.patch.yml`, Host and Client sources, committed `lib` artifacts, tests, bilingual README files, an MIT license, and GitHub Actions. Committed artifacts let pnpm install a tagged GitHub revision without compiling inside the DSH profile.

The release target is `v0.1.0`. The intended profile command is:

```sh
 dsh plugin --profile web add -w github:meizhou0228/dsh-model-input-capabilities#v0.1.0
```

The release process must execute that exact command against a clean profile before the plugin README presents it as verified. Removal uses the installed package name through `dsh plugin --profile web remove -w dsh-model-input-capabilities`.

## Core extraction

The DSH core keeps the generic provider-card slot and its owner props. The built-in Models editor removes the text and image checkboxes, plugin-specific validation, locale copy, styles, and tests. Its existing model fields and unknown-field preservation remain unchanged.

Existing `models[].input` values stay in user settings, so extracting the editor does not change runtime model capabilities. The DSH README and owning Agent Note direct capability editing to the extension slot without depending on one external repository as a required runtime component.

The core extraction is committed on a dedicated branch and pushed to `meizhou0228/deepseek-harness`. This work does not create an upstream pull request.

## Verification and release

The plugin must pass focused unit tests for effective input resolution, unknown-modality preservation, image-only repair, sibling isolation, read-only state, and revision conflict handling. TypeScript, lint, client localization, bundle, and package checks must pass before publication.

A local-path profile installation must show the compact panel under the current `blokess` card at `http://127.0.0.1:3080`. The seven configured aliases must report text and image. A toggle round trip must update one model without changing siblings, after which all seven aliases are restored to `[text, image]`.

A real image request through `gpt-5.6-sol` must pass DSH attachment admission and receive an image-grounded response. A browser GIF records installation-visible behavior without credentials. The tagged GitHub revision then receives a clean profile installation check before the public repository and `v0.1.0` release are declared complete.

## Non-goals

The plugin does not probe upstream endpoints, infer capability from names, edit installed catalog models, change provider-wide defaults, enable image generation, store credentials, or alter DSH attachment validation. The first release does not provide bulk enable or disable actions.
