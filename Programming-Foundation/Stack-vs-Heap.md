# Stack vs. Heap in C#

## 🧱 Stack

Der Stack ist ein Speicherbereich für:
- Werttypen (z. B. `int`, `double`, `bool`, `struct`)
- Lokale Variablen
- Funktionsaufrufe (Call Stack)

**Eigenschaften:**
- Wird automatisch verwaltet (LIFO: Last In, First Out)
- Sehr schnell
- Begrenzte Grösse
- Lebensdauer: so lange die Methode aktiv ist

---

## 📦 Heap

Der Heap ist ein Speicherbereich für:
- Referenztypen (z. B. `class`, `string`, `object`, Arrays)
- Dynamisch angeforderte Objekte

**Eigenschaften:**
- Wird vom Garbage Collector verwaltet
- Grösser als der Stack
- Etwas langsamer
- Lebensdauer: solange eine Referenz darauf existiert

---

## 🔍 Vergleich

| Eigenschaft       | Stack                     | Heap                         |
|------------------|---------------------------|------------------------------|
| Speicherart       | LIFO                      | Dynamisch                    |
| Typen             | Werttypen, lokale Variablen | Referenztypen                |
| Lebensdauer       | Kurz (Methodendauer)       | Lang (bis Garbage Collector) |
| Zugriff           | Sehr schnell               | Etwas langsamer              |
| Speichergrösse     | Begrenzt                   | Gross                         |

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
