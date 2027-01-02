# Hong Kong horse racing results 2025

**Race results are public. Getting them in a usable form shouldn't be this hard.**

Here's all of 2025 from Sha Tin and Happy Valley for free, which comes to **842 races**, **10,408 starts** and **1,473 horses** from 2025-01-01 to 2025-12-27. There's one row per starter with the finishing position, final win odds, draw, weight carried, jockey, trainer, margin and time.

**Hong Kong is first, and many more countries are coming.** The USA, UK, Australia and Japan are next on my list, so if there's one you'd like me to do first, write to me at hello@turfdataarchive.com and let me know.

## Why I made this

I'm a data scientist and racing enthusiast, and from 2012 to 2025 I spent five to ten hours a week gathering results, a lot of it manual data entry. Hong Kong was one of the places that took the most work. Some of the gathering is automated now, but the checking still takes a while.

If you've tried it yourself, you probably know how the small stuff eats up an evening. A result says FE, TNP or WX where the placing should be, and you have to find out that FE is a fall, TNP means the horse took no part and WX is a withdrawal. Or a horse that finished sixth goes missing because its number has one letter more than the others. Jockeys and trainers often show up with only a short name, so you can't follow them from one season to the next until you've sorted that out.

I've already done that part, so you can just load the files. The data is plain facts that have been publicly reported. There's nothing proprietary in it, and I've kept my own ratings and tips out. A few columns are calculated from those facts, and I explain how in the data dictionary. Finding the edge is up to you, of course.

| Track | Race days | Races | Starts |
|---|---:|---:|---:|
| Happy Valley | 37 | 331 | 3,857 |
| Sha Tin | 50 | 511 | 6,551 |

## Start here

Open `results_2025.csv` first. I've already joined everything there, so for most projects it's the only file you need.

```python
import pandas as pd

df = pd.read_csv("results_2025.csv", parse_dates=["race_date"],
                 dtype={"saddlecloth_number": "string"})
print(len(df), "starts in", df.race_id.nunique(), "races")

# How often does each starting stall win?
print(df.assign(win=df.finish_position.eq(1))
        .groupby(["track_name", "draw_number"]).win.agg(["mean", "size"]))
```

## Files

| File | One row per |
|---|---|
| `results_2025.csv` | start, with race and horse details joined on |
| `races.csv` | race |
| `runners.csv` | start |
| `horses.csv`, `jockeys.csv`, `trainers.csv` | horse, jockey, trainer |
| `data_dictionary.csv` | column, with its meaning |

The five separate tables have the same records as the joined file, and you can link them on `race_id`, `horse_id`, `jockey_id` and `trainer_id`.

## Good to know

- `standardized_finish_position` puts every finish on a scale from 1 to 10, where lower is better, so you can compare third of five with third of fourteen.
- `final_win_odds_decimal` is the final tote price with the stake included. It's shown the way the Hong Kong Jockey Club displays it, so the actual win payout can be slightly higher (a displayed 1.0 can have paid 1.05).
- If you're predicting a race, leave its position, margin and time out of the inputs, and remember that the final price wasn't known when betting opened.
- `weight_carried_kg` is the published weight in pounds converted to kilograms. Divide by 0.45359237 and round to get the pounds back, so 57.153 is 126 lb.
- `margin_behind_lengths` is the distance behind the first horse across the line. For 385 starts the gap was published as a word (nose, short head, head, neck or many lengths) instead of a number. The word is in `margin_description` and the lengths are left blank, because I haven't guessed a number. Fill in your own if you need one.
- `prize_money` belongs to the race, so sum it in `races.csv` and you won't count it once per runner.
- `prize_money_percentile` is calculated over the whole racing season, which runs from September to July.
- Jockeys and trainers without a published profile, mostly retired or visiting, are identified by their published name.
- `sex_at_start` tells you if a horse was a gelding on the day. Where `sex_record_basis` says `baseline`, I only have the horse's current profile to go by, so it may have been gelded a little later.
- Withdrawn horses and void races are not included.
- In two Happy Valley races, 2 April race 4 and 7 May race 6, a well-backed horse was marked as taking no part and is left out. The odds of the remaining runners do not add up as usual there.
- Sha Tin race 8 on 15 November was declared void, so that race number is missing.
- The Happy Valley meeting on 24 September was cancelled because of a typhoon, and Sha Tin on 21 September stopped after eight races.
- In Sha Tin race 11 on 9 February the first two places were swapped after an objection. `finish_position` has the official result, while the margin and time show how they crossed the line, so the winner there has the second-fastest time and a margin of a short head.
- Some values are blank: finishing position (did not finish or disqualified) for 24 starts, finish time for 23 starts, margin in either form for 24 starts.
- I've checked the race days against the official Hong Kong fixture list, but if you find an error, please write to support@turfdataarchive.com.

## Changes

- December 2026: I've corrected `sex_at_start` for 618 starts. Most of them were geldings that I had listed as entire males. `sex_record_basis` now says `dated` for most starts, because I've checked them against dated records. No results, prices or IDs have changed, but if you downloaded the files before this, please get them again.
- December 2026: I've made this page and the data dictionary clearer about margins published as a word, the amended result on 9 February, pounds and seasons. No data has changed, so there's no need to download the files again.

## Want more years?

I'm also preparing seven full seasons, 2019/20 to 2025/26, with the same columns. The IDs for horses, jockeys, trainers and races are the same as here, so these files will fit right in. The plan is to charge USD 99 for all seven seasons or USD 39 for a single one, paid once, but it isn't on sale yet. You can read more at [turfdataarchive.com](https://turfdataarchive.com/).

## Source and terms

The facts come from race results published by the Hong Kong Jockey Club. The IDs, unit conversions and calculated columns are mine. Turf Data Archive is independent and is not affiliated with or endorsed by the Hong Kong Jockey Club. See `LICENSE.md`.
