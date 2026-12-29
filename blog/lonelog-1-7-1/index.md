---
title: "Lonelog v1.7.1: What a Parser Couldn't Decide"
date: 2026-12-29
categories: [devlog]
description: "A small release that settles the points where the spec left a tool, or a careful reader, guessing."
---

Marco Dalla Vecchia built [quarto-lonelog](https://github.com/marcodallavecchia/quarto-lonelog), a Quarto extension that turns Lonelog blocks into formatted pages: scenes, clocks, dice, maps and a campaign index. Appendix D was written with that kind of project in mind.

It was also a good test of the spec. Running all 501 example blocks from the core, the add-ons and Partylog through it turned up two kinds of trouble. Some were bugs, and [the fixes are proposed to the project](https://github.com/marcodallavecchia/quarto-lonelog/pull/1). The others were ours: places where the spec allowed two readings, or where an example didn't follow the rules.

v1.7.1 fixes the second kind. It adds no new notation, and **no log becomes invalid.**

---

## Lists inside a tag

A category holds one state, so a later `status:` replaces the earlier one. But the Wargaming add-on asked for one `rule:` per modifier in the same tag, and by the letter of the spec the second would erase the first. Now a category repeated **within one tag** forms a list:

```
[Scenario:Raid|rule:Night fight|rule:Reinforcements on 6+]
```

A later tag still replaces the whole category. A comma always separates entries, so repeat the category when an entry needs more words.

## The same HP, with or without `stat:`

```
[PC:Jonah|stat:HP 8, Stress 2]
[PC:Jonah|HP-2]
```

Is that one HP or two? It's one: Jonah has HP 6 and Stress 2. A labelled number is the same number with or without a category.

## `≤` for roll-under systems

v1.7 retired `≤` as a way to write "failed", and the text used it correctly for roll-under games. The operator tables never listed it. Now they do:

```
d: d20=8 ≤ 12 -> Success
```

## Several rolls on one line

Each roll gets its own expression and total:

```
d: d20+2=15, d20+2=9 vs AC 11 -> 1 Hit, 1 Miss
```

## What only a person can tell

Old logs sometimes changed a state by writing a new one: `[N:Guard|alert]`, then `[N:Guard|unconscious]`. You know the guard isn't alert any more. A program can't, because plain values add up. The spec used to demand that tools read it correctly anyway. Now it says that a tool may keep both. If you want no doubt, write `[N:Guard|status:unconscious]`.

## Paper and tools

- The analog multi-line tag, without a leading `|`, is now in Appendix D as well as in §4.1.8.
- The one-line session header, `Date: 2025-09-03 | Duration: 1h30`, is valid next to the bracketed one.
- You can label a code block `lonelog` so that tools recognize it. It's optional.
- Keep each element on one line. If a sentence does wrap, a tool may join the lines.

---

## The add-ons

- **Combat v1.2.1.** A group and the members that leave it are separate elements, so lower the group's count when only some of them split off.
- **Resource Tracking v1.2.1.** In an analog `RESOURCES` block, `PC:`, `Wealth:` and `Inv:` are field labels, not dialogue.
- **Solo Wargaming v1.1.1.** The examples keep one name per unit, write `XP 6` and `Gold 50`, and put the dice before the target.
- **Partylog v1.1.1.** It gets the same rules on lists, numbers and `≤`, and loot counts are `×N` values.
- **Dice Notation, Card Notation, Dungeon Crawling and the Add-on Guidelines** are aligned with v1.7.1, with no changes to their rules.

The Italian and French translations still describe earlier versions.

---

If you're building something that reads Lonelog and the spec makes you guess, [open an issue](https://github.com/lonelog/lonelog/issues). A guess in a parser is usually a gap in the document.
