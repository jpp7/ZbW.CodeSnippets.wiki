# 📚 C# Sprachfeatures nach Version – Vollständig mit Beschreibung & Motivation

Dieses Dokument ist ein umfassendes Nachschlagewerk aller wichtigen **C#-Sprachfeatures**, geordnet nach Sprachversion.
Es enthält:

📝 Beschreibung – Was macht es und wie wirkt es sich aus?  
✅ Motivation – Warum wurde das Feature eingeführt?  
📌 Beispiel – Typischer C#-Code

---

## ✅ C# 1.0 (2002)

### 🔹 Klassen, Objekte, Methoden, Felder, `new`

📝 Beschreibung: Klassen kapseln Daten und Verhalten. Mit `new` erzeugt man eine neue Instanz. Methoden beschreiben das
Verhalten. Felder speichern Daten.

✅ Motivation: Grundlage für objektorientierte Programmierung

📌 Beispiel:

```csharp
class Auto
{
    // Feld
    private string _marke;

    // Konstruktor
    public Auto(string marke) => _marke = marke;

    // Methode
    public void Hupen() => Console.WriteLine($"{_marke} hupt!");

    // Verwendung
    public static void Demo()
    {
        var auto = new Auto("Volvo"); // new
        auto.Hupen();
    }
}
```

### 🔹 Zugriffsmodifizierer

📝 Beschreibung: Bestimmen, wer auf ein Feld oder eine Methode zugreifen darf (z. B. nur intern, innerhalb der Klasse
oder von außen).

✅ Motivation: Steuerung der Sichtbarkeit und Kapselung von Codebestandteilen

📌 Beispiel:

```csharp
public class Konto
{
    // public: von überall erreichbar
    public decimal Kontostand { get; private set; }

    // private: nur innerhalb der Klasse sichtbar
    private string _iban;

    // protected: in dieser und in abgeleiteten Klassen verfügbar
    protected void Protokolliere(string text) => Console.WriteLine(text);

    // internal: nur innerhalb derselben Assembly zugreifbar
    internal void LadeTestDaten() => Kontostand = 1000m;
}
```

### 🔹 Primitive Typen

📝 Beschreibung: Stellt grundlegende Datentypen wie Ganzzahlen, Gleitkommazahlen, Zeichen und Text bereit

✅ Motivation: Abbildung grundlegender Datenarten für Rechnen, Text, Wahrheitswerte

📌 Beispiel:

```csharp
int alter = 30;
double pi = 3.1415;
bool aktiv = true;
char buchstabe = 'A';
string begruessung = "Hallo Welt";
object beliebig = new { Id = 1 };
```

### 🔹 Arrays

📝 Beschreibung: Ein Container für Elemente eines Typs mit fester Länge

✅ Motivation: Speicherung und Zugriff auf mehrere gleichartige Werte

📌 Beispiel:

```csharp
// Deklaration und Initialisierung
int[] zahlen = { 1, 2, 3, 4 };

// Iteration
foreach (int z in zahlen)
    Console.WriteLine(z);
```

---

### 🔹 Klassen, Objekte, Methoden, Felder, `new`

📝 Beschreibung: Klassen kapseln Verhalten und Daten, `new` erstellt ein neues Objekt.

✅ Motivation: Grundlage für objektorientierte Programmierung

📌 Beispiel:

```csharp
class Auto
{
    // Feld
    private string _marke;

    // Konstruktor
    public Auto(string marke) => _marke = marke;

    // Methode
    public void Hupen() => Console.WriteLine($"{_marke} hupt!");

    // Verwendung
    public static void Demo()
    {
        var auto = new Auto("Volvo"); // new
        auto.Hupen();
    }
}
```

### 🔹 Zugriffsmodifizierer

`public`, `private`, `protected`, `internal`

📝 Beschreibung: Zugriffsmodifizierer ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
zugriffsmodifizierer verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
zugriffsmodifizierer.

📌 Beispiel:

```csharp
public class Konto
{
    // public: von überall erreichbar
    public decimal Kontostand { get; private set; }

    // private: nur innerhalb der Klasse sichtbar
    private string _iban;

    // protected: in dieser und in abgeleiteten Klassen verfügbar
    protected void Protokolliere(string text) => Console.WriteLine(text);

    // internal: nur innerhalb derselben Assembly zugreifbar
    internal void LadeTestDaten() => Kontostand = 1000m;
}
```

### 🔹 Primitive Typen

`int`, `float`, `double`, `char`, `bool`, `string`, `object`

