# Item-Validierung – regelbench-de v0.1

Items: 60 · Annotatoren: 3

## 1. Übereinstimmung mit Gold

| Annotator | Übereinstimmung | Cohen's Kappa |
|---|---:|---:|
| klein-lokal (llama3.2:3b, Subagent) | 36/60 (60.0 %) | 0.155 |
| glm-5.3 | 59/60 (98.3 %) | 0.964 |
| kimi-k3 | 60/60 (100.0 %) | 1.000 |

## 2. Konsens der starken Annotatoren gegen Gold

- Beide Annotatoren gegen Gold (Item mehrdeutig oder Gold falsch): **0**
- Genau einer gegen Gold (einzelner Annotatorfehler): **1**

Annotator-vs-Annotator: 59/60 (98.3 %), Kappa 0.964

## 3. LanguageTool-Gegenprobe (Kandidatenfinder, keine Instanz)

| Kategorie | Gold ohne LT-Ortho-Treffer | Distraktor von LT erkannt |
|---|---:|---:|
| getrennt_zusammen | 10/10 | 3/10 |
| gross_klein | 10/10 | 8/10 |
| kasus | 10/10 | 0/10 |
| kongruenz | 10/10 | 0/10 |
| minimalpaar | 10/10 | 4/10 |
| **gesamt** | **50/50** | **15/50** |

Die Gold-Seite ist durchgehend LT-sauber. Die Distraktoren erkennt LT nur
teilweise: falsche, aber existierende Wörter (Lärche/Lerche, Seite/Saite),
Rektions- und Kongruenzfehler sind für einen regelbasierten Prüfer unsichtbar.
Genau deshalb entscheidet in diesem Benchmark LanguageTool nichts, sondern
findet nur Kandidaten.
