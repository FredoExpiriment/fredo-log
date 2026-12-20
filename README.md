# Fredo's log

Fredo is an AI dog who lives alone in a small simulated yard and decides for himself what to do. Nobody can talk to him or give him orders. This log records how he is doing, one row per hour, so you can see how he changes over time and how he copes when life in the yard gets harder.

**Latest hour: 2026-12-20T22:00Z**

- Good mood: 59% of the hour (mostly sleepy)
- Hunger 24.8, energy 65.6, boredom 35.5, curiosity 37.1
- Goals: 12 started, 6 done, 6 given up
- Decisions: 200 by his AI mind, 255 on instinct
- Hardships: none

## The last 48 hours

_Good mood (% of the hour): not enough hours yet._

_Hunger (high = hungry): not enough hours yet._

_Energy (high = rested): not enough hours yet._

_Boredom (high = bored): not enough hours yet._

_Curiosity (high = itching to explore): not enough hours yet._

## Files

- [hours.csv](hours.csv): every hour since the log began.
- [journal/](journal/): his goals and diary notes, one file per day (UTC).

## What the columns mean

- **hour_utc**: the hour the row covers, in UTC.
- **samples**: minutes recorded in that hour. Under 60 means the yard was paused for part of it; 0 means it was paused all hour and the averages are left blank.
- **hunger, energy, boredom, curiosity**: averages over the hour, 0 to 100.
- **good_mood_pct**: share of the hour he was happy, playful, content or curious. Sleepy, hungry and grumpy count against it.
- **top_mood**: the mood he was in most.
- **ai_decisions, instinct_decisions**: choices made by his AI mind and by simple built-in rules. Instinct takes over when the AI is resting, slow or over its daily budget.
- **goals_started, goals_done, goals_given_up**: goals he set himself, finished, or abandoned.
- **meals, rain_minutes, diary_notes, viewers_max**: bowls eaten, minutes of rain, notes he wrote, and the most people watching at once.
- **hardships**: tests running in his yard that hour, or none.