📝 Beschreibung: Primitive Typen ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
primitive typen verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
primitive typen.

📌 Beispiel:

```csharp
int alter = 30;
double pi = 3.1415;
bool aktiv = true;
char buchstabe = 'A';
string begruessung = "Hallo Welt";
object beliebig = new { Id = 1 };
```

### 🔹 Arrays

```csharp
int[] zahlen = new int[] {1, 2, 3};
```

---

## ✅ C# 2.0 (2005)

📝 Beschreibung: Arrays ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für arrays
verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
arrays.

📌 Beispiel:

```csharp
// Deklaration und Initialisierung
int[] zahlen = { 1, 2, 3, 4 };

// Iteration
foreach (int z in zahlen)
    Console.WriteLine(z);
```

### 🔹 Nullable Value Types (`int?`)

📝 Beschreibung: Nullable Value Types (`int?`) ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das
typischerweise für nullable value types (`int?`) verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
nullable value types (`int?`).

📌 Beispiel:

```csharp
int? resultat = null;
if (int.TryParse("42", out int parsed))
    resultat = parsed;

Console.WriteLine(resultat ?? 0); // Fallback auf 0
```

### 🔹 `??` Operator

📝 Beschreibung: `??` Operator ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für `??`
operator verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei `??`
operator.

📌 Beispiel:

```csharp
string eingabe = null;
string name = eingabe ?? "(unbekannt)";
Console.WriteLine(name); // (unbekannt)
```

### 🔹 `yield return` / `yield break`

📝 Beschreibung: Methoden können sequentiell Daten liefern

✅ Motivation: Vereinfachung von Iterator-Implementierungen

📌 Beispiel:

```csharp
IEnumerable<int> Zahlen() {
    yield return 1;
    yield return 2;
    yield break;
}
```

---

## ✅ C# 3.0 (2007)

### 🔹 `var` – Typinferenz

📝 Beschreibung: `var` – Typinferenz ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
`var` – typinferenz verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`var` – typinferenz.

📌 Beispiel:

```csharp
var woche = new List<string> { "Mo", "Di", "Mi" }; // List<string>
woche.Add("Do");
```

### 🔹 Lambda-Ausdrücke

📝 Beschreibung: Kurzschreibweise für anonyme Methoden; kombiniert funktionalen Stil mit Delegates. Wird intensiv in
LINQ, Events und Callbacks genutzt.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
lambda-ausdrücke.

📌 Beispiel:

```csharp
// Liste aller Namen, die mit 'A' beginnen
var namen = new[] { "Anna", "Bob", "Anton" };
var aNamen = namen.Where(n => n.StartsWith('A'));
```

### 🔹 Objekt-Initialisierer

```csharp
var p = new Person { Name = "Lena" };
```

📝 Beschreibung: Objekt-Initialisierer ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
objekt-initialisierer verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
objekt-initialisierer.

📌 Beispiel:

```csharp
var auto = new Auto { Marke = "Volvo", Baujahr = 2024 };
```

### 🔹 Auto-Properties

```csharp
public string Vorname { get; set; }
```

📝 Beschreibung: Auto-Properties ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
auto-properties verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
auto-properties.

📌 Beispiel:

```csharp
public class Student
{
    public string Name { get; set; }
    public int Matrikel { get; set; }
}
```

### 🔹 Anonyme Typen

```csharp
var person = new { Name = "Max", Alter = 25 };
```

---

## ✅ C# 4.0 (2010)

📝 Beschreibung: Anonyme Typen ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für anonyme
typen verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
anonyme typen.

📌 Beispiel:

```csharp
var buch = new { Titel = "1984", Autor = "Orwell" };
Console.WriteLine(buch.Titel);
```

### 🔹 `dynamic`

📝 Beschreibung: `dynamic` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für `dynamic`
verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`dynamic`.

📌 Beispiel:

```csharp
dynamic x = "Hallo";
Console.WriteLine(x.Length);  // Laufzeitbindung
x = 5;
Console.WriteLine(x + 3);     // 8
```

### 🔹 Named & Optional Parameters

📌 Beispiel:

```csharp
void Log(string text, bool wichtig = false) =>
    Console.WriteLine(wichtig ? $"*** {text}" : text);

Log("Standard");
Log("Alert", wichtig: true);
```

---

## ✅ C# 5.0 (2012)

📝 Beschreibung: Named & Optional Parameters ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das
typischerweise für named & optional parameters verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
named & optional parameters.

