# Stack und Heap in C# – einfach erklärt

> **Merke:** In C# legen wir Daten an zwei Orten ab: **Stack** (Stapel) und **Heap** (Haufen).

---

## 1. Stack – der schnelle Stapel

* **Wie ein Tellerstapel**: Oben kommt etwas drauf, zuerst wieder runter.
* Enthält **kleine, kurze Daten**:
    * Zahlen (`int`, `double`)
    * `struct`‑Werte
    * Methoden‑Infos (Parameter, Rücksprungadresse)
* **Lebt nur so lange** wie die Methode läuft.
* **Sehr schnell**: Wird automatisch aufgeräumt, sobald das Ende der Methode erreicht ist.

```csharp
void Beispiel()
{
    int zahl = 5;   // liegt komplett auf dem Stack
} // 'zahl' ist hier sofort weg
```

---

## 2. Heap – der flexible Haufen

* **Wie eine Spielzeugkiste**: Dinge bleiben liegen, bis niemand sie mehr braucht.
* Enthält **Objekte** (`class`), z. B. `string`, `List<int>`, eigene Klassen.
* **Lebt länger**: Erst weg, wenn keine Referenz mehr zeigt → **Garbage Collector** räumt auf.
* Etwas **langsamer**: Allokation + spätes Aufräumen.

```csharp
void Beispiel()
{
    var person = new Person(); // Speicher auf dem Heap
    person.Name = "Ada";
} // Referenz verschwindet – GC räumt später auf
```

---

## 3. Schneller Überblick

| Eigenschaft     | Stack                             | Heap                    |
|-----------------|-----------------------------------|-------------------------|
| Speichergrösse  | Klein (≈ 1 MB pro Thread)         | Gross (so viel wie RAM) |
| Geschwindigkeit | Sehr schnell                      | Langsamer               |
| Aufräumen       | Sofort beim Verlassen der Methode | Garbage Collector       |
| Typische Daten  | Wertetypen, lokale Variablen      | Objekte, grosse Daten   |

---

## 4. Tipps

* **Vermeide unnötige Objekte** – viele kleine Heap‑Allokationen kosten Zeit.
* **Achte auf Boxing**: `int` → `object` legt eine Kopie auf dem Heap an.
* Nutze Tools wie Visual Studio **Diagnostic Tools** um Allokationen zu prüfen.

---

## 5. Merksatz

> **Stack = schnell & kurzlebig, Heap = gross & langlebig.**
