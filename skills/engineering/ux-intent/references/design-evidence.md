# Design evidence

## Linear product interview

The sampled footage includes actual Linear menus, list and detail views, and competing review designs. The interview and footage are evidence about what the team built and why.

- Around 9:00–11:20 the team demonstrates submenu aim, animation that follows actual menu placement, and a multi-select whose rows stay put while the menu is open. The skill already covers gesture intent and immediate reversal. Apply the same principle to sorting and filtering: preserve the control and the user's reference point while the data changes. [Menu demonstration](https://youtu.be/icRjQePEa_A?t=540)
- Around 15:08–18:00 local data and background sync explain responsive frequent actions. Drag motion explains where an item goes. Check how soon the next action becomes available in a working build, including during a slow response. [Responsiveness and motion](https://youtu.be/icRjQePEa_A?t=908)
- Around 27:03–31:55 the team shows working review alternatives and explains how trying them changed the assumed review sequence. Test entering midway, resuming after an interruption and checking the underlying evidence. [Review discussion](https://youtu.be/icRjQePEa_A?t=1623)

See [Linear interaction patterns](linear-interaction-patterns.md) for the detailed interaction guidance.

## Food discovery and real-estate filters

The video shows design alternatives, including differences in food imagery and card density and four real-estate filter sheets. Its examples illustrate design trade-offs. Evaluate those trade-offs with the tasks and data in the current product.

- A restaurant photo can help someone choose what looks appealing. A compact list can help someone compare known options. Decide whether people are browsing, scanning for a specific item, or comparing criteria before picking a layout. [Food discovery](https://youtu.be/U7jTCgIWS4w?t=125)
- The real-estate walkthrough starts with a goal in the buyer's words. An early design asks for multiple taps and only reveals the impact after applying. Later designs show the result count on the apply button, put a price distribution beside the range, and make common bedroom thresholds directly selectable. [Filter comparison](https://youtu.be/U7jTCgIWS4w?t=480) · [Price and bedroom controls](https://youtu.be/U7jTCgIWS4w?t=688)
- The most detailed design adds scoped counts, budget estimation and per-option counts. Include each only if it changes a decision. For a distribution or an option count, define the population, which other filters apply, and how loading and zero matches appear. For a budget estimate, expose the assumptions and let the user edit the inputs. [Market context and budget](https://youtu.be/U7jTCgIWS4w?t=773) · [Option counts and trade-offs](https://youtu.be/U7jTCgIWS4w?t=855)

## Sorting and repeated actions

In the directory example, Nearest introduced a status line that pushed the results down. Keep ordinary progress and completion within an existing control or status area, and make location failure actionable. For Pin and Directions, give featured and ordinary cards the same action positions and accessible names. Check the smallest supported viewport and a long title before committing to icon-only controls. Test a quick filter correction, a late result, and the return from a detail page. An intentional change to the result set can move rows while the controls remain predictable.

## Platform and design references

- Test predictability before a click and feedback afterward. Don Norman's chapters on discoverability, constraints and feedback give the rationale for looking at both sides of the action. [The Design of Everyday Things](https://jnd.org/the-design-of-everyday-things-revised-and-expanded-edition/)
- Start with conventions of the host platform for gestures, navigation and feedback. Keep controls that need frequent touch within reach where practical. Test the same task on the devices and inputs people use. [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) · [Samsung One UI design story](https://design.samsung.com/global/contents/one-ui/)
- Adapt the layout while preserving the task. Android's list-detail guidance shows how compact windows can drill into a detail and wide windows can show both panes while maintaining selection. [Android canonical layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)
- Scope filters and sorting to something the user recognizes. Notion documents separate settings for database views and distinguishes personal changes from changes saved for everyone. Apply that distinction when the product has shared and personal views. [Notion database views](https://www.notion.com/help/views-filters-and-sorts)
- Provide a simple pointer alternative to web dragging and check keyboard access separately. Keep state perceivable when motion is reduced. [WCAG Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html) · [WCAG Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
