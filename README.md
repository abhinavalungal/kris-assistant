# K.R.1.S

**Ask your fleet a question. Get the answer from your own records.**

K.R.1.S (say it "Kris") is a chat assistant for shipping teams that lives in the corner of their app. It answers questions about fuel use, vessel positions and the carbon rules ships must meet (the CII efficiency rating, FuelEU Maritime limits and emissions-trading allowances), in words and in charts.

**Built with:** JavaScript · Node.js · PostgreSQL (Supabase) · SQL views · a language model API · inline SVG

![K.R.1.S: the welcome screen, a one-year dashboard and the fleet map](screens/kris-1-hero.png)

*Screens use two made-up test vessels and sample replies.*

## My role

**I designed, built and delivered this as a freelance project for a client, from the database to the chat window.**

| Area | What I built |
|---|---|
| **Data pipeline** | A sync from two APIs with field mapping, repeat-safe upserts, raw records kept and run logs |
| **Data modelling** | A PostgreSQL model of 30 tables and 19 SQL views covering voyages, CII, FuelEU and emissions trading |
| **Query engine** | A hand-written parser and SQL builder that turns plain questions into parameterised queries |
| **AI layer** | A language model limited to six fixed tools, with a guard against invented vessel figures |
| **Backend** | A Node.js API with streamed replies and rate limiting, on a single runtime dependency |
| **Frontend** | An embeddable widget in plain JavaScript: nine visual types, dark mode, chat history and memory by consent |
| **Security and testing** | Per-user vessel access, a read-only database role, row-level security and tests on an in-memory Postgres |

The source code is private, so this page describes how it works. My other work and contact details are on [my profile](https://github.com/abhinavalungal).

### Skills used in this project

| Area | Skills and where they show |
|---|---|
| **AI** | ![AI Agents](https://img.shields.io/badge/AI_Agents-6f42c1?style=flat-square) ![LLM Integration](https://img.shields.io/badge/LLM_Integration-6f42c1?style=flat-square) ![Function Calling](https://img.shields.io/badge/Function_Calling-6f42c1?style=flat-square) ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-6f42c1?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-6f42c1?style=flat-square)<br>A model with six tools, and app-help articles retrieved into its prompt |
| **Backend** | ![Full-Stack Development](https://img.shields.io/badge/Full--Stack_Development-1f6feb?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-1f6feb?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-1f6feb?style=flat-square) ![REST API Development](https://img.shields.io/badge/REST_API_Development-1f6feb?style=flat-square)<br>Chat, health and sync endpoints with streamed replies |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f766e?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-0f766e?style=flat-square) ![SQL & Database Design](https://img.shields.io/badge/SQL_%26_Database_Design-0f766e?style=flat-square) ![Query Optimization](https://img.shields.io/badge/Query_Optimization-0f766e?style=flat-square)<br>30 tables, 19 views, lookup indexes and cached lookups |
| **Security** | ![Authorization](https://img.shields.io/badge/Authorization-b45309?style=flat-square) ![Application Security](https://img.shields.io/badge/Application_Security-b45309?style=flat-square)<br>Per-user vessel access, bound parameters, read-only database role and rate limiting |
| **Delivery** | ![Testing & Debugging](https://img.shields.io/badge/Testing_%26_Debugging-475569?style=flat-square) ![Performance](https://img.shields.io/badge/Performance-475569?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-475569?style=flat-square) ![CI/CD](https://img.shields.io/badge/CI%2FCD-475569?style=flat-square) ![Git / GitHub](https://img.shields.io/badge/Git_%2F_GitHub-475569?style=flat-square)<br>Automated tests on an in-memory Postgres and a container build |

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

## How it works

### Data pipeline

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        V["Voyage API<br/>legs, off-hire"]
        G["Report API<br/>vessel reports"]
    end
    subgraph ING["Scheduled sync"]
        M["Map<br/>fields"] --> U["Upsert on<br/>natural keys"]
    end
    subgraph PG["PostgreSQL"]
        T[("Synced<br/>tables")]
        B[("Voyage and<br/>compliance tables")]
        L[("Sync log")]
        VW["SQL views<br/>CII, FuelEU, ETS"]
    end
    V --> M
    G --> M
    U --> T
    U --> L
    T --> VW
    B --> VW
```

- **Safe to re-run:** every synced record is written as an upsert on a natural key, so a repeated run updates rows instead of duplicating them.

| Synced table | One row per |
|---|---|
| Vessel reports | vessel, report time and form type |
| Voyage legs | vessel, departure, arrival and leg number |
| Off-hire events | vessel and start time |

- **Rolling window:** vessel reports are pulled for the last 120 days by default, in 30-day pages. A failed page is logged and the rest carry on.
- **Upstream changes:** source field names are mapped to columns, and a missing required column raises a warning.
- **Traceable:** the raw record is stored beside the mapped columns, and each completed run logs its counts and warnings.

### Answering

```mermaid
flowchart LR
    Q["Question"] --> R{"Router"}
    R -->|data| P["Parser and<br/>SQL builder"]
    R -->|open| A["Language model<br/>with figure guard"]
    R -->|app help| I["Instant reply"]
    P --> DB[("PostgreSQL<br/>read-only,<br/>user's vessels only")]
    A -->|fixed tools| DB
```

| Path | What happens |
|---|---|
| **Instant** | Greetings, dates, simple maths and app help are answered without touching the database or a model |
| **Data** | A hand-written parser turns the question into vessel, measurement, period and calculation, then builds the query. No model is involved, so no figure can be invented |
| **Model** | Open questions go to a language model that reads records only through fixed tools. A guard replaces a reply that states a vessel figure it did not read |

### Data and safety

- **Facts in tables, figures in views:** balances, ratings and obligations are calculated in the database, so they cannot drift from the reports behind them.
- **Scope before parsing:** a user's vessels are resolved first. The query builder refuses to run without them, and a vessel outside them looks like it does not exist.
- **No user text in SQL:** table and column names come from a fixed list and every value is a bound parameter.
- **Least access:** questions are answered through a read-only database role with an 8-second query limit; syncing and logging use a separate writer role. Row-level security is on for every table, with policies for those two roles only.
- **Observable:** data questions are logged with their outcome (answered, empty, needs clarifying or unsupported), so gaps are visible.

### Speed and delivery

- **Streaming:** replies arrive a sentence at a time, and each sentence is checked before it is shown.
- **One script to embed:** the widget needs no framework and is isolated in a Shadow DOM, so the host page's styles cannot break it.
- **Tested without a database server:** automated tests load the real schema and test data into an in-memory Postgres.
