# Choosing a component or motion specialist

Choose one installed helper per outcome. Read that entry point and use it through verification. A drawer, toast or spring is the subject; the requested change determines the helper. Split work only for separately requested outcomes. If a helper is missing, continue with Aurea's [interaction](interaction-motion.md), [implementation](implementation-quality.md) or [visual QA](visual-qa.md) guidance.

| What the user wants | Lead |
| --- | --- |
| Tune an existing live transition, press response or reversal by observing it in the browser | `oil-motion-effect`. Exercise the control, including rapid input. A click-triggered drawer that snaps when closed is a typical case. |
| Build a new web animation for a single state change | `animate`. Verify entry, interruption and exit. |
| Coordinate several moving parts, their sequence or stagger | `choreograph`. Check the handoff between elements. |
| Fix drag tracking, momentum, release or snap points on the web | `gestures`. Follow the pointer through drag, release and re-grab. |
| Diagnose web frame drops or main-thread stalls | `animation-performance`. Reproduce and measure before and after under comparable conditions. |
| Implement or fix Expo / React Native motion, gestures or haptics | `animate-expo`. Platform takes precedence over the web motion helpers. |
| Identify missing motion opportunities, plan a codebase-wide motion audit, or remove excess motion | Select `find-animation-opportunities` for proposals, `improve-animations` for a prioritized read-only audit, or `remove-animations` for authorized subtraction. |
| Name a described effect | `animation-vocabulary`. Give the term and its distinguishing behavior. |
| Diagnose mobile web viewport, safe area, tap or scrolling problems | `mobile-native`. Distinguish device observations from emulation. |
| Apply Apple design principles, or polish the details of one component | `apple-design` for an Apple-directed brief, otherwise `emil-design-eng` for component craft when no narrower task fits. A general screen critique or direction comparison stays with `oil-ui`. |
| Stress a component with worst-case content | `break-ui`. Exercise empty, long or unusual data and report the concrete layout failures. |
| Diagnose Sonner configuration or toast lifecycle | `ask-sonner`. Reproduce the library issue. |
| Write or review Swift implementation | `write-swift` for the Swift work. |

## Explicit invocation

Five entries in the Emil collection declare `disable-model-invocation: true`. Honor the installed metadata. Use these when the user explicitly invokes them: `review-animations` for motion code critique, `prototype` for variants behind a live picker, `pick-ui-library` for library selection, `learn-taste` for recording design corrections and `ask-emil` for help choosing an Emil workflow. When the user calls only Aurea, handle these outcomes directly with Aurea's normal guidance (use Oil UI for a requested visual comparison). A review stays read-only. Do not chain the Emil router or start a second motion audit merely to verify the first.
