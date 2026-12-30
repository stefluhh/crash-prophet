# Weniger Drawdown bei ähnlicher Rendite

**[Paper auf Deutsch lesen](https://stefluhh.github.io/crash-prophet/)** | **[Read the paper in English](https://stefluhh.github.io/crash-prophet/en.html)**

**Deutsch:** Raus bei Crashes, Rebuy the dip und eine Makrostrategie als Versicherung gegen eine lange US-Rezession, zurückgerechnet von 2005 bis 2026. Ziel ist nicht die höchste Rendite, sondern ein kleinerer Verlust zwischendurch.

**English:** Exit on crashes, Rebuy the dip and a macro strategy as insurance against a long US recession, backtested from 2005 to 2026. The goal is not the highest return but smaller losses along the way.

| 2005–2026 | Halten / Hold | Strategie / Strategy |
|---|---|---|
| S&P 500 | 11.6% / −51% | 13.8% / −21% |
| MSCI World | 9.7% / −53% | 11.9% / −22% |
| MSCI World Momentum | 11.1% / −50% | 13.4% / −24% |
| MSCI World Quality | 10.8% / −40% | 12.4% / −19% |

Rendite pro Jahr / maximaler Drawdown, in Euro, vor Steuern. Die Crashes sind im Nachhinein ausgewählt, ein großer Teil des Vorteils stammt aus der Finanzkrise 2008.
Annual return / maximum drawdown, in euros, before tax. The crashes were selected in hindsight, and a large part of the advantage comes from the 2008 financial crisis.

## Crash-Prophet

Ein [Prompt für Claude](prompt.md), der jeden Börsentag nach Nachrichten mit Crash-Potenzial sucht, eine Ampel ausgibt und das Signal der Makrostrategie meldet. Einrichten: [setup.md](setup.md)

A [prompt for Claude](prompt.md) that looks for news with crash potential every trading day, returns a traffic light and reports the signal of the macro strategy.

Keine Anlageberatung. Not investment advice.
