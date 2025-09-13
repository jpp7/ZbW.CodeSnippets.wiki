# 🌳 Binärer Baum & Binärer Suchbaum – Kompakter Leitfaden

> Dieses Dokument fasst die wichtigsten Konzepte, Operationen und Algorithmen rund um **Binary Trees** und den
> Spezialfall **Binary Search Tree (BST)** zusammen – inklusive Einfügen, Löschen, Traversierung und Balancierung.

---

## 1 · Grundlagen

### 1.1 Was ist ein Baum?

Ein **Baum** ist eine hierarchische Datenstruktur aus **Knoten (Nodes)** und **Kanten (Edges)**.

| Begriff            | Bedeutung                           |
|--------------------|-------------------------------------|
| **Root**           | oberster Knoten – hat keinen Parent |
| **Parent / Child** | Beziehung zwischen Knoten           |
| **Leaf**           | Knoten ohne Children                |
| **Depth**          | Kantenanzahl vom Root zum Knoten    |
| **Height**         | grösste Tiefe im Baum               |

### 1.2 Binärer Baum

Ein **Binary Tree** beschränkt jeden Knoten auf **höchstens zwei** Children: `Left`, `Right`.  
Es existiert **keine Sortierregel**.

```
    8
   / \
  3   10
```

---

## 2 · Binärer **Such**baum (BST)

Ein BST ist ein sortierter Binärbaum. Für jeden Knoten `N` gilt:

```
LinksSubtree(N)  <  N  <  RechtsSubtree(N)
```

### Vorteile

- **Suchen, Einfügen, Löschen** in _O(log n)_ (wenn balanciert)
- Einfache Implementierung durch Rekursion

> **Gefahr:** Ungünstige Einfügereihenfolge → Baum degeneriert zu einer Liste → _O(n)_.

---

## 3 · Operationen

### 3.1 Einfügen (Insert)

```csharp
BinaryTreeNode<T> Insert(BinaryTreeNode<T>? node, T value)
{
    if (node == null) return new(value);
    int cmp = value.CompareTo(node.Value);
    if (cmp < 0)      node.Left  = Insert(node.Left,  value);
    else if (cmp > 0) node.Right = Insert(node.Right, value);
    return node;                 // cmp == 0 → Duplikat, ignorieren
}
```

### 3.2 Suchen (Find)

```csharp
BinaryTreeNode<T>? Find(BinaryTreeNode<T>? node, T value)
{
    while (node != null)
    {
        int cmp = value.CompareTo(node.Value);
        if (cmp == 0) return node;
        node = cmp < 0 ? node.Left : node.Right;
    }
    return null;
}
```

### 3.3 Löschen (Delete)

Drei Fälle:

1. **Leaf** → einfach entfernen
2. **Ein Kind** → Kind hochziehen
3. **Zwei Kinder** → ersetze durch *In‑Order Successor* (kleinstes Element im rechten Teilbaum)

```csharp
BinaryTreeNode<T>? Delete(BinaryTreeNode<T>? node, T val)
{
    if (node == null) return null;
    int cmp = val.CompareTo(node.Value);
    if (cmp < 0)      node.Left  = Delete(node.Left,  val);
    else if (cmp > 0) node.Right = Delete(node.Right, val);
    else
    {
        if (node.Left == null)  return node.Right;
        if (node.Right == null) return node.Left;
        var succ = Min(node.Right)!;
        node.Value = succ.Value;
        node.Right = Delete(node.Right, succ.Value);
    }
    return node;
}
```

---

## 4 · Traversierung

| Name            | Reihenfolge             | Zweck                                   |
|-----------------|-------------------------|-----------------------------------------|
| **Pre‑Order**   | Node → L → R            | Serialisierung, Kopie                   |
| **In‑Order**    | L → Node → R            | Sortierte Ausgabe bei BST               |
| **Post‑Order**  | L → R → Node            | Löschen, Auswerten von Expression Trees |
| **Level‑Order** | Ebene für Ebene (Queue) | Breiten­suche, kürzeste Pfade           |

Beispiel **In‑Order** (sortiert):

```csharp
void InOrder(Node n)
{
    if (n == null) return;
    InOrder(n.Left);
    Console.Write($"{n.Value} ");
    InOrder(n.Right);
}
```

---

## 5 · Balancierung

### 5.1 Warum?

Die Höhe `h` bestimmt die Komplexität: _O(h)_. Idealerweise gilt  
`h ≈ log₂ n`; in einem degenerierten Baum jedoch `h ≈ n`.

### 5.2 Ansätze

1. **Rebuild** (Top‑Down)
    - Per In‑Order in Liste ➜ rekursiv „Middle‑Element“ wählen
    - Laufzeit: _O(n)_, einfacher Code
   ```csharp
   Node? BuildBalanced(List<T> arr, int lo, int hi) { … }
   ```
2. **Selbstbalancierende Bäume**
    - **AVL‑Tree**: Höhen­differenz ≤ 1 ➜ Rotationen bei Insert/Delete
    - **Rot‑Schwarz‑Tree**: Farbinvariante ➜ amortisiert schneller
    - Garantieren _O(log n)_ **während** der Operationen

> Für viele Lehrzwecke reicht der Rebuild‑Ansatz: schnell implementiert und demonstriert deutlich, wie sich ein
> balancierter Baum verhält.

---

## 6 · Komplexitäts­übersicht

| Operation         | Durchschnitt (bal.) | Worst‑Case (unbal.) |
|-------------------|---------------------|---------------------|
| Insert            | O(log n)            | O(n)                |
| Find              | O(log n)            | O(n)                |
| Delete            | O(log n)            | O(n)                |
| Traverse          | O(n)                | O(n)                |
| Balance (Rebuild) | O(n)                | O(n)                |

---

## 7 · TL;DR

- **Binary Tree** = max. 2 Children, keine Ordnung.
- **Binary Search Tree** = sortierter Binärbaum.
- **In‑Order** → sortierte Ausgabe.
- Balancieren hält Höhe gering → Performance stabil.
- AVL / Rot‑Schwarz liefern _O(log n)_ **während** Inserts/Löschungen.

