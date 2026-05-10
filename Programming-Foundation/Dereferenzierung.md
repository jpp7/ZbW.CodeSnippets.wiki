# Dereferenzierung in der Programmierung

## Was bedeutet Dereferenzierung?

**Dereferenzierung** bedeutet, dass eine **Speicheradresse aufgelöst wird, um auf den tatsächlichen Wert zuzugreifen**.
Dies tritt auf, wenn eine **Referenz (Pointer, Zeiger oder Objektverweis)** verwendet wird, um auf die gespeicherten
Daten zuzugreifen.

---

## Beispiel in C#

```csharp
int[] numbers = new int[] { 1, 2, 3 }; // Ein Array wird erstellt
int[] reference = numbers;             // reference zeigt auf dasselbe Array

reference[0] = 42; // Dereferenzierung: Greift auf das erste Element des Arrays zu

Console.WriteLine(numbers[0]); // Ausgabe: 42 (da reference und numbers dasselbe Array referenzieren)
```

🔹 Hier passiert eine **Dereferenzierung**, wenn `reference[0]` auf das **erste Element des Arrays zugreift**.

---

## Dereferenzierung in Bezug auf Jagged Arrays

Ein **Jagged Array (`int[][]`)** ist ein Array von Arrays. Jedes Element ist ein Verweis auf ein anderes Array. Daher
muss das Programm **mehrere Dereferenzierungen durchführen**, um auf ein einzelnes Element zuzugreifen.

**Beispiel:**

```csharp
int[][] jaggedArray = new int[2][];  
jaggedArray[0] = new int[] { 1, 2, 3 };  
jaggedArray[1] = new int[] { 4, 5 };  

int value = jaggedArray[1][0]; // Dereferenzierung: Greift auf das erste Element des zweiten Arrays zu
Console.WriteLine(value); // Ausgabe: 4
```

*CodeSample: Dereferenzierung*

👉 Hier erfolgt die Dereferenzierung in zwei Schritten:

1. `jaggedArray[1]` → Holt das innere Array `{4, 5}`
2. `jaggedArray[1][0]` → Holt das erste Element (`4`)

---

## Unterschied zu einem Mehrdimensionalen Array

Ein **mehrdimensionales Array (`int[,]`)** speichert seine Werte in einem **zusammenhängenden Speicherblock**, sodass
keine zusätzliche Dereferenzierung notwendig ist.

**Beispiel:**

```csharp
int[,] multiArray = new int[2,3] { {1, 2, 3}, {4, 5, 6} };
int value = multiArray[1,0]; // Direkter Zugriff ohne zusätzliche Dereferenzierung
Console.WriteLine(value); // Ausgabe: 4
```

*CodeSample: Mehrdimensonales Array*

✔ **Vorteil**: Schnellerer Zugriff, da keine Referenzen aufgelöst werden müssen.  
❌ **Nachteil**: Weniger flexibel, da jede Zeile gleich viele Elemente haben muss.

---

## Zusammenfassung

✅ **Dereferenzierung** bedeutet, dass eine **Speicheradresse aufgelöst wird, um auf den gespeicherten Wert zuzugreifen
**.  
✅ **Jagged Arrays** benötigen mehrere Dereferenzierungen, da jedes Element ein Verweis auf ein anderes Array ist.  
✅ **Mehrdimensionale Arrays** benötigen keine zusätzlichen Dereferenzierungen, weil alle Daten in einem
zusammenhängenden Speicherblock liegen.