### 🔹 `async` / `await`

---

## ✅ C# 6.0 (2015)

📝 Beschreibung: Ermöglicht die einfache, nicht-blockierende Ausführung von lang laufenden I/O‑ oder CPU‑gebundenen
Vorgängen. `async` markiert eine Methode als asynchron; `await` wartet nicht-blockierend auf den Abschluss eines `Task`.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`async` / `await`.

📌 Beispiel:

```csharp
// Asynchrone Methode, die Daten lädt ohne den UI-Thread zu blockieren
public async Task<string> LadeDatenAsync()
{
    using var client = new HttpClient();
    string json = await client.GetStringAsync("https://api.example.com/data"); // non-blocking
    return json;
}

// Aufruf
string result = await LadeDatenAsync();
```

### 🔹 Expression-bodied Members `=>`

📝 Beschreibung: Expression-bodied Members `=>` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das
typischerweise für expression-bodied members `=>` verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
expression-bodied members `=>`.

📌 Beispiel:

```csharp
public class Kreis(double r)
{
    public double Radius { get; init; } = r;
    public double Fläche => Math.PI * Radius * Radius; // nur Ausdruck
}
```

### 🔹 Null-conditional `?.`

📝 Beschreibung: Null-conditional `?.` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
null-conditional `?.` verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
null-conditional `?.`.

📌 Beispiel:

```csharp
string? input = null;
int? length = input?.Length; // null-safe, Ergebnis: null

input = "Hello";
length = input?.Length;      // 5
```

### 🔹 `nameof`, `string interpolation`, `using static`

📌 Beispiel:

```csharp
using static System.Math;

double radius = 3;
double area   = PI * Pow(radius, 2);

// string interpolation + nameof
Console.WriteLine($"{nameof(radius)} = {radius}, Fläche = {area}");
```

---

## ✅ C# 7.0 – 7.3 (2017)

📝 Beschreibung: `nameof`, `string interpolation`, `using static` ermöglicht eine spezifische Ausdrucksweise oder
Verhalten, das typischerweise für `nameof`, `string interpolation`, `using static` verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`nameof`, `string interpolation`, `using static`.

### 🔹 Inline `out`-Variablen

📝 Beschreibung: Inline `out`-Variablen ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
inline `out`-variablen verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
inline `out`-variablen.

📌 Beispiel:

```csharp
if (int.TryParse("123", out int number))
    Console.WriteLine($"Erfolgreich: {number}");
else
    Console.WriteLine("Ungültige Zahl");
```

### 🔹 Tupel & Dekonstruktion

📝 Beschreibung: Tupel & Dekonstruktion ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
tupel & dekonstruktion verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
tupel & dekonstruktion.

📌 Beispiel:

```csharp
(string vorname, string nachname) person = ("Anna", "Meier");

// Dekonstruktion
var (v, n) = person;
Console.WriteLine($"{v} {n}");
```

### 🔹 Pattern Matching: `is`, `switch`, `when`

📌 Beispiel:

```csharp
object value = 42;

switch (value)
{
    case int i when i > 40:
        Console.WriteLine("Große Zahl");
        break;
    case string s:
        Console.WriteLine($"String: {s}");
        break;
    default:
        Console.WriteLine("Unbekannt");
        break;
}
```

📝 Beschreibung: Pattern Matching: `is`, `switch`, `when` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das
typischerweise für pattern matching: `is`, `switch`, `when` verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
pattern matching: `is`, `switch`, `when`.

### 🔹 Lokale Funktionen

```csharp
int Addiere(int a, int b) {
    return a + b;

    int Verdoppeln(int x) => x * 2;
}
```

---

## ✅ C# 8.0 (2019)

📝 Beschreibung: Lokale Funktionen ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
lokale funktionen verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
lokale funktionen.

📌 Beispiel:

```csharp
int SummeBis(int n)
{
    // Lokale Hilfsfunktion
    int Add(int a, int b) => a + b;

    int sum = 0;
    for (int i = 1; i <= n; i++)
        sum = Add(sum, i);
    return sum;
}

Console.WriteLine(SummeBis(5)); // 15
```

### 🔹 Nullable Reference Types

📝 Beschreibung: Nullable Reference Types ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise
für nullable reference types verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
nullable reference types.

📌 Beispiel:

```csharp
#nullable enable
string? maybeNull = GetInput();

if (maybeNull is { Length: > 0 })
    Console.WriteLine(maybeNull.ToUpper());
else
    Console.WriteLine("Kein Text");

string GetInput() => null!;
```

