# Stack vs. Heap in C#

## 🧱 Stack

**Definition:**  
Der Stack ist ein Speicherbereich, der als temporärer Speicher für einen Ausführungs-Thread dient.

**Verwendung:**  
Speichert lokale Variablen, Funktionsparameter und Rücksprungadressen.

**Verwaltung:**  
Automatisch – Speicher wird beim Funktionsaufruf reserviert und beim Verlassen der Funktion freigegeben.

**Struktur:**  
LIFO (Last-In, First-Out); der zuletzt reservierte Block wird zuerst freigegeben.

**Vorteile:**

- Schnelle Speicherzuweisung und -freigabe
- Geringer Verwaltungsaufwand

**Nachteile:**

- Begrenzte Grösse → Gefahr von *Stack Overflow*
- Nicht geeignet für grosse oder dynamisch benötigte Speicherbereiche

---

## 🗄️ Heap

**Definition:**  
Der Heap ist ein Speicherbereich für dynamische Speicherzuweisungen.

**Verwendung:**  
Speichert Objekte und Daten, deren Grösse oder Lebensdauer zur Kompilierzeit nicht bekannt ist.

**Verwaltung:**

- Manuell (z.B. `malloc/free` in C)
- Oder automatisch durch Garbage Collector (z.B. in Java, C#)

**Struktur:**  
Keine feste Struktur – Speicherblöcke können beliebig zugewiesen und freigegeben werden.

**Vorteile:**

- Flexibel
- Geeignet für grosse und dynamische Datenstrukturen

**Nachteile:**

- Langsamere Speicherzuweisung im Vergleich zum Stack
- Gefahr von Speicherlecks und Fragmentierung bei schlechter Verwaltung

---

## 🔍 Vergleich

| Eigenschaft    | Stack                              | Heap                                           |
|----------------|------------------------------------|------------------------------------------------|
| Speicherart    | LIFO (Last-In, First-Out)          | Dynamisch                                      |
| Typen          | Werttypen, lokale Variablen        | Referenztypen                                  |
| Lebensdauer    | Kurz (begrenzt auf Funktionsdauer) | Lang bis zur Freigabe (z.B. Garbage Collector) |
| Zugriff        | Sehr schnell                       | Etwas langsamer                                |
| Speichergrösse | Begrenzt                           | Gross (abhängig vom System)                    |
| Verwaltung     | Automatisch                        | Manuell oder durch Garbage Collector (z.B. C#) |

---

## 🧪 Beispiel in C#

```csharp
using System;

class Program
{
    class Person
    {
        public string Name;
    }

    struct Point
    {
        public int X;
        public int Y;
    }

    static void Main()
    {
        int alter = 30; // Stack

        Person p = new Person(); // p liegt im Stack, Objekt auf dem Heap
        p.Name = "Anna";         // "Anna" ist ein string → liegt im Heap

        Point punkt = new Point(); // Struct → kompletter Wert auf dem Stack
        punkt.X = 10;
        punkt.Y = 20;

        Console.WriteLine("Alter (Stack): " + alter);
        Console.WriteLine("Person.Name (Heap): " + p.Name);
        Console.WriteLine("Punkt.X (Stack): " + punkt.X);
        Console.WriteLine("Punkt.Y (Stack): " + punkt.Y);
    }
}
```

---

## 💡 Merksatz

> 🔁 **Stack** ist für schnelle, kurzlebige Daten  
> 🗃 **Heap** ist für grosse oder langfristige Objekte

---

## 📚 Siehe auch

- [Microsoft Docs: Value Types and Reference Types](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/)
- [C# Memory Management Deep Dive](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/)
