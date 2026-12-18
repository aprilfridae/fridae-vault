# Astryx product components

Use Astryx for application controls and page templates when the project already uses it, the user requests it, or a compatible new React app needs a component library. Check the manifest, existing design system and installed package peers first. A motion effect alone belongs with the effect implementation. Building a bespoke design system stays with its design-system lead.

## Set up in the consuming app

Use the project's package manager. In a React 19 app, install `@astryxdesign/core`, its compatible `@stylexjs/stylex` peer and `@astryxdesign/theme-neutral`. Add `@astryxdesign/cli` as a dev dependency. Align Core, theme and CLI versions. Run `npx @astryxdesign/cli init` at the app root and read the generated agent guidance there. In the tested 0.7.18 release, `AGENTS.md` contains the conventions and `GEMINI.md` points to it.

Import `@astryxdesign/core/reset.css` followed by `@astryxdesign/core/astryx.css` once at the entry. Run `npx astryx theme add neutral` and wrap the app in `Theme` from `@astryxdesign/core/theme`, passing `themes[defaultThemeSlug]` from the generated local theme module. This path uses precompiled styles. Check compiler requirements separately for templates that include custom StyleX.

## Implement and verify

- For a new page, run `npx astryx build "<intent>"` to discover a template, then scaffold the selected template into a new file. Preserve its responsive frame and substitute real content and working actions. On an existing page, add the needed controls inside its current sections.
- Inspect props with `npx astryx component <Name>`. Use component subpath imports, button `label`, controlled input `value` and `onChange`, and layout primitives. Prefer theme tokens and theme extension for shared visual changes.
- Build the host app. Run `npx astryx doctor --built dist` with its actual output directory. Run the same check against the project directory for source inspection. Exercise one complete task with real controls at desktop and mobile sizes, including its resulting state. Check the production bundle size when considering Astryx for a small surface.
