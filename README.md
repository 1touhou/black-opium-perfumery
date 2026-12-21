# Kitchen Perfumery: An Inspired-By Black Opium Recipe

[![Bounty](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135)
[![Rank](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/1touhou/black-opium-perfumery/rank.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/leaderboard)
[![Reward](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/1touhou/black-opium-perfumery/reward.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/leaderboard)

An original, beginner-friendly DIY perfume recipe inspired by the publicly
known Black Opium notes. It is not a claim to reproduce any proprietary formula.

## Recipe (920 characters)

> Kitchen Perfumery: Inspired-By Black Opium (original recipe, not the proprietary formula)
> 30g batch, ~20% concentrate: perfumer's alcohol 24.00g; vanilla absolute 1.20g; coffee CO2/absolute 0.90g; jasmine absolute 0.80g; orange blossom absolute 0.70g; patchouli oil 0.70g; pear accord 0.60g; cedarwood oil 0.60g; pink pepper oil 0.50g. Concentrate totals 6.00g.
> Notes: pink pepper + pear = bright top; coffee + jasmine + orange blossom = floral heart; vanilla + patchouli + cedar = warm base.
> Method: Weigh oils into clean glass, swirl, rest 24h. Add alcohol slowly, cap, shake gently. Macerate 2-4 weeks cool/dark, shake daily week 1, then weekly. Rest 48h, filter if cloudy, bottle.
> Safety: Patch-test diluted spray on inner elbow, wait 24h; stop if irritation. Avoid eyes/broken skin. Alcohol is flammable - keep from flame/heat. Check each supplier's IFRA/skin limits and lower any oil exceeding them; do not ingest.

## Note mapping

- **Top:** pink pepper and pear give the bright, sparkling opening.
- **Heart:** black coffee with jasmine and orange blossom gives the
  signature coffee-and-white-flowers core.
- **Base:** vanilla, patchouli, and cedar give the warm, sweet, woody dry-down.

The concentrate ingredients sum to 6.00g in 24.00g of perfumer's alcohol,
a 30g batch at roughly 20% fragrance strength. Vanilla is the largest
single ingredient, coffee and the white flowers form the next tier, and
the top notes are kept smaller so they sparkle without dominating.

## How to run

Requires Node.js (standard library only, no dependencies):

```sh
OUTPUT_DIR=/tmp/black-opium-out node main.ts
```

This validates that the recipe is 1–1000 characters and that the ingredient
grams sum to 30g, writes the recipe to `$OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`), reads it back to verify, and prints the
character count and the recipe text.
