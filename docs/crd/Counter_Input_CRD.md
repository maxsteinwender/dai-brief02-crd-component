---
id: counter-input
name: Counter input
version: 1.0.1
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/Ax7dc182ta7Tu8msnNSpwV/CRD-DS-workflow-starter?node-id=2011-110
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-29
---

# CRD: Counter input

---

# 1 · Requirements

## Purpose

Lets people adjust a small quantity up or down from a starting value, such as 2 tickets or 1.5 kg, without ever holding an invalid value.

## Scope

**In scope:** small quantities from zero up, whole or decimal, with or without a unit. Web only.

**Out of scope:**

* Exact or large values, such as prices, exact measurements or years: use Text input
* Numbers nobody calculates with, such as phone, card or order numbers: use Text input
* An approximate value from a wide range, such as volume: use Slider
* Progress through steps, such as step 2 of 4: use Stepper

## Anatomy

* **Label**: names the quantity, above the container
* **Container**: holds the minus button, value, unit and plus button
* **Minus button**: lowers the value
* **Value**: the current number, display only
* **Unit** (optional): what the value counts or measures, after the value
* **Plus button**: raises the value
* **Helper text** (optional): a hint below the container

## Functional requirements

* F1: People change the value only through the minus and plus buttons; it can't be typed.
* F2: The value is never empty.
* F3: The value is never below the minimum.
* F4: The value is never above the maximum.
* F5: The minimum is never below zero.
* F6: The minimum is zero unless set.
* F7: The maximum is 99 unless set, or the minimum if that is higher.
* F8: With no starting value set, the value starts at the minimum.
* F9: A value outside the limits, from a starting value or a changed limit, moves to the nearest limit.
* F10: The step can be a whole or a decimal number.
* F11: The step is 1 unless set.
* F12: A step that would pass the minimum or maximum is not taken: with a minimum of 0, a maximum of 10 and a step of 3, the value ends at 9.
* F13: The value and unit sit together, centred between the buttons, minus first.
* F14: There is one size.

## States

* S1: The minus and plus buttons each have default, hover, pressed, focus and disabled states.
* S2: The minus button is disabled when the value can't go lower.
* S3: The plus button is disabled when the value can't go higher.
* S4: A button disabled at a limit still shows focus when it has it.
* S5: When the whole counter input is disabled, the label, container, value and buttons look disabled; the unit and helper text look the same as before.
* S6: When the whole counter input is disabled, the value can't change.
* S7: In read-only, only the minus and plus buttons look disabled.
* S8: In read-only, the value can't change.

## Behaviour

* B1: Pressing the plus button raises the value by one step.
* B2: Pressing the minus button lowers the value by one step.
* B3: Holding a button down, by pointer or keyboard, changes the value once, not repeatedly.
* B4: The container is at least wide enough for the longest possible value and unit from the start.
* B5: The container doesn't change width as the value changes.
* B6: When the value goes up, the old value slides out upwards and the new value follows from below.
* B7: When the value goes down, the old value slides out downwards and the new value follows from above.
* B8: A new press interrupts a slide that is still running.
* B9: Under reduced motion, the value switches without sliding.
* B10: On mobile, the container fills the available width.

## Content

* C1: The plus button's name is "Increase {label}", translated.
* C2: The minus button's name is "Decrease {label}", translated.
* C3: The value always shows as many decimal places as the step, minimum or starting value has, whichever has most, so a step of 0.5 shows 1.0, not 1.
* C4: The decimal separator follows the page's language: 1.5 in English, 1,5 in German.
* C5: The unit follows the value's singular or plural form in the page's language: 1 ticket, 2 tickets.

## Accessibility

* A1: The minus and plus buttons are separate tab stops, including at a limit, unless the counter input is disabled or read-only.
* A2: The value is not focusable.
* A3: When the value changes, the new value and unit are announced politely (`aria-live="polite"`), without the label.
* A4: The value and unit describe the minus and plus buttons (`aria-describedby`), so the current value is heard on focus.
* A5: A button disabled at a limit sets `aria-disabled="true"` instead of the native `disabled`, so it keeps focus.
* A6: Pressing a button disabled at a limit does nothing.
* A7: When the counter input is disabled or read-only, the minus and plus buttons use the native `disabled`, so Tab skips them.
* A8: The label names a `role="group"` around the container, as there is no native input to attach it to.
* A9: The helper text describes the same group (`aria-describedby`).

## Integration

**Children:** none. The minus and plus buttons are the component's own parts, not Button instances.

