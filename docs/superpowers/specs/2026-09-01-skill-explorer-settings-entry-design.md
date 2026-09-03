# Skill Explorer Settings Entry Design

## Objective

Restore the installed `@linxin666/dsh-client-ui-skill-explorer` surface in the current Web profile by exposing it as a native Settings section. Preserve its existing skill listing, enable/disable, create, and recoverable-delete behavior.

## Current state

The Web profile already installs `@linxin666/dsh-web-all@0.3.11`, whose bundle mounts `@linxin666/dsh-client-ui-skill-explorer@0.3.11`. The profile patch enables `web-ui-skill-explorer`. Its Host routes are healthy: the health route reports 91 skills, and the list route returns the project and user catalogs.

The missing surface is browser-only. The published client bundle does not register a DSH slot. It searches the rendered sidebar DOM for legacy class fragments and inserts a button manually. The current sidebar composition includes `dsh-better-sidebar`; its DOM does not provide a supported insertion point for that legacy adapter, so no entry appears.

## Design

Patch the installed package as a profile-owned dependency patch:

1. Register a list entry in the declared `settings.section` slot with id `skills`, a localized “技能” / “Skills” label, and a stable order near the existing Plugins section.
2. Render the existing skill center content inside the Settings page rather than opening its standalone overlay.
3. Keep the existing `SkillApi` and Host routes unchanged. Listing, enable/disable, creation, and deletion continue to use the package’s current security checks and filesystem mutation rules.
4. Remove the legacy sidebar DOM insertion from the active client apply path so the page has one discoverable entry and no observer that can silently fight React rerenders.
5. Add the Settings client package to the published client dependency declaration so the module roster orders the plugin after the Settings slot owner.

The patch lives under the Web profile and is referenced through pnpm’s patched dependency mechanism. Reinstalling the profile therefore reapplies it; editing only `node_modules` is not an acceptable final state.

## Failure handling

If `settings.section` never becomes available, the client plugin remains pending rather than mutating arbitrary DOM. API failures render through the skill center’s existing loading/error states. Host mutation authorization, path revalidation, size bounds, symlink restrictions, and trash behavior remain unchanged.

## Verification

- Confirm the package’s Host health and list routes still return successfully.
- Refresh the existing `http://127.0.0.1:3080` GUI and verify Settings navigation contains “技能”.
- Open the section and verify the existing catalog renders.
- Verify the create form remains available without performing a destructive mutation.
- Check browser console/page errors during the interaction.
- Verify the profile patch survives a dependency reinstall or dry-run lockfile resolution.

## Non-goals

This repair does not create a new skill marketplace protocol, change skill discovery precedence, alter `/name` composer invocation, or move the external plugin into the DeepSeek Harness monorepo.
