# regelbench-de v0.1 – Pilotlauf

Items: 60 · Modelle: 1 · Calls: 187 · Prompt-Varianten: 3

Primärmetrik: Mehrheitsentscheid über 3 Prompt-Varianten pro Item.

## Gesamtergebnis

| Modell | korrekt | Accuracy [95% Wilson] | lesbar (Compliance) | Accuracy auf lesbaren |
|---|---:|---|---:|---:|
| `inkling2-coach:latest` | 44/60 | 73.3% [61.0, 82.9] | 52/60 | 84.6% |

## Pro Kategorie (Mehrheitsentscheid)

| Modell | getrennt_zusammen | gross_klein | kasus | komma | kongruenz | minimalpaar |
|---|---:|---:|---:|---:|---:|---:|
| `inkling2-coach:latest` | 3/10 | 6/10 | 10/10 | 7/10 | 8/10 | 10/10 |

## Prompt-Sensitivität (pro Variante, alle Items)

| Modell | Variante | Accuracy | lesbar |
|---|---|---:|---:|
| `inkling2-coach:latest` | v1_min | 45/60 (75.0%) | 45/60 |
| `inkling2-coach:latest` | v2_rolle | 48/60 (80.0%) | 48/60 |
| `inkling2-coach:latest` | v3_begruendung | 31/67 (46.3%) | 31/67 |

## Lesart

- Zufallsbasislinie: 50 % (Zwei-Varianten-Zwangswahl).
- `lesbar` = Modell hat überhaupt A/B geliefert. Niedrige Compliance bei hoher
  Accuracy-auf-lesbaren heißt: Formatproblem, nicht Sprachproblem.
- n = 60 Items: Konfidenzintervalle sind breit (± ~12 pp). Das ist ein Pilot,
  kein Ranking. Für stabile Aussagen 300+ Items.
- Orthografie-Items sind normativ belegt (§-Referenz im Item), Grammatik-Items
  nicht: es gibt kein amtliches Grammatik-Regelwerk, nur Referenzgrammatik + Konsens.
