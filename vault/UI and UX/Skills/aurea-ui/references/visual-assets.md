# Visual Assets and Deliverable Routing

Use for hero imagery, illustrations, product visuals, icons, image mockups, and reference-led asset edits. Follow the host's available image tools and their requirements.

## Deliver the requested medium

| Intended result | Route |
| --- | --- |
| Working website, interaction, application source | Implement software; image assets support it |
| Image mockup or visual exploration | Produce a concept image if generation is available; label it as nonfunctional |
| Editable, exact typography or reproducible layout | Use appropriate layout/vector/code tools, preserving requested source files |
| Quantitative chart | Render from real data with deterministic axes, units, labels, and scales |
| Structured flow, architecture, or dependency diagram | Use structured diagram source and verify relationships |
| Illustration, photography-like visual, creative image edit | Use suitable image generation/editing tools or authorized existing assets |

Interpret ambiguous requests using the surrounding task. Clarify only when the choice between an image and working software materially changes the deliverable. Do not satisfy a request for a functioning interface with a screenshot.

## Product demos

First name what a visitor should learn from the scene. For example, a budgeting hero can show a transaction being recategorized and the monthly total updating. Choose a still when the resulting state tells the story on its own. Choose motion when seeing the action cause the result matters. Skip the demo when it adds no product insight.

For an authored scene, look up `stageshow` in the host's available skills and read its entry point before building. Apply its example selection, framing and rehearsal workflow to the scene. The selected page-design lead owns the page layout, live calls to action and visual identity. Stageshow owns the authored scene. Give Stageshow the product's actual vocabulary, tokens, available space, action and visible outcome. Inspect the result at its final desktop and mobile size and provide a legible reduced-motion frame for an animated scene.

If Stageshow is unavailable, build the illustrative scene with the project's existing components or approved assets and the same acceptance criteria. If visitors must perform the action themselves, implement and test that real interaction. For mixed pages, keep this distinction per component: a walkthrough can illustrate a filter while the dashboard's actual filter must update its data.

## Technical drawings and films

Choose by what the viewer needs to understand. A dimensioned spec sheet, component anatomy or annotated exploded view explains construction. A Stageshow walkthrough demonstrates using a product. A working control belongs in the application. A blueprint aesthetic alone does not call for a technical drawing.

- **Sheet:** Read the installed `dimensional-drawing` skill and apply it to the relevant asset. Use the actual component source, design tokens or documented product measurements. Preserve units and mark unknown dimensions `[TBD]`. Check that callouts match the geometry and variable table.
- **Film from a sheet:** Read the installed `dimensional-drawing-motion` skill. Reuse the supplied finished sheet, including its geometry, labels and values. When only the subject is supplied, produce the source sheet first using the sheet route above. Inspect the reveal, layer separation and final frame against the sheet. For web placement, use a readable still for reduced motion.
- **Optional skills:** Resolve each skill independently through the host. If the drawing skill is missing, use existing HTML/SVG tools to produce a sourced, annotated sheet. If the motion skill is missing, use available animation and export tools to animate that sheet in the requested medium. Report any export that could not be verified.

## Asset brief

Before making or selecting an asset, identify its job and place in the design:

- Purpose and audience; what the asset explains, demonstrates, or communicates.
- Placement, aspect ratio, responsive sizes, subject focal point, and text-safe space.
- Brand palette, illustration/photographic style, material, lighting, and perspective.
- Required words, names, numbers, language, or an explicit absence of embedded text.
- Background/transparency, crop constraints, and source/usage rights where relevant.
- For edits: the exact target change and the identity, product features, or regions to preserve.

Example: “Hero illustration for a Vietnamese budgeting app: calm geometric style, warm neutral palette, 4:3 canvas, subject concentrated right, left area quiet for live HTML copy; mobile crop must retain the main subject; no embedded UI labels.”

## Integrate with the interface

For a working website, keep navigation, headings, CTAs, and essential information as semantic live text/controls rather than baking them into decorative imagery. A visual mockup may render text as part of the image, but must be labeled accordingly.

Use consistent identity, palette, lighting, geometry, and perspective across an asset set. Preserve product shape and markings in reference edits. Crop according to a defined focal point; use a separate mobile composition when one crop cannot preserve meaning. Verify alpha transparency when requested.

Follow project conventions for asset storage. Select local files, an existing asset pipeline, or approved storage/CDN based on the deployment; no provider or upload command is universally required. Reserve dimensions, choose appropriate image formats and sizes, and avoid unnecessary downloads for hidden/below-fold media. Do not lazy-load a critical hero asset without considering its loading role.

## Verify and report

Inspect assets at their actual desktop and mobile placement. Verify requested wording and critical numbers, subject completeness, crop, contrast with overlaid live text, and continuity with the design system. Inspect relevant details more closely when a visible defect or exactness requirement warrants it.

Describe informative imagery with contextual alternative text; mark purely decorative imagery appropriately. Do not invent product screenshots, client logos, testimonials, or usage rights as proof of a real product.

If generation is unavailable, use supplied/permitted assets or deliver an actionable asset brief and identify the missing output. A placeholder is not a completed generated image. Deliver editable sources or individual asset files when requested, and report remaining critical defects without endless subjective regeneration.
