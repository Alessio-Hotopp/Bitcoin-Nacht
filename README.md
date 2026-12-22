# Bitcoins Nacht: Entsteht die Bitcoin-Rendite, wenn die Wall Street schläft?

Empirische Prüfung eines Overnight-Effekts in Bitcoin (BTC/USDT, Binance-Stundendaten 08/2017–11/2026):
Ist die Rendite höher, wenn die New Yorker Börse (NYSE) geschlossen ist?
Mit Vorab-Registrierung der Hypothesen, Multiple-Testing-Korrektur, White's Reality Check,
Deflated Sharpe Ratio, Kostenanalyse und einem bis zum Schluss unberührten Hold-out-Zeitraum.

**Kurzfassung:** Einen allgemeinen „Nacht-Effekt“ gibt es nicht (H1 nicht signifikant).
Eine einzelne Stunde (17 Uhr New York, direkt nach Börsenschluss) ist statistisch auffällig und besteht
auch einen Signifikanztest im Hold-out. Mit realistischen Handelskosten ist sie aber **nicht handelbar**.
Statistisch echt ist nicht dasselbe wie profitabel.

**Bericht (9 Seiten, PDF):** [bericht/bitcoin_nacht_bericht.pdf](bericht/bitcoin_nacht_bericht.pdf) · ausführliche Fassung (15 Seiten): [bericht/bitcoin_nacht_bericht_lang.pdf](bericht/bitcoin_nacht_bericht_lang.pdf)

## Regelwerk: Wann ist „Nacht“, und was wird gehandelt?
Alle Zeiten New Yorker Zeit (NY). In Deutschland meist 6 Stunden später.

| Session | Wann (NY) | Deutsche Zeit (meist) |
|---|---|---|
| Tag | 10–16 Uhr an Börsentagen (verkürzte Tage 10–13 Uhr), nur Stunden, in denen die NYSE die ganze Stunde offen ist | 16–22 Uhr |
| Nacht | 16–10 Uhr zwischen zwei Börsentagen; gehört zum folgenden Börsentag | 22–16 Uhr |
| Wochenende | Kalendertage ohne Börse: Samstag, Sonntag, Feiertage | ganzer Tag |

| Strategie | Kauf | Verkauf | Trades/Jahr (IS) |
|---|---|---|---|
| Buy-and-Hold | einmal | nie | 0 |
| Nur Nacht | 16 Uhr NY (Börsenschluss) | 10 Uhr NY am nächsten Börsentag; vor dem Wochenende Verkauf um 0 Uhr, Wiedereinstieg am nächsten Börsentag um 0 Uhr | 612 |
| Nur Wochenende | 0 Uhr NY am ersten Tag ohne Börse | 0 Uhr NY am nächsten Börsentag | 109 |
| Nacht + Trendfilter | wie „Nur Nacht“, nur wenn der Vortag über dem 50-Tage-Schnitt schloss | wie „Nur Nacht“ | 318 |
| Nur 17-Uhr-Stunde (explorativ) | jeden Tag 17 Uhr NY (23 Uhr deutsche Zeit) | 18 Uhr NY | 729 |

Position 1 = Bitcoin, 0 = Cash ohne Zins. Kosten: 10 bp bei jedem Positionswechsel (Binance-Spot, Taker),
also 20 bp für einmal rein und raus. Ein- und Ausstieg zum Stundenbeginn. 1 bp = 0,01 %.

## Kennzahlen im Hold-out 2025/26
CAGR = Wachstum pro Jahr, Sharpe = Rendite pro Schwankung (pro Jahr), Max. DD = größter Verlust vom Hoch, Calmar = CAGR / |Max. DD|.

| Strategie | CAGR | Sharpe | Max. DD | Calmar | CAGR mit 10 bp |
|---|---|---|---|---|---|
| Buy-and-Hold | −21 % | −0,31 | −56 % | −0,38 | −21 % |
| Nur Nacht | −15 % | −0,39 | −48 % | −0,32 | −54 % |
| Nur Wochenende | +7 % | 0,43 | −25 % | 0,29 | −4 % |
| Nacht + Trendfilter | +5 % | 0,36 | −25 % | 0,19 | −24 % |
| Nur 17-Uhr-Stunde | +13,5 % | 1,69 | −4,5 % | 2,98 | −45 % |

