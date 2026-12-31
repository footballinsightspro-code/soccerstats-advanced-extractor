# SoccerStats Advanced Football Intelligence Extractor

[![Apify Store](https://img.shields.io/badge/Apify-Store-blue)](https://apify.com/patristack/soccerstats-advanced-extractor)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Cloud-ready data acquisition workflow that transforms football match pages into rich, structured, analysis-ready datasets.

**Run it on Apify Store:** [https://apify.com/patristack/soccerstats-advanced-extractor](https://apify.com/patristack/soccerstats-advanced-extractor)

---

## Overview

SoccerStats Advanced Football Intelligence Extractor eliminates manual football research by extracting every statistical table, normalizing values into consistent types, organizing findings into football intelligence categories, building home-vs-away comparison matrices, and validating the final dossier before saving.

Built for analysts, developers, researchers, and automated decision systems that need reliable match intelligence without copying data by hand.

## Key Capabilities

- **Fixture Discovery:** Loads the football statistics index and collects available fixtures with competition, teams, kickoff time, and match references.
- **Team Filtering:** Filter matches by home team, away team, or both (case-insensitive matching), or leave filters empty to process fixtures sequentially.
- **Complete Match Extraction:** Captures all statistical tables, page sections, stat blocks, metadata, and cleaned full text.
- **Normalized Statistics:** Converts raw table cells into typed numbers, percentages, and score pairs (e.g., `2-1` into separate home/away values) with availability status.
- **Football Categorization:** Automatically classifies metrics into goal timing, goals scored/conceded, over/under lines, BTTS, form, home/away splits, points/PPG, half-time splits, clean sheets, failed to score, results, and rankings.
- **Home vs. Away Comparisons:** Builds structured comparison records keyed by column.
- **Automated Data Validation:** Flags missing teams, empty tables, short text, duplicate labels, and missing comparisons without discarding valid raw data.
- **Resilient Network Handling:** Automatically rotates residential sessions on blocked attempts or verification pages, with country-specific and global residential fallback.

## How to Use on Apify

1. Open the Actor page: [SoccerStats Advanced Extractor](https://apify.com/patristack/soccerstats-advanced-extractor)
2. Click **Try for free**.
3. Paste an input JSON (see example below) and click **Start**.
4. Download results from the **Dataset** tab (JSON/CSV) or inspect the **Key-Value Store**.


## Input Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `home` | string | No | Case-insensitive substring filter for home team (e.g., `Tottenham`). |
| `away` | string | No | Case-insensitive substring filter for away team (e.g., `Brighton`). |
| `maxMatches` | integer (1–50) | No | Maximum matching fixtures to process. Default: `1`. |
| `includeFullText` | boolean | No | Include cleaned full page text in dossier. Default: `true`. |
| `proxyConfiguration` | object | No | Network routing settings. Defaults to residential networking (`NG`), with global residential fallback. |

### Example Input

```json
{
  "home": "Tottenham",
  "away": "Brighton",
  "maxMatches": 1,
  "includeFullText": true,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "NG"
  }
}