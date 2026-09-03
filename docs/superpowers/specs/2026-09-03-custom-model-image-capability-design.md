# Custom Model Image Capability Design

English | [中文](2026-09-03-custom-model-image-capability-design.zh.md)

## Objective

Allow a user to declare image understanding for each custom pi-ai model in Settings so DSH accepts image attachments only for models whose upstream route supports them. The seven confirmed GPT aliases under the current `blokess` route declare text and image input.

## Runtime contract

The pi-ai adapter resolves a model's supported input modalities from the model entry's `input` field, then its installed catalog entry, then the provider's `defaultInput`. Session admission resolves this metadata and rejects an image before the upstream request when the selected model does not include `image`.

The Models Settings section edits custom model ids, names, input capabilities, context windows, and output limits. The form preserves fields outside that curated set.

## Design

Add an input-capabilities control to each expanded model row of a hand-declared pi-ai route. Installed catalog routes keep their model capabilities adapter-owned because the current Settings data plane does not expose the intermediate catalog metadata:

1. Show two checkboxes named “Text” / “文本” and “Image understanding” / “图片理解”.
2. Require text because DSH conversations require textual prompts. Existing invalid image-only entries render text as unselected and cannot save until the user selects it.
3. Leave image understanding unselected unless the model entry explicitly includes `image` or the effective inherited value includes it.
4. Store an explicit `input: [text]` or `input: [text, image]` on a changed model row. The model-level value overrides provider defaults without affecting sibling models.
5. Preserve any future modality strings the editor does not understand when it updates the known text and image values.
6. Adopt models returned by discovery as explicit text-only entries because the discovery response does not describe input modalities.

After the user confirmed that the current `blokess` gateway serves image input for all seven configured GPT aliases, those existing entries use `input: [text, image]`. Future models remain text-only until the user enables image understanding for each one.

## User experience

A user opens Settings, selects Models, expands a custom model, and selects “Image understanding”. Applying the provider saves the model capability. The composer and attachment validation consume the refreshed model metadata, so that model permits image attachments while text-only siblings continue to reject them.

## Failure handling

The form refuses to save a hand-declared model whose effective input omits text and offers the text checkbox as its repair. An unknown stored modality survives edits. The setting declares upstream support; it does not make a text-only upstream endpoint process images. An upstream rejection remains visible through the normal model error presentation.

## Verification

- Unit tests cover model-level text and image capabilities, inherited defaults, unknown-modality preservation, and text-only discovery adoption.
- A saved pi-ai provider mutation contains `input: [text, image]` for the selected model and leaves sibling models unchanged.
- The live `blokess` editor reports image input support for all seven confirmed GPT aliases, including `gpt-5.6-sol`.
- A real image attached at `http://127.0.0.1:3080` reaches `gpt-5.6-sol` without DSH's unsupported-image error and receives an image-grounded response.
- The browser recording contains the attachment and successful image-understanding result without credentials.

## Non-goals

This change does not probe an upstream model to infer vision support, enable image generation, modify provider-wide defaults, or mark future custom models as image-capable.