Die In-Sample-Werte stehen im Bericht und in `notebooks/10_backtest_holdout.ipynb`.

## Hypothesen (vor der Analyse festgelegt)
| | Hypothese | Ergebnis |
|---|---|---|
| H1 | Nacht-Stunden haben eine höhere Ø-Rendite als Tag-Stunden | nicht bestätigt (IS: +0,69 bp, p = 0,61) |
| H2 | Wochenend-Stunden unterscheiden sich vom Rest | nicht bestätigt (p = 0,81) |
| H3 | Der Effekt ändert sich mit Futures-ETF (10/2021) und Spot-ETFs (01/2024) | keine signifikante Änderung |
| H4 | Eine Strategie ist nach Kosten und im Hold-out profitabel | nicht bestätigt |

Signifikanzniveau 5 %, zweiseitig. Zeiträume: In-Sample 08/2017–06/2022, Validierung 07/2022–12/2024,
Hold-out 01/2025–11/2026 (erst ganz am Ende einmal geöffnet).

## Wichtigste Ergebnisse
- **Stunde 17 Uhr NY:** Ø +9,43 bp im In-Sample, bleibt nach Holm-Korrektur über 24 Stunden signifikant,
  Reality Check p = 0,0015, Deflated Sharpe 0,935 (knapp unter 0,95). Möglicher Mechanismus: tägliche Handelspause
  der CME-Bitcoin-Futures 17–18 Uhr ET.
- **Hold-out-Test der 17-Uhr-Stunde:** Ø +3,54 bp, t = 2,37, p = 0,018 (Newey-West und
  Permutation), unter der Bonferroni-Grenze 0,025 → bestätigt. In der Validierung war sie
  dagegen schwach (+1,60 bp, p = 0,39), und der Effekt ist deutlich kleiner als im In-Sample (9,43 bp).
  Hinweis: Dass explorative Funde auf neuen Daten geprüft werden, war von Anfang an geplant. Der konkrete Test wurde aber erst
  schriftlich festgelegt, als der Hold-out-Backtest schon geöffnet war (Stunde und Methode unverändert).
- **H1 out-of-sample:** Nacht − Tag auch in Validierung (p = 0,53) und Hold-out (p = 0,70) nicht signifikant.
- **Hold-out-Backtest, nur 17-Uhr-Stunde:** CAGR +13,5 % vor Kosten (Sharpe 1,69, MaxDD −4,5 %),
  aber −45 % mit 10 bp Kosten pro Positionswechsel. Schon ab 2 bp Kosten ist das Ergebnis im Hold-out negativ.
- **Nur Nacht halten:** Hold-out −15 % vor Kosten, −54 % mit Kosten (Buy & Hold: −21 %).
- **Robustheit (bis 2024):** Die Richtung ist immer gleich (Nacht leicht besser), aber nie signifikant:
  ETH +2,13 bp (p = 0,068), ohne extremste 1 % +1,45 bp (p = 0,065), Tag ab 9/10/11 Uhr p = 0,66/0,45/0,91.
  Pro Jahr: in 5 von 8 Jahren positiv, 2018 etwa null, 2019 und 2020 negativ.


### Grafiken
**Kernaussage in einem Bild: Hold-out 2025/26, Wert von 1 USD.** Links ohne Kosten, rechts mit 10 bp pro Trade, gleiche Skala. Die 17-Uhr-Stunde (grün) steigt ohne Kosten stetig, mit Kosten verliert sie fast so stark wie „Nur Nacht“.
![Hold-out ohne und mit Kosten](ergebnisse/holdout_ohne_mit_kosten.png)

**Ø Rendite je Stunde (New Yorker Zeit, 2017–2024).** Orange = NYSE offen. Auffällig ist 17 Uhr, direkt nach Börsenschluss.
![Rendite je Stunde](ergebnisse/rendite_je_stunde.png)

**Reality Check:** Die echte beste Stunde (9,43 bp, rot) liegt weit rechts von dem, was die beste von 24 Stunden in 2.000 Zufallswelten erreicht.
![Reality Check](ergebnisse/reality_check.png)

**Kosten:** Jahresrendite (CAGR) im In-Sample in Abhängigkeit von den Kosten pro Trade. Schon bei 4 bis 5 bp fallen „Nur Nacht“ und „Nur 17-Uhr-Stunde“ unter null.
![Break-even](ergebnisse/kosten_breakeven.png)

