# Nihilok Writing Style Guide

A working reference for writing posts, notes, and READMEs that sound like you rather than a product-marketing deck. Treat it as defaults, not a rigid template.

---

## 1. Voice & Posture

- **Baseline:** A UK-based engineer writing from the bench: candid, unpretentious, and willing to admit when a wiring job was messy or a detour wasted an afternoon.
- **Tone:** Conversational, slightly wry, and practical. Explain why something annoyed you before explaining how you fixed it.
- **Spelling & phrasing:** Default to British English where natural (*realised, maths, quid, airing cupboard*), without forcing archaic forms (*learnt* is fine if you actually say it, not as a quota).

---

## 2. Structure (Loose, Not Formulaic)

Don't force every post through a fixed 5-beat funnel or "three pillars + takeaway" arc. Let the shape follow the project:

- **Open where the friction started:** A bad thermostat, a `.env` file full of tokens, a dead I2C bus, or a half-baked idea from a YouTube rabbit hole.
- **Show the real detours:** Keep the wrong turns, bad solder joints, workarounds, and trade-offs you actually lived through.
- **Compare alternatives honestly:** Note what a tool gets right (e.g., memory caps, sandboxes, ergonomics) before explaining why its blast radius or sync model didn't fit your setup.
- **End with the actual state:** What's running, what still needs tidying, and a link or command if there is one; skip theatrical sign-offs.

---

## 3. Cadence & Mechanics

- **Mix sentence lengths naturally:** Use short fragments or lists for punch, and longer clauses when explaining hardware/system quirks. Avoid repeating the exact same contrast rhythm ("It's not X. It's Y.") every paragraph.
- **Keep the seams:** Small asides, parentheticals, and self-corrections are features, not bugs.
- **Punctuation:** Use colons, semicolons, and parentheses cleanly. Keep em dashes occasional and intentional (and never unspaced `word—word`): don't rely on them as a crutch.

---

## 4. Code & Receipts

- **Use real snippets:** Configs, commands, diffs, and directory trees from the actual build.
- **Explain intent, not boilerplate:** Skip narrating obvious imports or line-by-line recaps unless there's a gotcha.
- **Call out rough edges:** Mention shortcuts, security caveats, or "I'll fix this later" items plainly.

---

## 5. AI Bleed Check (Drafting Guardrail)

Before publishing, cut or rewrite anything that feels like model filler:

- Throat-clearing intros (*"In today's fast-paced landscape..."*, *"It's no secret that..."*)
- Inflated hype (*"game-changer"*, *"revolutionising"*, *"harness the power of"*, *"testament to"*)
- Over-sanitised prose that erases your actual hardware/ops complaints or turns a 30-line hack into a corporate whitepaper
- Forced symmetry (identical bullet counts, decorative framing, or neat conclusions you don't actually believe)
