# Selecting a design.how skill

Match the requested output to one installed skill and read its entry point. Use the shipped UI, current token definitions and actual call sites as evidence. For a precise brief, go straight to the specialist.

| Requested output | Lead and acceptance check |
| --- | --- |
| Decide where to start with inconsistency across an existing app | `design-system-boss` owns triage and any handoff. Let it select the next step once. Use Aurea's normal design workflow for a new app without UI. |
| Build a design system from shipped UI, implement missing primitive states or replace hardcoded values with tokens | `build-design-system`. Check representative consumers and states after the change. |
| Move screens onto an existing component system, or assess its rollout | `migrate-design-system`. Verify adoption and behavior against the original screen. |
| Document one component | `component-docs`. Derive supported props, states and usage from implementation and call sites. Project-wide DESIGN.md goes to Impeccable. |
| Report which existing tokens match hardcoded values | `token-mapping`. Keep the report read-only, identify unmatched values and preserve uncertainty. |
| Decide whether a named screen or flow is ready to ship | `ui-review`. Exercise the primary task and rank observed release blockers. A visual critique or direction comparison stays with Oil UI. A specifically scoped accessibility, responsive or performance audit stays with Impeccable. |
| Produce a custom typeface and usable font files | `make-font`. Verify glyph coverage for the requested language, font loading and license. A page typography change uses existing fonts unless a new typeface is requested. |
| Produce original logo marks or wordmark directions | `make-logo`. Inspect the mark at its intended sizes and verify the delivered assets. Keep an existing logo during a site redesign unless a new logo is in scope. |
| Produce a standalone product launch, teaser or explainer video | `make-motion`. Verify the exported film, timing and requested audio. A cursor demo embedded in a page stays with Stageshow, animation of a dimensioned sheet with the drawing-motion helper, and a live transition with the motion guide. |

Keep verification with the selected lead. For separate outputs, pass the first result to the next specialist only when it is needed. If the build helper is absent and reusable tokens or components need consolidation, use the Impeccable [extract fallback](product-refinement.md) if available. Otherwise, for a missing helper use the applicable Aurea [system](design-system-selection.md), [visual asset](visual-assets.md) or [QA](visual-qa.md) guidance and available tools. Verify the requested deliverable before claiming it was produced.
