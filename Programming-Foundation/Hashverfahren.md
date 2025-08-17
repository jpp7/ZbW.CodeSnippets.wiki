# Hashverfahren – Übersicht (mit Primzahl-Länge und neuen Werten)

## a) Geschlossene Adressierung
- **Prinzip:** Jedes Feld der Hashtable zeigt auf eine verkettete Liste.
- **Bei Kollision:** Neues Element wird in die Liste eingefügt.
- **Vorteil:** Einfach.
- **Nachteil:** Benötigt Zusatzspeicher, kann bei vielen Elementen an einem Index langsam werden.

**Beschreibung:**  
Diese Variante ist sehr flexibel, da beliebig viele Elemente in einer Liste pro Feld gespeichert werden können.  
Die Ladefaktor-Probleme sind geringer, da die Tabelle nicht „voll“ werden kann – allerdings leiden Speicherverbrauch und Zugriffszeit, wenn die Listen sehr lang werden.

---

## b) Offene Adressierung
- **Hashtable-Länge:** `N = 11`
- **Hashfunktion:**  
  index(k) = ⌊k/100⌋ mod 11
- **Schrittweite:**  
  step(i) = 7 - (i mod 7)

**Beschreibung:**  
Alle Elemente liegen direkt in der Tabelle. Bei einer Kollision wird nach einem anderen Platz gesucht (Sondierung).  
Dadurch ist kein Zusatzspeicher nötig. Bei hoher Füllrate entstehen aber lange Suchketten, was Einfügen und Suchen verlangsamt.

### Beispielschlüssel
`873, 1922, 3051, 4467, 5284, 6379`

### Berechnung & Einfügen
1. **873**
    - index = 8 % 11 = 8 → frei → Index 8

2. **1922**
    - index = 19 % 11 = 8 → Kollision (873)
    - step = 7 - (8 % 7) = 6
    - nächste: 8+6=14 % 11=3 → frei → Index 3

3. **3051**
    - index = 30 % 11 = 8 → Kollision
    - step = 6
    - sondierung: 8 → 3 (belegt) → 9 (frei) → Index 9

4. **4467**
    - index = 44 % 11 = 0 → frei → Index 0

5. **5284**
    - index = 52 % 11 = 8 → Kollision
    - step = 6
    - sondierung: 8 (belegt) → 3 (belegt) → 9 (belegt) → 4 (frei) → Index 4

6. **6379**
    - index = 63 % 11 = 8 → Kollision
    - step = 6
    - sondierung: 8 → 3 → 9 → 4 (alle belegt) → (4+6=10) → frei → Index 10

### Ergebnis-Hashtable
```
Index:   0     1    2    3     4     5    6    7    8     9     10
Wert : 4467   —    —   1922  5284   —    —    —   873   3051   6379
```

---

## c) Doppeltes Hashing
- **Prinzip:** Zwei Hashfunktionen.
- **Formel:**  
  h1(k) = ⌊k/100⌋ mod N  
  h2(k) = 1 + (⌊k/100⌋ mod (N-1))  
  pos_j = (h1(k) + j * h2(k)) mod N

**Beschreibung:**  
Beim doppelten Hashing wird nicht nur ein Index berechnet, sondern auch eine zweite Hashfunktion bestimmt die Schrittweite.  
Das reduziert das Problem der „Clusterbildung“ und sorgt für eine gleichmäßigere Verteilung.  
Es gilt aber: Man benötigt zwei gute Hashfunktionen und die Berechnung ist etwas teurer.

### Beispiel
- N = 11
- Schlüssel 873:
    - h1 = 8, h2 = 1 + (8 mod 10) = 9 → Index 8
- Schlüssel 1922:
    - h1 = 8, Kollision
    - h2 = 1 + (19 mod 10) = 10
    - sondierung: 8 → (8+10=18 % 11=7) → frei → Index 7

### Ergebnis-Hashtable
```
Index:   0    1    2    3    4    5    6    7     8    9    10
Wert :   —    —    —    —    —    —    —   1922  873   —    —
```
