# 🔴⚫ Red-Black Tree – Selbstbalancierter Suchbaum

Ein **Red-Black Tree** (Rot-Schwarz-Baum) ist ein spezieller **binärer Suchbaum**, der sich **selbst balanciert** und
dadurch **effiziente Operationen** garantiert: Suchen, Einfügen und Löschen sind in **O(log n)** möglich.

---

## 🧠 Eigenschaften

Ein Red-Black Tree erfüllt folgende Regeln:

1. Jeder Knoten ist entweder **rot** oder **schwarz**.
2. Die **Wurzel** ist immer **schwarz**.
3. Alle **Blätter (NULL-Knoten)** sind **schwarz**.
4. **Rote Knoten** dürfen **keine roten Kinder** haben.
5. Jeder Pfad von einem Knoten zu einem Blatt enthält gleich viele **schwarze Knoten**.

Diese Regeln garantieren, dass der Baum **nie zu hoch wächst**, selbst bei ungünstiger Einfügereihenfolge.

---

## 🔄 Operationen

Beim **Einfügen** und **Löschen** werden ggf. folgende Korrekturen durchgeführt:

- **Rotationen** (Links- oder Rechtsrotation)
- **Recoloring** (Farbänderungen)
- **Rebalancing** zur Erhaltung aller Regeln

---

## 🌳 Beispielhafte Struktur (logisch, nicht vollständig):

```
        10(B)
       /     \
    5(R)     15(R)
   /   \       \
  3(B)  7(B)    18(B)
```

✅ Alle Regeln sind erfüllt – keine roten Kinder unter roten Knoten, gleiche Schwarzhöhe auf allen Pfaden.

---

## 🛠 C# Beispiel – Vereinfachter Red-Black Tree-Knoten

```csharp
public enum Color { Red, Black }

public class RBNode<T> where T : IComparable<T>
{
    public T Value;
    public Color Color;
    public RBNode<T>? Left, Right, Parent;

    public RBNode(T value)
    {
        Value = value;
        Color = Color.Red; // neu eingefügte Knoten sind rot
    }

    public bool IsRed => Color == Color.Red;
    public bool IsBlack => Color == Color.Black;
}
```

Dies ist nur der Grundbaustein – Einfüge- und Rebalancierlogik ist umfangreicher und basiert auf Fallunterscheidungen
und Rotationen.

---

## 🧰 Verwendung

- `TreeMap`, `TreeSet` in **Java**
- `map`, `set` in **C++ STL**
- Datenbanken & Compiler (z. B. Symboltabellen)

---

## 📚 Weiterführend

- [Wikipedia: Red–black tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)
- [Visualgo – Tree Visualizer](https://visualgo.net/en/bst)

