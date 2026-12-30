# Crash-Prophet einrichten

Ein Prompt für Claude, der jeden Börsentag zwei Dinge meldet, passend zu den beiden Bausteinen im [Paper](https://stefluhh.github.io/crash-prophet/).

**1. Ampel für fatale Nachrichten** aus Newsflow, VIX und EMA 20/50:

- **Grün:** nichts Ungewöhnliches, der Normalfall
- **Gelb:** Ein Szenario baut sich auf. Beobachten, nichts tun.
- **Rot:** Das Ereignis ist eingetreten und trifft die Weltwirtschaft. Ausgestiegen wird erst, wenn der EMA 20/50 Crossover es bestätigt.

**2. Rezessionssignal** nach der Makrostrategie, unabhängig von Nachrichten: RAUS, solange die US-Arbeitslosenrate zum zweiten Mal in Folge steigt und der S&P 500 am Monatsende unter seinem EMA 200 liegt. Sonst INVESTIERT. Es ändert sich höchstens einmal im Monat.

Der Prompt steht in **[prompt.md](prompt.md)**.

## Einrichten

Voraussetzung ist ein bezahltes Claude-Abo.

1. Unter [claude.ai/code/routines](https://claude.ai/code/routines) eine neue Aufgabe anlegen, ohne Repository.
2. Den Inhalt von [prompt.md](prompt.md) einfügen und die Schwellen anpassen.
3. Zeitplan: montags bis freitags, 19 Uhr.

In Claude Code geht es auch mit `/schedule`.

Meldet der Lauf „not verifiable“ bei den Kursen, in der Cloud-Umgebung `query1.finance.yahoo.com` und `api.bls.gov` als erlaubte Domains eintragen.

**Immer die aktuelle Fassung:** Repo forken, den Fork in der Aufgabe auswählen und als Prompt nur `Führe den Auftrag in prompt.md aus.` eintragen. Eigene Schwellen dann im Fork ändern.

## Schwellen

Die Schwellen der Ampel sind Startwerte und nicht zurückgerechnet. Jeder sollte sie so einstellen, wie es für ihn passt. Das gilt vor allem für die Arbeitslosigkeit durch KI, denn so ein Szenario wird wahrscheinlich eher früh als spät eingepreist.

Keine Anlageberatung.
