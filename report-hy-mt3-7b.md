# regelbench-de v0.1 – Pilotlauf

Items: 60 · Modelle: 1 · Calls: 180 · Prompt-Varianten: 3

Primärmetrik: Mehrheitsentscheid über 3 Prompt-Varianten pro Item.

## Gesamtergebnis

| Modell | korrekt | Accuracy [95% Wilson] | lesbar (Compliance) | Accuracy auf lesbaren |
|---|---:|---|---:|---:|
| `hy-mt3-7b` | 55/60 | 91.7% [81.9, 96.4] | 60/60 | 91.7% |

## Pro Kategorie (Mehrheitsentscheid)

| Modell | getrennt_zusammen | gross_klein | kasus | komma | kongruenz | minimalpaar |
|---|---:|---:|---:|---:|---:|---:|
| `hy-mt3-7b` | 8/10 | 7/10 | 10/10 | 10/10 | 10/10 | 10/10 |

## Prompt-Sensitivität (pro Variante, alle Items)

| Modell | Variante | Accuracy | lesbar |
|---|---|---:|---:|
| `hy-mt3-7b` | v1_min | 55/60 (91.7%) | 60/60 |
| `hy-mt3-7b` | v2_rolle | 54/60 (90.0%) | 60/60 |
| `hy-mt3-7b` | v3_begruendung | 57/60 (95.0%) | 60/60 |

## Lesart

- Zufallsbasislinie: 50 % (Zwei-Varianten-Zwangswahl).
- `lesbar` = Modell hat überhaupt A/B geliefert. Niedrige Compliance bei hoher
  Accuracy-auf-lesbaren heißt: Formatproblem, nicht Sprachproblem.
- n = 60 Items: Konfidenzintervalle sind breit (± ~12 pp). Das ist ein Pilot,
  kein Ranking. Für stabile Aussagen 300+ Items.
- Orthografie-Items sind normativ belegt (§-Referenz im Item), Grammatik-Items
  nicht: es gibt kein amtliches Grammatik-Regelwerk, nur Referenzgrammatik + Konsens.
