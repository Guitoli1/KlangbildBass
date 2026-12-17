# Klangbild Bass

Bass-Kanalzug im Klangbild-Vintage-Look – AU, VST3 und Standalone für macOS (Logic Pro).

![Klangbild Bass](docs/screenshot.png)

## Signalweg

```
OCTAVER → SUSTAIN → KOMPRESSOR → WEICHE ─┬─ Tiefen (sauber) ─────────────┬→ KLANG → BOX → AUSGANG
                                         └─ Mitten/Höhen → ZERRE (Mix) ──┘
```

Die Frequenzweiche trennt den Bass: Unterhalb der **Weiche** (80–400 Hz) bleibt das Fundament
immer sauber und druckvoll, nur darüber wird angezerrt. So bekommt der Bass Biss und setzt sich
im Mix durch, ohne dass der Tiefbass matschig wird.

| Regler | Aufgabe |
|---|---|
| **Kompression** | Gleichmäßiger Pegel, 4:1 mit weichem Knie; lange Töne regeln ruhiger aus |
| **Zerre** | Wie stark die Mitten/Höhen angezerrt werden (bei 0 völlig sauber) |
| **Mischung** | Anteil der Zerre gegenüber dem sauberen Mittenanteil |
| **Weiche** | Ab welcher Frequenz die Zerre greift |
| **Charakter** | Röhre (warm, gerade Obertöne) oder Transistor (härter, knurriger) |
| **Bass / Mitten / Höhen** | Klangregelung; Mitten mit wählbarer Frequenz 250 Hz – 3 kHz |
| **Box-Simulation** | DI (direkt) oder Bassbox: Tiefbass-Bauch, Mitten-Senke, früher Höhenabfall |
| **Ausgang** | Ausgangspegel |

### Pedale vor dem Kanal (neu)

| Pedal | Regler |
|---|---|
| **Octaver** | **Oktave** (Anteil der tiefen Oktave) · **Direkt** (Originalton) · **Ton** (dunkel ↔ hell) · Fußschalter |
| **Sustain** | **Sustain** (Verdichtung, wie Klangbild Sustain „Weich“) · **Pegel** · **Blend** (Parallelkompression) · Fußschalter |

Der Octaver arbeitet analog nach dem Flip-Flop-Prinzip (wie die klassischen Oktav-Pedale): Er folgt
einstimmigem Spiel ohne Latenz und klingt am besten auf den tiefen Saiten. Ausgeschaltet sind beide
Pedale völlig unbeteiligt; alte Songs klingen unverändert.

Zwei VU-Meter zeigen die Pegelreduktion des Kompressors und den Ausgangspegel.

**Stimmgerät:** Knopf **STIMMGERÄT** neben dem Programm-Menü – ein Zeigerinstrument legt sich über die Frontplatte
und misst den Eingang (bis hinunter zum tiefen H des Fünfsaiters, 31 Hz). *STUMM/DURCH* bestimmt, ob man beim
Stimmen etwas hört; Kammerton 430 – 450 Hz.

![Stimmgerät im Klangbild Bass](docs/stimmgeraet.png)

## Presets

| Preset | Gedacht für |
|---|---|
| Standard | Neutraler Startpunkt, leichte Kompression |
| Motown – Flatwound | Runde 60er-Soul-Bässe, Höhen weg, Box an |
| Funk – Slap | Mitten ausgehöhlt, kräftige Kompression, viel Attack |
| Soul – warm | Warm, leicht angeraut, sitzt unter der Gitarre |
| Blues – rau | Mehr Mitten und Röhrenzerre |
| Rock – Plektrum | Bissig und präsent für Plektrum-Spiel |
| Modern – Knurren | Transistor-Zerre ab 250 Hz, sauberer Tiefbass |
| Dub – Tiefbass | Viel Fundament, Höhen stark gedämpft |
| Synth-Bass – Oktave | Octaver kräftig, Sustain, Transistor-Zerre – Synth-Bass-Charakter |
| Funk – Sustain & Oktave | Oktave dezent dazu, Sustain mit Blend, ausgehöhlte Mitten |
| Soul – gleichmäßig | Sustain-Pedal für gleichmäßige Lines, warm mit Box |
| Fingerstyle – natürlich | Dezent, natürlicher Fingeranschlag |

Alle Presets sind auf etwa gleiche Lautstärke eingepegelt.

## Oberfläche

Das Fenster lässt sich an der rechten unteren Ecke stufenlos von 75 % bis 150 % vergrößern;
die Größe wird gemerkt.

## Installation

Am einfachsten über den [Klangbild Installer](https://github.com/Guitoli1/KlangbildInstaller):

```
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Build

JUCE 8 / CMake. GitHub Actions baut auf macOS 15 ein Universal Binary (arm64 + x86_64), signiert ad-hoc und prüft mit `auval`.
