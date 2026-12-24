# K.R.1.S

**Ask your fleet a question. Get the answer from your own records.**

K.R.1.S (say it "Kris") is a chat assistant for shipping teams that lives in the corner of their app. It answers questions about fuel, emissions, FuelEU, CII, carbon allowances and vessel positions, in words and in charts.

The source code is private. This repository describes the application.

![K.R.1.S: the welcome screen, a one-year dashboard and the fleet map](screens/kris-1-hero.png)

## My role

I built this as a freelance project for a client: the database, the data sync, the answer engine, the server and the chat widget.

## The problem

The figures a shipping team needs sit in vessel reports, voyage systems and compliance records. Answering "where do we stand?" means knowing where to look, exporting and adding up. A general chatbot cannot be trusted with it, because it will happily make a number up.

## What is now automatic

| Before | With K.R.1.S |
|---|---|
| Open reports and add up figures | Ask in plain words and get the total, average, trend or comparison |
| Build a chart in a spreadsheet | The answer arrives as a chart, gauge, map or timeline |
| Check each vessel for trouble | "Anything I should know?" lists deficits, off-hire and missing reports |
| Wonder where a number came from | A data answer shows vessel, period, number of reports and source |
| Repeat who you are | It remembers your name and role, only if you say yes |

## Answers you can see

Nine kinds of visual, alone or combined into a dashboard: key figures, bar, line, breakdown, gauge, side-by-side comparison, steps, timeline and map.

![Monthly fuel lines, a CII rating gauge and fuel by type](screens/kris-2-charts.png)

![A FuelEU comparison, an allowance timeline and a two-vessel fuel comparison](screens/kris-3-actions.png)

## It says when it does not know

It asks which vessel or which measurement you mean, refuses sums that are meaningless, and says when the records hold nothing.

![A clarifying question, a refusal in dark mode and a memory request](screens/kris-4-trust.png)

Screens use two made-up test vessels and sample replies.

## How it works

```mermaid
flowchart LR
    A["Voyage and off-hire API"] --> S["Sync: map and upsert"]
    B["Vessel report API"] --> S
    S --> DB[("PostgreSQL")]
    W["Chat widget"] --> R{"Router"}
    R -->|small talk, app help| F["Instant reply"]
    R -->|complete data question| P["Parser and SQL builder"]
    R -->|everything else| M["Language model with tools"]
    P <--> DB
    M <-->|tool calls| DB
    M --> G["Figure guard"]
```

### Answering

| Path | What happens |
|---|---|
| **Instant** | Greetings, dates, simple maths and app help are answered without touching the database or a model |
| **Data** | A hand-written parser turns the question into vessel, measurement, period and calculation, then builds the query. No model is involved, so no figure can be invented |
| **Model** | Open questions go to a language model that reads records only through fixed tools. A guard replaces a reply that states a vessel figure it did not read |

### Data and safety

- **Facts in tables, figures in views:** balances, ratings and obligations are calculated in the database, so they cannot drift from the reports behind them.
- **Scope before parsing:** a user's vessels are resolved first. The query builder refuses to run without them, and a vessel outside them looks like it does not exist.
- **No user text in SQL:** table and column names come from a fixed list and every value is a bound parameter.
- **Least access:** the server reads through a read-only role, with row-level security on every table.

### Speed and delivery

- **Streaming:** replies arrive a sentence at a time, and each sentence is checked before it is shown.
- **One script to embed:** the widget needs no framework and is isolated in a Shadow DOM, so the host page's styles cannot break it.
- **Tested without a database server:** automated tests load the real schema and test data into an in-memory Postgres.

**Built with:** JavaScript, Node.js, PostgreSQL (Supabase), a language model API, inline SVG.
