# Product refinement with Impeccable

Read the installed `impeccable` entry point when its outcome matches the brief. Pass the concrete target and inferred playbook directly so invoking Aurea alone is sufficient. Follow the helper's context setup in the target project and load only the relevant playbook.

| Requested outcome | Playbook and verification |
| --- | --- |
| Record the design system visible in existing code | `document` for DESIGN.md. Trace documented values to actual tokens, styles and components. For implementing shared tokens or primitives from shipped UI, prefer the [design.how guide](design-how.md). Use `extract` as a fallback if the build helper is unavailable. |
| Improve first-run guidance or empty states | `onboard`. Exercise the path from first visit to first successful action. |
| Rewrite confusing labels or error messages | `clarify`. Identify what happened and the action the user can take. Apply a supplied exact replacement directly in Aurea. |
| Prepare a flow for errors, retry, localization and incomplete data | `harden`. Exercise the affected states. A request specifically to stress-test a component with extreme data stays with Emil's `break-ui`. |
| Assess technical UI quality | `audit` for a read-only accessibility, responsive or performance assessment. Report the tested viewport, state and evidence. An isolated animation frame-drop diagnosis stays with the motion specialist. |

Choose one lead for each deliverable. Keep visual checks inside the selected workflow. Split a mixed request only for distinct outputs (for example, Oil UI compares layouts, then Impeccable documents the implemented system). Create project context files when requested or in scope. If Impeccable is absent, continue through Aurea's [design system](design-system-selection.md), [UX](ux-principles.md), [content](content-design.md) or [automated checks](automated-checks.md) as appropriate.