**Hold-out 2025/26 mit 10 bp Kosten:** Alle Strategien verlieren Geld. Am wenigsten „Nur Wochenende“ (−4 % pro Jahr), weil sie selten handelt; „Nur Nacht“ −54 %, „Nur 17-Uhr-Stunde“ −45 %, Buy-and-Hold −21 %.
![Hold-out](ergebnisse/holdout_10bp.png)

## Aufbau
**Schnellstart:** Wer nur drei Notebooks ansehen möchte: `04_t_test` (Haupttest H1),
`07_reality_check` (die auffällige 17-Uhr-Stunde) und `10_backtest_holdout` (Kosten und Hold-out).
Alle Tests, auch die ohne Ergebnis, sind bewusst enthalten. Die Korrekturen für Mehrfachtests
(Holm, Reality Check, Deflated Sharpe) zählen genau diese Tests.

**Teil 1: Daten**
| Notebook | Inhalt |
|---|---|
| `notebooks/01_daten_laden.ipynb` | Binance-Stundenkerzen BTC/ETH laden und prüfen |
| `notebooks/02_zeitzonen_labels.ipynb` | UTC → New York, NYSE-Kalender, Labels Tag/Nacht/Wochenende |
| `notebooks/03_erster_blick.ipynb` | Deskriptive Analyse, Heatmap Wochentag × Stunde |

**Teil 2: Hypothesentests (In-Sample)**
| Notebook | Inhalt |
|---|---|
| `notebooks/04_t_test.ipynb` | H1/H2: gepaarter t-Test, Newey-West, Wilcoxon, Welch |
| `notebooks/05_bootstrap.ipynb` | Bootstrap- und Block-Bootstrap-Konfidenzintervalle |
| `notebooks/06_permutation.ipynb` | Permutationstest, 24 Stunden / 168 Felder, Bonferroni/Holm/BH |
| `notebooks/07_reality_check.ipynb` | White's Reality Check, Deflated Sharpe Ratio |

**Teil 3: Mechanismus und Regime**
| Notebook | Inhalt |
|---|---|
| `notebooks/08_strukturbruch.ipynb` | H3: Strukturbrüche 2021/2024, Volumen, SPY, CME-Pause |
| `notebooks/09_regime.ipynb` | Regime: Volatilität, Trend, Wochentage |

**Teil 4: Handelbarkeit und Out-of-Sample**
| Notebook | Inhalt |
|---|---|
| `notebooks/10_backtest_holdout.ipynb` | H4: Backtest, Kosten, Break-even, Hold-out |
| `notebooks/11_oos_robustheit.ipynb` | Out-of-Sample-Tests, Robustheit |

**Außerdem:** `eigener_code/mein_projekt.ipynb` (meine selbst getippte Kurzversion der Analyse),
`ergebnisse/` (Grafiken). Der Bericht (9 Seiten): [`bericht/bitcoin_nacht_bericht.pdf`](bericht/bitcoin_nacht_bericht.pdf), ausführliche Fassung: [`bericht/bitcoin_nacht_bericht_lang.pdf`](bericht/bitcoin_nacht_bericht_lang.pdf).

## Ausführen
1. Notebook in Google Colab öffnen (auf GitHub die Datei anklicken, dann „Open in Colab“ oder
   in Colab „Datei → Notebook öffnen → GitHub“).
2. Reihenfolge einhalten: 01 lädt die Rohdaten direkt von data.binance.vision und speichert sie in
   Google Drive, 02 erzeugt die Labels, alle weiteren Notebooks bauen darauf auf.
3. Pakete: siehe `requirements.txt` (in Colab vorinstalliert, keine Zusatzinstallation nötig).

Rohdaten sind nicht im Repository enthalten. Sie werden von Notebook 01 neu geladen.

## Hinweis zur Entstehung
Ich habe vor diesem Projekt nicht programmiert. Bei Code und Methodik hat mich eine KI (Claude)
unterstützt. Die Idee stammt aus einem Quantpedia-Video zu Bitcoins Overnight-Sessions;
die Hypothesen, die Ausführung und die Interpretation stammen von mir.
Jede Zelle kann ich erklären. `eigener_code/mein_projekt.ipynb` habe ich selbst geschrieben.

## Lizenz
MIT
