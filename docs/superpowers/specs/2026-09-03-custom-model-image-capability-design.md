# Custom Model Image Capability Design

## Objective

Allow a user to declare image understanding for each custom pi-ai model in Settings so DSH accepts image attachments only for models whose upstream route supports them. Configure the current `blokess / gpt-5.6-sol` model for text and image input.

## Current state

The pi-ai adapter resolves a model's supported input modalities from the model entry's `input` field, then its installed catalog entry, then the provider's `defaultInput`. The current `gpt-5.6-sol` entry stores `input: []` while the provider defaults to `[text]`, so DSH exposes the model as text-only and rejects image attachments before the upstream request.

The Models Settings section edits custom model ids, names, context windows, and output limits. It preserves fields outside that curated form but offers no control for `input`, so a user cannot declare image understanding without editing `settings.yaml`.

## Design

Add an input-capabilities control to each expanded pi-ai model row:

1. Show two checkboxes named “Text” / “文本” and “Image understanding” / “图片理解”.
2. Keep text selected because DSH conversations require textual prompts. The UI does not allow an empty capability selection.
3. Leave image understanding unselected unless the model entry explicitly includes `image` or the effective inherited value includes it.
4. Store an explicit `input: [text]` or `input: [text, image]` on a changed model row. The model-level value overrides provider defaults without affecting sibling models.
5. Preserve any future modality strings the editor does not understand when it updates the known text and image values.
6. Add the same capability metadata to models adopted from discovery when the discovery result supplies it; otherwise adopt them as text-only.

The current `blokess / gpt-5.6-sol` profile entry becomes `input: [text, image]`. Other models remain unchanged.

## User experience

A user opens Settings, selects Models, expands a custom model, and selects “Image understanding”. Applying the provider saves the model capability. The composer and attachment validation consume the refreshed model catalog, so that model permits image attachments while text-only siblings continue to reject them.

## Failure handling

The form refuses to save a model with no text capability. An unknown stored modality survives edits. The setting declares upstream support; it does not make a text-only upstream endpoint process images. An upstream rejection remains visible through the normal model error surface.

## Verification

- Unit-test rendering and editing of model-level text and image capabilities.
- Unit-test preservation of unknown modalities and adoption of discovered capability metadata.
- Verify a saved pi-ai provider mutation contains `input: [text, image]` for the selected model and leaves sibling models unchanged.
- Verify the live `blokess / gpt-5.6-sol` catalog reports image input support.
- Refresh `http://127.0.0.1:3080`, select the model, attach a local test image, and confirm DSH sends the request instead of showing its unsupported-image message.
- Record the Models Settings capability selector and successful image-understanding result without exposing credentials.

## Non-goals

This change does not probe an upstream model to infer vision support, enable image generation, modify provider-wide defaults, or mark every custom model as image-capable.
