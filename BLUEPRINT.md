# Trainingstagebuch App – Umsetzungs-Blueprint (MVP)

## 1) Produktziel (MVP)

Die App ist ein **persönliches Trainingstagebuch mit System**.

Kernziel im Alltag:
- Training planen
- Training schnell tracken
- Progression sofort sehen

Nicht-Ziele im MVP:
- Social Features
- Chat
- komplexe Analytics
- zu viele Einstellungen

---

## 2) MVP-Funktionsumfang

### 2.1 Trainingspläne
- Nutzer kann Pläne anlegen: z. B. Push, Pull, Beine
- Ein Plan enthält eine geordnete Liste von Übungen

### 2.2 Übungen
- Bestehende Übungen aus Liste auswählbar
- Eigene Übungen erstellbar
- Übungsname eindeutig (pro Nutzer)

### 2.3 Training starten
- Start über Kalendertag
- Plan auswählen
- Workout-Session erstellen

### 2.4 Satz-Tracking (Hauptfeature)
Für jeden Satz:
- Wiederholungen
- Gewicht
- optional RIR
- schnelle +/- Eingabe statt viel Tippen

### 2.5 Speichern pro Tag
- Jede Session ist einem Datum zugeordnet
- Änderungen werden fortlaufend gespeichert

### 2.6 Letzte Leistung anzeigen
- Pro Übung: „Letztes Mal: 50 kg × 10"
- Referenz ist die letzte abgeschlossene Session dieser Übung

### 2.7 Kalenderübersicht
- Tage sichtbar
- Tage mit Training markiert
- Klick auf Tag zeigt Session-Details

---

## 3) Informationsarchitektur (Screens)

## 3.1 Home
- Kalender (Monatsansicht)
- CTA: „Training starten"
- Optional: letzter Trainingstag als Quick Card

## 3.2 Planverwaltung
- Liste aller Pläne
- Plan erstellen/bearbeiten/löschen
- Reihenfolge der Übungen im Plan ändern

## 3.3 Übungsauswahl
- Suchfeld
- Liste Übungen
- Aktion: „Neue Übung erstellen"

## 3.4 Workout-Screen (Kern)
Pro Übung:
- Header mit Übungsname + „Letztes Mal“-Wert
- Satzliste (Satz 1, Satz 2, ...)
- Input-Felder: Wdh, KG, RIR(optional)
- +/- Controls für schnelle Anpassung
- Add-Set / Delete-Set

## 3.5 Verlauf (später)
- Nicht Teil des MVP

---

## 4) Datenmodell (minimal & robust)

> Empfehlung: lokal starten (SQLite / local DB), später Sync ergänzen.

## 4.1 Entities

### User (optional im Single-User MVP)
- id
- created_at

### Exercise
- id
- name
- created_at
- archived_at (nullable)

### Plan
- id
- name (z. B. Push)
- created_at
- archived_at (nullable)

### PlanExercise
- id
- plan_id (FK)
- exercise_id (FK)
- sort_order (int)

### WorkoutSession
- id
- date (YYYY-MM-DD)
- plan_id (FK)
- started_at
- finished_at (nullable)
- status (`in_progress` | `completed`)

### WorkoutExercise
- id
- workout_session_id (FK)
- exercise_id (FK)
- sort_order

### WorkoutSet
- id
- workout_exercise_id (FK)
- set_number
- reps (int)
- weight_kg (decimal)
- rir (int, nullable)

## 4.2 Wichtige Regeln
- Jeder Kalendertag kann 0..n Sessions haben (MVP optional auf 1 begrenzen)
- „Letztes Mal“-Wert = letzte `completed` Session vor aktuellem Datum mit gleichem `exercise_id`
- Übungs- und Plan-Löschung im MVP als Soft-Delete (`archived_at`)

---

## 5) Kern-User-Flows

## 5.1 Plan anlegen
1. Planverwaltung öffnen
2. „Neuer Plan"
3. Name eingeben
4. Übungen hinzufügen + sortieren
5. Speichern

## 5.2 Training starten
1. Home → Tag im Kalender wählen
2. „Training starten"
3. Plan auswählen
4. Workout-Screen wird mit Plan-Übungen erzeugt

## 5.3 Während Training tracken
1. Satz durchführen
2. reps/weight(/rir) direkt über +/- oder Input setzen
3. App autospeichert nach jeder Änderung

## 5.4 Training abschließen
1. „Training beenden"
2. Session-Status auf `completed`
3. Tag im Kalender als trainiert markieren

---

## 6) UI/UX-Prinzipien (Gym-tauglich)

- Dark Mode als Standard
- Große Tap-Flächen
- Primäraktionen immer unten erreichbar
- Möglichst eine Hand bedienbar
- Numerische Eingabe mit Stepper (+/-)
- Sehr wenig Text, klare Labels

Empfohlene Komponenten:
- NumberStepper (reusable)
- ExerciseCard
- SetRow
- Sticky Save/Finish Bar

---

## 7) Technische Umsetzung in Phasen

## Phase 1 – Fundament
- Projektstruktur + Routing
- DB-Schema + Migrationen
- CRUD für Übungen und Pläne

## Phase 2 – Workout-Kern
- Session erstellen
- Satztracking + Autosave
- „Letztes Mal“-Abfrage

## Phase 3 – Kalender + Detail
- Monatsansicht
- Markierungen für Trainingstage
- Tagesdetails

## Phase 4 – Polishing
- Input-Optimierung (+/-)
- Error/Empty States
- Performance für häufige Eingaben

---

## 8) Akzeptanzkriterien (MVP-Definition of Done)

1. Ich kann einen Plan mit Übungen erstellen.
2. Ich kann am gewählten Tag ein Training mit Plan starten.
3. Ich kann pro Übung Sätze mit Wdh/KG/(RIR) schnell erfassen.
4. Daten bleiben nach App-Neustart erhalten.
5. Bei jeder Übung wird die letzte Leistung angezeigt.
6. Trainingstage sind im Kalender markiert und anklickbar.

---

## 9) Backlog nach MVP

- Progress-Charts
- Satzpause-Timer
- Notiz pro Workout/Übung
- Multi-User/Cloud Sync

