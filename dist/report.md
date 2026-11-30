# regelbench-de v0.1 – Pilotlauf

Items: 60 · Modelle: 9 · Calls: 1620 · Prompt-Varianten: 3

Primärmetrik: Mehrheitsentscheid über 3 Prompt-Varianten pro Item.

## Gesamtergebnis

| Modell | korrekt | Accuracy [95% Wilson] | lesbar (Compliance) | Accuracy auf lesbaren |
|---|---:|---|---:|---:|
| `gemma3:4b` | 55/60 | 91.7% [81.9, 96.4] | 60/60 | 91.7% |
| `gemma4:e2b` | 51/60 | 85.0% [73.9, 91.9] | 60/60 | 85.0% |
| `gemma4:e4b` | 57/60 | 95.0% [86.3, 98.3] | 60/60 | 95.0% |
| `llama3.1:8b` | 45/60 | 75.0% [62.8, 84.2] | 60/60 | 75.0% |
| `llama3.2:3b` | 41/60 | 68.3% [55.8, 78.7] | 60/60 | 68.3% |
| `ministral-3:8b` | 57/60 | 95.0% [86.3, 98.3] | 60/60 | 95.0% |
| `mistral-large-4` | 59/60 | 98.3% [91.1, 99.7] | 60/60 | 98.3% |
| `qwen2.5:3b` | 55/60 | 91.7% [81.9, 96.4] | 60/60 | 91.7% |
| `qwen3:4b` | 0/60 | 0.0% [0.0, 6.0] | 2/60 | 0.0% |

## Pro Kategorie (Mehrheitsentscheid)

| Modell | getrennt_zusammen | gross_klein | kasus | komma | kongruenz | minimalpaar |
|---|---:|---:|---:|---:|---:|---:|
| `gemma3:4b` | 7/10 | 10/10 | 9/10 | 10/10 | 10/10 | 9/10 |
| `gemma4:e2b` | 9/10 | 7/10 | 7/10 | 10/10 | 9/10 | 9/10 |
| `gemma4:e4b` | 8/10 | 10/10 | 10/10 | 10/10 | 9/10 | 10/10 |
| `llama3.1:8b` | 8/10 | 6/10 | 10/10 | 5/10 | 7/10 | 9/10 |
| `llama3.2:3b` | 8/10 | 6/10 | 6/10 | 6/10 | 7/10 | 8/10 |
| `ministral-3:8b` | 9/10 | 9/10 | 10/10 | 10/10 | 9/10 | 10/10 |
| `mistral-large-4` | 9/10 | 10/10 | 10/10 | 10/10 | 10/10 | 10/10 |
| `qwen2.5:3b` | 9/10 | 9/10 | 10/10 | 9/10 | 9/10 | 9/10 |
| `qwen3:4b` | 0/10 | 0/10 | 0/10 | 0/10 | 0/10 | 0/10 |

## Prompt-Sensitivität (pro Variante, alle Items)

