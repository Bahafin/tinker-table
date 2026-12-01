# App Store Optimization review

Reviewed 30 November 2026 against [docs/store-listing.md](../store-listing.md) and Apple's guidance: [Choosing keywords](https://developer.apple.com/app-store/search/) (100 characters, comma-separated, don't repeat words from the name, subtitle or category, plurals count as duplicates, no competitor names or trademarks, irrelevant terms are a rejection reason; promotional text does not affect search).

## Timing
Version 1.0 is in review. **Subtitle and keywords are version metadata: don't pull the build to change them.** Queue the changes for 1.0.1 or 2.0. Promotional text and (for a live app) the description can change without review of a build; promotional text is the place for the launch price.

## Current keywords: problems
Current: `physics,kids puzzle,machine,chain reaction,cause and effect,logic,building,toddler,preschool,STEM`
- "kids puzzle": "puzzle" is the category and "puzzles" is in the subtitle. Wasted.
- "chain reaction": already in the subtitle ("chain-reaction"). Wasted.
- "toddler", "preschool": the game is for 5 to 8 with the Kids band 6-8. Irrelevant terms risk rejection and attract the wrong buyers (and bad reviews).
- "STEM": invites the "educational claim" scrutiny the plan avoids. Optional; leave out.

## Proposed keywords (for 1.0.1)
`physics,kids,children,machine,cause and effect,logic,builder,ramps,dominoes,family,brain,offline`
Count: 96 characters (limit 100). Words that real parents search and the name/subtitle don't already cover: kids, children, physics, machine, ramps, dominoes, family, offline. Test one change at a time and watch App Analytics (search impressions and conversion) for two weeks.
Alternates to rotate in: `hamster,rocket,marbles,tinker,toy box,maker,ad free,no ads`. "no ads" is a phrase parents search but weak for ranking; the promise is better placed in the description and promotional text.

## Subtitle (30)
| Option | Chars | Verdict |
|---|---|---|
| Calm chain-reaction puzzles | 27 | **Keep.** Distinctive; "calm" is the position. |
| Calm physics puzzles for kids | 29 | Adds "physics" and "kids" but "physics" is already a keyword, so no gain. Fallback if the first underperforms. |
| Pay once. Calm kids puzzles | 27 | Leads with the promise but "Pay once" in a subtitle can read as a warning. Test after launch. |

## Promotional text (170, editable any time)
Launch week (143 chars):
> Launch price this week: US$2.99 / CA$3.99, then US$3.99 / CA$4.99. Pay once. No ads, no purchases, no data collected. 100 puzzles in ten rooms.

After launch week (152, the current text): "Pay once. No ads, no purchases, no data collected. 100 puzzles in ten rooms, a toy box to build anything, and a puzzle maker to share with grandparents."

## Google Play
- Short description (80), currently 73 characters: `Calm chain-reaction puzzles for kids 5–8. Pay once: no ads, no purchases.` Fine.
- Play tag "Educational" in store-listing.md: check it matches how the game is described. The marketing rule is no educational guarantees; choose "Puzzle" and "Kids" tags where Google allows.

## Description
Strong already: promise first, then three short blocks. Two edits for 1.0.1: add "Apple Family Sharing: one purchase covers your family" (a real reason to pay) and a line saying the game works on iPhone and iPad. Keep "made by a parent, for their own child". Don't add awards, "best", or ratings claims until they exist.

## Screenshots and preview
Order already leads with rooms. Test moving the machine screenshot first, since a machine running closes sales. The captions in store-listing.md are good. The iPad and iPhone preview videos exist in `store/previews/`.

## Ratings
Ask for the first ratings from the waitlist and friends in launch week (see [launch-email.md](launch-email.md)), never from a child and never inside play. Apple's page ranking also uses ratings and downloads.
