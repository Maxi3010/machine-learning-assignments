# Machine Learning – Lehrveranstaltung

[English](README.md) · **Deutsch**

> Vier Aufgaben aus der Lehrveranstaltung Machine Learning an der **IMC Fachhochschule Krems**.

**Autor:** Maximilian Knapp · Informatikstudent

---

## Themen

- Entscheidungsbäume
- Klassifikationsverfahren (SVM, KNN, Random Forest, AdaBoost, XGBoost)
- Clustering (K-Means, hierarchisch, DBSCAN)
- Neuronale Netze / Deep Learning (PyTorch & TensorFlow)

---

## Aufbau des Repositorys

```
machine-learning-projects/
├── decision_trees/
│   ├── seeds_analysis.Rmd
│   ├── seeds.R
│   └── seeds.csv
├── classification_eeg/
│   ├── eeg_eyelid_training.csv
│   └── eeg_eyelid_test.csv
├── clustering/
│   ├── Mobile_phone_picture.Rmd
│   ├── Mobile_phone_picture.html
│   ├── clustering_analysis_drilling.Rmd
│   ├── clustering_analysis_drilling.html
│   └── drilling.csv
├── neural_networks/
│   ├── dry_bean_classification_pytorch_Maximilian.ipynb
│   ├── dry_bean_classification_tensorflow_Maxmilian.ipynb
│   └── Lecture_10_Dry_Bean_Dataset.csv
├── README.md
└── README.de.md
```

---

## 1. Entscheidungsbäume – Klassifikation von Samen

**Ziel:** Drei Samensorten anhand geometrischer Messwerte unterscheiden (Fläche, Umfang, Länge, Breite, Formmerkmale).

**Datensatz:** `seeds.csv`

**Ablauf:**
1. Explorative Datenanalyse (EDA)
2. Aufteilung in Training und Test (80/20)
3. Drei Modellvarianten trainieren:
   - Entscheidungsbaum mit Standard-Abbruchkriterien
   - Vollständiger Entscheidungsbaum (ohne Abbruchregel)
   - Beschnittener Entscheidungsbaum (Pruning)
4. Auf dem Testdatensatz auswerten

**Metriken:** Accuracy · Precision · Recall · F1-Score · Konfusionsmatrix

---

## 2. EEG-Klassifikation – Lidschluss erkennen

**Ziel:** Aus 16 numerischen EEG-Sensorwerten vorhersagen, ob die Augenlider einer Person offen (`0`) oder geschlossen (`1`) sind.

**Datensatz:** `eeg_eyelid_training.csv` / `eeg_eyelid_test.csv`

**Verglichene Modelle:**

| Modell | Art |
|---|---|
| Entscheidungsbaum | baumbasiert |
| Support Vector Machine (SVM) | kernelbasiert |
| K-Nearest Neighbors (KNN) | instanzbasiert |
| Random Forest | Ensemble |
| AdaBoost | Boosting |
| XGBoost | Boosting |

**Metriken:** Accuracy · Precision · Recall · F1-Score

---

## 3. Clustering

### Aufgabe 1 – Farben eines Bildes reduzieren

**Datei:** `Mobile_phone_picture.Rmd`

Die Zahl der RGB-Farben in einem Handyfoto wird mit K-Means-Clustering reduziert. Die passende Clusterzahl K ergibt sich aus der **Elbow-Methode** (WSS-Plot).

**Ergebnisse:** Originalbild · WSS-Elbow-Plot · rekonstruierte Bilder für verschiedene K

### Aufgabe 2 – Zustände einer Bohrmaschine erkennen

**Dateien:** `clustering_analysis_drilling.Rmd` · `drilling.csv`

Eine Bohrmaschine arbeitet in mehreren unbekannten Zuständen. 400 Beobachtungen ohne Label mit zwei Variablen werden analysiert, um die Zahl der Zustände zu finden und jede Beobachtung einem Cluster zuzuordnen.

**Methoden:** K-Means · hierarchisches Clustering · DBSCAN

Die drei Ergebnisse werden verglichen, um zu prüfen, wie stabil die gefundene Struktur ist.

---

## 4. Neuronale Netze – Klassifikation von Trockenbohnen

**Ziel:** Ein Feed-Forward-Netz trainieren, das Bohnensorten aus dem Dry-Bean-Datensatz klassifiziert.

**Datensatz:** `Lecture_10_Dry_Bean_Dataset.csv`

**Pipeline:**
1. Explorative Datenanalyse
2. Vorverarbeitung und Normalisierung
3. Aufteilung in Training und Test (80/20)
4. Umwandlung in Tensoren
5. Neuronales Netz trainieren und auswerten

**Umsetzungen:** PyTorch (`dry_bean_classification_pytorch_Maximilian.ipynb`) · TensorFlow (`dry_bean_classification_tensorflow_Maxmilian.ipynb`)

---

## Technologien

`R` · `Python` · `PyTorch` · `TensorFlow` · `scikit-learn` · `RMarkdown` · `Jupyter Notebook`