| Modell | Variante | Accuracy | lesbar |
|---|---|---:|---:|
| `gemma3:4b` | v1_min | 55/60 (91.7%) | 60/60 |
| `gemma3:4b` | v2_rolle | 51/60 (85.0%) | 60/60 |
| `gemma3:4b` | v3_begruendung | 55/60 (91.7%) | 60/60 |
| `gemma4:e2b` | v1_min | 52/60 (86.7%) | 60/60 |
| `gemma4:e2b` | v2_rolle | 51/60 (85.0%) | 60/60 |
| `gemma4:e2b` | v3_begruendung | 42/60 (70.0%) | 47/60 |
| `gemma4:e4b` | v1_min | 58/60 (96.7%) | 60/60 |
| `gemma4:e4b` | v2_rolle | 56/60 (93.3%) | 60/60 |
| `gemma4:e4b` | v3_begruendung | 56/60 (93.3%) | 60/60 |
| `llama3.1:8b` | v1_min | 50/60 (83.3%) | 60/60 |
| `llama3.1:8b` | v2_rolle | 39/60 (65.0%) | 60/60 |
| `llama3.1:8b` | v3_begruendung | 42/60 (70.0%) | 50/60 |
| `llama3.2:3b` | v1_min | 47/60 (78.3%) | 60/60 |
| `llama3.2:3b` | v2_rolle | 35/60 (58.3%) | 60/60 |
| `llama3.2:3b` | v3_begruendung | 28/60 (46.7%) | 40/60 |
| `ministral-3:8b` | v1_min | 59/60 (98.3%) | 60/60 |
| `ministral-3:8b` | v2_rolle | 57/60 (95.0%) | 60/60 |
| `ministral-3:8b` | v3_begruendung | 53/60 (88.3%) | 60/60 |
| `mistral-large-4` | v1_min | 59/60 (98.3%) | 60/60 |
| `mistral-large-4` | v2_rolle | 59/60 (98.3%) | 60/60 |
| `mistral-large-4` | v3_begruendung | 58/60 (96.7%) | 60/60 |
| `qwen2.5:3b` | v1_min | 54/60 (90.0%) | 60/60 |
| `qwen2.5:3b` | v2_rolle | 56/60 (93.3%) | 60/60 |
| `qwen2.5:3b` | v3_begruendung | 53/60 (88.3%) | 58/60 |
| `qwen3:4b` | v1_min | 0/60 (0.0%) | 0/60 |
| `qwen3:4b` | v2_rolle | 0/60 (0.0%) | 0/60 |
| `qwen3:4b` | v3_begruendung | 1/60 (1.7%) | 2/60 |

## Paarweise Vergleiche (gepaart, McNemar + Bootstrap-CI)

