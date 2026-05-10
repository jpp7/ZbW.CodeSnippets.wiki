# Was ist die Fibonacci-Folge?

Die **Fibonacci-Folge** ist eine mathematische Zahlenreihe, die nach dem italienischen Mathematiker **Leonardo Fibonacci
** benannt wurde. Sie beginnt mit den Zahlen **0** und **1**, und jede weitere Zahl ist die **Summe der beiden
vorhergehenden Zahlen**.

## Die ersten Fibonacci-Zahlen:

```
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...
```

## Mathematische Formel:

Die Fibonacci-Folge kann rekursiv definiert werden als:

```
F(n) =
  0, wenn n = 0
  1, wenn n = 1
  F(n-1) + F(n-2), wenn n ≥ 2
```

Das bedeutet:

- **F(0) = 0**
- **F(1) = 1**
- **F(2) = F(1) + F(0) = 1 + 0 = 1**
- **F(3) = F(2) + F(1) = 1 + 1 = 2**
- **F(4) = F(3) + F(2) = 2 + 1 = 3**
- **F(5) = F(4) + F(3) = 3 + 2 = 5**  
  ...und so weiter.

---

## Wo findet man Fibonacci in der Natur?

Die Fibonacci-Zahlen tauchen in vielen natürlichen Strukturen auf, darunter:

- **Blütenblätter & Pflanzen** 🌿🌻  
  → Viele Blumen haben eine Anzahl von Blütenblättern, die einer Fibonacci-Zahl entspricht (z. B. Lilien mit 3,
  Gänseblümchen mit 34 oder 55).
- **Tannenzapfen & Sonnenblumen** 🌻  
  → Die Spiralen in der Mitte einer Sonnenblume folgen der Fibonacci-Folge.
- **Muscheln & Galaxien** 🌀🐚  
  → Die Form der Nautilus-Muschel ähnelt einer logarithmischen Spirale, die mit der Fibonacci-Folge zusammenhängt.

---

## Anwendungen der Fibonacci-Folge

Die Fibonacci-Folge wird in vielen Bereichen verwendet, z. B.:

- **In der Informatik** 💻 → Algorithmen & Datenstrukturen
- **In der Finanzwelt** 📈 → Fibonacci-Retracements in der Börsenanalyse
- **In der Kunst & Architektur** 🎨🏛 → Das Verhältnis zur **Goldenen Spirale**
- **In der Musik** 🎵 → Strukturierung von Kompositionen

---

## Fibonacci & der Goldene Schnitt

Das Verhältnis zweier aufeinanderfolgender Fibonacci-Zahlen nähert sich mit zunehmender Zahl dem **Goldenen Schnitt** (~
1,618), der in der Kunst und Natur oft als besonders ästhetisch empfunden wird.

---

## Zusammenfassung

Die **Fibonacci-Folge** ist eine faszinierende mathematische Zahlenreihe, die auf einem einfachen Prinzip basiert: *
*Jede Zahl ist die Summe der zwei vorhergehenden Zahlen**. Sie taucht überall in der Natur, Kunst, Architektur und
Mathematik auf und hat viele praktische Anwendungen.

✨ **Fibonacci ist überall!** ✨ 😊

---

## Code Beispiele:

### Rekurisve Berechnung

Hier ist ein C#-Programm, das die Fibonacci-Zahlen bis zur 40. Stelle berechnet und ausgibt:

```csharp
using System;

class Program
{
    static void Main()
    {
        int n = 40;
        for (int i = 0; i <= n; i++)
        {
            Console.WriteLine($"Fibonacci({i}) = {Fibonacci(i)}");
        }
    }

    static long Fibonacci(int n)
    {
        if (n <= 1)
            return n;
        return Fibonacci(n - 1) + Fibonacci(n - 2);
    }
}
```

*CodeSample: Fibonacci-Zahlen rekursiv*

### Iterative Berechnung

Da die rekursive Berechnung ineffizient ist, kannst du sie mit Memoization oder einer iterativen Methode beschleunigen:

```csharp
using System;

class Program
{
    static void Main()
    {
        int n = 40;
        long[] fib = new long[n + 1];
        fib[0] = 0;
        fib[1] = 1;

        for (int i = 2; i <= n; i++)
        {
            fib[i] = fib[i - 1] + fib[i - 2];
        }

        for (int i = 0; i <= n; i++)
        {
            Console.WriteLine($"Fibonacci({i}) = {fib[i]}");
        }
    }
}
```

*CodeSample: Fibonacci-Zahlen iterativ*

### Fazit

- Rekursion: Exponentielle Laufzeit (sehr langsam für Grösse n)
- Iterative Methode: Lineare Laufzeit O(n), sehr effizient