### 🔹 `default!`

📝 Beschreibung: `default!` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für `default!`
verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`default!`.

📌 Beispiel:

```csharp
public class Artikel
{
    // Wird von z. B. einem ORM nachträglich gesetzt
    public string Titel { get; set; } = default!; // null-Warnung unterdrückt
}
```

### 🔹 `switch` Expressions

📝 Beschreibung: `switch` Expressions ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
`switch` expressions verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`switch` expressions.

📌 Beispiel:

```csharp
```csharp
// Klassischer switch in C# 1‑7
int tag = 2;
switch (tag)
{
    case 1:
        Console.WriteLine("Montag");
        break;
    case 2:
        Console.WriteLine("Dienstag");
        break;
    default:
        Console.WriteLine("Anderer Tag");
        break;
}
``` Expressions
```

### 🔹 Ranges und Indices

```csharp
var teil = namen[1..3];
```

---

## ✅ C# 9.0 (2020)

📝 Beschreibung: Ranges und Indices ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
ranges und indices verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
ranges und indices.

📌 Beispiel:

```csharp
string[] monate = { "Jan", "Feb", "Mär", "Apr", "Mai", "Jun" };
string[] fruehjahr = monate[2..5]; // Mär, Apr, Mai
Console.WriteLine(string.Join(", ", fruehjahr));
```

### 🔹 `record`

📝 Beschreibung: `record` ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für `record`
verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`record`.

📌 Beispiel:

```csharp
```csharp
// Ein unveränderliches Record für Personendaten
public record Person(string Vorname, string Nachname);

var p1 = new Person("Anna", "Meier");
var p2 = p1 with { Nachname = "Muster" }; // Kopie mit geändertem Feld

Console.WriteLine(p1); // Person { Vorname = Anna, Nachname = Meier }
Console.WriteLine(p2); // Person { Vorname = Anna, Nachname = Muster }
```

```

### 🔹 Init-only Setter  

📝 Beschreibung: Init-only Setter ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für init-only setter verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei init-only setter.

📌 Beispiel:
```csharp
public record Adresse
{
    public string Strasse { get; init; }
    public string Stadt   { get; init; }
}

// Verwendung
var adr = new Adresse { Strasse = "Hauptstr. 1", Stadt = "Bern" };
```

### 🔹 Mit Dekonstruktion überschreiben

```csharp
public record Person(string Vorname, string Nachname);
```

---

## ✅ C# 10.0 (2021)

📝 Beschreibung: Erlaubt Records oder beliebigen Typen ihr eigenes `Deconstruct`‑Verhalten zu definieren, damit
dekonstruierte Variablen genau die gewünschten Informationen liefern (z. B. zusammengesetzte oder berechnete Werte)
statt nur die Auto‑Property‑Reihenfolge.

✅ Motivation: Bietet Flexibilität bei der Pattern‑Matching‑Dekonstruktion: Man kann zusätzliche/alternative Komponenten
zurückgeben oder deren Reihenfolge anpassen, um den Code lesbarer zu machen.

📌 Beispiel:

```csharp
public record Person(string Vorname, string Nachname)
{
    // Benutzerdefiniert: Wir wollen einen zusammengesetzten Namen + Länge zurückgeben
    public void Deconstruct(out string fullName, out int length)
    {
        fullName = $"{Vorname} {Nachname}";
        length = fullName.Length;
    }
}

var person = new Person("Anna", "Muster");
var (name, len) = person; // Dekonstruktion nutzt den überschriebenen Deconstruct
Console.WriteLine($"{name} ({len})"); // Anna Muster (11)
```

### 🔹 Global Usings

📝 Beschreibung: Global Usings ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für global
usings verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
global usings.

📌 Beispiel:

```csharp
// In einer Datei GlobalUsings.cs
global using System.Net.Http;

// In anderen Dateien: HttpClient direkt nutzen
var client = new HttpClient();
```

### 🔹 File-scoped Namespaces

📝 Beschreibung: File-scoped Namespaces ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
file-scoped namespaces verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
file-scoped namespaces.

📌 Beispiel:

```csharp
namespace MeineApp;

class Program
{
    static void Main() => Console.WriteLine("Hallo");
}
```

### 🔹 Lambda mit natürlichen Rückgabetypen

```csharp
var mult = (int x, int y) => x * y;
```

---

## ✅ C# 11.0 (2022)

