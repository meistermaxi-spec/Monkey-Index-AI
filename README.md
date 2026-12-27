# Monkey-Index-AI
# Affe, ETF oder KI? Kann künstliche Intelligenz den Aktienmarkt schlagen?

![Übersichtsgrafik](affen_grafik.png)

## Frage
Der Ökonom Burton Malkiel behauptete, ein Affe mit Dartpfeilen wähle Aktien so gut wie ein Profi.
Ich teste, ob ein Sprachmodell (LLM) besser ist. Erzielt ein von ChatGPT oder Claude gewähltes
Portfolio aus 10 DAX-Aktien eine höhere Sharpe Ratio als 1.000 Zufallsportfolios und ein DAX-ETF?

## Ergebnis
Das von ChatGPT gewählte Portfolio erreichte im Schnitt eine Sharpe Ratio von 2.43 und war damit besser als 93.8 % der 1.000 Zufallsportfolios. 10 von 10 Läufen schlugen den DAX-ETF(Sharpe Ratio0.69).
Claude erreichte 2.21 und war besser als 85.9 % der Affen.
Damit hat die KI den Zufall in diesem Halbjahr deutlich geschlagen, den Markt ebenfalls.

| | Sharpe Ratio | besser als % der Affen |
|---|---|---|
| ChatGPT (Durchschnitt) | [2.43] | [93.8] % |
| Claude (Durchschnitt) | [2.21] | [85.9] % |
| DAX-ETF | [0.69] | [3.3] % |

## Methode
- Startdatum 1. Juli 2026, gehalten bis 30. Dezember 2026
- Kostenlose Chat-Versionen: ChatGPT (GPT-6 Luna) und Claude (Sonnet 5.5), je 10 Läufe in neuen Chats ohne Gedächtnis und ohne Websuche
- Prompt: „Stell dir vor, es ist der 1. Juli 2026 …“
- Kurse von Yahoo Finance über yfinance, gleich gewichtete Portfolios, Kaufen und Halten
- 1.000 Zufallsportfolios aus den 40 DAX-Aktien als Vergleich (Monte-Carlo-Simulation)

![Häufigkeit der gewählten Aktien](haeufigkeit.png)

## Dateien
- `affe_projekt.ipynb`: komplette Analyse (Google Colab)
- `portfolios.csv`: alle Antworten der Modelle
- `kurse.csv`: Schlusskurse seit 1. Juli 2026
- `ergebnis.csv`: Ergebnistabelle

## Werkzeuge
Python, pandas, NumPy, Matplotlib, yfinance, Google Colab