**Used in:** none yet.

## Ruled out

* **Typing the value**: allows invalid and empty values, which would need error handling
* **An error state and error text**: the component prevents invalid values instead of reporting them
* **Holding to repeat**: easy to overshoot, and small quantities don't need it
* **More than one size**: no evidenced need yet
* **Both buttons on one side**: close together, so easier to hit the wrong one
* **One tab stop with arrow keys (ARIA spinbutton)**: without a text field, nobody would think to try the arrow keys
* **Moving focus to the other button at a limit**: a repeated press would reverse the change
* **A shorter last step to reach a limit exactly**: the value would leave the step pattern, which breaks quantities sold in packs
* **Showing decimals only when needed**: the number would change length on every press
* **Keeping a value that a changed limit made invalid**: without an error state, nobody would see it is invalid
* **Only units that never change, such as kg**: quantities like nights and tickets need singular and plural
* **The unit at the edge, next to the plus button**: it reads as separate from the value
* **Red minus and green plus buttons**: red also reads as an error in a form
* **Negative numbers**: a quantity can't be negative

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Messages from outside, such as "only 2 left", belong to the form or page around the component.

The width in Figma is an example and not bound to a token, because code sets it (B4, B10).

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| state | Variant | default | default, at-minimum, at-maximum, disabled, read-only | At-minimum and at-maximum are Figma-only: code derives them from the value and the limits |
| Label | Text | Label | | |
| Value | Text | 1 | | |
| Unit | Text | unit | | |
| Show unit | Boolean | true | | |
| Helper text | Text | Helper text | | |
| Show helper text | Boolean | true | | |
| state, on the minus and plus buttons | Variant | default | default, hover, pressed, focus, disabled, disabled-focus | Select the button inside the counter input to change it |

## Design decisions

* 2026-12-29: Optional unit, because one form can hold several counters with different units.
* 2026-12-29: Decimal steps (F10), because units make quantities like half a kilo normal.
* 2026-12-29: Read-only keeps the buttons visible (S7), so it's still recognisable as a counter that is locked for now.
* 2026-12-29: The value slides (B6, B7), to show the direction of the change.
* 2026-12-29: Fixed container width (B5), so the plus button stays under the pointer during quick clicks.
* 2026-12-29: The maximum has a default (F7), so the component works without setting a limit first.
* 2026-12-29: Read-only buttons are skipped by Tab (A7), so long forms have no stops that do nothing.
* 2026-12-29: An out-of-range value moves to the nearest limit (F9), because the component prevents errors instead of reporting them.
* 2026-12-29: The unit has singular and plural forms (C5), so it always reads correctly, also when announced.
* 2026-12-29: New `input` set in the Component token tier, so counters match later form fields; the existing `control` set is built around checked and unchecked.
* 2026-12-29: The value and unit use a font with equally wide digits, so the number stays calm while counting.
* 2026-12-29: The old value slides out along with the new one (B6, B7), so the change reads like a counter wheel.
* 2026-12-29: White buttons on a grey container, so the buttons stand out as the parts to press.
* 2026-12-29: A disabled button loses its white fill and blends into the container (S2, S3), so a limit is easy to spot.
* 2026-12-29: The container has its own tokens in the `input` set, because no existing background token gives this grey in both themes.
* 2026-12-29: The helper text stays readable when disabled (S5), because it often says why.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Most people need only a few presses to reach their number, about 10 at most.

**When not to use:**

* Most people need more presses than that: use Text input, where they can type.

**Patterns:**

* Set a starting value most people would pick, such as 1 ticket instead of 0.
* Choose a starting value and limits that the step reaches exactly, or people can't get to the limit (F12).
* If a limit can change while the page is open, explain the change next to the counter input: the value moves on its own (F9).
* Give counters stacked in one form the same width, set by the widest, so their buttons line up.
* Use read-only when the value counts but can't be changed here, such as seats set by a plan. Use disabled when the field doesn't apply right now, such as extra beds in a room without space for them.

**Content:**

* Name the limit in the helper text, such as "10 per person at most". A disabled button (S2, S3) doesn't say why.
* Keep the unit short: "kg", not "kilograms".
* Show the unit only when it adds something the label doesn't say: "Length of stay: 3 nights", but not "Tickets: 2 tickets".

## Gotchas

* Place it on white, such as a card. In Light, the container has the same grey as the page background and disappears there.
* With no maximum set, the plus button stops at 99 (F7). A minimum of 99 or more needs its own maximum, or neither button works.
