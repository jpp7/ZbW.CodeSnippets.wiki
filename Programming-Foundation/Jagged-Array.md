# Jagged Arrays in C#

## Was ist ein Jagged Array?

Ein **Jagged Array** (gezacktes Array) ist ein **Array von Arrays**, wobei die inneren Arrays unterschiedliche Längen
haben können. Dies unterscheidet es von einem **mehrdimensionalen Array**, bei dem jede Dimension eine feste Grösse hat.

---

## Beispielcode

Hier ist eine **C#-Implementierung** eines Jagged Arrays:

```csharp
using System;

class Program
{
    static void Main()
    {
        // Jagged Array mit 3 Zeilen (Arrays mit unterschiedlicher Länge)
        int[][] jaggedArray = new int[3][];

        // Initialisierung der inneren Arrays mit unterschiedlicher Länge
        jaggedArray[0] = new int[5]; // 5 Elemente
        jaggedArray[1] = new int[2]; // 2 Elemente
        jaggedArray[2] = new int[4]; // 4 Elemente

        // Werte zuweisen (Beispiel: Zeile * 10 + Spalte)
        for (int i = 0; i < jaggedArray.Length; i++)
        {
            for (int j = 0; j < jaggedArray[i].Length; j++)
            {
                jaggedArray[i][j] = i * 10 + j;
            }
        }

        // Ausgabe des Jagged Arrays
        Console.WriteLine("Inhalt des Jagged Arrays:");
        for (int i = 0; i < jaggedArray.Length; i++)
        {
            Console.Write($"Zeile {i}: ");
            for (int j = 0; j < jaggedArray[i].Length; j++)
            {
                Console.Write(jaggedArray[i][j] + " ");
            }
            Console.WriteLine();
        }
    }
}
```

*CodeSample: Jagged Array in C#*

---

## **Erwartete Konsolenausgabe**

```
Inhalt des Jagged Arrays:
Zeile 0: 0 1 2 3 4 
Zeile 1: 10 11 
Zeile 2: 20 21 22 23 
```

---

## **Erklärung**

### **1️⃣ Initialisierung des Jagged Arrays:**

- Drei Zeilen (`jaggedArray[0]`, `jaggedArray[1]`, `jaggedArray[2]`)
- Unterschiedliche Längen: `{5, 2, 4}`

### **2️⃣ Befüllung mit Werten:**

- `jaggedArray[i][j] = i * 10 + j;` → Setzt Werte basierend auf Zeilen- und Spaltenindex

### **3️⃣ Ausgabe des Arrays:**

- Jedes innere Array wird mit einer Schleife durchlaufen und auf der Konsole ausgegeben.

---

## **Vorteile von Jagged Arrays**

✅ **Speichereffizient**, wenn die Zeilen unterschiedliche Längen haben.  
✅ **Mehr Flexibilität**, da jede Zeile eine eigene Grösse hat.  
✅ **Schnellerer Zugriff**, wenn Zeilen unterschiedlich gross sind (kein unnötiger Speicherverbrauch).

🚫 **Nachteil:** Erfordert **zusätzliche Dereferenzierung**, da jede Zeile ein eigener Array-Referenztyp ist.

---

## **Fazit**

Ein **Jagged Array** ist eine flexible Möglichkeit, Arrays mit unterschiedlicher Grösse zu speichern. Es eignet sich
besonders gut für **nicht-rechteckige Datenstrukturen**, wie etwa **Dreiecksmatrizen oder ungleich verteilte Daten**.
