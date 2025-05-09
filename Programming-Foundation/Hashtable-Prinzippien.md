# Hash‑Tabellen – Prinzipien und Implementierung in C#

> *„Datenstrukturen fokussieren auf das **Wie**, Algorithmen auf das **Was**.“*  
> Dieses Dokument fasst die wichtigsten **Prinzipien von Hash‑Tabellen** zusammen und zeigt drei typische
> Kollisionsstrategien anhand von C#‑Beispielklassen.

---

## 1 | Motivation

Eine Hash‑Tabelle erlaubt es, Schlüssel ➞ Werte in _durchschnittlich_ **O(1)** Zeit abzulegen und nachzuschlagen.  
Typische Einsatzgebiete sind Symbol‑Tabellen von Compilern, Caches oder Index‑Strukturen in Datenbanken.

---

## 2 | Von Schlüssel zu Index

| Schritt               | Zweck                                                       |
|-----------------------|-------------------------------------------------------------|
| **Hashfunktion**      | Berechnet aus dem Schlüssel eine Ganzzahl (den *Hashcode*). |
| **Modular­er Abbild** | `index =                                                    |hash| % ARRAY_LÄNGE` verteilt Hashcodes auf die Buckets. |

### 2.1 Eigenschaften einer guten Hashfunktion

* Deterministisch & schnell
* Gleichmässige Verteilung („Uniformity“)
* Minimiert Kollisionen
* Verwendet _alle_ Schlüsselinformationen

```mermaid
flowchart LR
  K[🔑 Schlüssel] -->|Hashfunktion| H[⚙️ Hashcode]
  H -->|Modulo| I[📦 Bucket‑Index]
```

---

## 3 | Kollisionen & Lastfaktor

* **Kollision** = zwei unterschiedliche Schlüssel landen im selben Bucket.
* **Lastfaktor α = belegte Buckets / Array‑Länge**
    * Faustregel: α ≤ 0,7 hält Lookup‑Zeit kurz.
    * Bei Überschreitung wird die Tabelle auf die **nächste Primzahl ≥ 2·n** vergrössert.

---

## 4 | Strategien zur Kollisionsbehandlung

| Strategie            | Beispielklasse      | Prinzip                            | Einfügen                          | Suchen       | Entfernen   |
|----------------------|---------------------|------------------------------------|-----------------------------------|--------------|-------------|
| *Separate Chaining*  | `HashTableChaining` | Verlinkte Liste je Bucket          | O(1) am Listen‑Kopf               | O(1 + α)     | O(1 + α)    |
| *Lineares Sondieren* | `HashTableOpen`     | Freies Feld per +1 Probe           | O(1 / (1‑α))                      | O(1 / (1‑α)) | Lazy delete |
| *Doppeltes Hashing*  | `HashTableDouble`   | Zweite Hashfunktion = Schrittweite | wie oben, aber weniger Clustering | wie oben     | wie oben    |

### 4.1 Separate Chaining

```mermaid
flowchart LR
  subgraph Bucket‑Array
    B0[(0)]
    B1[(1)]
    B2[(2)]
  end
  K42[42] -->|hash=2| B2
  K19[19] -->|hash=2| B2
  B2 --> LL{{Linked List}}
  LL --> N1[(42 :"A")]
  LL --> N2[(19 :"B")]
```

### 4.2 Lineares Sondieren (Open Addressing)

```mermaid
flowchart LR
  T0[(0)]
  T1[(1)]
  T2[(2)]
  T3[(3)]
  K7[7] -->|hash=1| T1
  T1 --belegt--> probe
  probe -->|+1| T2
```

### 4.3 Doppeltes Hashing

```mermaid
flowchart LR
  style R fill:#fff
  K7[7] -->|h1=1| idx1[(Slot 1)]
  idx1 --belegt--> step
  step[step = h2(7)=3] --> idx2[(Slot 4)]
```

---

## 5 | Dynamisches **Resizing**

1. Prüfe `α` nach Einfügen.
2. Allokiere neues Array **grösser & prim**.
3. Rehash _alle_ bestehenden Einträge.

---

## 6 | Best Practices

* Nutze **Primezahlen** für Array‑Grössen.
* Halte `α ≤ 0,7`; triggere Resize in Power‑of‑Two‑Schritten.
* Wähle eine Hashfunktion, die Schlüsselcharakteristika abbildet.
* Vermeide Synchrone Nutzung ohne Locks – Implementierung ist *nicht* thread‑safe.
* Teste mit **≥ 1 000 000** zufälligen Schlüsseln, um Verteilung zu prüfen.

---

## 7 | Weiterführende Ressourcen

* _Introduction to Algorithms_, Cormen et al., Kapitel 11
* .NET‑Klasse [`System.Collections.Generic.Dictionary<TKey,TValue>`](https://learn.microsoft.com/dotnet)
* Implementierungsbeispiele in diesem Repository:
    * `HashTableChaining.cs`
    * `HashTableOpen.cs`
    * `HashTableDouble.cs`


