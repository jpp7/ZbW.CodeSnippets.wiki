# 🌳 Huffman Tree – Datenkompression

Ein **Huffman-Tree** (Huffman-Baum) ist ein binärer Baum, der zur **verlustfreien Kompression** von Daten verwendet
wird. Das Prinzip: Häufig vorkommende Zeichen erhalten **kürzere Binärcodes**, seltene **längere**.

---

## 🧠 Grundidee

- Ziel: Minimale Gesamtlänge des kodierten Textes
- Vorgehen: Präfixfreie Codierung auf Basis der **Häufigkeit von Zeichen**

---

## 🔄 Aufbau

1. Zähle die Häufigkeit aller Zeichen
2. Erstelle Knoten für jedes Zeichen (mit Frequenz)
3. Kombiniere immer zwei kleinste Knoten zu einem neuen
4. Wiederhole, bis nur noch ein Wurzelknoten existiert
5. Weise Codes zu: links `0`, rechts `1`

---

## 📦 Beispiel

Text: `ABBC`  
Häufigkeit:

- A: 1
- B: 2
- C: 1

Baum:

```
       (4)
      /   \
    (2)   (2)
   /  \     \
 A    C     B
```

Resultierende Codes:

- A: `00`
- C: `01`
- B: `1`

---

## 🛠 C# Beispiel – Vereinfachte Huffman-Codierung

```csharp
public class HuffmanNode
{
    public char? Symbol;
    public int Frequency;
    public HuffmanNode? Left, Right;
}

public static HuffmanNode BuildTree(Dictionary<char, int> frequencies)
{
    var queue = new PriorityQueue<HuffmanNode, int>();

    foreach (var pair in frequencies)
        queue.Enqueue(new HuffmanNode { Symbol = pair.Key, Frequency = pair.Value }, pair.Value);

    while (queue.Count > 1)
    {
        var left = queue.Dequeue();
        var right = queue.Dequeue();

        var parent = new HuffmanNode
        {
            Frequency = left.Frequency + right.Frequency,
            Left = left,
            Right = right
        };
        queue.Enqueue(parent, parent.Frequency);
    }

    return queue.Dequeue(); // Root node
}

public static void PrintCodes(HuffmanNode node, string code = "")
{
    if (node.Symbol != null)
        Console.WriteLine($"{node.Symbol}: {code}");
    else
    {
        PrintCodes(node.Left!, code + "0");
        PrintCodes(node.Right!, code + "1");
    }
}
```

---

## 🧰 Verwendung

- Formate: ZIP, GZIP, PNG, MP3
- Compiler, Netzwerk, Datenübertragung
- Ideal für Texte mit häufig wiederholten Zeichen

---

## 📚 Weiterführend

- [Wikipedia: Huffman coding](https://en.wikipedia.org/wiki/Huffman_coding)