📝 Beschreibung: Seit C# 10 kann der Compiler den Delegate-Typ einer Lambda‑Expression ohne explizite Typangabe aus den
Parameter‑ und Rückgabetypen ableiten.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
lambda mit natürlichen rückgabetypen.

📌 Beispiel:

```csharp
// Lambda ohne expliziten Func<>-Delegaten – natürlicher Rückgabetyp 'int'
var quadriere = (int x) => x * x;
int result = quadriere(5);  // 25
```

### 🔹 `required`

📝 Beschreibung: Mit dem Modifier `required` (C# 11) erzwingt der Compiler, dass eine init‑only Property beim
Objektaufbau initialisiert wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`required`.

📌 Beispiel:

```csharp
public class Benutzer
{
    public required string Benutzername { get; init; }
    public required string PasswortHash { get; init; }
}

// korrekte Initialisierung
var user = new Benutzer
{
    Benutzername = "jdoe",
    PasswortHash = "abc123"
};
```

### 🔹 Raw String Literals

```csharp
string s = """ 
Zeile 1
Zeile 2 
""";
```

---

## ✅ C# 12.0 (2023)

📝 Beschreibung: Raw String Literals ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
raw string literals verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei raw
string literals.

📌 Beispiel:

```csharp
string json = """{
  "id": 1,
  "name": "Test"
}""";

Console.WriteLine(json);
```

### 🔹 Collection Expressions

```csharp
int[] zahlen = [1, 2, 3];
```

📝 Beschreibung: Collection Expressions ermöglicht eine spezifische Ausdrucksweise oder Verhalten, das typischerweise für
collection expressions verwendet wird.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
collection expressions.

📌 Beispiel:

```csharp
int[] zahlen = [1, 2, 3, 4];
var wochentage = ["Mo", "Di", "Mi"];
```

### 🔹 `ref readonly` Parameter in Lambdas

📝 Beschreibung: Erlaubt es, Referenz‑Parameter, die nur gelesen werden dürfen, in Lambda‑Ausdrücken zu verwenden (C#
12).

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
`ref readonly` parameter in lambdas.

📌 Beispiel:

```csharp
// Lambda, das zwei Ganzzahlen via ref readonly entgegennimmt
var sum = (ref readonly int a, ref readonly int b) => a + b;

int x = 4, y = 5;
int s = sum(ref x, ref y); // 9
```

### 🔹 Primary Constructors für alle Typen

---

## 🧠 Basisoperationen in C#

| Feature             | Beschreibung                                     | Beispiel                    |
|---------------------|--------------------------------------------------|-----------------------------|
| `new`               | Erstellt ein neues Objekt                        | `new Person()`              |
| `return`            | Gibt einen Wert zurück                           | `return 5;`                 |
| `ref`, `out`, `in`  | Übergabeparameter by-reference                   | `void Add(ref int x)`       |
| `this`              | Verweis auf aktuelles Objekt                     | `this.Name = name;`         |
| `base`              | Zugriff auf Basisklasse                          | `base.Methode();`           |
| `static`            | Klassengebundener Member (nicht instanzgebunden) | `public static int Zähler;` |
| `const`, `readonly` | Konstante Felder                                 | `const double Pi = 3.14;`   |

---

## 🧾 Fazit

C# ist heute eine vielseitige Sprache, die OOP, funktionale und asynchrone Programmierung kombiniert. Die Sprachfeatures
entwickeln sich mit Fokus auf:

- **Lesbarkeit**
- **Null-Sicherheit**
- **Performance**
- **Entwicklerproduktivität**

---

## 📚 Quellen

- [Microsoft C# What's New](https://learn.microsoft.com/dotnet/csharp/whats-new/)
- [Learn C#](https://learn.microsoft.com/dotnet/csharp/)
- [C# Feature Evolution](https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/introduction)

🛠️ Stand: Juni 2025

📝 Beschreibung: Seit C# 12 können Klassen und Strukturen einen Konstruktor direkt in der Typdeklaration definieren –
ähnlich wie bei records.

✅ Motivation: Dieses Feature wurde eingeführt, um Code effizienter, sicherer oder lesbarer zu machen – speziell bei
primary constructors für alle typen.

📌 Beispiel:

```csharp
public class Punkt(int x, int y)
{
    public int X => x;
    public int Y => y;
    public double Länge => Math.Sqrt(x * x + y * y);
}

var p = new Punkt(3, 4);
Console.WriteLine(p.Länge); // 5
```