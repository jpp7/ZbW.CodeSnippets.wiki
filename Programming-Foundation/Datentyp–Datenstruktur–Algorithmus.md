# Datentyp – Datenstruktur – Algorithmus: Die Grundlagen kompakt erklärt

## 1. Datentyp (engl. *data type*)

Ein **Datentyp** beschreibt,

* **welche Werte** in einem Programm vorkommen dürfen (z. B. `int`, `double`, `string`, `bool`),
* **wie viel Speicher** sie belegen,
* **welche elementaren Operationen** darauf erlaubt sind (addieren, vergleichen …).

> **Merke:** Datentyp ```int``` sagt: „Hier steht eine ganze Zahl, 32-Bit, die ich +, –, *, / verarbeiten kann.“

---

## 2. Datenstruktur (engl. *data structure*)

Eine **Datenstruktur** legt fest,

* **wie mehrere Werte** logisch **organisiert und verknüpft** werden,
* **wie** man effizient **hinzufügen, suchen, löschen** kann.

Beispiele

| Struktur | Kurzcharakteristik                   | Typische Operationen             |
|----------|--------------------------------------|----------------------------------|
| Array    | feste Länge, Position → Index        | O(1) Zugriff per Index           |
| Liste    | dynamische Länge, Verkettung         | schnelles Einfügen am Ende       |
| Stack    | LIFO-Prinzip (Last In First Out)     | `Push`, `Pop`, `Peek`            |
| Baum     | hierarchisch, keine Zyklen           | Traversierung, Einfügen sortiert |
| Hash-Map | Schlüssel → Wert, streut im Speicher | O(1) Suche/Einfügen im Mittel    |

*Tabelle: Datenstrukturen und ihre Eigenschaften*

---

## 3. Algorithmus

Ein **Algorithmus** ist ein **endlicher, eindeutiger, ausführbarer** Ablauf von Schritten,  
der eine Aufgabe löst oder ein Problem beantwortet.

Eigenschaften

1. **Eingabe → Ausgabe** (liefert ein Ergebnis).
2. **Deterministisch**: gleiche Eingabe ⇒ gleiche Schritte ⇒ gleiche Ausgabe.
3. **Endlichkeit**: Er endet nach endlich vielen Schritten.
4. **Effizienz**: messbar mit Laufzeit O(n) und Speicherbedarf.

Beispiele

* **Sortieren**: *Quicksort*, *Mergesort*, *Bubblesort* …
* **Suchen**: *Binäre Suche*, *Depth-First Search* im Graphen.
* **Verschlüsselung**: *AES*, *RSA*.

---

## Wie hängen die drei zusammen?

1. **Datentypen** sind die **Bausteine** (Zahlen, Zeichen …).
2. **Datenstrukturen** ordnen **viele Bausteine** sinnvoll (z. B. eine Liste von `string`).
3. **Algorithmen** arbeiten **auf** Datenstrukturen, um Aufgaben effizient zu lösen (z. B. „sortiere die Liste“).

> **Analogie**  
> *Datentyp* ≈ Baumaterial, *Datenstruktur* ≈ Architektur des Hauses, *Algorithmus* ≈ Bauplan-Ablauf, wie das Haus
> Schritt für Schritt errichtet wird.
