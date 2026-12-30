# Weniger Drawdown bei ähnlicher Rendite

**[Paper auf Deutsch lesen](https://stefluhh.github.io/crash-prophet/)** | **[Read the paper in English](https://stefluhh.github.io/crash-prophet/en.html)**

**Deutsch:** Raus bei Crashes, Rebuy the dip und eine Makrostrategie nach US-Inflation und US-Arbeitslosenrate, zurückgerechnet von 2005 bis 2026. Ziel ist nicht die höchste Rendite, sondern ein kleinerer Verlust zwischendurch.

**English:** Exit on crashes, Rebuy the dip and a macro strategy based on US inflation and US unemployment, backtested from 2005 to 2026. The goal is not the highest return but smaller losses along the way.

| 2005–2026 | Halten / Hold | Strategie / Strategy |
|---|---|---|
| S&P 500 | 11.6% / −51% | 11.8% / −33% |
| MSCI World | 9.7% / −53% | 10.1% / −35% |
| MSCI World Momentum | 11.1% / −50% | 11.2% / −31% |
| MSCI World Quality | 10.8% / −40% | 10.9% / −22% |

Rendite pro Jahr / maximaler Drawdown, in Euro, vor Steuern. Die Crashes sind im Nachhinein ausgewählt.
Annual return / maximum drawdown, in euros, before tax. The crashes were selected in hindsight.

## Crash-Prophet

Ein [Prompt für Claude](prompt.md), der jeden Börsentag nach Nachrichten mit Crash-Potenzial sucht und eine Ampel ausgibt. Einrichten: [setup.md](setup.md)

A [prompt for Claude](prompt.md) that looks for news with crash potential every trading day and returns a traffic light.

Keine Anlageberatung. Not investment advice.
