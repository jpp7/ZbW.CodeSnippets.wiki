
# 🧠 Stack vs Heap – und warum heissen beide „Heap“?

---

## 📦 Stack vs Heap (Speicherverwaltung)

| Merkmal                     | **Stack**                                               | **Heap**                                               |
|----------------------------|----------------------------------------------------------|--------------------------------------------------------|
| **Speicherart**            | LIFO (Last In, First Out)                               | Dynamischer Speicher                                  |
| **Verwendung**             | Lokale Variablen, Methodenaufrufe                      | Objekte, dynamische Arrays                            |
| **Lebensdauer**            | Kurz (solange der Funktionsaufruf aktiv ist)           | Lang (bis explizit gelöscht oder GC)                  |
| **Verwaltung**             | Automatisch durch Compiler/Runtime                     | Manuell oder durch Garbage Collector                  |
| **Zugriff**                | Sehr schnell                                            | Etwas langsamer, flexibler                            |
| **Thread-Sichtbarkeit**    | Pro Thread ein eigener Stack                           | Heap ist global sichtbar                              |

### Beispiel in C#
```csharp
void Demo()
{
    int x = 42;              // Stack (primitive)
    var person = new Person(); // Heap (Objekt)
}
```

---

## 🌳 Heap als Datenstruktur

Ein **Heap** (in der Informatik) ist eine Datenstruktur mit folgenden Eigenschaften:

- Vollständiger binärer Baum
- Ordnung:
    - **MinHeap**: Parent ≤ Children
    - **MaxHeap**: Parent ≥ Children
- Ideal für **Priority Queues**

### Beispiel MaxHeap:
```
       20
      /  \
     15   10
    / \
   8   7
```

---

## ❓ Warum heissen beide „Heap“?

| Begriff                      | Bedeutung                                            | Ursprung des Namens         |
|-----------------------------|------------------------------------------------------|-----------------------------|
| **Heap (Speicher)**         | Dynamischer Speicherhaufen für Objekte              | „heap“ = Haufen, ungeordnet |
| **Heap (Datenstruktur)**    | Strukturierter Baum mit Ordnungsregel               | „heap“ = strukturierter Haufen |

📝 **Fazit**:  
Beide heissen „Heap“, weil „heap“ im Englischen einfach „Haufen“ bedeutet – aber sie sind **völlig unterschiedlich**.

---

## 📚 Weiterführende Links

- [Heap (Data structure) – Wikipedia](https://en.wikipedia.org/wiki/Heap_(data_structure))
- [Memory management – Stack vs Heap](https://stackoverflow.com/questions/79923/what-and-where-are-the-stack-and-heap)
