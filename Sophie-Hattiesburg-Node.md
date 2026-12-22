# Sophie and the Hattiesburg Node

**AVC Partner Solutions** builds store nodes that meet customers where they are when making buying decisions. The first fully built node is **Mattress Express Hattiesburg, Mississippi**, live at https://hattiesburg.avcpp.com/.

## What was built, December 18-19, 2026

- **Manufacturer catalog APIs, recreated for AVC clients**, one brand at a time: Tempur-Pedic, Stearns & Foster, Sealy, and Purple. Each API carries the product ladder top down (mattresses first, then adjustable bases, then accessories), features, layers, and precision linkage to checkout, booking, call, and navigate.
- **Master Product Proof Plates**: one plate per product, verified on-location floor photo on the left, manufacturer product view on the right, fully optimized embedded metadata with proof ID, credit, and rights. No match, leave it out. Nothing is claimed floored without a label read on location.
- **Sophie**, the node's voice and text guide, trained per brand and per node as a product knowledge expert and storyteller. Tap a plate and she walks you through that bed: story first, grounded feature-benefit-advantage value statements, honest answers when something is not on the plate, and a clear next step to try it in store, book, call, or check out.
- **Price discipline**: price is never volunteered. When a guest asks, that buying signal is answered honestly (Tempur-Pedic Queen MSRP in numbers; other brands confirmed in writing until an authoritative price feed is signed) and navigated to the conversion destination the guest chooses.
- **Proof chain**: every plate carries a proof ID through tap, question, price signal, and booking or checkout click, so conversion can be attributed to the exact proof that earned it.

## Validation

Sandbox simulation loops across thousands of probable guest questions and voice roleplay personas run to zero failures before each deploy, with live byte-match verification after. Real-device phone validation and store-team floor re-confirmation remain part of the gate discipline: proofs before deployment, publish proof before any mint.

## The standard

One node, one brand at a time. Verified on location to try before you buy. Stories sell, told truthfully. See [Proof-of-Work.md](Proof-of-Work.md) and [Standards.md](Standards.md).

## Tempur-Pedic Queen catalog, December 20, 2026

The Tempur-Pedic Queen set was rebuilt plate by plate against the AVC Master Mattress Brand API: lifestyle staged product on the left, value support on the right, top/bottom/left/right symmetry, robust metadata indexing (plate text to canonical key to exact record to proof ID), and no duplicate value claims. Brian Miller approved the 16-plate Queen set, and it deployed live at the Hattiesburg node the same morning with served-byte verification and sandbox simulation loops at 2,000 PASS / 0 FAIL. Variants without an exact-feel, exact-size picture are held rather than substituted, so every plate a guest sees matches its description. That lifestyle/value-support layout is the current layout for the December 20 Queen set; the floor-photo/manufacturer-view description above records the December 18-19 plates as built then, not the Queen set's layout.
