# Crash-Prophet

Ein Prompt für Claude, der jeden Börsentag Newsflow, VIX und EMA 20/50 prüft und eine Ampel ausgibt. Gesucht werden die seltenen Nachrichten, die das Potenzial für einen Crash haben.

- **Grün:** nichts Ungewöhnliches, der Normalfall
- **Gelb:** Ein Szenario baut sich auf. Beobachten, nichts tun.
- **Rot:** Das Ereignis ist eingetreten und trifft die Weltwirtschaft. Ausgestiegen wird erst, wenn der EMA Crossover 20/50 es bestätigt.

Der Prompt steht in **[prompt.md](prompt.md)**.

## Die Strategie dahinter

„Raus bei Crashes + Makrostrategie“: weniger Drawdown bei ähnlicher Rendite, zurückgerechnet von 2005 bis 2026.

- **[Deutsch](https://stefluhh.github.io/crash-prophet/)**
- **[English](https://stefluhh.github.io/crash-prophet/en.html)**

## Einrichten

Voraussetzung ist ein bezahltes Claude-Abo.

1. Unter [claude.ai/code/routines](https://claude.ai/code/routines) eine neue Aufgabe anlegen, ohne Repository.
2. Den Inhalt von [prompt.md](prompt.md) einfügen und die Schwellen anpassen.
3. Zeitplan: montags bis freitags, 19 Uhr.

In Claude Code geht es auch mit `/schedule`.

Meldet der Lauf „not verifiable“ bei den Kursen, in der Cloud-Umgebung `query1.finance.yahoo.com` als erlaubte Domain eintragen.

**Immer die aktuelle Fassung:** Repo forken, den Fork in der Aufgabe auswählen und als Prompt nur `Führe den Auftrag in prompt.md aus.` eintragen. Eigene Schwellen dann im Fork ändern.

## Schwellen

Die Schwellen sind Startwerte und nicht zurückgerechnet. Jeder sollte sie so einstellen, wie es für ihn passt. Das gilt vor allem für die Arbeitslosigkeit durch KI, denn so ein Szenario wird wahrscheinlich eher früh als spät eingepreist.

Keine Anlageberatung.