| A vs. B | Δ Accuracy | 95% Bootstrap-CI | McNemar p | diskordant (A>B / B>A) |
|---|---:|---|---:|---|
| `gemma3:4b` vs `gemma4:e2b` | +6.7 pp | [-5.0, +18.3] | 0.4240 | 9 / 5 |
| `gemma3:4b` vs `gemma4:e4b` | -3.3 pp | [-11.7, +5.0] | 0.6875 | 2 / 4 |
| `gemma3:4b` vs `llama3.1:8b` | +16.7 pp | [+5.0, +28.3] | 0.0129 | 12 / 2 |
| `gemma3:4b` vs `llama3.2:3b` | +23.3 pp | [+10.0, +36.7] | 0.0026 | 17 / 3 |
| `gemma3:4b` vs `ministral-3:8b` | -3.3 pp | [-11.7, +3.3] | 0.6875 | 2 / 4 |
| `gemma3:4b` vs `mistral-large-4` | -6.7 pp | [-15.0, +0.0] | 0.2188 | 1 / 5 |
| `gemma3:4b` vs `qwen2.5:3b` | +0.0 pp | [-10.0, +10.0] | 1.0000 | 4 / 4 |
| `gemma3:4b` vs `qwen3:4b` | +91.7 pp | [+83.3, +98.3] | 0.0000 | 55 / 0 |
| `gemma4:e2b` vs `gemma4:e4b` | -10.0 pp | [-20.0, +0.0] | 0.1094 | 2 / 8 |
| `gemma4:e2b` vs `llama3.1:8b` | +10.0 pp | [-5.0, +25.0] | 0.2863 | 14 / 8 |
| `gemma4:e2b` vs `llama3.2:3b` | +16.7 pp | [+1.7, +31.7] | 0.0525 | 16 / 6 |
| `gemma4:e2b` vs `ministral-3:8b` | -10.0 pp | [-20.0, +0.0] | 0.1094 | 2 / 8 |
| `gemma4:e2b` vs `mistral-large-4` | -13.3 pp | [-23.3, -3.3] | 0.0215 | 1 / 9 |
| `gemma4:e2b` vs `qwen2.5:3b` | -6.7 pp | [-18.3, +5.0] | 0.4240 | 5 / 9 |
| `gemma4:e2b` vs `qwen3:4b` | +85.0 pp | [+75.0, +93.3] | 0.0000 | 51 / 0 |
| `gemma4:e4b` vs `llama3.1:8b` | +20.0 pp | [+8.3, +31.7] | 0.0042 | 14 / 2 |
| `gemma4:e4b` vs `llama3.2:3b` | +26.7 pp | [+15.0, +40.0] | 0.0004 | 18 / 2 |
| `gemma4:e4b` vs `ministral-3:8b` | +0.0 pp | [-5.0, +5.0] | 1.0000 | 1 / 1 |
| `gemma4:e4b` vs `mistral-large-4` | -3.3 pp | [-8.3, +0.0] | 0.5000 | 0 / 2 |
| `gemma4:e4b` vs `qwen2.5:3b` | +3.3 pp | [-5.0, +13.3] | 0.7266 | 5 / 3 |
| `gemma4:e4b` vs `qwen3:4b` | +95.0 pp | [+88.3, +100.0] | 0.0000 | 57 / 0 |
| `llama3.1:8b` vs `llama3.2:3b` | +6.7 pp | [-8.3, +21.7] | 0.5235 | 13 / 9 |
| `llama3.1:8b` vs `ministral-3:8b` | -20.0 pp | [-31.7, -10.0] | 0.0018 | 1 / 13 |
| `llama3.1:8b` vs `mistral-large-4` | -23.3 pp | [-35.0, -11.7] | 0.0005 | 1 / 15 |
| `llama3.1:8b` vs `qwen2.5:3b` | -16.7 pp | [-30.0, -5.0] | 0.0213 | 3 / 13 |
| `llama3.1:8b` vs `qwen3:4b` | +75.0 pp | [+63.3, +85.0] | 0.0000 | 45 / 0 |
| `llama3.2:3b` vs `ministral-3:8b` | -26.7 pp | [-40.0, -13.3] | 0.0004 | 2 / 18 |
| `llama3.2:3b` vs `mistral-large-4` | -30.0 pp | [-43.3, -18.3] | 0.0000 | 1 / 19 |
| `llama3.2:3b` vs `qwen2.5:3b` | -23.3 pp | [-36.7, -11.7] | 0.0013 | 2 / 16 |
| `llama3.2:3b` vs `qwen3:4b` | +68.3 pp | [+56.7, +80.0] | 0.0000 | 41 / 0 |
| `ministral-3:8b` vs `mistral-large-4` | -3.3 pp | [-10.0, +3.3] | 0.6250 | 1 / 3 |
| `ministral-3:8b` vs `qwen2.5:3b` | +3.3 pp | [-5.0, +13.3] | 0.7266 | 5 / 3 |
| `ministral-3:8b` vs `qwen3:4b` | +95.0 pp | [+88.3, +100.0] | 0.0000 | 57 / 0 |
| `mistral-large-4` vs `qwen2.5:3b` | +6.7 pp | [+0.0, +15.0] | 0.2188 | 5 / 1 |
| `mistral-large-4` vs `qwen3:4b` | +98.3 pp | [+95.0, +100.0] | 0.0000 | 59 / 0 |
| `qwen2.5:3b` vs `qwen3:4b` | +91.7 pp | [+83.3, +98.3] | 0.0000 | 55 / 0 |

## Lesart

- Zufallsbasislinie: 50 % (Zwei-Varianten-Zwangswahl).
- `lesbar` = Modell hat überhaupt A/B geliefert. Niedrige Compliance bei hoher
  Accuracy-auf-lesbaren heißt: Formatproblem, nicht Sprachproblem.
- n = 60 Items: Konfidenzintervalle sind breit (± ~12 pp). Das ist ein Pilot,
  kein Ranking. Für stabile Aussagen 300+ Items.
- Orthografie-Items sind normativ belegt (§-Referenz im Item), Grammatik-Items
  nicht: es gibt kein amtliches Grammatik-Regelwerk, nur Referenzgrammatik + Konsens.
