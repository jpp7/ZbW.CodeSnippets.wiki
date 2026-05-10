# Erklärung von `Action<int, int>? step` in `Sort(int[] a, Action<int, int>? step = null)`

## 1 | Grundidee

1. **Action‑Delegat**: `Action<T1, T2>` beschreibt eine Methode, die zwei Parameter entgegennimmt und `void` zurückgibt.
2. **Optional (`?`)**: Der Parameter darf `null` sein; mit `?.Invoke` wird nur aufgerufen, wenn tatsächlich ein Delegate
   vorhanden ist.
3. **Einsatz**: Übergibst du eine Methode oder Lambda an `step`, kann sich dein Sortier‑Algorithmus bei jedem
   Zwischenschritt melden – perfekt zum Debuggen oder Visualisieren.

---

## 2 | Bubble‑Sort mit Hook‑In‑Punkt

```csharp
public static void Sort(int[] a, Action<int, int>? step = null)
{
    for (int i = 0; i < a.Length - 1; i++)
    {
        for (int j = 0; j < a.Length - 1 - i; j++)
        {
            // Bei jedem Vergleichen Bescheid sagen
            step?.Invoke(j, j + 1);

            if (a[j] > a[j + 1])
            {
                // Bei jedem Tausch Bescheid sagen
                step?.Invoke(j, j + 1);

                (a[j], a[j + 1]) = (a[j + 1], a[j]); // tuple swap
            }
        }
    }
}
```

---

## 3 | Beispielaufruf

```csharp
int[] numbers = { 5, 3, 2, 4, 1 };

Sort(
    numbers,
    (i, j) => Console.WriteLine(
        $"→ Schritt: Index {i} ({numbers[i]}) und {j} ({numbers[j]})")
);

Console.WriteLine("Fertig sortiert: " + string.Join(", ", numbers));
```

### Beispielausgabe (gekürzt)

```
→ Schritt: Index 0 (5) und 1 (3)
→ Schritt: Index 0 (3) und 1 (5)
→ Schritt: Index 1 (5) und 2 (2)
...
Fertig sortiert: 1, 2, 3, 4, 5
```

---

## 4 | Eleganz & Vorteile

| Vorteil              | Erklärung                                                                  |
|----------------------|----------------------------------------------------------------------------|
| **Lose Kopplung**    | `Sort` kennt keine UI‑ oder Logging‑Klasse.                                |
| **Wiederverwendbar** | Gleiche Methode für Debug‑Ausgaben, GUI‑Animationen oder komplett lautlos. |
| **Kein Overhead**    | Ist `step` `null`, kostet `step?.Invoke` praktisch nichts.                 |

---

## 5 | Delegaten‑Crashkurs

| Typ                | Zweck                                      |
|--------------------|--------------------------------------------|
| `Action<…>`        | Führt Code aus, **liefert nichts zurück**. |
| `Func<…, TResult>` | Führt Code aus, **liefert einen Wert**.    |
| `Predicate<T>`     | Kurzform für `Func<T, bool>`.              |

Alle drei sind generische Delegaten: Sie beschreiben nur die Signatur; du übergibst passende Methoden, Lambdas oder
anonyme Methoden.

---

### TL;DR

- `Action<int,int>? step` = **Steckdosen‑Anschluss** im Algorithmus.
- Mit `step?.Invoke(...)` meldet sich dein Code nur, wenn du etwas angeschlossen hast.
- Ohne Anschluss keine Extrakosten, mit Anschluss volle Kontrolle.

