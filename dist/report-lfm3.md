# regelbench-de v0.1 – Pilotlauf

Items: 60 · Modelle: 1 · Calls: 180 · Prompt-Varianten: 3

Primärmetrik: Mehrheitsentscheid über 3 Prompt-Varianten pro Item.

## Gesamtergebnis

| Modell | korrekt | Accuracy [95% Wilson] | lesbar (Compliance) | Accuracy auf lesbaren |
|---|---:|---|---:|---:|
| `lfm3:1.7b` | 44/60 | 73.3% [61.0, 82.9] | 60/60 | 73.3% |

## Pro Kategorie (Mehrheitsentscheid)

| Modell | getrennt_zusammen | gross_klein | kasus | komma | kongruenz | minimalpaar |
|---|---:|---:|---:|---:|---:|---:|
| `lfm3:1.7b` | 4/10 | 9/10 | 9/10 | 7/10 | 7/10 | 8/10 |

## Prompt-Sensitivität (pro Variante, alle Items)

| Modell | Variante | Accuracy | lesbar |
|---|---|---:|---:|
| `lfm3:1.7b` | v1_min | 28/60 (46.7%) | 59/60 |
| `lfm3:1.7b` | v2_rolle | 38/60 (63.3%) | 57/60 |
| `lfm3:1.7b` | v3_begruendung | 44/60 (73.3%) | 53/60 |

## Lesart

- Zufallsbasislinie: 50 % (Zwei-Varianten-Zwangswahl).
- `lesbar` = Modell hat überhaupt A/B geliefert. Niedrige Compliance bei hoher
  Accuracy-auf-lesbaren heißt: Formatproblem, nicht Sprachproblem.
- n = 60 Items: Konfidenzintervalle sind breit (± ~12 pp). Das ist ein Pilot,
  kein Ranking. Für stabile Aussagen 300+ Items.
- Orthografie-Items sind normativ belegt (§-Referenz im Item), Grammatik-Items
  nicht: es gibt kein amtliches Grammatik-Regelwerk, nur Referenzgrammatik + Konsens.
