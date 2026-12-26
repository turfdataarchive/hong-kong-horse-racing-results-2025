# Hong Kong horse racing results 2025

**Race results are public. Getting them in a usable form shouldn't be this hard.**

Here is all of 2025 from Sha Tin and Happy Valley, free and ready to load: **842 races**, **10,408 starts** and **1,473 horses**, from 2025-01-01 to 2025-12-27. One row per starter, with finishing position, final win odds, draw, weight carried, jockey, trainer, margin and time.

**Many more countries are coming.** Hong Kong is first. The USA, the UK, Australia and Japan are on the list. Which one do you want first? Write to hello@turfdataarchive.com.

## Why I made this

I'm a data scientist and racing enthusiast. From 2012 to 2025 I spent five to ten hours a week gathering results, much of it manual data entry. Hong Kong was among the places that took the most work. Part of the gathering is automated now, but the checking still takes time.

If you have tried it yourself, you know the kind of thing that eats your evenings:

- Result codes nobody explains. FE is a fall, TNP took no part, WX was withdrawn.
- A horse that finished sixth goes missing because its number has one letter too many.
- Jockeys and trainers appear as short names, with no ID to follow them from season to season.
- Placings, prices, margins and times all need to land on the right horse before you can ask your first question.

I've done that part, so you can skip it. There's nothing proprietary here: no ratings, no tips, no models. Just plain, publicly reported facts, plus a few simple calculations that are explained in the data dictionary.

Finding the edge is up to you.

| Track | Race days | Races | Starts |
|---|---:|---:|---:|
| Happy Valley | 37 | 331 | 3,857 |
| Sha Tin | 50 | 511 | 6,551 |

## Start here

Open `results_2025.csv`. It is already joined, so one file is enough for most projects.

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

The five separate tables hold the same records as the joined file. Link them on `race_id`, `horse_id`, `jockey_id` and `trainer_id`.

## Good to know

- `standardized_finish_position` puts every finish on a scale from 1 to 10, so third of five and third of fourteen can be compared. Lower is better.
- `final_win_odds_decimal` is the final tote price, stake included. It is shown the way the Hong Kong Jockey Club displays it, so the actual win payout can be slightly higher. A displayed 1.0 can have paid 1.05. The final price was not known when betting opened. Position, margin and time are results. Leave them out of the inputs when you predict the same race.
- `prize_money` belongs to the race. Sum it in `races.csv`, not across runners.
- `prize_money_percentile` is calculated over the whole racing season, which runs from September to July.
- Jockeys and trainers without a published profile, mostly retired or visiting, are identified by their published name.
- Withdrawn horses and void races are not included.
- In two Happy Valley races, 2 April race 4 and 7 May race 6, a well-backed horse was marked as taking no part and is left out. The odds of the remaining runners do not add up as usual there.
- Sha Tin race 8 on 15 November was declared void, so that race number is missing.
- The Happy Valley meeting on 24 September was cancelled because of a typhoon, and Sha Tin on 21 September stopped after eight races.
- Some values are blank: finishing position (did not finish or disqualified) for 24 starts, finish time for 23 starts, margin for 24 starts.
- The race days are checked against the official Hong Kong fixture list. If you find an error, write to support@turfdataarchive.com.

## Want more years?

I'm preparing the same columns for seven full seasons, 2019/20 to 2025/26. The horse, jockey, trainer and race IDs are the same as in these files, so everything joins. The planned price is USD 99 for all seven seasons together, or USD 39 for one season, paid once. It isn't on sale yet. Have a look at [turfdataarchive.com](https://turfdataarchive.com/).

## Source and terms

The facts come from race results published by the Hong Kong Jockey Club. The IDs, unit conversions and calculated columns are mine. Turf Data Archive is independent and is not affiliated with or endorsed by the Hong Kong Jockey Club. See `LICENSE.md`.
