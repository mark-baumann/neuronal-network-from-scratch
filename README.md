# 🧠 Neuronales Netz von Grund auf — Nur mit NumPy

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243.svg)](https://numpy.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mark-baumann/neuronales-netz-von-grund-auf/blob/main/neuronales_netz.ipynb)
[![Status](https://img.shields.io/badge/Status-Aktiv-brightgreen.svg)]()

Ein vollständig von Hand implementiertes neuronales Netz — **ohne TensorFlow, ohne PyTorch, nur mit NumPy**. Dieses Projekt zeigt, was wirklich unter der Haube passiert: Forward-Pass, Backpropagation, Gradient Descent und Training auf MNIST — alles Schritt für Schritt nachvollziehbar und interaktiv visualisiert.

## ✨ Features

- **🏗️ Architektur** — Netzwerk-Topologie mit Layer-Dimensionen und Parameteranzahl
- **⚡ Forward-Pass** — Live-Demonstration: Eingabe → Gewichtete Summe → Aktivierung → Ausgabe
- **↩️ Backpropagation** — Gradientenfluss rückwärts durch das Netz, Schritt für Schritt erklärt
- **🏋️ MNIST-Training** — Training auf echten MNIST-Daten mit Verlustkurve
- **🧩 Modulare Bausteine** — `Dense`, `ReLU`, `SGD` als wiederverwendbare Komponenten
- **📊 W&B-Integration** — Experiment-Tracking mit Weights & Biases
- **✅ Vollständig getestet** — Unit-Tests für alle Kernkomponenten

## 🚀 Schnellstart in Google Colab

Der einfachste Weg, alles auszuprobieren — **ohne Installation, ohne GUI**:

1. Klicke auf das **Open in Colab**-Badge oben (oder öffne [`neuronales_netz.ipynb`](https://colab.research.google.com/github/mark-baumann/neuronales-netz-von-grund-auf/blob/main/neuronales_netz.ipynb) direkt)
2. Wähle im Colab-Menü **Laufzeit → Alle ausführen**
3. Das Notebook führt dich durch jede Komponente und trainiert das Netz auf MNIST

Das Notebook ist **vollständig self-contained**: Jede Klasse wird direkt in einer Zelle definiert,
MNIST wird automatisch heruntergeladen — es werden keine lokalen Dateien oder zusätzlichen Pakete benötigt.

## 🚀 Installation (lokal, optional)

```bash
# Repository klonen
git clone https://github.com/mark-baumann/neuronales-netz-von-grund-auf.git
cd neuronales-netz-von-grund-auf

# Virtuelle Umgebung erstellen
uv venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows

# Abhängigkeiten installieren
uv pip install -e ".[dev]"
```

## 🎯 Nutzung (ohne GUI)

```bash
# MNIST-Training als Skript
python train_mnist.py
```

Alle Kernfunktionen leben in `nn_core.py` und lassen sich auch direkt in einem
Python-Skript oder in einem Colab-Notebook importieren.

## 🧪 Tests ausführen

```bash
pytest -v
```

## 🛠️ Tech-Stack

| Technologie | Einsatz |
|-------------|---------|
| **NumPy** | Alle mathematischen Operationen (Matrix-Multiplikation, Aktivierungsfunktionen) |
| **Jupyter/Colab** | Interaktives Notebook für Onboarding |
| **Matplotlib** | Visualisierung von Trainingsverläufen und Architektur |
| **Weights & Biases** | Experiment-Tracking |
| **Pytest** | Test-Framework |
| **Ruff** | Linting & Code-Qualität |

## 📁 Projektstruktur

```
neuronales-netz-von-grund-auf/
├── neuronales_netz.ipynb   # Onboarding-Notebook (Google Colab-fähig)
├── pyproject.toml          # Projekt-Konfiguration
├── nn_core.py              # Kern-Implementierung (Dense, ReLU, NeuralNetwork, SGD)
├── train_mnist.py          # MNIST-Trainingsskript
├── wandb_utils.py          # W&B-Integration
├── test_nn_core.py         # Unit-Tests für nn_core
└── tests/
    └── test_wandb_utils.py # Tests für W&B-Utilities
```

## 🧮 Was du lernst

- **Forward-Pass**: Wie aus Eingabedaten eine Vorhersage wird
- **Backpropagation**: Wie der Fehler durch das Netz zurückfließt
- **Gradient Descent**: Wie Gewichte optimiert werden
- **Aktivierungsfunktionen**: ReLU und ihre Ableitung
- **Loss-Funktionen**: Cross-Entropy für Klassifikation

## 👤 Autor

**Mark Baumann** — [GitHub](https://github.com/mark-baumann)

---

*Der beste Weg, neuronale Netze zu verstehen, ist, sie selbst zu bauen. Dieses Projekt verzichtet bewusst auf High-Level-Frameworks und zeigt jeden Rechenschritt.*
