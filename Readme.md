# kuKI – Testpipeline Checkworthiness

Gemeinsamer Arbeitsplatz für die erste konkrete Implementierung im Projekt **kuKI** (kulturalisierungssensible Desinformationsanalyse auf Deutsch, Türkisch und Russisch).

## Wozu dieses Repo da ist

- **Gemeinsamer Arbeitsplatz** für Code, Daten-Pointer, Notebooks und Ergebnisse rund um die Checkworthiness-Pipeline.
- **Organisation und Abstimmung von Experimenten:** Wer testet was, mit welchem Setup und mit welchem Ergebnis.
- **Aufgaben laufen über Issues.** Tasks werden als Issue angelegt, dort diskutiert und dort abgeschlossen (siehe [Arbeitsweise](#arbeitsweise)).

> **Hinweis:** Die unten beschriebene Pipeline ist ein **vorläufiger Plan**. Sie kann sich jederzeit ändern, wenn Experimente zeigen, dass etwas nicht trägt. Änderungen am Plan bitte per Issue vorschlagen.

## Die Pipeline (vorläufig)

Ziel: Bestimmen, ob ein Beitrag einen **checkwürdigen Claim** enthält.
Die Pipeline besteht aus einem vorgelagerten Schritt und drei nachfolgenden, voneinander unabhängigen Prüfungen.

![Testpipeline Checkworthiness](docs/pipeline.png)

### 1 · Vorgelagert: Claim-Extraktion und Vorfilter

Aus dem Beitrag wird der Claim extrahiert. Danach zwei Prüfungen:

- **1a – Bekannt?** Ist der Claim bereits in der Faktensammlung enthalten? Falls ja: Ausstieg.
- **1b – Checkbar?** Nur Tatsachenbehauptungen gehen weiter. Ausgeschlossen sind:
  Meinungen, Zukunftsprognosen, abstrakte Verschwörungstheorien und erkennbare Satire.

### 2 · Aktuelle Relevanz

Vorschlag: **Clustering** der Claims. Damit sollen zwei Eigenschaften abgedeckt werden:

| Fall | Bedeutung |
|---|---|
| Gehört zu bekanntem Cluster | z. B. sehr aktuelles Thema |
| Gehört keinem Cluster an | neuartige Behauptung |
| Grundrauschen | über Clustering nicht identifizierbar |

### 3 · Potenziell schädlich

- **Vorschlag:** Klassifikator für systemische Risiken nach dem DSA, [Art. 34](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_34.html).
- **Alternative:** Hate Score nach Kennedy et al. (2020), [arXiv:2009.10277](https://arxiv.org/abs/2009.10277).
  Zu beachten: Nicht jede Hassrede ist im Sinne des Faktenforums checkbar.
- Weitere Alternativen sind möglich.

### 4 · Reichweite

Bisher gemessen über Impressions, Reshares, Forwards und Links.

### Ergebnis

Die drei Signale werden zu einer **Checkworthiness-Einschätzung** zusammengeführt. Wie genau aggregiert wird, ist noch offen.

## Arbeitsweise

1. **Neue Aufgabe oder Idee?** Issue anlegen. Kurz beschreiben: Ziel, betroffener Pipeline-Schritt und wie die Aufgaben zwischen den beteiligten Personen aufgeteilt werden.
2. **Experimente** dokumentieren: Setup (Daten, Modell, Parameter), Ergebnis, Schlussfolgerung.
3. **Code** über Branches und Pull Requests einbringen und im PR auf das Issue verweisen (z. B. `closes #12`).
4. **Planänderungen** an der Pipeline ebenfalls per Issue vorschlagen. Nach der Abstimmung wird diese README angepasst.

Empfohlene Labels: `schritt-1-extraktion`, `schritt-2-relevanz`, `schritt-3-schaden`, `schritt-4-reichweite`, `experiment`, `diskussion`.

## Repo-Struktur

> Vorschlag, wird angepasst, sobald Code dazukommt.

```
├── README.md
├── docs/          # Pipeline-Grafik, Notizen, Entscheidungen
├── data/          # nur Pointer/Beispiele, keine Rohdaten mit personenbezogenen Inhalten
├── src/           # Code je Pipeline-Schritt
└── experiments/   # Konfigurationen und Ergebnisse
```
