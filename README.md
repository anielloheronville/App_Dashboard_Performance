# Real-Estate Broker Performance Dashboard

**English** | [Português](README.pt-BR.md)

A Streamlit dashboard that tracks how real-estate brokers perform with prospective buyers of a land-lot developer. It reads directly from PostgreSQL and shows volume, conversion, lead quality and customer-service ratings.

## Overview

A lot developer sells through a network of brokers. Sales managers need to know:

- which brokers and developments generate the most customer contacts
- how many of those contacts become first-lot purchases
- how strong lead interest is
- how customers rate the service they received

The dashboard turns the customer-contact records stored in a PostgreSQL table into a filterable, near-real-time performance view. It is meant for sales managers and commercial leadership. The UI text is in Brazilian Portuguese.

## Key features

**Sidebar**
- Filters for date range, development and broker.
- A "refresh now" button that clears the cache and reloads. Otherwise, data is cached for 15 seconds.

**KPI row**
| KPI | Definition |
|---|---|
| Total contacts | Number of records in the filtered period |
| Conversions | Records where the customer bought their first lot, with the conversion rate (%) |
| High interest | Leads classified as high interest, with their share (%) |
| Average rating (1–5) | Mean service rating over rated contacts only (unrated = 0 is excluded), with the number of ratings |
| Top broker | Broker with the most contacts in the filtered period |

**Charts (Plotly)**
- Contacts by development (bar)
- Top 10 brokers by contact volume (horizontal bar)
- Interest-level distribution (donut)
- Purchases vs. non-purchases by interest level (grouped bar)

**Raw data**
- An expandable table of the filtered records, sorted with the newest first.
- A one-click CSV export.

**Styling**
- Custom CSS in a green color palette that matches the developer's visual identity.

## Tech stack

- **Python**, **Streamlit**
- **pandas** for transformation and KPIs, **Plotly Express** for charts
- **PostgreSQL** through **psycopg2**
- **python-dotenv** for local configuration

## Data model

The app reads one table, `atendimentos` (customer contacts):

| Column | Meaning | Handling in the app |
|---|---|---|
| `id` | Record ID | |
| `data_hora` | Contact timestamp | Parsed to datetime; drives the date filter |
| `nome` | Customer name | Shown only in the raw-data table |
| `nome_corretor` | Broker | Missing values become "Not informed / organic" |
| `cidade` | Customer city | Raw-data table only |
| `loteamento` | Development (subdivision) | Missing values become "Not informed" |
| `comprou_1o_lote` | Bought first lot (`Sim`/`Não`) | Missing values become `Não`; `Sim` counts as a conversion |
| `nivel_interesse` | Interest level (e.g., `Alto`) | Missing values become "Not classified" |
| `foi_atendido` | Whether the customer was served | Raw-data table only |
| `nota_atendimento` | Service rating, 1–5 | Coerced to a number; missing values become 0 (not rated) |

## Project structure

```
App_Corrretores_KPIs.py   # The Streamlit app: data loading, filters, KPIs, charts, export
requirements.txt
```

## Getting started

Requirements: Python 3 and network access to a PostgreSQL database that contains the `atendimentos` table.

```bash
git clone https://github.com/anielloheronville/App_Dashboard_Performance.git
cd App_Dashboard_Performance
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Set the `DATABASE_URL` environment variable to a PostgreSQL connection string. You can also put it in a local `.env` file; the app falls back to `.env.txt`. Then run:

```bash
streamlit run App_Corrretores_KPIs.py     # http://localhost:8501
```

If `DATABASE_URL` is missing or the query fails, the app shows an error message and no KPIs.

## Data

- This repository ships **no data** and no database schema.
- The dashboard only reads an existing `atendimentos` table. It does not create or populate the table; records are captured outside this repository.
- The table holds customer and broker information, so it should be treated as confidential.

## Limitations and next steps

- **Can't be tried without the database.** Without access to the production database the app cannot be demonstrated. Adding a schema script and a synthetic seed dataset would fix that.
- **No authentication.** The raw-data table and CSV export include customer names. A login, or masking those columns, is needed before broad sharing.
- **"Top broker" measures volume only.** It ranks by number of contacts, not by conversions or ratings. A conversion-weighted ranking would be fairer.
- **Fragile date filter.** It expects both a start and an end date; while only one date is selected, the app raises an error.
- **Whole-table queries.** Each refresh loads the entire table and filters it in pandas. Pushing filters into SQL would help as volume grows.
- **Loose dependencies.** `requirements.txt` is unpinned, lists `psycopg2-binary` twice and includes Flask and gunicorn, which this app does not use.
- **No automated tests.**

## Author

[anielloheronville](https://github.com/anielloheronville) on GitHub
