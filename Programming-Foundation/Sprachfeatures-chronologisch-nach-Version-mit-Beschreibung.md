# C# Sprachfeatures 1.0 bis 12.0

## C# 1.0 – Die Anfänge (2002)

*Veröffentlicht mit .NET Framework 1.0 und Visual Studio .NET 2002*

**Überblick:** C# 1.0 wurde als „einfache, moderne, objektorientierte Sprache“ konzipiert und ähnelte in vieler Hinsicht
Java. Im Vergleich zu heutigen Versionen wirkte C# 1.0 aber spartanisch – es gab noch keine Generics, LINQ oder
asynchrone Sprachunterstützung. Dennoch legte C# 1.0 den Grundstein mit wichtigen Kernfeatures wie Klassen, Strukturen,
Interfaces, Delegates/Ereignisse, Eigenschaften und Ausnahmen. Diese Version etablierte die starke Typisierung,
automatische Speicherbereinigung (Garbage Collection) und ein einheitliches Typsystem mit Value- und Reference-Typen.

### Klassen, Strukturen und Interfaces

* 📝 **Beschreibung:** C# 1.0 bot die grundlegenden OOP-Bausteine: **Klassen** (Referenztypen mit Vererbung), *
  *Strukturen** (Werttypen) und **Interfaces** (Schnittstellen). Klassen unterstützen einfache Vererbung (eine
  Basisklasse) und polymorphe Methoden über `virtual`/`override`. Strukturen sind leichtgewichtige Werttypen, die auf
  dem Stack liegen können und keine Vererbung von anderen Strukturen erlauben (aber Interfaces implementieren dürfen).
  Interfaces definieren Methoden-/Eigenschaftssignaturen ohne Implementation, sodass Klassen und Strukturen multiple
  Interface-Vererbung nutzen können.
* ✅ **Motivation:** Diese Konzepte ermöglichen objektorientierte Programmierung in C#: Klassen kapseln Daten und
  Verhalten, Vererbung fördert Wiederverwendung, und Interfaces erlauben polymorphes Programmieren ohne gemeinsame
  Basisklasse. Strukturen wurden eingeführt, um effiziente Werttypen (z.B. für numerische Punkte, Koordinaten) ohne
  Heap-Allocation bereitzustellen – ähnlich wie primitive Datentypen, aber vom Entwickler definierbar. Dadurch erreicht
  C# von Anfang an eine Mischung aus Referenzsemantik (für komplexe Objekte) und Wertsemantik (für kleine Datenträger),
  was je nach Anwendungsfall Performance- und Speicher-Vorteile bietet.
* ⚠️ **Stolperfallen:** Anfänger müssen den **Unterschied zwischen Wert- und Referenztypen** verstehen. Bei Werttypen (
  Strukturen) erzeugt eine Zuweisung oder Parameterübergabe **eine Kopie** des Werts, Änderungen am Kopie-Objekt
  beeinflussen das Original nicht. Demgegenüber werden Referenztypen (Klasseninstanzen) via Referenz übergeben, sodass
  mehrere Variablen auf dasselbe Objekt zeigen – Änderungen über eine Referenz sind für alle sichtbar. Ein typischer
  Fehler ist, anzunehmen, dass `struct`-Instanzen wie Klassen funktionieren (was zu unerwarteten Kopien führen kann)
  oder umgekehrt, Referenztypen zu kopieren ohne ein neues Objekt zu instanziieren (was nur die Referenz kopiert, nicht
  das Objekt). Zudem kann eine Struktur nicht `null` sein (au sser als `Nullable<T>`), während Klassentypen `null` sein
  können – **Nullreferenzen** führten schon in C# 1.0 oft zu Laufzeitfehlern (NullReferenceException). Anders Hejlsberg
  nannte das Fehlen einer **Non-Null-Sicherheit** später einen der grö ssten Fehler im C# 1.0-Design (dies wurde erst
  mit **Nullable Reference Types** in C# 8 entschärft).
* 🎓 **Lehr-Hinweise:** Zur Veranschaulichung der Wert-/Referenzsemantik bietet sich ein Experiment an: Studierende
  lassen zwei Methoden eine Klasse bzw. eine Struktur bearbeiten und beobachten, wie Änderungen innerhalb der Methode
  das Original beeinflussen. Ein Diagramm mit Stack (für Werttypen) und Heap (für Referenzen) kann helfen, die
  Speicherplätze nachzuvollziehen. **Übungsidee:** Schreiben Sie eine kleine `Point`-Struktur mit X/Y-Koordinaten und
  eine `PointClass`-Klasse mit gleichen Feldern. Lassen Sie jeweils in einer Methode die Koordinate verändern und
  drucken Sie davor/danach den Wert im Aufrufer – so erkennen die Lernenden den Kopier-Effekt bei der Struktur.
* 📌 **Beispielcode (Klasse vs. Struktur):**

  ```csharp
  public struct PointStruct {
      public int X;
      public int Y;
  }
  public class PointClass {
      public int X;
      public int Y;
  }

  // Hilfsmethoden, die den X-Wert ändern
  static void ChangeStruct(PointStruct ps) {
      ps.X = 999;  // wirkt nur auf Kopie
  }
  static void ChangeClass(PointClass pc) {
      pc.X = 999;  // wirkt auf das übergebene Objekt
  }

  // Nutzung
  PointStruct a = new PointStruct { X = 5, Y = 5 };
  PointClass  b = new PointClass  { X = 5, Y = 5 };
  ChangeStruct(a);
  ChangeClass(b);
  Console.WriteLine(a.X); // 5  (unverändert, da Kopie geändert wurde)
  Console.WriteLine(b.X); // 999 (Originalobjekt wurde geändert)
  ```

### Eigenschaften (Properties)

* 📝 **Beschreibung:** **Eigenschaften** (`property`) sind syntaktischer Zucker für Getter/Setter-Methoden. Sie erlauben
  den Zugriff auf interne Felder einer Klasse über eine Feld-ähnliche Syntax, obwohl im Hintergrund Methoden aufgerufen
  werden. Eine Eigenschaft bündelt also einen Getter (zum Auslesen) und optional einen Setter (zum Zuweisen) unter einem
  Namen. Beispiel: `public int Alter { get; set; }` definiert eine ganzzahlige Property mit automatischen Getter/Setter.
  In C# 1.0 gab es **noch keine Auto-Properties**, d.h. man musste ein privates Feld anlegen und die Zugriffsmethoden
  von Hand schreiben:

  ```csharp
  private string _name;
  public string Name {
      get { return _name; }
      set { _name = value; }
  }
  ```

  Dieses Muster wurde in späteren Versionen (C# 3.0 und C# 6.0) mit Auto-Properties und Initializern stark vereinfacht,
  aber in 1.0 war es ein wesentliches Sprachfeature gegenüber z.B. Java, wo es solche Properties nicht gibt.
* ✅ **Motivation:** Properties verbessern **Kapselung und Lesbarkeit**. Anstatt direkt Felder öffentlich zu machen (was
  gegen Information Hiding verstö sst), kann man mit Properties kontrollierten Zugriff gewähren. Der Aufrufer kann
  `obj.Name = "Max";` schreiben, was wie eine Feldzuweisung aussieht, aber der Setter könnte intern Validierung
  durchführen oder andere Aktionen. Damit verbinden Eigenschaften die Einfachheit der Feldzugriffe mit der Flexibilität
  von Methoden. Au sserdem erleichtern Properties das Ändern der Implementierung später, ohne dass die aufrufende Syntax
  sich ändert.
* ⚠️ **Stolperfallen:** In C# 1.0 mussten Entwickler beim Implementieren darauf achten, keine Endlosschleife zu
  verursachen (z.B. im Getter versehentlich wieder `Name` aufrufen statt das Feld). Da automatische Properties fehlten,
  war der Boilerplate-Code fehleranfällig und mühsam. Ein Missverständnis ist bisweilen, dass Properties wie blo sse
  öffentliche Felder behandelt werden – tatsächlich können sie aufwändige Logik enthalten. Beispielsweise kann ein
  Getter bei jedem Zugriff etwas berechnen, was seitens des Aufrufers nicht offensichtlich ist. Lehrende sollten
  betonen, dass Properties **Methoden** sind – etwa indem man eine Ausgabe in den Getter/Setter-Code integriert, um
  Zugriffe zu visualisieren.
* 🎓 **Lehr-Hinweise:** Zeigen Sie zunächst manuell implementierte Properties (wie oben), um das Prinzip von
  Getter/Setter zu erläutern. Vergleichen Sie dies dann mit **öffentlichen Feldern**, um deutlich zu machen, warum
  Letztere problematisch sind (keine Kontrolle, keine Validierung). Eine gute Übung ist, eine Klasse `Konto` mit einer
  Eigenschaft `Kontostand` zu erstellen, die im Setter keinen negativen Wert zulässt – so verstehen die Lernenden den
  Mehrwert gegenüber einem direkten Feld. Anschlie ssend kann gezeigt werden, wie sich ab C# 3.0 derselbe Effekt mit
  weniger Code durch Auto-Properties erzielen lässt (in C# 1.0 muss man den längeren Weg noch kennen, um ihn
  wertzuschätzen).
* 📌 **Beispielcode:**

  ```csharp
  public class Person {
      private int _alter;
      public int Alter {
          get { return _alter; }
          set {
              if (value < 0) 
                  throw new ArgumentOutOfRangeException("Alter darf nicht negativ sein");
              _alter = value;
          }
      }
  }

  Person p = new Person();
  p.Alter = 30;
  Console.WriteLine(p.Alter);  // 30
  p.Alter = -5;               // wirft Ausnahme (Setter verhindert ungültigen Wert)
  ```

### Delegates und Ereignisse

* 📝 **Beschreibung:** **Delegates** sind typsichere Funktionszeiger – also Objekte, die eine Methode referenzieren. Ein
  Delegate-Typ deklariert den Methodensignatur-Kontrakt (Parameter und Rückgabetyp). In C# 1.0 definierte man z.B.
  `public delegate void AlarmHandler(object sender, EventArgs e);` und konnte dann Variablen dieses Typs verwenden, um
  Methoden mit passender Signatur zu speichern und aufzurufen. **Ereignisse (Events)** bauen auf Delegates auf: Ein
  `event` ist im Grunde ein spezielles Delegate-Feld, das multicasting unterstützt (d.h. mehrere Methoden können
  registriert werden). Das typische Muster: Eine Klasse deklariert ein Event vom Delegate-Typ, andere können mit `+=`
  Abonnement-Methoden anhängen, und die Klasse löst das Event aus, indem sie den Delegate aufruft. Beispiel:

  ```csharp
  // Delegate-Typ definieren
  public delegate void AlarmHandler(object sender, EventArgs e);

  public class Alarmanlage {
      public event AlarmHandler AlarmAusgeloest;  // Event basierend auf Delegate

      public void Ausloesen() {
          // alle Abonnenten aufrufen
          if (AlarmAusgeloest != null) {
              AlarmAusgeloest(this, EventArgs.Empty);
          }
      }
  }
  ```

  Hier können andere Objekte sich mit `anlage.AlarmAusgeloest += MeineReaktion;` registrieren. Delegates/Ereignisse
  ermöglichen das *Observer/Listener*-Muster auf Sprachebene. Im .NET-Framework wurden viele Ereignismodelle (GUI,
  Timer, etc.) darauf aufgebaut. C# 1.0 erforderte zum Anhängen `+=` und zum Entfernen `-=`, unterstützt durch
  Compiler-Sugar (im Hintergrund sind Events eine Kombination aus `add_AlarmAusgeloest`/`remove_AlarmAusgeloest`
  -Methoden).
* ✅ **Motivation:** Delegates und Events vereinfachen die Implementierung des Entwurfsmusters **Beobachter** (Observer)
  erheblich. Anders als in Sprachen ohne Delegates (z.B. Java zur damaligen Zeit, wo man Interfaces implementieren und
  Listener registrieren musste) konnte man in C# mit wenig Syntax Rückruffunktionen definieren. Das ermöglichte z.B.
  unkompliziertes Event-Handling in GUI-Anwendungen (Windows Forms nutzte Ereignisse für Button-Klicks usw.). *
  *Multicast-Delegates** erlauben eine Event-Benachrichtigung an mehrere Handler gleichzeitig – etwas, das in C# direkt
  unterstützt wurde (ein Delegate kann intern eine Aufrufliste haben). Dadurch war C# 1.0 besonders gut für **asynchrone
  Benachrichtigungen** und **Entkopplung** geeignet: der Sender kennt die Empfänger nicht, ruft aber alle registrierten
  Methoden auf.
* ⚠️ **Stolperfallen:** Ein häufiger Stolperstein ist das **Abbestellen von Events**: Wenn ein Objekt ein Event
  abonniert (`obj.Event += Handler`), sollte es bei Nichtgebrauch oder vor dem Löschen auch wieder mit `-=` entfernen.
  Geschieht dies nicht, bleibt ein Verweis im Delegate bestehen, was das Empfängerobjekt unnötig am Leben hält – es
  entsteht ein **Memory Leak**. Da der Event-Publisher eine Referenz auf den Subscriber hält, verhindert vergessene
  Abmeldung das Garbage Collecting des Subscribers. In längerlaufenden Anwendungen (z.B. WPF/WinForms) kann dies zu
  Speicherproblemen führen. Zudem sollte man beachten, dass das Auslösen eines Events (Multicast-Delegate) nur den
  Rückgabewert des **letzten** Handlers liefert – Events vom Typ `void` umgehen dieses Problem. Eine weitere
  Fehlerquelle war in C# 1.0 das Arbeiten mit **anonymen Methoden** – die gab es nämlich noch nicht! Man musste also
  immer eigene Methoden als Handler schreiben. Dadurch war der Code manchmal aufgebläht, bis C# 2.0 anonyme Methoden und
  später C# 3.0 Lambda-Ausdrücke brachten.
* 🎓 **Lehr-Hinweise:** Um Events zu vermitteln, kann man mit den Studierenden eine einfache **Ereigniskette**
  implementieren: z.B. eine Klasse `Timer` mit einem Event `Tick`. Eine andere Klasse (oder Main-Methode) registriert
  einen Handler, der bei jedem Tick eine Meldung ausgibt. So erleben sie das Pub/Sub-Prinzip in Aktion. Wichtig: Zeigen
  Sie, wie man mit `-=` wieder abmeldet, und erklären Sie das Problem der Speicherleckage anhand eines
  Subscriber-Objekts, das ansonsten nie vom GC gesammelt wird. Eine Visualisierung der Aufruferkette (Publisher ruft
  Delegates der Subscriber) kann hilfreich sein. Auch die Begriffe **Sender** (üblich `object sender`) und **EventArgs
  ** (für zusätzliche Daten) sollten erläutert werden, da dieses Muster in .NET durchgängig genutzt wird.
* 📌 **Beispielcode (Event-Nutzung):**

  ```csharp
  // Delegate-Typ für das Event definieren
  public delegate void TickHandler(object sender, EventArgs e);

  public class Timer {
      public event TickHandler Tick;  // Event-Definition

      public void OnTick() {
          Tick?.Invoke(this, EventArgs.Empty);
          // Alternative: if (Tick != null) Tick(this, EventArgs.Empty);
      }
  }

  // Verwendung:
  Timer t = new Timer();
  t.Tick += (s, args) => Console.WriteLine("Tick empfangen!"); 
  // Anonyme Methode (Lambda) als Event-Handler (ab C# 3.0, in 1.0 müsste hier eine benannte Methode stehen)

  t.OnTick();  // Löst Event aus -> Console: "Tick empfangen!"
  t.Tick -= null; // (immer vom Event abmelden, hier nur Demo – null zeigt keine Wirkung)
  ```

  *Kommentare:* Im obigen Code wird `Tick?.Invoke(...);` verwendet – dieser Null-Conditional-Operator ist eigentlich
  erst ab C# 6.0 verfügbar. In C# 1.0 hätte man `if (Tick != null) Tick(...);` geschrieben. Das Lambda als Handler ist
  ebenfalls moderner Syntaxzucker (C# 3.0). Für Lehre kann man es dennoch zeigen und darauf hinweisen, dass ältere
  C#-Versionen expliziter waren. Wichtig ist, das Konzept zu verstehen: Die `Timer`-Klasse wei ss nicht, was beim Tick
  passiert – sie ruft nur alle registrierten Methoden auf.

### Ausnahmebehandlung (Exceptions)

* 📝 **Beschreibung:** C# 1.0 führte ein strukturiertes **Exception-Handling** ein, ähnlich Java: Das Werfen und
  Auffangen von **Ausnahmen** steuert den Fehlerfluss. Mit dem Keyword `throw` wird ein Exception-Objekt (Unterklasse
  von `System.Exception`) geworfen, z.B. `throw new InvalidOperationException("Fehler");`. Fehler können mit
  `try { ... } catch (Exception ex) { ... } finally { ... }` abgefangen werden. Der `try`-Block umschlie sst Code, der
  Exceptions auslösen könnte. `catch`-Blöcke fangen bestimmte Exception-Typen ab (z.B.
  `catch (ArgumentNullException ex)`), und das optionale `finally` wird *immer* ausgeführt – ob Exception oder nicht –
  etwa um Ressourcen freizugeben. C# 1.0 legte fest, dass jede geworfene Ausnahme ein Objekt sein muss, das von
  `System.Exception` erbt. Dadurch wird zur Laufzeit erzwungen, dass man keine beliebigen Typen als Fehler „durch die
  Gegend werfen“ kann (anders als z.B. in C++).
* ✅ **Motivation:** Ziel der Ausnahmebehandlung ist es, einen **sauberen, objektorientierten** Mechanismus für
  Fehlerfälle zu bieten, statt mit Rückgabewerten oder Fehlercodes zu arbeiten. Ausnahmen trennen den regulären
  Kontrollfluss vom Fehlerpfad: Der Code wird übersichtlicher, weil Fehler nicht ständig geprüft werden müssen, sondern
  bei Bedarf eine Exception „nach oben“ fliegt. Zudem erzwingt C# Typsicherheit: Nur Exception-Objekte können geworfen
  werden, was einheitliche Infos (Fehlermeldung, Stacktrace) ermöglicht. Die `finally`-Klausel erleichtert
  Ressourcenmanagement, indem Entwickler garantieren können, dass z.B. Dateien oder Locks auch bei Fehlern geschlossen
  werden – ein Konzept, das eng mit der Garbage Collection zusammenwirkt (da GC alleine nicht für
  Nicht-Speicher-Ressourcen verantwortlich ist).
* ⚠️ **Stolperfallen:** Ein häufiger Fehler ist, **Exceptions zu fangen und zu ignorieren** (leerer `catch`-Block) – das
  unterdrückt den Fehler und erschwert die Fehlersuche. Auch sollte man nicht zu allgemeine Exceptions fangen (z.B.
  `catch (Exception) { ... }`), da dies auch unerwartete Fehler abdeckt, die man vielleicht nicht vernünftig behandeln
  kann. In C# 1.0 gab es zudem keine speziellen **Exception-Filter** (diese kamen erst in C# 6.0), daher musste man
  manche Fehlerbehandlungen umständlicher machen (z.B. Exception-Typ prüfen im Catch und ggf. rethrow). Apropos
  *rethrow*: Ein Pitfall ist, eine gefangene Exception mit `throw ex;` erneut zu werfen – besser ist `throw;` ohne
  Parameter, da sonst der Stacktrace verloren geht. Lehrend sollte man diese Unterschiede betonen. Schlie sslich ist *
  *Performance** ein Aspekt: Exceptions sind für echte Fehler gedacht, nicht für normale Kontrollflussabweigungen. In
  .NET sind sie vergleichsweise teuer; daher gilt die Regel: *Exceptions nur in Ausnahmefällen!*
* 🎓 **Lehr-Hinweise:** Lassen Sie die Studierenden eine einfache Methode schreiben, die z.B. Division durch Null
  behandelt. Zeigen Sie zuerst eine Variante mit Rückgabecode (etwa `int? Divide(int a, int b)` gibt null zurück bei
  Fehler) und dann mit Exceptions. Diskutieren Sie Vor- und Nachteile. Eine Visualisierung der Sprungweite einer
  Exception (sie durchläuft Call-Stack, bis ein passender Catch gefunden ist) hilft beim Verständnis. **Übung:**
  Schreiben Sie eine Funktion `Berechne(int[] zahlen)`, die bei bestimmten Eingaben eine selbst definierte Exception
  wirft (z.B. `NegativeNumberException`), fangen Sie diese im Main und geben Sie eine Fehlermeldung aus. So lernen
  Studierende, eigene Exception-Klassen (abgeleitet von Exception) zu erstellen und zu verwenden.
* 📌 **Beispielcode:**

  ```csharp
  static int Teile(int x, int y) {
      if (y == 0)
          throw new DivideByZeroException("Teilen durch 0 nicht erlaubt");
      return x / y;
  }

  try {
      int resultat = Teile(10, 0);
      Console.WriteLine($"Ergebnis: {resultat}");
  } catch (DivideByZeroException ex) {
      Console.WriteLine($"Fehler: {ex.Message}");
  } finally {
      Console.WriteLine("Berechnung abgeschlossen (Cleanup in finally).");
  }
  ```

  *Erläuterung:* Hier wird im Fehlerfall eine Ausnahme geworfen. Der `catch` fängt genau diese Art von Fehler ab und
  gibt die Meldung aus. Im `finally`-Block könnte man z.B. aufräumen (hier nur Demonstration durch eine Meldung). Dieses
  Muster zeigt, wie Exceptions den normalen Ablauf (Ergebnis ausgeben) unterbrechen. Hinweis: Die Klasse
  `DivideByZeroException` existiert in .NET als vordefinierte Exception.

### Ressourcenmanagement und `using`-Statement

* 📝 **Beschreibung:** Obwohl die Garbage Collection den Speicher bereinigt, müssen andere Ressourcen (Dateien,
  Netzwerkverbindungen, etc.) vom Entwickler freigegeben werden. C# 1.0 führte das `using`-Statement ein, um *
  *IDisposable**-Objekte bequem zu disposen. Eine Klasse kann das Interface `IDisposable` implementieren und in der
  `Dispose()`-Methode Aufräumcode bereitstellen. Das `using`-Statement wird dann so genutzt:

  ```csharp
  using (FileStream fs = new FileStream("test.txt", FileMode.Open)) {
      // im Block mit fs arbeiten
  }  // am Blockende wird fs.Dispose() automatisch aufgerufen
  ```

  Dabei garantiert der Compiler, dass auch bei Exceptions im Block der `Dispose()`-Aufruf im Hintergrund in einen
  `finally`-Block gestellt wird. Das vereinfacht Muster wie „open file -> use it -> ensure close file“. C# 1.0 hatte
  noch keine *using declarations* (die kamen erst in C# 8.0), sondern nur das blockbasierte `using (...) { ... }`.
* ✅ **Motivation:** Das `using`-Statement adressiert die Notwendigkeit, **deterministisches Aufräumen** durchzuführen.
  Garbage Collection kümmert sich nur um Speicher, nicht um z.B. offene Datei-Handles oder GDI-Ressourcen. Ohne `using`
  musste man überall try-finally schreiben, um im Finally `Dispose()` aufzurufen – fehleranfällig und repetitiv. `using`
  ist also ein **Sicherheitsschalter**, der sicherstellt, dass Ressourcen rechtzeitig freigegeben werden (z.B. wird eine
  Datei nicht bis zum GC-Lauf offen gehalten). Gleichzeitig verbessert es die **Lesbarkeit**, weil klar erkennbar ist,
  wann eine Ressource nur in einem bestimmten Scope gebraucht wird.
* ⚠️ **Stolperfallen:** Wichtig ist, dass das Objekt innerhalb des `using`-Blocks nicht au sserhalb verwendet wird –
  nach dem Block ist es disposed und weitere Zugriffe können Fehler werfen. Anfänger könnten versucht sein, die Referenz
  nach dem Block noch zu nutzen (was zu `ObjectDisposedException` führt). Zudem **darf im `using`-Header keine
  Null-Referenz** stehen – ist die Variable null, gibt es nichts zu disposen, aber das Konstrukt erwartet ein gültiges
  Objekt (man sollte also das Objekt vor `using` erstellen oder prüfen). Ein weiterer Punkt: Man sollte *alle*
  IDisposable-Objekte in using verwenden oder zumindest Dispose manuell aufrufen. Im .NET-Framework gab/gibt es Klassen,
  die zwar Dispose implementieren, wo es aber nicht offensichtlich ist (z.B. `System.Drawing.Bitmap`) – hier müssen
  Entwickler sensibilisiert werden, um Ressourcenlecks zu vermeiden.
* 🎓 **Lehr-Hinweise:** Demonstrieren Sie `using` am besten mit Datei- oder Stream-Operationen. Lassen Sie z.B. innerhalb
  eines using-Blocks eine Datei schreiben und erklären Sie, dass am Blockende automatisch `Close()`/`Dispose()`
  passiert. Eine gute Übung: ohne `using` dasselbe mit try-finally umsetzen, damit die Studierenden den von `using`
  generierten Code verstehen. Au sserdem kann man mit einem kleinen Experiment zeigen, dass nach dem Block die Ressource
  unzugänglich ist (Versuch, auf das geschlossene FileStream zu schreiben).
* 📌 **Beispielcode:**

  ```csharp
  // Datei schreiben mit using
  using (StreamWriter sw = new StreamWriter("demo.txt")) {
      sw.WriteLine("Hallo Welt");
  }  // <-- sw.Dispose() wird hier automatisch aufgerufen

  // Äquivalenter Code ohne 'using':
  StreamWriter sw2 = new StreamWriter("demo.txt");
  try {
      sw2.WriteLine("Hallo Welt");
  } finally {
      if (sw2 != null) sw2.Dispose();
  }
  ```

  Dieses Beispiel zeigt, wie viel knapper `using` ist. Im zweiten Teil sieht man den `finally`-Block, den der Entwickler
  von Hand schreiben müsste – `using` erledigt das automatisch und fehlerfrei. Hinweis: In neueren C#-Versionen (C# 8+)
  gibt es die Kurzschreibweise `using var sw = ...;` ohne Block, was noch eleganter ist, aber das Prinzip bleibt gleich.
  Schüler\*innen sollten verstehen, dass `using` nichts Magisches macht, sondern vom Compiler in einen Try-Finally
  umgewandelt wird.

<br>

## C# 2.0 – Generics, Iterators und mehr (2005)

*Wichtige Sprachversion mit .NET Framework 2.0 und Visual Studio 2005*

**Überblick:** C# 2.0 markierte einen gro ssen Sprung in der Sprachentwicklung. Es wurden **Generics** eingeführt – ein
Feature, das Typen parametrisierbar macht und für Typsicherheit in Sammlungen sorgt. Zudem kamen **anonyme Methoden** (
als Vorläufer der Lambda-Ausdrücke), **Iteratoren** mittels `yield` für einfache Enumerationen, **Nullable Value Types
** (`int?`), **Partial**-Typen zur Aufteilung von Klassen sowie viele kleinere Verbesserungen (z.B. separate
Getter/Setter-Zugriffsrechte, `static` Klassen, Delegate-Type Inferenz). Diese Neuerungen machten C# deutlich
ausdrucksstärker und leistungsfähiger. Insbesondere **Generics** gelten als das mächtigste Feature von C# 2.0 und
brachten das Typsystem auf eine neue Stufe.

### Generische Typen und Methoden (Generics)

* 📝 **Beschreibung:** **Generics** erlauben die Definition von Klassen, Strukturen, Schnittstellen und Methoden mit *
  *Typparametern**. Statt für jeden Datentyp eigene Klassen zu schreiben (z.B. `ListInt`, `ListString`), kann man eine *
  *generische Klasse** `List<T>` definieren, wobei `T` ein Platzhalter für den später einzusetzenden Typ ist. Bei der
  Verwendung wird dann ein konkreter Typ angegeben, z.B. `List<string>` oder `List<int>`. Innerhalb der generischen
  Klasse verhält sich `T` wie ein Typ, sodass man z.B. ein Array vom Typ `T[]` anlegen oder Parameter vom Typ `T`
  entgegennehmen kann. Das gilt ebenso für generische **Methoden** (`void PrintArray<T>(T[] array) { ... }`). Wichtig:
  In .NET werden für Referenztypen die Implementierungen **wiederverwendet**, für Werttypen jedoch je Type eine eigene
  Maschinencode-Instanz erzeugt – der JIT kompiliert also z.B. `List<int>` getrennt von `List<double>`, um die
  jeweiligen Werttypen effizient zu handhaben. Generics wirken zur Compile-Zeit: Der Compiler prüft die
  Typverträglichkeit und ermöglicht *ohne* Casts auf Objekt zu arbeiten.
* ✅ **Motivation:** Vor Generics arbeiteten .NET-Entwickler oft mit der Klasse `ArrayList` oder `Hashtable`, die
  `object` speicherte. Das bedeutete, dass Werttypen **geboxt** werden mussten (z.B. int zu object) und beim Auslesen
  wieder **unboxing** nötig war, was Laufzeitkosten und mögliche InvalidCast-Fehler brachte. Generics lösen dieses
  Problem: Man erhält **Typsicherheit zur Compilezeit** und vermeidet Boxing. Das erhöht die Performance und verhindert
  viele Laufzeitfehler. Beispielsweise kann eine `List<string>` nur Strings enthalten – der Versuch, etwas Anderes
  hinzuzufügen, wird vom Compiler geblockt. Zudem fördert es **Code-Wiederverwendung**: Datenstrukturen oder
  Algorithmen (wie Sortierfunktionen) müssen nicht für jeden Typ neu geschrieben werden, sondern einmal generisch
  implementiert und mit verschiedenen Typargumenten genutzt werden. Kurz: Generics machen den Code sicherer, schneller
  und eleganter. Sie waren auch eine Antwort auf Java’s Generics (eingeführt 2004), jedoch sind .NET-Generics *reif* (
  zur Laufzeit existieren die konkreten Typen), was bessere Performance bietet als Java’s Erasure-Modell.
* ⚠️ **Stolperfallen:** Anfangs tun sich viele mit der Syntax und Konzeption schwer. Ein typisches Missverständnis: *
  *Generics sind keine Templates wie in C++** – man kann z.B. nicht einfach mit generischen Typparametern arithmetische
  Operationen durchführen (bis C# 11 fehlte etwa die Möglichkeit `T+T` zu nutzen, au sser man schränkte T über
  Interfaces ein). C# 2.0 erlaubte zwar **Constraints** (Einschränkungen) wie `where T : struct` oder
  `where T : IComparable`, aber es gab keine Möglichkeit, z.B. „T unterstützt + Operator“ auszudrücken (sowas kam erst
  mit statischen Interfaces in C# 11 generische Mathematik). Weitere Stolperfallen: **Boxing von Werttypen** geschieht
  zwar weniger, aber wenn man z.B. ein generisches Interface ohne Constraints wie `IComparable` verwendet, kann es
  intern doch zu Boxing kommen, wenn T ein Werttyp ist und in ein `object` konvertiert wird. Au sserdem kann man keine
  Generics mit **Primitivtypen-Ersatz** nutzen (z.B. kein `List<void>` – unsinnig; oder kein generischer Array-Typ ohne
  Referenz). In C# 2.0 fehlte auch die Möglichkeit, **generische Typen in Attributen** zu verwenden (Attributklassen
  konnten nicht generisch sein – das wurde erst in C# 11 gelöst). Entwickler sollten auch auf **Typinflation** achten:
  zu viele Spezialisierungen können theoretisch zu grö sserem IL führen, aber in der Praxis ist das selten
  problematisch.
* 🎓 **Lehr-Hinweise:** Der Mehrwert von Generics lässt sich am besten durch Vergleich demonstrieren: Schreiben Sie mit
  den Lernenden eine Klasse `KisteObjekt`, die ein `object` enthält (also unspezifisch, analog zu einer vor-generischen
  Liste), und zeigen Sie, dass man dort *alles* reinpacken kann, aber beim Herausnehmen casten muss – was zu
  Fehlerquellen führt. Dann definieren Sie eine generische `Kiste<T>` mit demselben Zweck. Plötzlich ist `Kiste<int>`
  streng auf int fixiert; ein Cast entfällt. Eine Übung: Implementieren Sie eine generische Methode
  `T Max<T>(T a, T b)`, die das grö ssere von zwei Objekten zurückgibt, und nutzen Sie dafür Constraint
  `where T : IComparable<T>` um das Vergleichs-Interface zu verlangen. So sehen die Studierenden Generics in Verbindung
  mit Constraints. Auch das Thema **Boxing/Unboxing** kann man mit einem einfachen Benchmark vergleichen: 1 Mio.
  Zugriffe auf eine `ArrayList` mit int vs. 1 Mio. Zugriffe auf `List<int>` – der Zeitunterschied macht Eindruck.
* 📌 **Beispielcode:**

  ```csharp
  // Ohne Generics (C# 1.x):
  ArrayList list = new ArrayList();
  list.Add("Hallo");
  list.Add(42);
  foreach (object o in list) {
      string s = (string)o; // InvalidCastException, wenn o kein string ist
  }

  // Mit Generics (C# 2.0):
  List<string> liste = new List<string>();
  liste.Add("Hallo");
  // liste.Add(42);  // Compiler-Fehler! 42 ist kein string
  foreach (string s in liste) {
      // Kein Cast nötig, s ist direkt string
      Console.WriteLine(s.ToUpper());
  }
  ```

  *Kommentar:* Im ersten Fall kann `list` heterogene Typen aufnehmen (hier versehentlich ein int in eine String-Liste) –
  der Fehler wird erst zur Laufzeit sichtbar (InvalidCast). Im generischen Fall verhindert der Compiler das Hinzufügen
  inkompatibler Typen. Dies zeigt die **Typsicherheit** von Generics. Zudem entfallen Casts beim Auslesen, was den Code
  sicherer und lesbarer macht. Im Hintergrund erstellt .NET für `List<string>` und `List<int>` getrennte
  Implementierungen, vermeidet aber Code-Duplizierung für Referenztypen – ein fortgeschrittenes Detail, das aber
  erklärt, warum Generics sowohl sicher als auch performant sind.

### Iteratoren und `yield`

* 📝 **Beschreibung:** C# 2.0 führte **Iteratoren** als Sprachfeature ein, erkennbar am `yield return` und `yield break`.
  Damit kann man auf einfache Weise benutzerdefinierte Sequenzen (Aufzählungen) erstellen, ohne den gesamten
  Enumerator-Mechanismus von Hand zu schreiben. Beispielsweise:

  ```csharp
  IEnumerable<int> GeradeZahlen(int bis) {
      for (int i = 0; i <= bis; i++) {
          if (i % 2 == 0) 
              yield return i;
      }
      // Am Ende optional: yield break;
  }
  ```

  Diese Methode liefert ein `IEnumerable<int>` zurück, obwohl kein explizites `IEnumerator`-Objekt erzeugt wurde. Der
  Compiler transformiert solch eine Methode mit `yield` in einen automatsich generierten Iterator-Klassenzustand (einen
  **State Machine**), der das `IEnumerator`-Interface implementiert. Jedes `yield return` gibt dem Aufrufer einen Wert
  und pausiert die Ausführung der Iterator-Methode bis zum nächsten MoveNext-Aufruf. `yield break` kann verwendet
  werden, um die Sequenz vorzeitig zu beenden. Durch Iteratoren kann man z.B. lazy (auf Anforderung) Sequenzen erzeugen.
* ✅ **Motivation:** Vor C# 2.0 musste man, um ein benutzerdefiniertes Iterable zu bauen, eine innere Klasse schreiben,
  die `IEnumerator` implementiert, mit Feldern für den aktuellen Index etc. Das war umständlich und fehleranfällig. Mit
  `yield` verkürzt C# diesen Vorgang dramatisch – man schreibt fokussiert nur die Logik der Folge, und der Compiler
  generiert das nötige „Drumherum“ (Klasse, Zustand, MoveNext/Current). Das fördert **Iterierbarkeit** in eigenen
  Klassen, weil die Einstiegshürde sinkt. Zudem macht `yield` Code **lesbarer**: die Logik einer Sequenz kann linear im
  Codefluss beschrieben werden, statt über einen komplexen Enumerator. Iterators trugen auch zur **Performance** bei,
  weil sie **Deferred Execution** unterstützen – Elemente werden erst berechnet, wenn sie gebraucht werden (Stichwort
  LINQ, was in C# 3.0 kam, aber auf yield-basierten Iteratoren aufbaut). Insgesamt hat dieses Feature die Art und Weise
  revolutioniert, wie .NET-Entwickler Schleifen und Aufzählungen implementieren: vom expliziten Entwurfsmuster zum
  Sprachkonstrukt.
* ⚠️ **Stolperfallen:** Obwohl `yield` sehr komfortabel ist, muss man die entstehende „Magie“ verstehen. Der generierte
  Iterator behält zwischen Aufrufen seinen Zustand. Achtung: **Lokale Variablen** innerhalb der Iterator-Methode werden
  Teil des Zustandsobjekts – sie überleben zwischen den `yield`-Aufrufen. Das kann zu subtilen Fehlern führen, etwa wenn
  eine Methode sowohl einen Iterator liefert als auch Nebeneffekte hat. Man sollte Iteratormethoden möglichst **ohne
  Seiteneffekte** gestalten. Zudem darf `yield return` nur in bestimmten Kontexten stehen (innerhalb von Methoden oder
  gettern, die ein passendes Rückgabeinterface haben). Ein Sonderfall: In einem `try`-Block, der ein `yield return`
  enthält, ist ein `finally`-Block erlaubt, aber dessen Ausführung erfolgt beim vollständigen Verwerfen des Iterators (
  z.B. wenn die Aufzählung abgebrochen wird). Dadurch kann es verwirren, wann Finally-Code ausgeführt wird. Lehrende
  sollten auch darauf hinweisen, dass bei **nicht vollständiger Iteration** einer Sequenz das `finally` u.U. nicht
  sofort läuft (sondern erst bei Garbage Collection des Iterators oder explizitem Dispose). In C# 1.x musste man bei
  manuellem Enumerator im `finally` das Dispose des Enumerators sicherstellen – in C# 1.2 wurde übrigens der Compiler
  dahingehend geändert, im `foreach` automatisch `Dispose()` aufzurufen. Mit yield übernimmt das der Compiler für uns.
* 🎓 **Lehr-Hinweise:** Ein anschauliches Beispiel ist die Implementierung einer Fibonacci-Folge mit `yield`: Studierende
  können eine Methode schreiben, die unendlich die Fibonacci-Zahlen generiert (`while(true) yield return a; ...`). Dann
  kann man demonstrieren, wie man via `foreach(var n in Fibonacci())` die ersten x Zahlen nimmt und dann abbricht – so
  sehen sie, dass die Berechnung tatsächlich lazy passiert und nach dem Abbruch eingestellt wird. Eine andere Übung:
  Schreiben Sie eine Methode, die alle Dateien in einem Verzeichnisbaum via Iterator durchläuft (rekursiv mit
  `yield return`/`yield break`), im Vergleich zu einer Version, die vielleicht eine List sammelt und zurückgibt. Die
  Iterator-Version wird effizienter sein, weil keine vollständige Liste im Speicher gehalten wird.
* 📌 **Beispielcode:**

  ```csharp
  // Iterator: Liefert n Fibonacci-Zahlen
  IEnumerable<int> Fibonacci(int n) {
      int a = 0, b = 1;
      for(int i = 0; i < n; i++) {
          yield return a;
          int temp = a + b;
          a = b;
          b = temp;
      }
      // (kein yield break nötig, Methode endet regulär)
  }

  // Nutzung des Iterators:
  foreach(int fib in Fibonacci(5)) {
      Console.Write(fib + " ");  // Ausgabe: 0 1 1 2 3 
  }
  ```

  *Erläuterung:* Hier sorgt `yield return` dafür, dass bei jedem Durchlauf der Schleife der nächste Fibonacci-Wert
  ausgegeben wird, dann pausiert die Methode. Beim nächsten `MoveNext()` (durch den `foreach` intern aufgerufen) läuft
  die Methode weiter. Nach 5 Zahlen endet die Schleife. Ohne Iteratoren müsste man eine separate `IEnumerator<int>`
  -Klasse bauen, was deutlich mehr Code wäre. Der Code illustriert auch die **Lazy Evaluation**: Würde man die Schleife
  auf bspw. 10000 erhöhen, würden die Werte erst bei Bedarf generiert, nicht auf einmal. Dieses Muster bildet die
  Grundlage für viele LINQ-Operatoren später.

### Anonyme Methoden

* 📝 **Beschreibung:** Vorläufer der Lambda-Expressions waren in C# 2.0 die **anonymen Methoden**. Mit dem Keyword
  `delegate` konnte man direkt beim Zuweisen zu einem Delegate eine Inline-Methode angeben, anstatt eine separate
  benannte Methode zu definieren. Beispiel:

  ```csharp
  Action<string> begruesse = delegate(string name) {
      Console.WriteLine("Hallo, " + name);
  };
  begruesse("Lisa");  // Aufruf der anonymen Methode
  ```

  Hier wird einer `Action<string>` (ein vordefinierter Delegate-Typ für Methoden ohne Rückgabewert mit einem
  string-Parameter) eine Methode zugewiesen, die keinen Namen hat. Anonyme Methoden können auf Variablen des umschlie
  ssenden Scopes zugreifen (**Closure** bilden). Allerdings war die Syntax noch etwas verboser als die später
  eingeführten Lambda-Ausdrücke.
* ✅ **Motivation:** Anonyme Methoden vereinfachten den Umgang mit Delegates und Events enorm. In C# 1.0 musste man immer
  eigene Methoden definieren, um z.B. Event-Handler bereitzustellen, was zu „Methodenflut“ führen konnte, wenn Handler
  nur einmal verwendet wurden. Mit anonymen Methoden konnte man **Inline-Callbacks** schreiben, also z.B. einen
  Button-Click-Eventhandler direkt dort definieren, wo man ihn zuweist. Das erhöhte die **Lesbarkeit** (der Code steht
  an Ort und Stelle) und **Förderte funktionalen Programmierstil**, da man Funktionen als erstklassige Objekte
  behandelt. Zudem bereiteten anonyme Methoden den Weg für die noch kürzere Lambda-Syntax in C# 3.0. Sie zeigten auch
  das Prinzip der **Closures**: anonyme Funktionen können auf lokale Variablen zugreifen und deren Lebensdauer
  verlängern, was vorher in gängigen OOP-Sprachen nicht trivial möglich war.
* ⚠️ **Stolperfallen:** Ein Problem war, dass anonyme Methoden keinen einfachen Weg boten, Parameter auszublenden – man
  musste den kompletten `delegate(Type param)` schreiben, selbst wenn man Parametertypen vom Kontext hätte ableiten
  können. Das wurde mit Lambdas (die Typinferenz erlauben) verbessert. Aber in C# 2.0 war ein Stolperstein vor allem die
  **Variablen-Capture**: Wenn eine Schleifenvariable in einer anonymen Methode verwendet wurde, kam es zu dem bekannten
  Problem, dass alle Handler die *gleiche* Variable referenzierten (in C# 2.0 wurden variable Captures *by reference*
  behandelt). Z.B.:

  ```csharp
  for(int i=0; i<3; i++) {
      Action act = delegate { Console.WriteLine(i); };
      actList.Add(act);
  }
  // Erwartung: druckt 0,1,2 – Realität in C#2: dreimal 3
  ```

  Dieses verwirrende Verhalten (jede anonyme Methode sah am Ende i==3) war eine typische Falle und wurde viel
  diskutiert. C# 5 hat das mit geänderten Capture-Semantik in foreach-Schleifen behoben. Lehrende sollten darauf
  hinweisen, dass geschlossene Variablen über ihre Lebenszeit hinaus bestehen (hier die Schleifenvariable, die nach
  Schleife =3 ist). Ein weiterer Punkt: Exception-Debugging wurde leicht komplexer, weil anonyme Methoden im Stacktrace
  als Namen wie "<>AnonymousMethod" auftauchten.
* 🎓 **Lehr-Hinweise:** Man kann anhand eines einfachen Event-Beispiels zeigen, wie man in C# 1.0 umständlich einen
  Handler schreibt vs. in C# 2.0 eine anonyme Methode direkt beim `+=`. Als Übung können Studierende eine Liste von
  Buttons generieren und jedem mit einer anonymen Methode eine individuelle Nachricht verpassen – dabei stö sst man auf
  das erwähnte Capture-Problem, was diskutiert werden kann. Au sserdem lohnt es, darauf hinzuweisen, dass Lambdas diese
  Syntax ablösen – man kann eine anonyme Methode mit einer Lambda im nächsten Abschnitt vergleichen, damit der Übergang
  klar wird.
* 📌 **Beispielcode:**

  ```csharp
  // Anonyme Methode als Event-Handler zuweisen (C# 2.0 Stil)
  button.Click += delegate(object sender, EventArgs e) {
      Console.WriteLine("Button wurde geklickt!");
  };

  // Vergleich: C# 1.0 hätte erfordert:
  button.Click += ButtonHandler;  // Zuweisung
  ...
  void ButtonHandler(object sender, EventArgs e) {
      Console.WriteLine("Button wurde geklickt!");
  }
  ```

  Im ersten Fall spart man sich die separate Methode. Die anonyme Methode *captured* evtl. äu ssere Variablen.
  Beispielsweise könnte man `int count=0; ... delegate { count++; }`. Dann wird `count` auch nach der Methode
  weiterleben, solange der Delegate lebt. Das ist mächtig, aber erklärungsbedürftig (Closures). Die zweite Variante
  zeigt den Boilerplate in C# 1.0 – man brauchte einen Methodennamen. In modernen C# verwendet man fast immer Lambdas
  statt `delegate {...}`. Dennoch ist das Verständnis wichtig, denn anonyme Methoden machen das Verhalten von Delegates
  greifbarer.

### Partial Classes (Teilklassen)

* 📝 **Beschreibung:** Das `partial`-Schlüsselwort erlaubt es, die Definition einer Klasse, Struktur oder eines
  Interfaces auf mehrere Dateien aufzuteilen. Eine **Partial Class** wird an mehreren Stellen mit
  `partial class KlassenName { ... }` deklariert, und der Compiler fügt sie zur Kompilierzeit zu einer Einheit zusammen.
  Neu in C# 2.0 war, dass Designer-generierter Code und vom Entwickler geschriebener Code in getrennten Dateien
  derselben Klasse koexistieren konnten. Z.B. generierte das Windows Forms Designer eine Datei `Form1.Designer.cs` mit
  `partial class Form1` (darin die UI-Initialisierung), während der Entwickler in `Form1.cs` ebenfalls
  `public partial class Form1` schrieb mit dem Logik-Code. Zur Laufzeit gibt es nur eine Klasse `Form1`, die beide Teile
  enthält. Partial können auch Methoden sein (ab C# 3.5), aber in 2.0 betraf es hauptsächlich Klassen.
* ✅ **Motivation:** Partial Classes wurden primär zur **besseren Code-Organisierung und zur Tool-Unterstützung**
  eingeführt. Automatisch generierter Code (durch Designer oder Code-Generatoren wie ORM-Mapper) sollte getrennt von
  handgeschriebenem Code sein, damit er bei Neugenerierung nicht überschrieben wird. Mit partial konnte man z.B.
  Entity-Klassen aus einer Datenbank erzeugen lassen und eigene Methoden/Eigenschaften in einer anderen Datei
  hinzufügen, ohne die Generierung zu stören. Ebenso in WinForms: Vor C# 2.0 wurde der Designer-Code in einer
  Riesenmethode im selben File abgelegt (oft im InitializeComponent innerhalb Form1.cs), was unübersichtlich war und bei
  versehentlichem Editieren Probleme machte. Partial Classes verbesserten auch die **Teamarbeit** – mehrere Entwickler
  konnten an verschiedenen Teilen derselben Klasse arbeiten, ohne ständig Merge-Konflikte in einer Datei. Kurz: Partial
  Classes erhöhen Modularität und Wartbarkeit gro sser Klassen oder generierter Klassen.
* ⚠️ **Stolperfallen:** Partial bedeutet nicht, dass beliebige Aufteilung immer sinnvoll ist. Es ist eher für
  tool-generierten Code gedacht. Wenn Entwickler eigenständig ihre Klasse auf viele Dateien verteilen, kann das ein *
  *Code-Smell** sein (Klasse evtl. zu gro ss oder unübersichtlich). Au sserdem gibt es einige Einschränkungen: Alle
  Partial-Teile müssen dasselbe **Assembly**-Modul ergeben (man kann nicht halbe Klasse in DLL A und halbe in DLL B
  haben). Der Compiler meldet Fehler, wenn sich Teile widersprechen (z.B. zwei unterschiedliche Basisklassen
  deklarieren). **Konstruktoren** können tricky sein: Es gibt keine *partial constructors* – man muss einen
  „Master“-Konstruktor in einem Teil definieren. Verstreut man Initialisierungslogik auf Teile, läuft man Gefahr,
  Invarianten zu verletzen, wenn z.B. in Datei A ein Feld mit Länge eines Arrays initialisiert wird und in Datei B ein
  anderer Konstruktor denselben Array mit anderer Länge erstellt. Entwickler müssen also wissen, dass partial nur auf
  Syntaxebene trennt – am Ende ist es *eine* Klasse. Für Methoden gibt es partial methods mit besonderen Regeln (müssen
  void sein, optional implementiert), aber abseits dessen können doppelte Definitionen zu Problemen führen.
* 🎓 **Lehr-Hinweise:** Zeigen Sie ein praktisches Beispiel: Erstellen Sie eine Partial-Klasse `Demo` in zwei Dateien (
  z.B. `Demo_P1.cs` und `Demo_P2.cs`). In eine Datei schreiben Sie eine Methode `Teil1()` in die andere `Teil2()`, beide
  greifen auf ein gemeinsames privates Feld. Kompilieren und ausführen – es funktioniert, als wäre es aus einer Datei.
  Machen Sie klar, dass es *nicht* zwei Klassen sind, sondern vom Compiler zusammengesetzt wird. Erklären Sie auch die
  typischen Anwendungsfälle (Designer-Code vs. User-Code). Eine mögliche Übung: Lassen Sie Studierende ein kleines
  Datenmodell per Code Generation (Simulation) erzeugen und mittels partial ihre eigenen Methoden ergänzen, um zu sehen,
  wie Updates am generierten Teil ihren Code intakt lassen.
* 📌 **Beispielcode:**
  Datei *Person.Technik.cs*:

  ```csharp
  public partial class Person {
      public string Vorname { get; set; }
      public string Nachname { get; set; }
      // Generierter Teil (z.B. vom Designer oder ORM)
  }
  ```

  Datei *Person.Logik.cs*:

  ```csharp
  public partial class Person {
      // Entwickler-Teil
      public string VollerName() {
          return Vorname + " " + Nachname;
      }
  }
  ```

  Verwendung:

  ```csharp
  Person p = new Person { Vorname = "Max", Nachname = "Mustermann" };
  Console.WriteLine(p.VollerName());  // "Max Mustermann"
  ```

  Hier sieht man, dass die Klasse `Person` aus zwei Teilen besteht, aber im Programm als Einheit genutzt wird.
  Änderungen in *Technik.cs* (etwa durch einen Code-Generator) überschreiben nicht *Logik.cs*. **Lehrnotiz:** Im
  Hintergrund werden bei Partial Classes alle Teil-Definitions-Bodies einfach zusammengeführt. Hinweis: Private Felder
  aus einem Teil stehen im anderen zur Verfügung, als wären sie dort deklariert – das kann gut sein, birgt aber das
  Risiko, dass man über Dateien hinweg invarianten brechen kann, wenn man nicht aufpasst. Overall sollen Partial Classes
  bewusst und sparsam eingesetzt werden, primär um Maschine und Mensch sauber zu trennen.

<br>

## C# 3.0 – LINQ und funktionale Features (2007)

*Veröffentlicht mit .NET Framework 3.5 (Visual Studio 2008)*

**Überblick:** C# 3.0 brachte eine Reihe von Sprachinnovationen, die eng zusammenwirkten und die Grundlage für LINQ (
Language Integrated Query) bildeten. Zu den wichtigsten neuen Features gehören **Lambda-Ausdrücke**, **Expression Trees
**, **anonyme Typen**, **objekt-/Collection-Initialisierer**, **erweiterte Initialisierung von Arrays/Listen**, *
*Extension Methods** sowie **implizit typisierte Variablen** (`var`). Diese Features verzahnen sich: Lambdas und
Expression Trees ermöglichen LINQ-Abfragen, anonyme Typen erlauben Projektionen, `var` vereinfacht den Umgang damit,
Extension Methods machen LINQ-Methodensyntax (`.Where()`, `.Select()`) möglich. Au sserdem wurden **Auto-Implemented
Properties** (Kurzschreibweise für Properties) und **Partial Methods** (Erweiterung der partial-Konzepte) eingeführt.
Insgesamt galt C# 3.0 als bahnbrechend, da es die Sprache um viele *funktionale Elemente* ergänzte und LINQ als
*Killer-Feature* lieferte. C# entwickelte sich so von einer rein objektorientierten Sprache zu einem
multiparadigmatischen Kraftpaket.

### Lambda-Ausdrücke

* 📝 **Beschreibung:** **Lambda Expressions** sind eine prägnante Syntax, um anonyme Funktionen (ähnlich den in C# 2.0
  eingeführten anonymen Methoden) darzustellen. Eine Lambda hat die Form `(Parameter) => Ausdruck` oder Block. Beispiel:
  `(int x, int y) => x + y` definiert eine anonyme Funktion mit zwei int-Parametern, die ihre Summe zurückgibt. C# 3.0
  kann die Parametertypen meist **infernieren** (ableiten), sodass man oft schreiben kann: `(x, y) => x + y`. Lambdas
  können einem passenden Delegate-Typ oder Expression-Tree-Typ zugewiesen werden. So ist
  `Func<int,int,int> add = (a,b) => a+b;` ein Delegate, während `Expression<Func<int,int,int>> expr = (a,b) => a+b;`
  einen Ausdrucksbaum ergibt. Lambdas können auch keinen Rückgabewert haben (dann `Action<...>` als Typ). Im Gegensatz
  zu anonymen Methoden integrieren Lambdas sich besser in den Typableitungsmechanismus und erfordern weniger Syntax (
  kein `delegate`-Keyword).
* ✅ **Motivation:** Lambdas machten die Definition von Inline-Funktionen **kürzer und intuitiver**. Gerade für LINQ sind
  sie essentiell: Statt umständlich anonyme Methoden zu schreiben, kann man einfach `numbers.Where(n => n % 2 == 0)`
  formulieren – `n => n % 2 == 0` ist viel knapper als `delegate(int n) { return n % 2 == 0; }`. Das steigert die *
  *Lesbarkeit** von Code, insbesondere bei funktionalen Ketten. Lambdas sind ein Grundbaustein, um C# ausdrucksstärker
  zu machen, z.B. Higher-Order-Functions einfacher zu nutzen (Methoden, die Methoden übergeben bekommen). Darüber hinaus
  erlauben Lambdas mit Expression Trees, Code als Datenstruktur zu behandeln – das war für LINQ to SQL/Entities wichtig:
  Ein Lambda `c => c.Age > 30` konnte als Expression Tree ausgewertet werden, um eine SQL-Where-Klausel zu bauen. Das
  hei sst Lambdas eröffneten neue Möglichkeiten wie *metaprogramming at runtime*. Insgesamt tragen sie zum Paradigmenmix
  bei: funktionale Patterns (Filter, Map, Reduce) lassen sich in C# elegant ausdrücken.
* ⚠️ **Stolperfallen:** Obwohl Lambdas syntaktisch einfacher sind, bergen sie ähnliche Fallen wie anonyme Methoden: *
  *Closures**. Das erwähnte Schleifenvariablen-Capture-Problem existierte ursprünglich auch mit Lambdas (bis C# 5
  foreach-Scoping fixte). Entwickler müssen verstehen, dass Lambdas Variablen der umgebenden Methode *by reference*
  einfangen (für Referenztypen) bzw. dass eine Kopie von Werttypen im Closure-Objekt gehalten wird – was manchmal
  unerwartete Lebensdauern erzeugt. Ein weiterer Punkt: **Lebensdauer von Lambdas** – wenn ein Lambda auf eine lokale
  Variable zugreift, wird diese Variable auf dem Heap „hochgehoben“. Das hat selten praktische Auswirkungen, aber man
  sollte es wissen (z.B. Memory-Analyse). Eine spezifische Stolperfalle: Lambdas können in LINQ zwei Bedeutungen haben –
  als Delegates (für LINQ to Objects) oder als Expression Trees (für LINQ to SQL). Ein Missverständnis ist, dass jeder
  Lambda ein Expression Tree sei – dem ist nicht so, nur wenn der zugewiesene Typ `Expression<...>` erwartet wird. Au
  sserdem können Lambdas in Debuggern schwerer zu lesen sein (Name generiert). Schlie sslich kann **übermä ssiger
  Lambda-Einsatz** den Code unübersichtlich machen, wenn Schachtelungen zu tief werden – wie immer gilt: lesbarer Code >
  cleverer Code.
* 🎓 **Lehr-Hinweise:** Beginnen Sie mit einfachen Beispielen: Wandeln Sie eine Liste mit
  `.ConvertAll(x => x.ToUpper())` – so sehen Studierende, wie eine anonyme Funktion als Parameter fungiert. Stellen Sie
  gegenüber: anonyme Methode vs. Lambda – z.B. `list.FindAll(delegate(Person p) { return p.Age > 30; })` versus
  `list.FindAll(p => p.Age > 30)`. Die Kürze spricht für sich. Eine gute Übung: Bauen Sie eine kleine Funktion, die eine
  andere Funktion als Parameter nimmt – z.B. `DoTwice(Func<int,int> f, int value)`, die `f` zweimal auf `value`
  anwendet. Rufen Sie das mit einem Lambda auf: `DoTwice(x => x*x, 3)` (erwartet 81). Das demonstriert
  High-Order-Funktion mit Lambda. Um Expression Trees anzudeuten (für Fortgeschrittene): Zeigen Sie, dass man
  `Expression<Func<int,int>> e = x => x*2;` schreiben kann und dass man aus `e` den Body inspizieren kann (e.Body zeigt
  einen Ausdrucksbaum). Das ist zwar komplex, aber man kann erklären, dass dadurch Linq-to-SQL überhaupt möglich wurde.
* 📌 **Beispielcode:**

  ```csharp
  // Eine Liste filtern mit Lambda (LINQ-Methodensyntax)
  List<int> zahlen = new List<int> { 1, 2, 3, 4, 5, 6 };
  IEnumerable<int> gerade = zahlen.Where(n => n % 2 == 0);
  Console.WriteLine(string.Join(", ", gerade)); // Ausgabe: 2, 4, 6

  // Entsprechende Syntax vor Lambdas (C# 2.0 anonym Methode):
  IEnumerable<int> geradeAlt = zahlen.Where(delegate(int n) { return n % 2 == 0; });
  ```

  Hier zeigt sich, wie Lambdas den Code kürzen. Das Lambda `n => n % 2 == 0` ist ein Prädikat für gerade Zahlen. In C#
  3.0 wurde auch `System.Linq.Enumerable.Where` als Extension Method bereitgestellt, wodurch dieser Code funktioniert (
  siehe nächstes Feature). Der Vergleich mit dem delegate zeigt \~50% weniger Text. Die Ausgabe bestätigt die Funktion.
  **Wichtig:** Erklären, dass `Where` hier `IEnumerable<int>` zurückgibt und dank `yield`-Basierung (in der
  Implementation) erst beim iterieren wirklich filtert – Lambdas sind das Input, yield das Werkzeug, LINQ das Ergebnis.

### LINQ und Query Expressions

* 📝 **Beschreibung:** **LINQ (Language Integrated Query)** ermöglicht Abfragen auf Collections und anderen Datenquellen
  mit einer SQL-ähnlichen Syntax direkt in C#. Kern von LINQ sind neue Query Keywords (`from`, `where`, `select`, etc.),
  die vom Compiler in Aufrufe von Extension Methods übersetzt werden. Beispiel:

  ```csharp
  var ergebnisse = from person in personenListe
                   where person.Alter >= 18
                   orderby person.Name
                   select person.Name;
  ```

  Diese Query comprehension wird vom Compiler in Aufrufe wie
  `personenListe.Where(person => person.Alter >= 18).OrderBy(person => person.Name).Select(person => person.Name)`
  umgewandelt. LINQ nutzt mehrere C# 3.0 Features: **Extension Methods** (z.B. `.Where` als Erweiterungsmethode auf
  `IEnumerable<T>`), **Lambdas** (für Filter- und Projektion-Funktionen), **anonyme Typen** (für Projektionen mehrerer
  Werte), **`var`** (zur Typinferenz bei anonymen Typen) und **Expression Trees** (für LINQ-to-SQL Übersetzung). Es gibt
  LINQ-Provider für In-Memory-Objekte (LINQ to Objects), Datenbanken (LINQ to SQL/Entities), XML (LINQ to XML) u.v.m.
  LINQ integriert damit Abfragesprachen als erstklassigen Bestandteil in C#.
* ✅ **Motivation:** Vor LINQ mussten Entwickler für Datenabfragen entweder umständliche Schleifen/Filter bauen oder in
  andere Sprachen (SQL, XPath) wechseln, was fehleranfällig war (man hatte Strings für Queries, ohne
  Compilezeit-Prüfung). LINQ vereinheitlicht den **Zugriff auf verschiedene Datenquellen**, ermöglicht **statische
  Typprüfung** der Abfragen und macht den Code oft **deklarativer**. Eine LINQ-Abfrage liest sich oft wie eine
  Beschreibung *was* man will (z.B. „alle Personen über 18, sortiert nach Name“), statt das *wie* in Schleifendetails zu
  codieren. Das erhöht die **Lesbarkeit und Wartbarkeit**. Zudem erlaubt LINQ komplexe Datenverarbeitung in wenigen
  Zeilen, wo man zuvor viele temporäre Listen und verschachtelte Schleifen brauchte. Durch Expression Trees konnte z.B.
  LINQ to SQL die Abfragen in echte SQL-Statements übersetzen – das spart dem Entwickler das Erlernen zweier Sprachen
  oder OR-Mapping-Handarbeit. Insgesamt hat LINQ die Art, wie C#-Programmierer mit Daten arbeiten, revolutioniert und *
  *Boilerplate bei Datenzugriff drastisch reduziert**.
* ⚠️ **Stolperfallen:** Eine Tücke von LINQ ist die **verzögerte Ausführung** (Deferred Execution). Viele
  LINQ-Operatoren (z.B. `Where`, `Select`) führen die Abfrage erst aus, wenn man das Ergebnis iteriert oder
  materialisiert (mit `ToList()` etc.). Das kann zu Überraschungen führen, z.B. wenn sich zwischen Definieren der Query
  und der Ausführung die Datenquelle ändert, was dann berücksichtigt wird. Man muss also aufpassen, Queryables nicht zu
  früh oder ungewollt mehrfach zu enumerieren. Ein weiterer Punkt: **Performance** – LINQ to Objects ist oft effizient
  genug, aber sehr komplexe Abfragen oder unbedachte Nutzung (z.B. mehrfaches Durchlaufen der selben IEnumerable) können
  overhead bringen. Zudem sollte man wissen, dass LINQ-Abfragen oft **nicht debug-freundlich** sind: Der Debugger zeigt
  anonyme Typen und Lambdas nur eingeschränkt an. Bei LINQ to SQL muss man ein Gefühl dafür entwickeln, welche
  C#-Konstrukte in SQL übersetzt werden können – z.B. lässt sich nicht jede .NET-Methode innerhalb eines LINQ to SQL
  Query verwenden, manches führt zu Laufzeitfehlern oder ineffizienter Client-Auswertung. Im Unterricht sollte man auch
  erwähnen, dass Query-Syntax und Method-Syntax gemischt werden können, aber unpassende Mischung unübersichtlich wird.
* 🎓 **Lehr-Hinweise:** Starten Sie mit einfachen Beispielen auf Listen, z.B. `from x in zahlen where x%2==0 select x*x`.
  Zeigen Sie auch die äquivalente Method-Syntax (`zahlen.Where(x=>x%2==0).Select(x=>x*x)`) um klarzumachen, dass es zwei
  Gesichter derselben Sache sind. Eine spannende Übung: Nutzen Sie LINQ auf XML (XDocument) um zu demonstrieren, wie
  angenehm man strukturierte Daten abfragen kann. Oder verbinden Sie LINQ mit benutzerdefinierten Iterators: z.B.
  `Fibonacci().Take(10)` – so sieht man, wie die Komponenten zusammenspielen. Auch toll: Schreiben Sie eine LINQ-Abfrage
  mit `group by` und erklären Sie, dass die Syntax hier besonders elegant ist (gleiches Konzept wie SQL GROUP BY).
  Lassen Sie Studenten kleine Abfragen formulieren, etwa alle Wörter in einem Text, gruppiert nach Anfangsbuchstaben.
  Durch LINQ lernen sie auch, funktional zu denken (Was? statt Wie?).
* 📌 **Beispielcode:**

  ```csharp
  // Beispieldaten:
  var personen = new [] {
      new { Name = "Anna", Alter = 25 },
      new { Name = "Bob", Alter = 17 },
      new { Name = "Clara", Alter = 30 }
  };

  // LINQ Query Syntax:
  var namesÜ18 = from p in personen
                 where p.Alter >= 18
                 orderby p.Name
                 select p.Name;

  Console.WriteLine(string.Join(", ", namesÜ18)); // "Anna, Clara"
  ```

  **Erläuterung:** Wir haben ein Array anonymer Typen (Name+Alter). Die LINQ-Abfrage filtert auf Alter ≥ 18 und sortiert
  nach Name, projiziert dann den Namen. Ergebnis ist z.B. "Anna, Clara". Hinter den Kulissen wird die Query zu
  Methodenaufrufen: `personen.Where(p=>p.Alter>=18).OrderBy(p=>p.Name).Select(p=>p.Name)`. Hier kommen Lambdas zum
  Einsatz. Beachten Sie: Der Typ von `namesÜ18` ist `IEnumerable<string>`; hätten wir ohne `select p.Name` geschrieben,
  wäre es `IEnumerable<{Name, Alter}>` (eine Sammlung anonymer Typen, wofür wir `var` brauchen, da der Typnamen nicht
  benannt ist). Dieses Beispiel zeigt, wie *sprachintegriert* Abfragen in C# sind – ohne Strings, mit IntelliSense und
  Typprüfung. LINQ steigert die Ausdruckskraft und schult zugleich das Verständnis für höherwertige Abstraktionen (
  Filter, Projektion, Sortierung als separate Schritte).

### Anonyme Typen

* 📝 **Beschreibung:** **Anonyme Typen** erlauben die deklarative Erzeugung von Klassen zur Laufzeit, ohne explizit einen
  Namen dafür anzugeben. Mit der Syntax `new { Prop1 = wert1, Prop2 = wert2, ... }` kreiert der Compiler einen neuen
  Referenztyp mit den angegebenen Eigenschaften (nur Read-Only Properties) und inferiert ihre Typen aus den zugewiesenen
  Werten. Beispiel: `var person = new { Name = "Eva", Alter = 28 };` erzeugt einen anonymen Typ mit `string Name` und
  `int Alter`. Dieser Typ ist nur innerhalb dieser Assembly und Methode relevant und zwei anonyme Typen mit gleicher
  Property-Liste (Name und Typen in gleicher Reihenfolge) werden vom Compiler als *gleicher Typ* behandelt (Strukturelle
  Gleichheit innerhalb eines Assemblies). Anonyme Typen sind vor allem in LINQ nützlich, um Projektionen mehrerer Werte
  zurückzugeben, ohne dafür erst eigene Klassen/Structs definieren zu müssen. Sie überschreiben `ToString()` (geben die
  Property-Werte aus) und `Equals`/`GetHashCode` auf Wertbasis aller Properties.
* ✅ **Motivation:** In vielen Abfragen oder Methoden möchte man nur **ad-hoc Datenstrukturen** zusammenstellen, ohne den
  Overhead einer vollständigen Klassendefinition. Anonyme Typen bieten hier schnelle Abhilfe – man kann mal eben ein
  Objekt „zusammenbasteln“. Insbesondere in LINQ `select` wird das genutzt: z.B. `select new { p.Name, p.Age }` – man
  bekommt für jedes Element einen anonymen Typ mit Name und Age. Das erleichtert das **Daten-Shaping** ungemein. Vorher
  hätte man entweder eine Tuple (in .NET 2.0 gab es noch keine ValueTuple, nur die unschönen `System.Tuple` in .NET 3.5)
  nutzen müssen oder eine eigene Klasse definieren müssen. Anonyme Typen erhöhen also die **Produktivität** und halten
  den Code lokal – nur dort, wo die Struktur gebraucht wird, existiert sie. Zudem sind sie **typsicher** (im Gegensatz
  zu z.B. einer `Hashtable`, wo man per string keys heterogene Daten hätte mappen können) und werden vom Compiler
  vollständig verwaltet. Zusammen mit `var` muss man nicht mal den Typnamen kennen. Anders gesagt: anonyme Typen
  ermöglichen **„Gestalt nach Bedarf“** im Code, was ideal zum Projektieren von Teildaten ist, gerade in der
  funktionalen Programmierung mit LINQ.
* ⚠️ **Stolperfallen:** Ein anonymer Typ ist nur innerhalb der **gleichen Methode** (bzw. dem Gültigkeitsbereich)
  wirklich brauchbar, weil er keinen Namen hat. Man kann `var` verwenden, um ihn lokal zu halten, aber man kann ihn
  nicht als Rückgabetyp einer öffentlichen Methode verwenden (au sser man gibt `object` zurück, was aber die Vorteile
  negiert). Daher eignen sich anonyme Typen vor allem für *transiente, interne* Datenstrukturen. Versucht man, sie aus
  einer Methode herauszugeben, muss der Aufrufer `dynamic` oder Reflection nutzen – was nicht Sinn der Sache ist. Für
  öffentliche APIs sollte man lieber benannte Klassen oder Tupel (ab C# 7 ValueTuple) verwenden. Au sserdem sind anonyme
  Typen **immutable** (alle Properties readonly) – das ist meist ok (Datentransferobjekte), aber man kann ihre Felder
  nach Erstellung nicht ändern. Ein weiteres Missverständnis: Manche denken, `var person = new { ... }` sei etwas wie
  `dynamic` – aber es ist streng typisiert, nur der Typ ist eben vom Compiler erzeugt. Für Lernende ist wichtig, dass
  man die Eigenschaften korrekt benennt, denn diese sind der einzige Zugriffspunkt. Anonyme Typen mit gleichen
  Properties sind *nur dann* kompatibel, wenn in derselben Assembly definiert (der Compiler erzeugt sie einmal, nutzt
  bei weiteren identischen Aufrufen denselben Typ). In unterschiedlichen Assemblies gelten sie als unterschiedliche
  Typen selbst wenn sie die gleichen Properties haben.
* 🎓 **Lehr-Hinweise:** Führen Sie anonyme Typen am besten zusammen mit LINQ ein. Zum Beispiel eine Liste von Personen,
  und man will nur Name+Alter ausgeben:
  `var query = from p in personen select new { p.Name, Geburtsjahr = DateTime.Now.Year - p.Alter };`. Dann zeigen: Das
  Ergebnis ist eine Sammlung anonymer Objekte mit `Name` (string) und `Geburtsjahr` (int). Die Studierenden können über
  `foreach` iterieren und `item.Name` verwenden, obwohl `item` ein unbekannter Typ ist – dank `var` und Inferenz. Als
  Übung: Lassen Sie die Teilnehmer eine Methode schreiben, die z.B. zwei Werte zusammen verpackt und innerhalb derselben
  Methode damit weiterarbeitet. Etwa: `var duo = new { A = 5, B = "X" }; Console.WriteLine(duo.A + ", " + duo.B);`. So
  sehen sie, wie einfach man strukturierte Daten erzeugen kann. Diskutieren Sie, wann man besser eine eigene Klasse
  schreibt (z.B. wenn die Struktur mehrfach oder au sserhalb gebraucht wird).
* 📌 **Beispielcode:**

  ```csharp
  var auto = new { Marke = "VW", Baujahr = 2020, Elektro = false };
  Console.WriteLine(auto);  
  // Ausgabe z.B.: "{ Marke = VW, Baujahr = 2020, Elektro = False }"

  // Zugriff auf Properties:
  string marke = auto.Marke;
  int baujahr = auto.Baujahr;
  bool istElektro = auto.Elektro;
  ```

  Hier erzeugen wir einen anonymen Typ mit drei Eigenschaften. `auto` hat einen vom Compiler generierten Typ, der
  `Marke` (string), `Baujahr` (int) und `Elektro` (bool) enthält. `auto.ToString()` wurde vom Compiler überschrieben,
  sodass es alle Property-Namen und Werte anzeigt. Wir können `auto.Marke` nutzen, der Compiler wei ss, dass das ein
  `string` ist – **starke Typisierung trotz anonymem Typ!** Versucht man, `return auto;` aus einer Methode zu geben,
  wird das schwierig zu handhaben beim Aufrufer, weil der Typ kein Namen hat (au sser als `object` oder via `dynamic` –
  was die Vorteile verliert). Im Kontext von LINQ werden solche anonymen Typen oft in einer Methode verbleiben (z.B. in
  der Main oder in einer Query-Ausführung). **Fazit:** Anonyme Typen sind praktische temporäre Datenhalter,
  hauptsächlich für LINQ und lokale Verwendung gedacht.

### Erweiterungsmethoden (Extension Methods)

* 📝 **Beschreibung:** Erweiterungsmethoden ermöglichen es, bestehenden Typen nachträglich Methoden hinzuzufügen, ohne
  deren Originalcode zu ändern oder von ihnen abzuleiten. Sie werden als `static`-Methoden definiert, deren erster
  Parameter mit dem `this`-Modifikator versehen ist. Beispiel:

  ```csharp
  public static class StringExtensions {
      public static int AnzahlWorte(this string str) {
          return str.Split(' ').Length;
      }
  }
  ```

  Diese Methode kann nun auf jedem `string` als wäre sie eine Instanzmethode aufgerufen werden:
  `"Hallo Welt".AnzahlWorte()` gibt 2 zurück. Der Compiler wandelt dies intern um zu
  `StringExtensions.AnzahlWorte("Hallo Welt")`. Extension Methods wurden in C# 3.0 eingeführt, vor allem um LINQ
  methodisch abbilden zu können (die LINQ-Standardabfrageoperatoren wie `.Where`, `.Select` sind Extension Methods auf
  `IEnumerable<T>`). Man kann Extensions auch für eigene Zwecke definieren. Wichtig: Der erweiterte Typ kann ein
  Interface oder eine Klasse sein; die Methode muss sich in einer `static` Klasse befinden und ist **statisch**.
* ✅ **Motivation:** Extension Methods erhöhen die **Flexibilität der API-Gestaltung**. Sie erlauben es,
  Utility-Funktionen so zu schreiben, als gehörten sie zum Objekt. Für LINQ war das essenziell: man konnte
  `meineListe.Where(...)` schreiben, ohne die Klasse List<T> verändern zu müssen – `Where` ist einfach eine Extension
  auf IEnumerable<T>. So konnte Microsoft LINQ-Funktionalität allen Auflistungen beibringen, ohne den Collections-Code
  anzufassen. Darüber hinaus fördern Extension Methods die **Fluent API**-Stilistik: Methodenketten wie
  `obj.Methode1().Methode2()` lassen sich auch dann realisieren, wenn `obj.Methode1` eigentlich au sserhalb definiert
  ist. Entwickler können eigene Erweiterungen schreiben, z.B. `.ToInt32(this string s)` um Strings bequem in Ints zu
  konvertieren, was die Lesbarkeit erhöht (`"123".ToInt32()` statt `Int32.Parse("123")`). Kurz: Man kann die
  Sprache/Library **erweitern**, als hätte man die Klassen selbst modifiziert – natürlich unter Kontrolle: Extensions
  rufen intern offizielle APIs auf, sie sind kein echter Eingriff in den Typ.
* ⚠️ **Stolperfallen:** Extension Methods werden nur genutzt, wenn der Namespace der statischen Klasse importiert ist (
  via `using ...`). Vergisst man das, „fehlt“ scheinbar die Methode. Auch kann es zu **Namenskollisionen** kommen: Hat
  ein Typ bereits eine Instanzmethode gleichen Namens und Signatur, gewinnt immer die Instanzmethode – die Extension
  wird ignoriert. Ebenso können mehrere Extensions mit gleichem Namen existieren (aus unterschiedlichen Namespaces); der
  Compiler wählt nach gewissen Regeln oder gibt Ambiguitätsfehler. Eine konzeptionelle Falle: Manche könnten denken,
  Extension Methods *ändern* die Klasse – dem ist nicht so. Sie sind syntaktischer Zucker. Im IL sind es weiterhin
  normale statische Methoden, d.h. z.B. `private` Member des erweiterten Typs können sie nicht sehen (sie sind nicht
  Teil der Klasse). Für den objektorientierten Entwurf hei sst das: Extension Methods verletzen nicht die Kapselung des
  Types. Allerdings können sie bei **Intellisense** alle auftauchen, was bei übermä ssig vielen Extensions an
  Standardtypen zu Unübersichtlichkeit führen kann. Ein Design-Tipp: Nur sinnvolle, zum Typ passende Extensions
  definieren. Au sserdem aufpassen bei Vererb hierarchien: Extension Methods werden *nicht* virtuell gebunden – der
  aufrufende Typ bestimmt, welche Extension zum Einsatz kommt, nicht die tatsächliche Laufzeitklasse. Das ist selten
  relevant, aber man sollte wissen, dass Polymorphie hier nicht greift.
* 🎓 **Lehr-Hinweise:** Ein guter Start ist es, eine simple Extension Method für einen bekannten Typ zu schreiben – z.B.
  eine Methode `.IsEven()` für int:

  ```csharp
  public static bool IsEven(this int x) => x % 2 == 0;
  ```

  Dann demonstrieren: `5.IsEven()` (ergibt false), `10.IsEven()` (true). Das staunende „das ging vorher doch nicht!“ der
  Studierenden ist garantiert. Erklären, dass das vom Compiler umgesetzt wird und keine Magie zur Laufzeit ist. Weisen
  Sie auch darauf hin, dass diese static class im Gültigkeitsbereich sein muss. Auch schön: Zeigen Sie eine Extension
  auf einem Interface, z.B. `IEnumerable<T> PrintAll(this IEnumerable<T> seq) { ... }` und dann `.PrintAll()` auf
  verschiedenen Collections. Studierende verstehen dann, wie LINQ so universell sein kann. Eine Übung: Jeder soll eine
  kleine Extension für `string` schreiben (z.B. `ReverseText()`, `CountOccurrences(char)`, etc.) und dann in Main testen
  mit diversen Strings. Das übt auch static class und Import.
* 📌 **Beispielcode:**

  ```csharp
  // Extension definieren
  public static class IntExtensions {
      public static bool IstPrimzahl(this int zahl) {
          if (zahl < 2) return false;
          for(int i=2; i*i <= zahl; i++) {
              if (zahl % i == 0) return false;
          }
          return true;
      }
  }

  // Nutzung:
  int n = 37;
  bool prim = n.IstPrimzahl();
  Console.WriteLine($"{n} ist Prim? {prim}");  // "37 ist Prim? True"
  ```

  Hier haben wir die Zahl 37 und rufen direkt `37.IstPrimzahl()` auf. Ohne Extension müssten wir
  `IntExtensions.IstPrimzahl(37)` schreiben. Das Ergebnis zeigt, dass 37 als Primzahl erkannt wird. Zu beachten: Diese
  Methode ist nicht innerhalb `int` definiert, sondern als Erweiterung. Entfernt man das `using` auf den Namespace von
  `IntExtensions`, würde der Compiler `n.IstPrimzahl()` nicht finden. Auch wenn irgendwann .NET eine echte
  Instanzmethode `IstPrimzahl` für int bekäme (sehr unwahrscheinlich, nur hypothetisch), würde unsere Extension nicht
  mehr aufgerufen. So etwas sollte man berücksichtigen, aber in der Praxis sind Namenskollisionen mit gängigen Typen
  selten, wenn man spezifische Namen wählt.

### Implizit typisierte lokale Variablen (`var`)

* 📝 **Beschreibung:** C# 3.0 führte das Keyword **`var`** ein, mit dem lokale Variablen deklariert werden können, ohne
  expliziten Typ anzugeben – der Typ wird vom Compiler aus dem rechten Wert (Initializer) **infernziert**. Beispiel:
  `var x = 5;` lässt den Compiler erkennen, dass x vom Typ `int` sein muss. Danach ist x fest ein int (statisch
  typisiert!). `var` kann nur verwendet werden, wenn direkt eine Initialisierung erfolgt, damit ein Typ ableitbar ist.
  In Kombination mit anonymen Typen ist `var` unerlässlich, denn anonyme Typen haben keinen Namen, aber der Compiler
  kann dennoch den Typ intern kennen und über `var` zuweisen. Auch lange generische Typbezeichnungen werden durch `var`
  abgekürzt. Wichtig: `var` ist kein JavaScript-ähnliches dynamic – der Typ steht zur Compilezeit fest.
* ✅ **Motivation:** `var` dient primär der **Verbesserung der Lesbarkeit** und Entwicklerproduktivität, besonders wenn
  der Typ offensichtlich oder sehr lang ist. Beispielsweise: `Dictionary<string, List<Customer>> customersByCity = ...;`
  kann man als `var customersByCity = ...;` schreiben – der Typ ist rechts klar und muss nicht nochmal redundant links
  stehen. Bei LINQ-Abfragen, die anonyme Typen zurückliefern, ist `var` unabdingbar, weil man sonst den Rückgabetyp (den
  anonymen Typ) nicht benennen kann. Insgesamt fördert `var` einen **prägnanteren Coding-Stil**, insbesondere wenn die
  genaue Typbezeichnung nicht zentral ist fürs Verständnis (z.B. bei Zwischenergebnissen). Andersrum zwingt `var` den
  Entwickler, auf die rechte Seite zu schauen, um den Typ zu kennen – was bei sprechenden Methodennamen meist kein
  Problem ist. In Summe macht `var` den Code knapper und oft leserlicher, ohne die Typsicherheit aufzugeben.
* ⚠️ **Stolperfallen:** Eine potentielle Gefahr ist **Überbenutzung von `var`**, sodass der Code undurchsichtig wird.
  Wenn der Typ nicht aus dem Kontext klar hervorgeht, kann `var` die Lesbarkeit mindern. Beispiel:
  `var result = DoStuff();` – hier wei ss man ohne IntelliSense nicht, was DoStuff zurückgibt. Best Practice: `var` dort
  nutzen, wo der Typ *eindeutig ersichtlich* ist (literale oder New-Expression rechts, oder bekannte Methode). In Teams
  sollte man Konventionen abstimmen, wie streng `var` eingesetzt wird. Ein weiteres Missverständnis: Manche dachten
  anfangs, `var` mache C# zu einer dynamisch getypten Sprache – dem ist nicht so. Der Compiler ersetzt `var x = <expr>`
  durch `<TypeOfExpr> x = <expr>`. Versucht man, `var x;` ohne Initialisierung zu schreiben, gibt es einen
  Compilerfehler, weil er den Typ nicht bestimmen kann. Ebenfalls wichtig: `var` funktioniert nur mit **lokalen**
  Variablen (und in C# implicitly typed lambdas parameter), aber nicht bei Feldern, Properties oder methodischen
  Rückgabetypen – hier muss man weiterhin den Typ angeben (bzw. ab C# 7 gibt es Rückgabentyp Inferenz bei lokalen
  Funktionen und anonymen Delegates, aber das ist fortgeschritten).
* 🎓 **Lehr-Hinweise:** Zeigen Sie zunächst banale Beispiele: `var a = 1; // int`, `var s = "hello"; // string` um zu
  betonen, dass nach Zuweisung der Typ fix ist (z.B. `a = "text";` würde Compilerfehler geben, weil a int ist). Dann
  bringen Sie komplexere: `var list = new List<Dictionary<string,int>>();` – hier spart `var` viel Tipparbeit. Ein
  weiterer Aspekt: anonyme Typen – erklären Sie, dass ohne `var` man `new { ... }` kaum einer Variable zuweisen könnte.
  Für Lernende ist es wichtig zu wissen, dass `var` kein Allheilmittel ist, aber in modernem C# sehr üblich. Man kann
  als Gegenübung mal Code ohne `var` schreiben lassen und dann mit, um das Gefühl zu bekommen. Auch gilt: Bei primitiven
  oder sehr klaren Typen kann man ruhig weiterhin den Typ hinschreiben, das ist oft Geschmackssache. Diskutieren Sie mit
  den Schülern, wo `var` sinnvoll ist und wo nicht.
* 📌 **Beispielcode:**

  ```csharp
  var i = 10;                 // i ist int
  var txt = "Beispiel";       // txt ist string
  var liste = new List<double>();        // liste ist List<double>
  var kompliziert = new Dictionary<string, List<int>>(); 
  // kompliziert ist Dictionary<string, List<int>>

  // Verwendung mit anonymem Typ:
  var person = new { Name = "Lisa", Punkte = 99 };
  Console.WriteLine(person.Name + ": " + person.Punkte);
  ```

  Hier sieht man mehrere `var`-Nutzungen. Bei `i` und `txt` wäre der Typ auch ohne var trivial, aber `var` macht es
  konsistent. Bei `liste` und `kompliziert` spart es viel Schreibarbeit. Bei `person` (anonymer Typ) *muss* man var
  nutzen, denn der Typ hat keinen Namen. Wichtig: Würde man `person = new { ... }` ein zweites Mal mit anderer
  Property-Zusammenstellung zuweisen, würde das nicht gehen – `person` hat einen festgelegten anonymen Typ nach erster
  Initialisierung. Das demonstriert, dass `var` **statisch typisiert** ist. Einige IDEs markieren mit Hover, welchen Typ
  `var` hat, was beim Lernen hilft. Als kleine Anekdote kann erwähnt werden, dass das Keyword `var` bewusst so gewählt
  wurde, dass es an C++ `auto` oder an „Variable“ erinnert, um nicht zu suggerieren, es sei `Variant` oder dynamisch –
  aber trotzdem gab es anfangs Verwirrung. In der Praxis gilt: **Lieber `var` einmal mehr als einmal zu wenig**, solange
  klar ist, was es für ein Typ wird, denn es reduziert kognitiven Lärm im Code.

### Auto-Implemented Properties

* 📝 **Beschreibung:** C# 3.0 führte **automatisch implementierte Eigenschaften** ein, um den Boilerplate von trivialen
  Properties zu entfernen. Statt ein privates Feld plus Getter/Setter zu schreiben, kann man nun einfach
  `public string Name { get; set; }` notieren – der Compiler generiert im Hintergrund ein anonymes privates Feld für
  diese Property. Diese Auto-Property verhält sich wie eine normal implementierte Property, aber ohne dass man das Feld
  sieht. Optionale Standardinitialisierung ist erlaubt: `public int Count { get; set; } = 0;` (Initial-Setter kam in C#
  6.0). In C# 3.0 galt: Auto-Properties müssen sowohl Getter als auch Setter haben (zumindest einen setter, der nicht
  readonly ist), ansonsten konnte man kein Backing-Feld generieren – erst C# 6 ermöglichte get-only Auto-Properties mit
  einmaliger Init im Konstruktor.
* ✅ **Motivation:** Das Ziel war, den Code zu **vereinfachen und redundante Schreibarbeit zu sparen**. Sehr oft in
  POCOs (Plain Old CLR Objects) hat man nur Properties, die simpel ein Feld lesen oder setzen, ohne Zusatzlogik. Vor C#
  3.0 musste man trotzdem all den Code ausschreiben (wie bei Person.Alter im Abschnitt zu Properties gezeigt).
  Auto-Properties machen die Klassendefinitionen deutlich **knapper und übersichtlicher**, da nur noch die Intention (
  ein Property namens X vom Typ Y) im Code steht, nicht die Implementation. Dadurch können Entwickler schneller Klassen
  mit vielen Eigenschaften definieren (z.B. Datenmodell-Klassen) ohne Copy-Paste Orgie. Zudem verringert es die
  Fehleranfälligkeit – es gibt kein „versehentlich im Getter statt Feld die Property aufrufen“-Problem mehr, da man
  keinen Getter-Body hat. Insgesamt war dies eine kleine, aber extrem willkommene Verbesserung für den Alltagscode.
* ⚠️ **Stolperfallen:** Bei Auto-Properties erstellt der Compiler ein privates Feld im Hintergrund – der Name ist vom
  Entwickler nicht direkt zugreifbar (heutzutage könnte man via `[field]` in Attributen oder C# 12 `field` Keyword im
  Init-Konstruktor darauf referenzieren, aber das geht schon ins Detail). Wichtig: dieses Feld existiert pro Instanz;
  manche fragten, ob Properties ohne Feld memory-sparend wären – nein, es ist genauso als hätte man das Feld definiert.
  In C# 3.0 gab es keine **readonly** Auto-Properties – jedes Auto-Property hatte zwingend einen Setter (wenn auch
  `private` möglich, um es nur intern zu ändern). Das konnte Design etwas limitieren, aber ab C# 6 gab es dann get-only
  Properties, und ab C# 9 sogar `init`-only setter für Immutability. Ein weiteres potenzielles Missverständnis: Manche
  dachten, das Property *sei* das Feld – nein, es ist weiter eine Methode (in IL), nur mit unsichtbarem Feld.
  Performance/unterscheidet es sich nicht von manuell implementierten trivialen Properties. Lehrende sollten betonen,
  dass sobald man *Logik* im Getter oder Setter braucht (z.B. Validierung), man zurück zur klassischen Syntax muss –
  aber man kann jederzeit eine Auto-Property später in eine voll implementierte Property ändern, ohne dass Aufrufer
  etwas merken (binary kompatibel, sofern Sichtbarkeit gleich bleibt).
* 🎓 **Lehr-Hinweise:** Bauen Sie auf dem vorigen Properties-Thema auf: Zeigen Sie eine Klasse erst in 1.0-Stil mit
  vollem Property-Code, dann die gleiche mit Auto-Properties – Erleichterung garantiert! Lassen Sie Studierende z.B.
  eine Klasse `Kunde` mit 5 Properties definieren erst auf die lange Art, dann mit Auto-Props – der Unterschied in
  Zeilen ist enorm. Diskutieren Sie, dass dies keine Magie ist: Der Compiler generiert im Grunde genau den Code, den sie
  zuvor von Hand geschrieben haben, nur eben automatisch. Dadurch kann man ihnen auch vermitteln, wie mächtig
  Compiler-Features sein können, um Routinearbeiten abzunehmen.
* 📌 **Beispielcode:**

  ```csharp
  // Klasse mit Auto-Properties (C# 3.0+)
  public class Produkt {
      public int Id { get; set; }
      public string Name { get; set; }
      public decimal Preis { get; private set; }  // privater Setter erlaubt, ab C# 2.0
      // (C# 3.0 verlangte zumindest private set, get-only kam später)
  }

  // Verwendung
  var prod = new Produkt { Id = 1, Name = "Buch", Preis = 9.99m };
  Console.WriteLine(prod.Name + " kostet " + prod.Preis);
  prod.Name = "Roman";
  // prod.Preis = 12m;  // nicht erlaubt, Setter ist privat
  ```

  In diesem Beispiel sieht man eine Klasse `Produkt` mit drei Properties, keine Felder sichtbar. Dennoch kann man mit
  Objekt-Initialisierern (auch neu in C# 3.0) die Properties setzen und verwenden. Der `Preis` hat einen privaten
  Setter – d.h. von au ssen read-only, innen (z.B. im Konstruktor oder Methoden) könnte man ihn setzen. In C# 3.0 war
  dies der Weg, um quasi readonly-Properties zu haben (nur intern setzbar). Wichtiger Hinweis: Der Compiler erstellt
  intern etwa so etwas wie:

  ```csharp
  private string <Name>k__BackingField;
  public string Name {
      get { return <Name>k__BackingField; }
      set { <Name>k__BackingField = value; }
  }
  ```

  (Tatsächliche Namensgebung compiler-generiert). Das muss man aber selten wissen, au sser man macht z.B. Reflection
  oder Serialisierung – dort tauchen diese Fieldnamen auf. Insgesamt machen Auto-Properties den Code von
  Standard-Datenobjekten viel sauberer – ein klarer Gewinn an Didaktik und Effizienz.

### Objekt- und Collection-Initialisierer

* 📝 **Beschreibung:** C# 3.0 ermöglichte das Initialisieren von Objekten und Auflistungen mit einer speziellen
  Initializer-Syntax direkt bei der Erstellung. **Objekt-Initialisierer**: Nach dem Konstruktoraufruf in geschweiften
  Klammern kann man Properties oder Felder setzen. Beispiel: `var p = new Person { Name = "Tom", Alter = 20 };`
  entspricht `var p = new Person(); p.Name="Tom"; p.Alter=20;`. **Collection-Initialisierer**: Bei Objekten, die
  `IEnumerable` implementieren und eine Add-Methode haben, kann man beim Initialisieren direkt Elemente angeben.
  Beispiel: `var list = new List<int> { 1, 2, 3 };` ruft intern dreimal `Add` mit 1,2,3 auf. Ebenso für Dictionaries:
  `new Dictionary<string,int> { { "eins", 1 }, { "zwei", 2 } }` ruft Add("eins",1) usw. auf. Diese Syntax verkürzt das
  Erstellen und Befüllen von Objekten.
* ✅ **Motivation:** Vorher musste man in mehreren Zeilen erst Objekt instanziieren, dann Eigenschaften setzen, oder erst
  Collection erzeugen, dann Add-Aufrufe durchführen. Das neue Initializer-Feature macht den Code **deklarativer und
  kompakter**. Man sieht auf einen Blick, welche Werte ein Objekt hat oder welche Elemente eine Liste enthält, ohne
  zusätzliche Codezeilen. Das ist auch für die Lesbarkeit von Tests oder Beispielen toll: man kann in einer Zeile ein
  komplexes Objekt vollständig definieren. Für Collections war es insbesondere hilfreich, um etwa fixe Listen oder
  Dictionaries unkompliziert zu erstellen. Letztlich passt dieses Feature in das Ziel, C# ausdrucksstärker zu machen und
  Boilerplate zu reduzieren. Es trägt auch zur Immutability-Kultur bei – indem man ein Objekt komplett initial befüllt (
  z.B. mit einem anonymen Typ oder per object init), bleibt danach eventuell kein weiterer Änderungsbedarf.
* ⚠️ **Stolperfallen:** Objekt-Initialisierer rufen **kein speziellen Konstruktor** auf – sie nutzen immer erst einen
  Konstruktor (default oder angegeben) *und danach* Setter. Man kann also nicht im Initializer Felder setzen, die nur im
  Konstruktor verfügbar sind. Aber tatsächlich kann man auch benutzerdefinierte Konstruktoren mit Initializer
  kombinieren: z.B. `new Punkt(5) { Y = 10 }` ruft den Konstruktor (der X=5 setzt) und dann Y=10. Muss man nur wissen,
  dass die Reihenfolge Konstruktor -> Initializer ist. Bei Collections: Der Typ muss eine geeignete `Add`-Methode haben.
  Manche könnten erwarten, dass z.B. `new MyCollection { 1,2,3}` einfach Properties setzt – aber es ruft Add. Daher für
  benutzerdefinierte Collections muss man oft eine Add-Methode definieren, wenn man Initializer nutzen will. Ebenfalls
  potentielle Fehlerquelle: Mit Initializern kann man leicht **unverändert gebliebene** Objekte erstellen, wenn man
  vergisst, Properties anzugeben. Etwa `new Person { Name="A" }` lässt Alter auf Default(0) – das ist klar, aber
  manchmal übersieht man Felder. Das ist jedoch kein Problem der Syntax, eher Aufmerksamkeit. Debugging von Initializer
  kann verwirrend sein, weil es als ein Statement erscheint, obwohl intern mehrere Zuweisungen passieren – aber das ist
  selten ein Thema.
* 🎓 **Lehr-Hinweise:** Das lässt sich sehr einfach vorführen: Zuerst altmodisch:

  ```csharp
  Person p = new Person();
  p.Name = "Max";
  p.Age = 33;
  ```

  Dann neu: `Person p = new Person { Name = "Max", Age = 33 };`. Die Studenten erkennen sofort den Vorteil. Ebenso bei
  Listen: alt: `var list = new List<int>(); list.Add(1); list.Add(2); ...`, neu:
  `var list = new List<int> { 1, 2, 3 };`. Als Übung: Geben Sie eine Klasse mit vielen Properties und eine Zielliste,
  lassen Sie sie Objekte erstellen – erst ohne, dann mit Initializer. Diskutieren Sie auch, dass im ersten Fall `Name`
  gesetzt wird, *bevor* `Alter`, was aber irrelevant ist in dem Kontext. Und dass der Standardkonstruktor aufgerufen
  wird. Falls Zeit, kann man mal einen Konstruktor definieren und mit Initializer mischen, um die Reihenfolge zu zeigen.
* 📌 **Beispielcode:**

  ```csharp
  // Objekt-Initialisierer
  var person = new Person { Vorname = "Erika", Nachname = "Mustermann", Alter = 42 };

  // Collection-Initialisierer
  var zahlen = new List<int> { 2, 4, 6, 8 };
  var farbMap = new Dictionary<string, string> {
      { "rot", "#ff0000" },
      { "grün", "#00ff00" },
      { "blau", "#0000ff" }
  };
  ```

  Ohne Initialisierer würde der Code viel länger: 3 Zuweisungen für `person`, 4 `Add`-Aufrufe für `zahlen`, 3 `Add` für
  `farbMap`. Mit der neuen Syntax ist es kompakt und klar. Man erkennt direkt, person hat Vorname Erika etc., Liste hat
  vier gerade Zahlen, Dictionary mappt Farbname zu Hexcode. Die geschwungenen Klammern in Dictionary-Init sind etwas
  verschachtelt (man braucht pro Eintrag nochmal `{ }`), was man erwähnen sollte. Aber auch das ist einmal gelernt,
  eindeutig. Diese Literal-ähnliche Schreibweise hat auch semantisch Charm: Liste-Literale und Dictionary-Literale
  kannte man z.B. aus Python – nun kann C# etwas ähnliches, typensicher. Somit wird C# für kleine Datenkonstrukte fast
  so bequem wie Skriptsprachen, was in Lehrkontexten das Aufsetzen von Beispieldaten deutlich erleichtert.

### Partial Methods

* 📝 **Beschreibung:** Partial Methods ergänzen das Partial-Klassen-Konzept: In einer Partial-Class-Deklaration kann man
  eine Methode als `partial void MeineMethode(...);` **ohne Body** deklarieren. In einer anderen Partial-Datei kann man
  optional die Implementierung `partial void MeineMethode(...) { ... }` bereitstellen. Wenn keine Implementierung
  vorhanden ist, werden *Aufrufe* dieser Methode beim Kompilieren entfernt. Partial Methods müssen `void` sein (keine
  Rückgabe au sser eventuell via `out`-Parameter) und haben implizit `private` Sichtbarkeit. Ihr Haupteinsatzzweck ist
  es, Code-Generatoren Hooks zu bieten: Der generierte Teil einer Klasse kann eine partial method definieren und an
  bestimmten Stellen aufrufen; der Entwickler kann entscheiden, ob er diese Hooks implementiert (dann passiert beim
  Aufruf etwas) oder nicht (dann ist der Aufruf ein No-Op).
* ✅ **Motivation:** Partial Methods ermöglichen **Erweiterbarkeit von generiertem Code**, ohne Laufzeit-Overhead, wenn
  keine Erweiterung erfolgt. Beispiel: Ein OR-Mapper generiert eine Klasse `Person` mit einer partial Method `OnSaved()`
  und ruft diese am Ende der Save-Methode auf. Der Entwickler kann nun optional in seiner Partial-Klassenhälfte
  `partial void OnSaved() { ... }` implementieren, um z.B. Logging durchzuführen. Wenn er es nicht tut, entfernt der
  Compiler den Aufruf komplett – es entsteht kein leerer Methodencall zur Laufzeit. Dadurch sind Partial Methods eine
  sehr effiziente Variante von **Hooks/Events** speziell für Zwei-Dateien-Teile. Sie wurden eingeführt, weil mit Partial
  Classes Code-Generation häufiger wurde und man so Anpassungspunkte schaffen wollte, ohne Virtual oder Events im
  Code-Gen zu erzwingen. Partial Methods haben Null Overhead, wenn nicht benutzt – das ist ein Vorteil gegenüber z.B.
  immer Virtual machen (wo ein leerer Virtual-Methodenaufruf minimal kostet).
* ⚠️ **Stolperfallen:** Die Einschränkung auf `void` (bis C# 9, wo `partial T?` mit Generics etwas erweitert wurde)
  bedeutet, man kann kein Ergebnis von partial Methods erwarten. Auch können sie keine Zugriffsmodifizierer haben (immer
  implizit private) und kein `out` (nur `ref` erlaubt), keinen Iterator `yield` etc. Das sind bewusste Limits, um die
  Einfachheit zu gewährleisten. Für Entwickler kann es verwirrend sein, dass der Aufruf einer Partial Method je nach
  Implementationsstatus entweder da ist oder nicht – aber der Compiler sorgt dafür, dass wenn nicht implementiert, alles
  konsistent weggelassen wird (auch an Stellen, wo man z.B. ihren Rückgabewert nutzen wollte, was nicht geht, weil sie
  void ist). In der Praxis bekommen normale Anwendungsentwickler partial methods selten direkt zu Gesicht – es ist eher
  ein Mechanismus im generierten Code. Deshalb kann es sein, dass Studierende kaum auf Partial Methods sto ssen, au sser
  sie schauen auto-generierten Code (z.B. WinForms Designer ruft partial `InitializeComponent()` auf, den es in einer
  Teilklasse implementiert).
* 🎓 **Lehr-Hinweise:** Partial Methods kann man demonstrieren, indem man eine Partial Class per Hand schreibt: z.B.

  ```csharp
  // File1:
  public partial class GeneratorDemo {
      partial void Log(string msg);
      public void Run() {
          Console.WriteLine("Start");
          Log("Running");
      }
  }
  // File2:
  public partial class GeneratorDemo {
      partial void Log(string msg) {
          Console.WriteLine("LOG: " + msg);
      }
  }
  ```

  Zeigen Sie, dass wenn man die Implementierung auskommentiert, der Aufruf `Log("Running")` komplett verschwindet (kann
  man durch IL-Disassembler oder einfach Laufzeitbeobachtung zeigen). Mit Implementierung sieht man die Log-Ausgabe.
  Erklären Sie, dass so Code-Generatoren optionales Verhalten einschieben können. Für Übungen sind Partial Methods
  weniger relevant, es sei denn man behandelt CodeGen. Aber es ist gut zu wissen, dass sie existieren, falls man mal
  nach "partial void OnSomething" im Code-Gen sucht.
* 📌 **Beispielcode:**

  ```csharp
  // Datei: Automatisch generiert (Beispiel)
  public partial class DataEntity {
      partial void OnNameChanging(string neuerName);
      public string Name {
          get => _name;
          set {
              OnNameChanging(value);
              _name = value;
          }
      }
      private string _name;
  }

  // Datei: Benutzerdefiniert
  public partial class DataEntity {
      partial void OnNameChanging(string neuerName) {
          Console.WriteLine($"Name wird geändert auf {neuerName}");
      }
  }

  // Nutzung:
  var ent = new DataEntity();
  ent.Name = "ABC";  // Konsole: "Name wird geändert auf ABC"
  ```

  In diesem konstruierten Beispiel hat der generierte Teil (vielleicht von einem ORM) vorgesehen, beim Ändern des Namens
  eine Hook-Methode zu callen. Der Nutzer hat sich entschieden, diese Hook zu implementieren und loggt eine Meldung.
  Hätte er die Implementation weggelassen, würde der Setter einfach \_name setzen, ohne Performance-Einbu sse, denn
  `OnNameChanging`-Aufruf würde wegoptimiert. So zeigen Partial Methods ihr Potenzial. Beachten: OnNameChanging ist
  `void`, man kann keine Werte damit beeinflussen au sser via ref/out Parameter (hier nicht genutzt). Dieses Pattern (
  On<Property>Changing/Changed) wurde tatsächlich in einigen .NET-Generatoren verwendet (z.B. LINQ to SQL Entities
  hatten solche Partial Methods für Validate, OnLoaded etc.). Für Studierende ist dies ein fortgeschrittenes Feature –
  interessant, aber nicht alltäglich im eigenen Code.

<br>

## C# 4.0 – Dynamik und Interop (2010)

*Veröffentlicht mit .NET Framework 4.0 und Visual Studio 2010*

**Überblick:** C# 4.0 erweiterte die Sprache vor allem um Features, die die **Interoperabilität** und Flexibilität
verbessern: Der bedeutendste Neuzugang war das `dynamic`-Keyword für dynamische Typbindung zur Laufzeit. Darüber hinaus
kamen **benannte und optionale Parameter**, welche insbesondere beim COM-Interop (Office-Automatisierung) nützlich sind.
Des Weiteren wurde die Generics-Funktionalität durch **kovariante und kontravariante** Typparameter bei Interfaces und
Delegates erweitert, um flexiblere Zuweisungen zu erlauben. Ein weiteres praktisches Feature war **Embedded Interop
Types** (Primary Interop Assemblies überflüssig machen), vor allem für Office-PIAs – weniger ein Sprachfeature, aber ein
Compiler/CLR-Feature. Insgesamt kann man C# 4.0 als Version sehen, die C# offener für dynamische Szenarien und COM
gemacht hat, aber keine tiefgreifenden Syntaxänderungen wie LINQ einführte.

### `dynamic` – Dynamische Typen

* 📝 **Beschreibung:** Das `dynamic`-Keyword erlaubt Variablen, Member und Ausdrücke, deren Typauflösung **erst zur
  Laufzeit** erfolgt. Eine Variable vom Typ `dynamic` umgeht die statische Typprüfung des Compilers – man kann ihr
  *beliebige* Ausdrücke zuweisen und beliebige Member aufrufen, der Compiler nimmt an „wird schon passen“. Zur Laufzeit
  übernimmt die **Dynamic Language Runtime (DLR)** diese Auflösung: Sie versucht, den tatsächlichen Typ oder Binders zu
  verwenden, um Methoden/Eigenschaften aufzurufen. Beispiel:

  ```csharp
  dynamic obj = GetIrgendeinCOMObjekt();
  obj.UnbekannteMethode(5);
  ```

  Der Compiler compiliert den Aufruf ohne zu wissen, ob `UnbekannteMethode` existiert. Erst zur Laufzeit wird geschaut:
  hat das COM-Objekt so eine Methode? Wenn ja, ruf sie auf, wenn nein, zur Laufzeit Fehler (RuntimeBinderException).
  `dynamic` kann auch mit .NET-Objekten verwendet werden: z.B. `dynamic text = "hallo"; int len = text.Length;` – hier
  kennt der Compiler zwar string.Length, aber er behandelt es dynamic: Der Aufruf wird erst zur Laufzeit gebunden (in
  dem Fall erfolgreich). Intern erzeugt dynamic Code ähnlich wie Reflection-Aufrufe, aber optimiert und mit Caches.
* ✅ **Motivation:** `dynamic` wurde primär eingeführt, um C# besser mit **dynamisch typisierten APIs** interagieren zu
  lassen, insbesondere COM (Office Automation) und dynamic languages (IronPython, JavaScript via interop). Vorher musste
  man in C# viel Casting und Reflection einsetzen, um z.B. aus `object` die konkreten Typen zu holen. Mit dynamic kann
  man Code schreiben, der so aussieht als wäre er typisiert, aber in Wahrheit erst zur Laufzeit gebunden wird. Beispiel:
  Office-Interop: `ExcelApp.Workbooks.Add()` – dank optionaler Parameter und dynamic muss man keinen Cast auf
  Excel.\_Application usw. machen. Darüber hinaus ermöglicht dynamic eine einfachere Zusammenarbeit mit ExpandoObject (
  einem dynamischen Objekt, dem man zur Laufzeit Properties hinzufügen kann) und JSON deserialisierung (
  Expando/Dictionary), wo man Felder per dynamic zugreifen kann. Im Kern verfolgt dynamic das Ziel, die **Produktivität
  ** in typübergreifenden Szenarien zu erhöhen – man kann in C# fast so schreiben wie in einer Scriptsprache, wenn man
  es benötigt. Für manche Metaprogrammierung oder Proxy/Dispatch-Szenarien kann dynamic ebenso nützlich sein (z.B.
  Logging-Wrapper, die Methodenaufrufe durchreichen).
* ⚠️ **Stolperfallen:** Der gro sse Nachteil: Man verliert die **Compilezeit-Prüfung** und IntelliSense. Fehler im
  Umgang mit dynamic zeigen sich erst zur Laufzeit. Das kann robusten Code gefährden, wenn man dynamic unbedacht überall
  einsetzt. Daher sollte dynamic sparsam und gezielt verwendet werden. Performance: dynamic-Aufrufe sind deutlich
  langsamer als normale statische Aufrufe – im Hintergrund laufen Reflection oder COM-Dispatch-Calls. Der DLR binder
  cached zwar, aber es bleibt overhead. Zudem kann dynamic zu unerwarteten Bindings führen: z.B. Überladungsauswahl
  passiert zur Laufzeit je nach tatsächlichen Argumenttypen – das kann andere Entscheidungen treffen als man erwartet.
  Auch Interop: Bei COM kann dynamic zwar LateBinding, aber man verliert manchmal Details (z.B. Indexer vs Properties).
  Eine weitere Gefahr: Versehentliches Ausbreiten – wenn man dynamic in eine Expression mischt, propagiert es:
  `dynamic d = 5; var x = d + 2;` hier wird x auch dynamic (zur Compilezeit), da der Operator + als dynamic behandelt
  wird. Man muss also mit dem Typbewusstsein aufpassen. In Summe soll dynamic nicht statisches Typing ersetzen, sondern
  dort ergänzen, wo es wirklich gebraucht wird.
* 🎓 **Lehr-Hinweise:** Demonstrieren Sie dynamic am besten mit einem klaren Anwendungsfall: etwa den Unterschied
  zwischen `object` und `dynamic`. Beispiel:

  ```csharp
  object o = "Test";
  // o.Substring(1);  // Compile-Fehler, da object kein Substring hat
  dynamic dy = "Test";
  Console.WriteLine(dy.Substring(1));  // ok (zur Laufzeit aufgerufen)
  ```

  Zeigen Sie, dass der Compiler bei dynamic den Aufruf erlaubt und es zur Laufzeit funktioniert. Dann vielleicht ein
  Beispiel, wo dynamic zur Laufzeit fehlschlägt: `dynamic z = 123; Console.WriteLine(z.Substring(1));` – Laufzeitfehler,
  weil int hat kein Substring. So lernen sie, dass die Sicherheit hier auf den Entwickler übergeht. Wenn möglich, binden
  Sie eine kleine COM-Automation (falls Office nicht geht, evtl. ein einfaches dynamic .NET Beispiel wie ExpandoObject).
  Erklären Sie, dass dynamic kein "Variant" im alten Sinne ist, sondern integraler DLR-Teil. Auch erwähnenswert: in C# 4
  wurde für dynamic sogar die Arithmetic / Operator-Bindung definiert, sodass man z.B. dynamic a,b summieren kann, dann
  entscheidet sich zur Laufzeit was + bedeutet (z.B. Strings konkatenieren oder numerisch addieren).
* 📌 **Beispielcode:**

  ```csharp
  dynamic val = 10;
  Console.WriteLine(val.GetType());    // System.Int32
  Console.WriteLine(val + 5);          // 15  (als int Addition)
  val = "Hallo";
  Console.WriteLine(val.GetType());    // System.String
  Console.WriteLine(val + " Welt");    // "Hallo Welt"  (als string Konkatenation)
  val.NeueMethode(); // Compiler ok, RuntimeBinderException, da String hat das nicht
  ```

  Hier sieht man, wie `val` erst ein int ist (Add führt int-Addition aus), dann ein string (jetzt führt `+`
  String-Konkatenation aus). Der letzte Aufruf `val.NeueMethode()` kompiliert durch, aber zur Laufzeit gibt es einen
  Fehler, dass der Member nicht gefunden wurde. Dieses Beispiel verdeutlicht die Freiheit und Gefahr von dynamic. In
  einem statisch typisierten Kontext wäre sowas sofort Fehler. Für Fortgeschrittene kann man noch ExpandoObject zeigen:

  ```csharp
  dynamic exp = new ExpandoObject();
  exp.Vorname = "Max";
  exp.ZeigeGruss = (Action)(() => Console.WriteLine("Hallo, " + exp.Vorname));
  exp.ZeigeGruss();  // Ausgabe: Hallo, Max
  ```

  Hier haben wir zur Laufzeit ein neues Property und eine Methode definiert. Das zeigt, wie dynamic auch als
  leichtgewichtige Objektstruktur dienen kann (ähnlich JS-Objekte). Insgesamt sollten Lernende dynamic als
  zweischneidiges Schwert sehen: mächtig in bestimmten Situationen, aber nichts für den allgemeinen Gebrauch im streng
  typisierten Code.

### Benannte und optionale Parameter

* 📝 **Beschreibung:** C# 4.0 führte **optionale Parameter** ein, bei denen man einen Standardwert in der
  Methodensignatur definieren kann, sowie **benannte Argumente**, bei denen man beim Aufruf den Parametername explizit
  angibt. Beispielsweise:

  ```csharp
  void Connect(string server, int port = 80, bool useSsl = false) { ... }
  ```

  Hier sind `port` und `useSsl` optional. Aufrufe können weggelassen werden: `Connect("example.com");` nutzt dann
  port=80, useSsl=false als Default. Man kann auch nur den letzten angeben: `Connect("ex.com", useSsl: true);` – hierbei
  wird port=80 aus Default genommen, useSsl überschrieben. **Benannte Argumente** erlauben out-of-order-Zuweisung: z.B.
  `Connect(useSsl: true, server: "ex.com");` – Reihenfolge egal, Klarheit erhöht. Der Compiler matcht Namen zu
  Parametern.
* ✅ **Motivation:** Diese Features machen Methodenaufrufe flexibler und unterstützen insbesondere COM-Interop-Szenarien.
  Viele COM-Methoden (wie Office Automatisierung) haben lange Parameterlisten mit Default-Values. Vor C# 4.0 musste man
  für jeden optionalen COM-Parameter Missing-Objekte übergeben oder zig Overloads in .NET definieren. Mit optionalen
  Parametern kann man eine Methode mit vielen Parametern definieren, aber nur wesentliche angeben beim Aufruf. Benannte
  Parameter verbessern die **Lesbarkeit**, gerade wenn boolsche oder numerische Werte übergeben werden –
  `Connect(useSsl: true)` ist selbsterklärender als `Connect("ex.com", 80, true)`. Zusammen erlauben sie auch, beim
  Aufruf nur die **relevanten Parameter** anzugeben, anstatt alle in richtiger Reihenfolge. Das macht APIs user-friendly
  und reduziert Overload-Explosion (früher hätte man zig Overloads gemacht für 1,2,3 Parameter). Speziell mit optional
  param kann man in C# nun wie in VB oder C++ default values definieren und den Aufrufern weglassen lassen.
* ⚠️ **Stolperfallen:** Ein wichtiges Issue ist das Thema **API-Versionierung** mit optionalen Parametern. Default-Werte
  werden beim **Compile des Aufrufers** festgelegt. Ändert man einen Default-Wert in einer Bibliothek, greifen
  bestehende, nicht neu kompilierte Aufrufe weiter den alten Wert (weil er in IL als konstanter Wert eingebettet ist).
  Das kann zu unerwarteten Diskrepanzen führen. Daher sollte man Default-Parameterwerte in öffentlichen APIs vorsichtig
  ändern. Das Benennen von Parametern birgt kein technisches Risiko, aber man sollte auf Konsistenz achten: z.B. nicht
  Parameter umbenennen, da aufrufender Code ja Namen nutzt. Auch können benannte Parameter zusammen mit params-Arrays
  oder optional in Grenzfällen zu Ambiguitäten führen (der Compiler hat klare Regeln, aber es kann für Menschen
  verwirren). Von einer Designperspektive sollte man optional params nicht exzessiv nutzen – vielleicht besser manchmal
  Method Overloads definieren, wenn unterschiedliche Kombinationen wirklich verschiedene Bedeutungen haben. Aber richtig
  eingesetzt, klarer Vorteil.
* 🎓 **Lehr-Hinweise:** Zeigen Sie einfache Beispiele: eine Methode mit optionalen Parametern definieren und
  verschiedenartig aufrufen. Beispielsweise:

  ```csharp
  void SagHallo(string name, string gruss = "Hallo", bool gross = false) {
      var text = gruss + " " + name;
      Console.WriteLine(gross ? text.ToUpper() : text);
  }
  ```

  Dann Aufrufe: `SagHallo("Welt");` (nimmt "Hallo", false), `SagHallo("Welt", "Hi");` (nimmt Hi, false),
  `SagHallo("Welt", gross:true);` (Hallo in Gro ssbuchstaben, da gruss default "Hallo" bleibt), etc. Studierende sehen,
  dass je nach weggelassenen Parametern unterschiedliche Defaults greifen. Betonen Sie, dass die Signatur in IL so
  behandelt wird, als gäbe es Overloads – und erklären Sie das Versionierungsproblem vielleicht anhand Haacked-Blog, den
  wir zitiert haben. Benannte Parameter: Ermutigen Sie, diese zu nutzen, wenn man an Klarheit gewinnt (z.B. wenn eine
  Methode 3 bool-Parameter hat, sind benannte fast Pflicht, sonst wei ss niemand, welcher true für was steht). Machen
  Sie aber auch klar, dass man nicht alles immer benennen muss – meistens nur ab dem ersten optional, oder zur Klarheit.
* 📌 **Beispielcode:**

  ```csharp
  // Funktion mit optionalen Parametern
  void Melde(string text, string prefix = "[Info]", bool newline = true) {
      string ausgabe = prefix + " " + text;
      if (newline) Console.WriteLine(ausgabe);
      else Console.Write(ausgabe);
  }

  // Aufrufe:
  Melde("Programm gestartet");                   // nimmt prefix "[Info]", newline true
  Melde("Warnung: Low Disk", prefix: "[Warn]");  // newline bleibt true
  Melde("Weiter ohne NL", newline: false);       // prefix bleibt "[Info]"
  Melde(prefix: "[Debug]", text: "X", newline:false); // alle benannt, Reihenfolge egal
  ```

  Hier sehen wir verschiedene Kombinationen. Die Konsolenausgabe würde entsprechend variieren (Warnung mit \[Warn] Tag,
  etc.). Beim letzten Aufruf ist die Reihenfolge vertauscht, aber dank Namensangabe funktioniert es korrekt. In IL sind
  z.B. die Standardwerte `'[Info]'` und `true` als DefaultAttribute eingebettet. Wenn wir jetzt in der Methode den
  Default für prefix z.B. zu "\[Information]" ändern und neu kompilieren, aber den Aufrufer-Code nicht neu kompilieren,
  würde er immer noch "\[Info]" senden – gutes Anschauungsbeispiel fürs Versionierungsproblem (schwer praktisch zu
  demonstrieren ohne separate Assemblies, aber zumindest theoretisch). Dieses Feature war etwas von VB "geborgt", weil
  VB-Entwickler bei Umstieg auf C# diese vermissten. Es macht inter-lang Operabilität besser und verleiht C# mehr
  Ergonomie.

### Kovarianz und Kontravarianz in Generics

* 📝 **Beschreibung:** C# 4.0 führte **Kovarianz** und **Kontravarianz** für generische Interfaces und Delegates ein, wo
  sinnvoll. Kovarianz bedeutet: Ist `A` eine Unterklasse von `B`, dann darf `IEnumerable<A>` als `IEnumerable<B>`
  verwendet werden (Ausgabe-Position). Kontravarianz: Ist `A` Unterklasse von `B`, dann darf `IComparer<B>` als
  `IComparer<A>` verwendet werden (Eingabe-Position). Konkret:

    * **Kovariant (Out)** generische Typparameter, markiert mit `out`, können in Returnpositionen genutzt werden.
      Beispiel: `public interface IEnumerable<out T> { T Current { get; } ... }`. Dadurch kann man z.B.
      `IEnumerable<string>` einer Variable vom Typ `IEnumerable<object>` zuweisen. Das war in C# 2 nicht erlaubt.
    * **Kontravariant (In)** Typparameter mit `in` (nur als Parameter gebraucht). Z.B.
      `public interface IComparer<in T> { int Compare(T x, T y); }`. Damit kann man z.B. einen `IComparer<object>`
      überall dort einsetzen, wo ein `IComparer<string>` erwartet wird, weil ein Comparer von object kann auch zwei
      Strings vergleichen (als object).
      Delegatetypen wurden analog varianten: Ein `Action<Animal>` kann als `Action<Dog>` verwendet werden (
      contravariant, Dog ist spezieller), ein `Func<Dog>` kann als `Func<Animal>` verwendet werden (covariant im
      Rückgabewert).
* ✅ **Motivation:** Dieses Feature beseitigt gewisse **Ungereimtheiten** und Beschränkungen im Generics-System. In .NET
  2.0 war z.B. `IEnumerable<Cat>` *nicht* einem `IEnumerable<Animal>` zuweisbar, obwohl es logisch sicher wäre (nur
  Ausgabe von Cats als Animals). Man musste casten. C# 4 macht diese Zuweisungen typsicher möglich, was den Code
  flexibler macht und Casting reduziert. Insbesondere bei APIs wie LINQ/Collections erhöht das die **Kompatibilität**.
  Delegates: Ein Eventhandler, der auf Base-Klasse parametriert ist, konnte nun auch für abgeleitete Klasse Events
  genutzt werden. All das macht Generics **natürlicher** in Bezug auf die Is-a Beziehungen. Bemerkung: Array-Kovarianz
  gab es seit .NET 1 (z.B. string\[] ist object\[] zuweisbar), allerdings unsicher, da zur Laufzeit Typprüfung nötig (
  store check). Die generische Kovarianz in Interfaces ist *nur* in sicheren Fällen erlaubt (nur Output), daher
  garantiert Typsicherheit ohne Laufzeitchecks.
* ⚠️ **Stolperfallen:** Varianz gilt nur für Referenztypen. Mit Werttypen kann man das nicht nutzen – z.B.
  `IEnumerable<int>` ist *nicht* kovariant zu `IEnumerable<object>`, das funktioniert nicht, weil int->object Boxen
  involviert. Auch ist Varianz nur an Interface- und Delegate-Definitionen möglich, nicht an Klassen (Klassen können
  nicht `out`/`in` generisch sein). Au sserdem gilt es nur in bestimmten Kontexten: Ein `List<Cat>` ist *keine*
  `List<Animal>` – weil List<T> hat sowohl Getter als auch Setter (Input und Output), daher kann es nicht kovariant
  sein. Sprich: nur reine Output-Interfaces wie IEnumerable sind kovariant. Manchmal erwarten Entwickler dann, alles sei
  flexibel, und stolpern darüber, dass invariante generische Typen streng bleiben. Ein kleiner Pitfall: Covarianz
  ermöglicht Zuweisung, aber der Typ im Interface bleibt der Base-Typ. Beispiel:

  ```csharp
  IEnumerable<Animal> animals = new List<Dog>();
  Animal a = animals.First();  // okay, liefert Animal, das eigentlich Dog war
  // animals.Add(new Cat());  // geht nicht, IEnumerable hat kein Add (zum Glück)
  ```

  Wäre Add vorhanden, wäre es problematisch (deshalb ist List invariant). Also man muss als Entwickler verstehen, warum
  manches geht und anderes nicht. Für Kontravarianz ähnlich: das erlaubt v.a. Parameter nutzen. Echte Stolperfallen sind
  wenige, eher sind das fortgeschrittene Konzepte, die normal funktionieren, aber schwerer zu kapieren sind.
* 🎓 **Lehr-Hinweise:** Dieses Thema ist anspruchsvoll; es kann in fortgeschrittenem Unterricht behandelt werden. Ein
  visuelles Beispiel: Tier-Hierarchie (Animal->Dog, Cat). Zeigen Sie dass ein `IEnumerable<Dog>` problemlos einem
  `IEnumerable<Animal>` zuweisbar ist in C# 4, und erklären Sie, dass es sicher ist, weil nur Dogs rauskommen, was auch
  Animals sind. Umgekehrt `IComparer<Animal>` als `IComparer<Dog>` – ein Comparer, der mit Animals umgehen kann, kann
  natürlich auch zwei Dogs vergleichen. Machen Sie evtl. Code-Demos:

  ```csharp
  IEnumerable<string> strings = new List<string>();
  IEnumerable<object> objects = strings;  // Kovarianz erlaubt
  object obj = objects.First();           // returns a string as object
  ```

  Und

  ```csharp
  IComparer<object> compObj = ...; 
  IComparer<string> compStr = compObj;    // Kontravarianz erlaubt
  int result = compStr.Compare("a", "b"); // calls compObj.Compare(object,object)
  ```

  Kontravarianz ist trickier zu erklären; evtl. analog: ein Tier-Vergleicher kann auch Hund vergleichen, also
  Hund-Verfolger-Referenz kann Tier-Comparer sein. Das Konzept ist formal, aber wichtig z.B. bei EventHandler (
  EventHandler<in TEventArgs> ist contravariant).
* 📌 **Beispielcode:**

  ```csharp
  // Kovarianz-Beispiel:
  List<string> namen = new List<string> { "X", "Y" };
  IEnumerable<object> objEnumerable = namen;    // ok, IEnumerable<T> ist covariant
  foreach(object o in objEnumerable) {
      Console.WriteLine(o);  // gibt "X", "Y"
  }

  // Kontravarianz-Beispiel:
  IComparer<object> objComparer = Comparer<object>.Default;
  IComparer<string> stringComparer = objComparer;  // IComparer<T> ist contravariant
  int comp = stringComparer.Compare("abc", "xyz"); // nutzt objComparer unterm Strich
  Console.WriteLine(comp < 0 ? "abc < xyz" : "abc >= xyz");
  ```

  Im ersten Teil sehen wir, dass wir `List<string>` problemlos als `IEnumerable<object>` behandeln können. Das war vor
  C# 4 nicht möglich. Wir iterieren als object, was klappt, und schreiben Strings aus. Im zweiten Teil generieren wir
  einen Standard-Comparer für object (der wahrscheinlich via IComparable vergleicht). Durch Kontravarianz können wir
  diesen Comparer als IComparer<string> verwenden – d.h. immer wenn `Compare(string x, string y)` aufgerufen wird, ruft
  es intern `Compare(object x, object y)` auf und funktioniert, weil der Default-Comparer feststellt, dass es
  IComparables sind. Dieses flexible Zuweisen erspart separate Implementierungen von Comparern für jede Spezialisierung,
  wenn der generische für object schon reicht. Solche Beispiele mögen nicht alltagsüblich sein, zeigen aber, dass die
  Typ-Theorie von Generics sich in C# 4 verfeinert hat, um mehr natürliche Polymorphie zuzulassen.

<br>

## C# 5.0 – Async/Await und Caller Info (2012)

*Veröffentlicht mit .NET Framework 4.5 und Visual Studio 2012*

**Überblick:** C# 5.0 fokussierte sich fast ausschlie sslich auf das bahnbrechende **Async/Await**-Muster für asynchrone
Programmierung. Dieses Sprachfeature ermöglichte es, asynchrone Vorgänge mit einer Syntax zu schreiben, die dem
synchronen Code sehr ähnlich sieht – eine enorme Erleichterung gegenüber den bisherigen Callback- und
Task-Contination-Methoden. Daneben gab es kleinere Ergänzungen wie die **Caller-Info-Attribute** (`CallerMemberName`,
etc.) zur besseren Protokollierung und Debug-Unterstützung. Insgesamt machte Async/Await C# 5.0 zu einem Meilenstein,
der asynchrone Programmierung in .NET dramatisch vereinfachte und populär machte.

### Async/Await (Asynchrone Programmierung)

* 📝 **Beschreibung:** Das `async`-Modifikator an einer Methode (oder Lambda/Anon-Methode) in Kombination mit dem `await`
  -Operator ermöglicht *kooperatives Multithreading* bzw. asynchrone nicht-blockierende Aufrufe mit prozeduraler
  Schreibweise. Eine `async` Methode kann `await` vor einem Aufruf eines `Task`-zurückgebenden Vorgangs nutzen, um die
  Ausführung zu pausieren, bis der Task fertig ist, ohne den aktuellen Thread zu blockieren. Beispiel:

  ```csharp
  public async Task LadeDatenAsync() {
      string inhalt = await httpClient.GetStringAsync(url);
      Console.WriteLine(inhalt);
  }
  ```

  Hier startet `GetStringAsync` im Hintergrund (gibt Task zurück), das `await` bewirkt, dass die Kontrolle an den
  Aufrufer zurückgeht, **aber** nach Abschluss wird der Rest der Methode fortgesetzt (automatisch auf ursprünglichem
  Synchronisationskontext, z.B. UI-Thread). Die Methode selbst gibt sofort einen Task zurück, den der Aufrufer wiederum
  awaiten kann. Der Compiler transformiert async-Methoden in eine State Machine (ähnlich wie Iteratoren mit yield) –
  unter der Haube teilt er die Methode an await-Punkten in Teile, erstellt Continuations etc. Für den Entwickler sieht
  es aus wie normaler sequentieller Code, obwohl tatsächlich nicht-blockierend auf I/O gewartet wird.
* ✅ **Motivation:** Vor Async/Await war asynchrone Programmierung in .NET entweder sehr umständlich (
  Begin/End-IAsyncResult Pattern, Ereignisse) oder schwer lesbar (Callbacks mit Lambda/Anon-Methoden,
  Task.ContinueWith-Ketten). Dies führte zu **Callback-Hell** und komplexem Fehlerhandling. Async/Await revolutionierte
  das, indem es die *Inversion of Control* wieder ent-invertiert hat: Man schreibt Code linear (Try/Catch funktioniert
  erwartungsgemä ss über await hinweg), aber die Ausführung ist asynchron. Dadurch können Entwickler leicht **Responsive
  UIs** und skalierfähige Server schreiben, ohne in blockierende Aufrufe zu laufen, und ohne den Kopf in komplizierte
  Zustandsautomaten zu zerbrechen – der Compiler erledigt das. Es verbessert auch die **Fehlerbehandlung**: eine
  Exception in einer async-Methode wird im zurückgegebenen Task vermerkt und kann durch await im Aufrufer in einem
  normalen try/catch gefangen werden. Insgesamt hat Async/Await die .NET-Welt verändert und asynchrone Programmierung
  zum Mainstream gemacht, weil sie viel einfacher zugänglich wurde.
* ⚠️ **Stolperfallen:** Trotz der Erleichterung gibt es Fallstricke. Einer der grö ssten: **Deadlocks durch
  Synchronisationskontext** – wenn man `Task.Result` oder `.Wait()` auf einen Task im UI-Thread macht, kann es
  passieren, dass der erwartende Fortsetzungsthread blockiert ist (typisches Deadlock-Muster). Deshalb die Regel: Nicht
  mischen, nie `async`-Aufgaben synchron blockieren, sondern immer `await` verwenden („async all the way down“). Eine
  andere: **Vergessen von `await`** – ruft man eine async-Methode ohne await auf, startet sie zwar, aber Ausnahmen darin
  gehen unbemerkt in den Task, oder die Operation läuft im Hintergrund weiter, obwohl man vielleicht sofort danach mit
  dem (nicht fertig) Ergebnis weitermacht. Das führt zu logischen Fehlern. Man muss also darauf achten, Tasks entweder
  awaited oder zumindest überwacht (z.B. via `.ContinueWith` oder letztes Option: `Task.FireAndForget` mit Exception
  Handling) zu lassen. Ebenfalls verwirrend für Anfänger: Der `async void`-Fall (für Eventhandler). `async void`
  -Methoden können nicht awaited werden und Exceptions darin gehen direkt an Synchronisationskontext (Unhandled), daher
  sollen nur Eventhandler `async void` sein, alle anderen async-Methoden lieber `Task` oder `Task<T>` zurückgeben.
  Weitere Feinheiten: Das Verständnis, dass `await` den Kontext erbt und man ggf. `ConfigureAwait(false)` nutzen soll in
  Bibliotheken, um Deadlocks zu vermeiden – das geht tief, aber wichtig in Libraries. Lehrend sollte man betonen:
  Async/Await vereinfacht vieles, aber die zugrundeliegenden Mechanismen (Tasks, Threads) sollte man dennoch ungefähr
  kennen, um solche Stolperfallen zu vermeiden.
* 🎓 **Lehr-Hinweise:** Am besten führt man Async/Await mit einem UI- oder zumindest zeitverzögerten Beispiel ein. Z.B.
  ein Programm, das mehrere Webdownloads sequentiell macht. Erst ohne Async: entweder blockierend (UI hängt) oder mit
  WebClient+Event oder TaskContinueWith – beides unschön. Dann mit Async: schöne lineare Codeabfolge. Wenn UI-Framework
  erlaubt, kann man live zeigen, dass die UI responsiv bleibt während `await` wartet. In Console kann man stattdessen
  künstlich Wartepausen (Task.Delay) einbauen und veranschaulichen, dass während Delay andere Dinge passieren könnten.
  Eine gute Übung: Eine Methode `BerechneAsync(n)` definieren, die z.B. 2s wartet (simuliert Rechenzeit) und dann n\*2
  zurückgibt. Dann in Main via `await` Ergebnisse kombinieren. So lernen sie, mehrere awaits zu nutzen und ggf.
  `Task.WhenAll`. Wichtig: auf Common mistakes hinweisen (siehe oben). Auch CallerInfo (weiter unten) in dem Kontext
  erklären: bei Logging in Async kann CallerMemberName helfen etc.
* 📌 **Beispielcode:**

  ```csharp
  static async Task LadeZweiUrlsAsync(string url1, string url2) {
      HttpClient client = new HttpClient();
      Task<string> t1 = client.GetStringAsync(url1);
      Task<string> t2 = client.GetStringAsync(url2);
      // Beide gleichzeitig gestartet, nun awaiten:
      string result1 = await t1;
      string result2 = await t2;
      Console.WriteLine($"Ergebnis 1: {result1.Length} Zeichen, Ergebnis 2: {result2.Length} Zeichen");
  }

  // Aufruf (in Main Methode einer Console-App C# 7+):
  await LadeZweiUrlsAsync("http://example.com", "http://example.org");
  ```

  In diesem Beispiel werden zwei HTTP-Requests parallel durchgeführt (Tasks direkt gestartet ohne aufeinander zu
  warten). Durch `await` werden die Ergebnisse asynchron entgegengenommen. Die Schreibweise ist fast so, als würde man
  es synchron nacheinander lesen, aber tatsächlich laufen die Downloads gleichzeitig und blockieren den Thread nicht
  während des Wartens. In einer GUI-App würde die UI frei bleiben. Das `await` sorgt auch dafür, dass nach t1
  Fertigstellung in denselben Synchronisationskontext zurückgekehrt wird (bei Console hat man keinen speziellen, bei GUI
  zu UI-Thread). Mögliche Fallen: Würde man stattdessen `.Result` verwenden, könnte die App hängen, falls auf UI-Thread.
  Und wenn man die Tasks nacheinander gestartet hätte (await vor Start des zweiten), wäre es langsamer. So kann man
  Performance gewinnen und Lesbarkeit behalten.
  Insgesamt zeigt das, warum Async/Await so mächtig ist: parallele asynchrone Operationen koordinieren ist einfach wie
  Variablenzuweisung. Für Studierende: Auf Exceptions eingehen – wenn z.B. eine URL nicht erreichbar ist, wirft
  `GetStringAsync` HttpRequestException, die beim await `t1` hochkommt und per try/catch gefangen werden könnte, wie
  gewohnt. Async/Await macht Exception-Handling wesentlich intuitiver als alte Patterns (wo man z.B. ContinueWith
  Fehlerpfade behandeln musste).

### Caller-Info-Attribute

* 📝 **Beschreibung:** C# 5 führte drei spezielle **Caller Info** Attribute ein, die man an optionale Parameter vom Typ
  string/int anwenden kann: `[CallerMemberName]`, `[CallerFilePath]` und `[CallerLineNumber]`. Diese füllen beim Aufruf
  automatisch den Namen der aufrufenden Methode/Property, den vollständigen Dateipfad der Quellcodedatei des Aufrufs
  bzw. die Zeilennummer im Quellcode ein, sofern der Aufrufer den Parameter weglässt. Typischer Einsatz:

  ```csharp
  void Log(string message,
           [CallerMemberName] string member = null,
           [CallerFilePath] string file = null,
           [CallerLineNumber] int line = 0) {
      Console.WriteLine($"{file}({line}): In {member}: {message}");
  }
  ```

  Aufruf: `Log("Etwas passiert");` – der Compiler ersetzt das intern durch
  `Log("Etwas passiert", "Main", "C:\\Projekt\\Program.cs", 42)`. So erhält die Log-Methode Infos über den Aufrufer,
  ohne dass der Aufrufer sie jedes Mal übergibt.
* ✅ **Motivation:** Diese Attribute dienen vor allem dem **Debugging, Logging und INotifyPropertyChanged**-Szenarien.
  Beispielsweise in `OnPropertyChanged([CallerMemberName] string propName = null)` kann man `OnPropertyChanged();`
  aufrufen, und es wird automatisch der Name der aufrufenden Property eingefügt – das reduziert Tippfehler und
  Boilerplate beim Implementieren von INotifyPropertyChanged (man muss nicht den Property-Namen als string angeben, was
  fehleranfällig ist). Für Logging und Fehlerausgaben sind Caller Infos extrem nützlich, um im Code anzuzeigen, woher
  ein Log-Eintrag kam, ohne jede Log-Zeile manuell anpassen zu müssen. Dies ersetzt in vielen Fällen Makros oder
  manuelle Reflection. Es macht den Code sauberer (Aufrufer muss keinen Parameter angeben) und trotzdem aussagekräftig
  in Diagnosen.
* ⚠️ **Stolperfallen:** Diese Infos werden zur **Compilezeit** fest eingebettet (also der FilePath und Zeile zum
  Zeitpunkt des Kompilierens). Änderungen nach Kompilat erzeugen klarerweise neue Zeilennummern nur bei neuem Compile.
  Der FilePath ist vollständig – kann Sicherheitsbedenken auslösen, wenn man Pfade in Logs haben will oder nicht (ggf.
  kann man per `Path.GetFileName` kürzen). Das MemberName liefert bei Properties den Property-Namen, bei Methoden den
  Namen, bei Asynclambdas wird's komplizierter (kann Compiler-generierte Namen liefern), aber in der Regel passt es. Au
  sserdem funktioniert CallerMemberName nicht bei parametrierter generischer Methode (dann spuckt es manchmal
  Compiler-spezifische Namen). Aber in normaler Anwendung solide. Anders als generelle Reflection ist dies nur für
  Logging etc., nicht für Programmlogik – sollte man auch so einsetzen (z.B. nicht ControlFlow drauf bauen).
* 🎓 **Lehr-Hinweise:** Am besten anhand eines simplen Logging-Methoden Beispiels demonstrieren. Schreiben Sie eine
  `void Trace(string msg, [CallerMemberName] string member = null, [CallerLineNumber] int line = 0)` und rufen Sie sie
  aus verschiedenen Methoden. Zeigen Sie, wie Ausgabe variiert mit MemberName und LineNumber. Und dann fragen: Was haben
  wir in den Code geschrieben? Nichts – der Compiler hat’s erledigt. Für WPF/INotifyPropertyChanged können Sie
  theoretisch ein kleines Beispiel zeigen: eine Property im ViewModel ruft `PropertyChanged?.Invoke(propertyName)` auf,
  und statt `nameof(Property)` nutzen Sie CallerMemberName – das können Studierende aber erst schätzen, wenn sie das
  Problem kennen. Als separate Übung in Logging/Diagnostics aber gut.
* 📌 **Beispielcode:**

  ```csharp
  public static void DebugLog(string info,
      [CallerMemberName] string caller = null,
      [CallerFilePath] string file = null,
      [CallerLineNumber] int line = 0) 
  {
      Console.WriteLine($"{Path.GetFileName(file)}:{line} ({caller}) -> {info}");
  }

  // woanders:
  void Foo() {
      DebugLog("Start Foo");
      // ...
      DebugLog("End Foo");
  }
  ```

  Wenn `Foo()` aufgerufen wird, könnte die Ausgabe etwa sein:

  ```
  Program.cs:23 (Foo) -> Start Foo  
  Program.cs:25 (Foo) -> End Foo  
  ```

  (Angenommen in Program.cs Zeile 23 steht der erste DebugLog-Aufruf). Das ist sehr hilfreich, weil wir ohne manuelle
  Angabe wissen, aus welcher Zeile in Foo diese Logs kamen. Die `DebugLog`-Methode muss default Parameter haben; der
  Aufrufer gibt nichts an – der Compiler fügt aber tatsächlich Literale ein. Im IL der aufrufenden Methode sieht man,
  dass `DebugLog("Start Foo", "Foo", "C:\\Pfad\\Program.cs", 23)` übergeben wird. Für InfoPropertyChanged:

  ```csharp
  void RaisePropertyChanged([CallerMemberName] string propName = null) {
      PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propName));
  }
  // usage in set { field = value; RaisePropertyChanged(); }
  ```

  Das erspart uns `RaisePropertyChanged("FieldName")` oder `nameof(FieldName)`. Das verringert Tippfehler und erfordert
  keine Repetition des Namens, was Wartung verbessert, sollte der Name sich ändern (Rename-Refactoring erfasst
  methodenNamen aber es gab oft Strings, die verga ssen).
  Insgesamt sind Caller Infos kleinere Features, aber sehr praktisch – und (im Kontext Didaktik) auch interessant, weil
  sie zeigen, dass der Compiler sehr kontextabhängig Code generieren kann, der dem Entwickler Diagnosedaten liefert ohne
  Performance-Kosten (die Werte sind Konstanten).

<br>

## C# 6.0 – Ausdrucksfolie und Syntax-Zucker (2015)

*Veröffentlicht mit .NET Framework 4.6 und Visual Studio 2015*

**Überblick:** C# 6.0 brachte eine Reihe von **kleineren Sprachverbesserungen**, die zusammen viel Boilerplate
eliminierten und den Code knapper und klarer machen. Darunter: **Null-Conditional Operator** (`?.` – auch Null
Propagator genannt) zur eleganten Null-Prüfung, **String Interpolation** (`$"Hallo {name}"`) anstelle von
`string.Format`, **nameof**-Operator, **Expression-bodied Member** (Lambda-ähnliche Methoden/Properties), *
*Auto-Property Initializer** (Initialwert direkt bei Auto-Property), **using static** (Statische Importe), **Exception
Filters** (`catch (Exception ex) when (Bed)`), u.a. Au sserdem wurde der C#-Compiler Roslyn selbst open-source und in C#
geschrieben – was aber eher für Tools wichtig ist. Das gemeinsame Ziel vieler C# 6 Features war, **Code zu verkürzen und
typische Muster eleganter** auszudrücken.

### Null-Conditional Operator (`?.` und `?[]`)

* 📝 **Beschreibung:** Der Null-Conditional Operator `?.` erlaubt es, auf Member (Eigenschaften, Methoden) eines Objekts
  zuzugreifen, ohne vorher explizit auf `null` zu prüfen. Wenn das Objekt vor `?.` null ist, wird der gesamte Ausdruck
  zu null (bzw. bei Methodenaufruf: gibt default zurück) anstatt eine NullReferenceException zu werfen. Beispiel:
  `var len = person?.Name?.Length;` – ist `person` null, ergibt der Ausdruck null (Len vom Typ `int?`), andernfalls
  prüft er `person.Name` etc. Analog gibt es `?[]` für Indexer: `var item = array?[0]` gibt null wenn array null ist. In
  Kombination mit `??` (Null-Coalescing) kann man auch Standardwerte angeben: `int length = person?.Name?.Length ?? 0;`.
* ✅ **Motivation:** Null-Prüfungen gehörten zu den häufigsten Boilerplate in C#. Vor C# 6.0 schrieb man oft:

  ```csharp
  if(person != null && person.Name != null)
      len = person.Name.Length;
  else
      len = 0;
  ```

  oder nutzte kurze `?:`-Ausdrücke – immer wieder viel Tipperei. Mit `?.` wird das Muster **drastisch verkürzt** und
  weniger fehleranfällig (vergisst man mal einen Teil zu prüfen, droht NullRef). Das erhöht die **Lesbarkeit** (
  fokussiert auf wesentliches, nicht auf Nullcheck) und mindert Fehler. Insbesondere bei tief verschachtelten Strukturen
  `a?.b?.c?.d` ist das Gold wert – früher musste man unübersichtliche if-Kaskaden oder logische Verkettungen machen. Der
  Operator trägt zur *defensiven Programmierung* bei, weil er Nullpfade sanft abfängt, statt Crash. Er wird häufig mit
  `??` genutzt, um im Nullfall etwas zu substituieren.
* ⚠️ **Stolperfallen:** Der `?.` macht *stille* Nullpropagation – das hei sst, wenn wirklich ein Nullproblem vorliegt,
  bemerkt man es u.U. nicht, weil man es wegpropagiert. Das ist erwünscht in manchen Fällen, in anderen will man
  vielleicht doch explizit eine Exception, um einen Bug früh zu sehen. Also sollte man ihn bewusst einsetzen, wo Null
  ein erwartbarer Zustand ist, nicht reflexartig überall. Der Rückgabewerttyp bei ValueTypes wird hochgehoben zu
  Nullable: z.B. `person?.Age` wobei Age int gibt `int?`. Das muss man beachten (z.B. an Value verketten oder mit ??,
  sonst Typmismatch). Bei `?.Invoke()` (Delegate-Aufruf) ist es besonders nützlich (ersetzt `if(del != null) del();`),
  aber dann result type auch Nullable falls void -> bool? evtl. ungenutzt. Ein Randfall: `obj?.Method()` wenn Method
  void ist, ergibt der Gesamtausdruck null (vom Typ void? - was es nicht gibt, aber hier speziell: es wird als `void`
  Statement behandelt mit Nullcheck). Das hei sst man kann `obj?.M();` als Kurzform für `if(obj != null) obj.M();`
  nutzen; das ist toll, aber es hat das unbeschriebene semantics dass es Null ausblendet.
* 🎓 **Lehr-Hinweise:** Zeigen Sie ein einfaches Szenario: z.B. eine verschachtelte Objektstruktur
  `person.Adresse.Stadt.Name`. Erklären Sie, man will checken ob person, address, stadt jeweils existieren bevor Name zu
  holen. Ohne `?.`: viel if, mit `?.`: `string cityName = person?.Adresse?.Stadt?.Name;`. Testen Sie es mit person null,
  address null etc. (Ergebnis wird null, keine Exception). Auch ein Array-Beispiel: `int? first = arr?[0];` safe. Machen
  Sie ein Delegaten-Beispiel:

  ```csharp
  event EventHandler Something;
  // raise:
  Something?.Invoke(this, EventArgs.Empty);
  ```

  – Eleganz gegenüber `var tmp = Something; if(tmp != null) tmp(...);`.
  Warnen Sie, dass `?.` nicht in allen Sprachen existiert (aber viele moderne habens, JS etc.), und dass es Kette bricht
  sobald null. Als Übung: lassen Sie sie Code bereinigen mit ?. anstatt explicit null checks.
* 📌 **Beispielcode:**

  ```csharp
  Produkt produkt = null;
  // Ohne null-conditional:
  string name;
  if(produkt != null && produkt.Kategorie != null)
      name = produkt.Kategorie.Name;
  else
      name = "(unbekannt)";
  // Mit null-conditional + coalescing:
  string name2 = produkt?.Kategorie?.Name ?? "(unbekannt)";
  ```

  Funktional identisch, aber `name2`-Zuweisung ist deutlich kürzer und leichter zu lesen. Selbst wenn `produkt` z.B.
  null ist, bricht die Kette und `??` liefert "(unbekannt)". Keine Ifs nötig.
  Auch:

  ```csharp
  int? anzahl = warenkorb?.Artikel?.Count;
  Console.WriteLine($"Artikel im Korb: {anzahl ?? 0}");
  ```

  Hier falls `warenkorb` oder `Artikel`-Liste null sind, wird anzahl null und wir geben 0 aus.
  Dieses Feature wird sehr häufig genutzt in modernem C# – es ist fast stilbildend geworden für Null-Handling.

### String Interpolation (`$"..."`)

* 📝 **Beschreibung:** Mit `$` vor einem Stringliteral kann man direkt C#-Ausdrücke in `{ }` im String platzieren, die
  beim Lauf zur Ausgabe interpoliert werden. Beispiel:

  ```csharp
  string user = "Tim";
  int count = 5;
  string msg = $"Hallo {user}, Sie haben {count} neue Nachrichten.";
  ```

  Das Ergebnis wäre z.B. `"Hallo Tim, Sie haben 5 neue Nachrichten."`. In den geschweiften Klammern kann man auch
  komplexere Ausdrücke und Formatierung angeben: z.B. `{count*2}` oder `{datum:dd.MM.yyyy}`. Das erspart die Nutzung von
  `string.Format` und macht Strings mit Variablen **lesbarer** und weniger fehleranfällig (bei string.Format muss Indexe
  und passender Argumentreihenfolge managen).
* ✅ **Motivation:** String Interpolation erhöht enorm die **Lesbarkeit und Wartbarkeit** von Code, der Strings
  zusammenbaut. Es rückt die statischen und dynamischen Teile näher zusammen, ähnlich wie es in vielen anderen
  Sprachen (z.B. JavaScript ES6, Python f-strings) möglich ist. Fehler wie falsche Format-Index-Zahlen werden vermieden,
  und man kann direkt im Code sehen, was in den String einflie sst. Für Lokalisierung oder Logging ist das hilfreich.
  Letztlich ist es syntaktischer Zucker, der aber Code deutlich aufräumt. Zusammen mit verbesserter Formatierung (man
  kann in Klammern auch `:` für Formatstring nutzen, z.B. DateTime Format, Zahlenformat etc.), deckt es alles ab, was
  string.Format konnte, aber eben kompakter und typischerweise inlined.
* ⚠️ **Stolperfallen:** Die Ausdrücke in `{ }` sind normalen C#-Ausdrücken – aber man muss aufpassen mit Braces: Um
  Literale `{` oder `}` zu schreiben, muss man sie verdoppeln (`{{` `}}`). Das ist ähnlich string.Format. Wenn man
  kulturelle Formatierung will, kann man mit `$"{val:N2}"` Kultur-abhängiges Format invarant? Standard nutzt
  CurrentCulture. Um z.B. Strings mit Dollar selbst anzuzeigen, kann man kombinieren mit Verbatim:
  `$@"Folder: {pfad}\"` - hier muss man aber immer gucken, wie Escapes arbeiten. Im Grunde aber straightforward.
  Performance: Interpolation compiliert zu string.Format-Aufruf oder StringBuilder je nach Komplexität (C#10 hat
  compile-time const Interpolations für konstante Teile). Normalerweise kein Problem.
* 🎓 **Lehr-Hinweise:** Zeigen Sie Vergleich:

  ```csharp
  string s1 = "Hallo " + user + ", Ergebnis: " + (a+b);
  string s2 = string.Format("Hallo {0}, Ergebnis: {1}", user, a+b);
  string s3 = $"Hallo {user}, Ergebnis: {a+b}";
  ```

  Diskutieren: s1 ist anfällig (viele Strings, schwerer zu ändern), s2 besser aber Indexe müssen passen, s3 am klarsten.
  Studierende adaptieren das in der Regel schnell, da es in neueren Sprachen Standard ist. Als Übung: Formatieren Sie
  z.B. Währungen, Datums:

  ```csharp
  Console.WriteLine($"Heute ist der {DateTime.Now:dd.MM.yyyy}");
  Console.WriteLine($"Betrag: {betrag:C}");
  ```

  Formatstrings funktioneren analog wie string.Format.
* 📌 **Beispielcode:**

  ```csharp
  string name = "Chris";
  int alter = 28;
  Console.WriteLine($"Name: {name}, Alter in 5 Jahren: {alter + 5}");
  // Ausgabe: "Name: Chris, Alter in 5 Jahren: 33"
  ```

  Hier sieht man, dass man direkt rechnen kann im Platzhalter. Versus
  `Console.WriteLine("Name: {0}, Alter in 5 Jahren: {1}", name, alter+5)`, gewinnt Interpolation an Kürze und Klarheit.
  Noch Format:

  ```csharp
  DateTime d = DateTime.Now;
  Console.WriteLine($"Es ist {d:HH:mm} Uhr am {d:dddd}");
  ```

  Das druckt z.B. "Es ist 17:45 Uhr am Mittwoch" (je nach Kultur), was mit string.Format ähnlich ginge aber mit
  Interpolation sofort ersichtlich ist.
  Das Feature wird heutzutage sehr viel benutzt, zu Recht.

### `nameof`-Operator

* 📝 **Beschreibung:** `nameof(x)` gibt zur Compilezeit den Namen des Symbols `x` als string zurück. Beispielsweise:

  ```csharp
  class Kunde { public int Id; }
  Console.WriteLine(nameof(Kunde));       // "Kunde"
  Console.WriteLine(nameof(Kunde.Id));    // "Id"
  Kunde k = new Kunde();
  Console.WriteLine(nameof(k));           // "k"
  ```

  Also für Typen, Member, Variablen etc. Der Clou: Das ist typsicher – wenn sich das Symbol ändert (Renaming), ändert
  sich auch das nameof-Resultat, weil es neu compiliert wird. D.h. es ersetzt viele Magic Strings (z.B. Property-Namen
  in INotifyPropertyChanged).
* ✅ **Motivation:** `nameof` dient vor allem der **Refaktorierungssicherheit**. Wo man früher
  `PropertyChanged("PropName")` aufgerufen hat, kann man nun `PropertyChanged(nameof(PropName))` schreiben – kein
  Vertippen und bei Umbenennen automatisch richtig. Es wird vom Compiler in konstante Strings umgewandelt. Auch nützlich
  in Exceptions: `throw new ArgumentNullException(nameof(param));` statt "param". So kann man nie Parameter falsch
  benennen. `nameof` steigert also Codequalität und reduziert Wartungsaufwand in bestimmten Patterns. Es ist klein, aber
  immens beliebt.
* ⚠️ **Stolperfallen:** `nameof` muss ein gültiges Symbol kennen – es kann nicht irgendeinen Ausdruck nehmen. Z.B.
  `nameof(1+2)` geht nicht, weil 1+2 kein Symbol. Aber `nameof(Kunde.Id)` geht, `nameof(kundeInstanz.Id)` geht auch,
  aber zur Compilezeit wird Typ verwendet. Muss man nur wissen. Au sserdem generiert es genau den Bezeichner, nicht etwa
  den kompletten Pfad. `nameof(NamespaceA.NamespaceB.ClassX)` gibt "ClassX". Das reicht aber meist. In generischen
  Typen: `nameof(List<int>)` -> "List\`1" (inkl. Backtick syntaktisch, also man sieht generische Arity). Aber das ist
  selten Problem.
* 🎓 **Lehr-Hinweise:** Zeigen Sie es im Kontext: z.B. INotifyPropertyChanged, Parameter-Validation. Wenn Sie
  `void DoStuff(string fileName){ if(fileName==null) throw new ArgumentNullException(nameof(fileName)); }`
  demonstrieren, wird klar, es spart Magic-String "fileName". Auch mal `nameof(System.String)` etc. Dieselbe Mechanik
  hat VB übrigens mit `NameOf` auch.
* 📌 **Beispielcode:**

  ```csharp
  class Person {
      public string Name { get; set; }
      public void CheckParam(string param) {
          if(param == null)
              throw new ArgumentNullException(nameof(param));
      }
      public void OnPropertyChanged(string propertyName) {
          Console.WriteLine($"Property geändert: {propertyName}");
      }
      public void UpdateName(string newName) {
          Name = newName;
          OnPropertyChanged(nameof(Name));
      }
  }
  ```

  Hier sieht man zwei Einsätze: In `CheckParam` wird `nameof(param)` den String "param" liefern – kein Tippfehler
  möglich. In `UpdateName` wird beim PropertyChanged "Name" geliefert über nameof(Name). Sollte man die Property
  umbenennen, gibt es automatisch den neuen Namen aus. Das ist deutlich besser als `"Name"` hardcoden, was nach
  Umbenennen falsch wäre.
  Der Operator ist zur Compilezeit und gibt Konstanten; man kann z.B. ein `switch` über `nameof()` verschiedener
  Konstanten nutzen oder in Attributen (die Strings erfordern) `nameof` verwenden, da es constant is. Das Patterns hat
  die Magic Strings in vielen Codebasen nahezu eliminiert.

### Expression-bodied Members (=>)

* 📝 **Beschreibung:** C# 6 erlaubte es, kurze Methoden, Property-Getter oder Indexer in Lambda-ähnlicher Syntax zu
  definieren. Z.B.:

  ```csharp
  public override string ToString() => $"{Vorname} {Nachname}";
  ```

  statt

  ```csharp
  public override string ToString() {
      return Vorname + " " + Nachname;
  }
  ```

  Für Methoden mit einem Ausdruck, Property getter mit einem Ausdruck. In C# 6 ging das nur für Methoden und getter, in
  späteren Versionen auch für Setter, Ctor, Finalizer, etc. Der Vorteil: Weniger Klammern, return etc. Es ist rein
  syntaktischer Zucker – der Compiler wandelt das in normal Methodenbody mit Return um.
* ✅ **Motivation:** Wieder Code-Verschlankung. Für einfache Funktionen wirkt der Lambda-Stil sehr prägnant und oft
  lesbarer. Gerade in Entities/DTOs mag man z.B. `public int Alter => BerechneAlter();` definieren – das sieht knapp
  aus. Es betont, dass es eine berechnete Eigenschaft ist. Mit C# 7/8 hat sich das Konzept noch erweitert. Insgesamt
  passt es in die Linie: Lambdas populär -> warum nicht Methoden so schreiben, wenn trivial.
* ⚠️ **Stolperfallen:** Geschmackssache: Manche mögen es nicht, weil es ungewöhnlich aussieht, speziell bei mehreren
  Zeilen nicht möglich. Aber kann man dann eh nicht nutzen – nur 1 Expression. Wenn es komplexer wird, bleibt man beim
  klassischen Block. Ansonsten wenig Fallen – es ist einfach syntaktisch.
* 🎓 **Lehr-Hinweise:** Zeigen Sie vorher/nachher, z.B. ToString Example, oder eine calculcated Prop. Achten: `=>` muss
  last in signature (keine extra method braces). Nicht verwechseln mit Lambda, was Value erzeugt – hier generiert es
  Methoden.
* 📌 **Beispielcode:**

  ```csharp
  public class Kreis {
      public double Radius { get; }
      public Kreis(double radius) => Radius = radius;
      public double Flaeche => Math.PI * Radius * Radius;
      public override string ToString() => $"Kreis(R={Radius})";
  }
  ```

  Hier haben wir den Konstruktor expression-bodied (C# 7 Feature, aber egal, Konzept gleich), die Property Flaeche als
  expression-bodied get (keine set), und ToString als expression-bodied Methode. Alle sehr kompakt. Im IL sind es
  normale Methoden mit returns. Für den Lernenden: Weniger Ablenkung – Code ist fokussiert.

### Auto-Property Initializer

* 📝 **Beschreibung:** In C# 6.0 kann man Auto-Properties direkt einen Initialwert geben, auch wenn sie keinen Setter (
  read-only) haben. Z.B.:

  ```csharp
  public string Name { get; set; } = "Unbekannt";
  public DateTime ErstelltAm { get; } = DateTime.Now;
  ```

  Der Compiler initialisiert das Backing Field im Konstruktor vor dem Body (ähnlich Feldinitialisierer). Das erspart
  Konstruktor-Logik für Standardwerte. Zudem war es neu, dass get-only AutoProps initialisiert werden können (somit sind
  sie effectively readonly Properties).
* ✅ **Motivation:** Erneut: Weniger Boilerplate. Vorher:

  ```csharp
  public string Name { get; set; }
  public Person() { Name = "Unbekannt"; }
  ```

  jetzt direkt im Property definieren. Auch macht es get-only properties nützlich, indem man initial value setzen kann (
  so hat man quasi `init` semantics vor C# 9). Es vereinfacht insbesondere Immutable Types: Man kann get-only Property
  mit initializer definieren und muss keinen custom getter schreiben.
* ⚠️ **Stolperfallen:** Reihenfolge: Feld-/Property-Initialisierer laufen vor dem Konstruktor. Wenn man im Konstruktor
  denselben Prop-Wert überschreibt, hat der Konstruktor last say. Das muss man im Kopf haben, aber analog zu
  Feldinitialisierer. Au sserdem, get-only mit initializer ist nach Konstruktion unveränderlich – gut, aber man muss
  wissen, dass man die auch in Konstruktor nicht mehr ändern kann (in C# 6 war es sogar nicht erlaubt, in Ctor zu
  setzen; ab C# 7.2 oder so durfte man im Ctor get-only noch setzen *wenn* Autoprop initializer, unsicher – nein,
  get-only autoprop kann in C# 6 nur im initializer gesetzt werden und ist damit truly read-only nach type init).
* 🎓 **Lehr-Hinweise:** Zeigen Sie ein Standardbeispiel:

  ```csharp
  class File {
      public Guid Id { get; } = Guid.NewGuid();
      public string Name { get; set; } = "Neu";
  }
  ```

  So hat jede neue File-ID auto generiert, Name default "Neu". Diskutieren: Konnte man auch im Konstruktor, aber so ist
  es knapper. Machen Sie klar, dass falls man in einem bestimmten Konstruktor param was anders haben will, kann man den
  initializer überschreiben:

  ```csharp
  public File(string name) { Name = name; }
  ```

  Der initial "Neu" wird überschrieben.
* 📌 **Beispielcode:**

  ```csharp
  class Nutzer {
      public int Id { get; } = new Random().Next(1000);
      public string Status { get; set; } = "Aktiv";
      public DateTime Registriert { get; } = DateTime.Now;
  }
  var n = new Nutzer();
  Console.WriteLine($"{n.Id}, {n.Status}, {n.Registriert}");
  ```

  Das erzeugt z.B. "42, Aktiv, 01.06.2025 08:00:00". Jedes neue Nutzer-Objekt kriegt auto Id und Zeitstempel. Pre-C#6
  hätte man das in Konstruktor machen müssen. Hier nur Definition. Simpel und gut.

### Using Static

* 📝 **Beschreibung:** Mit `using static Klassenname;` kann man auf `static` Member dieser Klasse zugreifen, ohne den
  Klassennamen ständig zu schreiben. Beispiel:

  ```csharp
  using static System.Math;
  ...
  double result = Sqrt(Pow(x,2) + Pow(y,2));
  ```

  Hier wurde `Math.` weggelassen. Gilt für Konstanten auch (z.B. PI, E).
* ✅ **Motivation:** Hilft bei häufig verwendeten Utility-Klassen (Math, Console, etc.) Code knapper zu machen. Es bringt
  C# näher an Sprachen, die globale Functions haben, indem man eben so tut als wären static Methods global. In
  Domain-Specific Code kann das sinnvoll sein (z.B. Testframeworks: using static Assert => direkt AreEqual/IsTrue
  schreiben). Kleines Komfort-Feature.
* ⚠️ **Stolperfallen:** Kann Namenskonflikte schaffen, wenn zwei static imports gleiche Member haben. Dann muss man
  vollqualifizieren. Sollte daher sparsam einsetzen, nur wo es eindeutig Sinn macht (Math, Console).
* 🎓 **Lehr-Hinweise:** Zeigen Sie `using static System.Console;` und dann direkt `WriteLine("...")` ohne Console. Spart
  Tipparbeit. Oder `using static System.Math;` wie oben. Erwähnen: Der Compiler erweiterte das Namensauflösung.
* 📌 **Beispielcode:**

  ```csharp
  using static System.Console;
  using static System.Math;
  ...
  WriteLine($"Hypotenuse: {Sqrt(Pow(a,2)+Pow(b,2))}");
  ```

  Ohne using static hätten wir `Console.WriteLine` und `Math.Sqrt`, `Math.Pow`. Das Feature findet in Projekten moderate
  Verwendung – man muss es aber bewusst pflegen. In Tests sieht man es oft: using static NUnit.Framework.Assert; =>
  direkt Assert.AreEqual(...).

### Exception Filters (`when`)

* 📝 **Beschreibung:** C# 6 erlaubt `catch(SomeException ex) when (Bed)` – das `when`-Clausule ist ein Filter, der
  entscheidet, ob der Catch-Block wirklich greifen soll. Wenn `when`-Bedingung false ist, wird die Exception so
  behandelt, als hätte der Catch sie nicht gefangen, d.h. sie fliegt weiter zu nächstem Catch. Beispiel:

  ```csharp
  try { ... }
  catch(Exception ex) when (ex.Message.Contains("Ignorable")) {
      // Filter passt, dann hier behandeln
      return;
  }
  ```

  Man könnte z.B. unterschiedliche Reaktionen implementieren, oder Logging in Filter tun etc.
* ✅ **Motivation:** Feingranulare Exceptionbehandlung. Vorher musste man im Catch die Bedingung prüfen und dann evtl.
  rethrow, was aber Stacktrace anpasst (rethrow ex; setzt new throw, vs throw;), unschön. Mit Filter kann man gezielt
  fangen oder weiterwerfen ohne diese Klimmzüge. Zudem in Debugging, Filter code wird ausgeführt *ohne* den Catch als "
  gehört gefangen" markiert zu haben (d.h. im Debugger kann man Exceptions vor Filter anhalten).
* ⚠️ **Stolperfallen:** Der Filter-Ausdruck sollte keine Nebenwirkungen haben, ideal nur prüfen. Wenn man dennoch dort
  was tut, muss man bedenken, falls Filter false und Exception weiterfliegt, hat man evtl. halbfertige Operation (z.B.
  logged, aber dann niemand fängt?). Im Normalfall aber straightforward.
* 🎓 **Lehr-Hinweise:** Demonstrieren mit einem Fall:

  ```csharp
  try { ... }
  catch(IOException ex) when (ex.Message.Contains("Disk")) { ... }
  catch(IOException ex) { ... }
  ```

  Hier fängt man IOExceptions mit "Disk" getrennt von anderen IOExceptions. Vorher hätte man zwei catch of same type
  machen müssen, was nicht ging (konnte man, aber zweiter unreachable). Oder man fangt einmal und innen if. Filter
  macht's eleganter.
* 📌 **Beispielcode:**

  ```csharp
  try {
      // ...
  }
  catch (InvalidOperationException ex) when (ex.HResult == SOME_KNOWN_ERR) {
      Console.WriteLine("Known error occurred, can continue.");
  }
  catch (InvalidOperationException ex) {
      Console.WriteLine("Unexpected IOP: " + ex.Message);
      throw; // rethrow others
  }
  ```

  Hier werden bestimmte, bekannte Fehler (erkennbar am HResult oder custom property) gezielt behandelt, andere
  InvalidOperationExceptions gehen in zweiten Catch (wo wir z.B. nur loggen und rethrowen). Mit Filter ist das möglich.
  Filter sind insbesondere in Visual Basic altbekannt; C# hat's nachgezogen.

C# 6.0 enthielt noch ein paar weitere Kleinigkeiten (z.B. Index Initializer für Dictionary:
`var dict = new Dictionary<int,string> { [1] = "eins", [2] = "zwei" };` – syntactic sugar), aber die obigen sind die
prominentesten. Insgesamt resultierte Version 6 in *prägnanterem und sichererem Code*, da viele Patterns vereinfacht
wurden.

<br>

## C# 7.0 – Tuples, Pattern Matching und lokale Funktionen (2017)

*Veröffentlicht mit .NET Core 1.0/ .NET Framework 4.7 und Visual Studio 2017*

**Überblick:** C# 7.0 (und die kleinen Folge-Releases 7.1–7.3) brachte zahlreiche neue Konstrukte, mit Fokus auf *
*Datenstrukturen** und **Pattern Matching**. Die Highlights: **Value Tuples** und **deconstruction** für multiple
Rückgabewerte, ein erster Entwurf von **Pattern Matching** in `is` und `switch`, **lokale Funktionen** (Methoden
innerhalb von Methoden), **Out-Variables** (Deklaration direkt beim Ausgabeargument), **Discards** (`_` Platzhalter für
nicht genutzte Werte), **Binärliterale** (`0b1010`) und `Digit Separator` (`1_000_000`), **`ref` returns und locals** (
Referenz-Rückgaben), **`throw`-Expressions** (z.B. in ternary oder Coalesce), etc. Diese Features zielten einerseits
darauf, C# expressiver für Low-Level-Optimierungen zu machen (`ref` returns, Span-Szenarien), andererseits auf höhere
Abstraktionen (Pattern Matching ähnlich funktionaler Sprachen).

### Tuples und Dekonstruktion

* 📝 **Beschreibung:** C# 7 führte **Value Tuples** als Sprachkonstrukt ein, mit einfacher Syntax `(var1, var2, ...)` für
  Erstellung und Zuweisung. Beispiel:

  ```csharp
  (int x, int y) coords = (10, 20);
  var (a, b) = coords;  // Dekonstruktion: a=10, b=20
  ```

  Anders als die bestehenden `System.Tuple`-Referenztypen sind ValueTuples Strukturen (ValueType), effizienter und mit
  netter Syntax. Man kann optional Elemente benennen: `var tup = (Name: "Alice", Alter: 30);` – dann `tup.Name` ist "
  Alice". Methoden können mehrere Werte zurückgeben:
  `public (int sum, int count) Compute(int[] arr) { ... return (sum, count); }`. Der Aufrufer kann direkt dekonstruiert
  empfangen: `var (s, n) = Compute(data);`. Das vermeidet das Erstellen von extra Klassen oder Out-Parameter-Geplänkel.
* ✅ **Motivation:** Erleichtert **Rückgabe mehrerer Werte** und gruppiert ad-hoc Daten. Vorher war man auf out-Parameter
  angewiesen (unschön) oder auf Tuple-Klassen (heap-allokation, unhandlich) oder extra Typen definieren. Value Tuples
  machen es schnell und syntaktisch leicht. Dekonstruktion verallgemeinert dies: Nicht nur Tuples, auch eigene Typen
  können ein `Deconstruct(out ...)` definieren, sodass man sie per `var (...) = obj;` auseinandernehmen kann. Z.B. kann
  man Koordinaten-Klasse Deconstruct definieren, und dann `var (xx, yy) = myPoint;`. Das fördert ein **leichtes
  Aufteilen** von Daten. Namensgebung in Tuples macht Code lesbarer als Item1, Item2.
* ⚠️ **Stolperfallen:** Tuples sind Werttypen – Kopieren von gro ssen Tuples kann Overhead bedeuten (aber meist klein).
  Named Elements in Tuples sind nur zur Compilezeit – der IL-Typ kennt sie nur als Item1 etc., aber der Compiler mappt
  Namen auf Position. Das hei sst z.B. Method signature returning (int max, int min) und capturing as (low, high) ist
  okay – Names sind keine Teil der method signature (sie sind in Metadata als Hint, aber ignoriert beim Type identity).
  Also man kann Names beliebig umbenennen beim Assign. Nur Anzahl und Typen müssen passen. Minor: Overuse von Tuples
  kann den Code etwas kryptisch machen, besser gezielt einsetzen.
* 🎓 **Lehr-Hinweise:** Zeigen Sie altes vs neues: eine Funktion
  `Divide(int a, int b, out int quotient, out int remainder)` vs. `Divide(int a,int b) => (a/b, a%b);`. Aufrufer: alt:
  out-Parameter, neu: `var (q, r) = Divide(5,2);`. Viel eleganter. Übung: Return multiple from a single pass (like
  computing sum and avg). Machen Sie auch klar, dass `var point = (X:4, Y:5);` => point.X, Y. Und `var (x,y) = point;`.
* 📌 **Beispielcode:**

  ```csharp
  // Mehrfachrückgabe
  (int sum, int count) SumAndCount(int[] nums) {
      int s = nums.Sum();
      return (s, nums.Length);
  }
  var (gesamt, anzahl) = SumAndCount(new[]{1,2,3});
  Console.WriteLine($"Summe: {gesamt}, Anzahl: {anzahl}");  // "Summe: 6, Anzahl: 3"

  // Tupel erstellen und aufteilen
  var tup = (Name: "Bob", Punkte: 42);
  Console.WriteLine(tup.Name);         // "Bob"
  string n; int p;
  (n, p) = tup;                        // Dekonstruktion in vorhandene Variablen
  Console.WriteLine($"{n} hat {p} Punkte");  // "Bob hat 42 Punkte"
  ```

  Dies zeigt, wie natürlich das wirkt. Studierende werden es mögen, denn es erinnert an Python/JavaScript Multi-returns
  oder deconstruct assignment.
  In memory, (Name,Punkte) ist ein ValueType mit zwei Feldern. Das ist i.d.R. effizient, und man spart GC.

### Pattern Matching (C# 7.0 Basisebene)

* 📝 **Beschreibung:** C# 7 implementierte erste Pattern Matching Features:

    * **`is`-Pattern:** Man kann prüfen und casten in einem: `if(obj is Person p && p.Age > 18) { ... }`. Das
      `is Person p` macht wie früher den Typ-Check, aber zusätzlich deklariert `p` vom Typ Person im True-Zweig (kein
      Cast nötig mehr).
    * **`switch` mit Patterns:** Man kann im switch nun nicht nur konstante Werte vergleichen, sondern Patterns wie
      `case Person p when p.Age > 18:` – d.h. wenn obj eine Person ist und Alter über 18, dann dieser Case. Es gab auch
      ein `_` Pattern (Discard) für "alles andere".
      Diese Pattern Matching Ansätze erlaubten elegantere Typprüfungen und bedingte Verzweigungen.
* ✅ **Motivation:** Ziel war, C# um mächtige **Pattern Matching**-Konzepte zu erweitern, ähnlich funktionalen Sprachen (
  F# etc.), um komplexe Switches und Typtests lesbarer zu machen. Das Ersatz oft Kaskaden von `if` mit `as` casts und
  null-checks. `is`-Pattern kompakt: vorher: `if(obj is Person) { var p=(Person)obj; if(p.Age>18) {...} }` nun in einer
  Bedingung. Minimiert Fehler (Cast wird nur im True-Fall durchgeführt mit korrektem Scope). `switch` Patterns erlauben
  ausdrucksstarke Verzweigungen in einem Konstrukt statt verschachtelten if-else.
* ⚠️ **Stolperfallen:** In C# 7.0 war Pattern Matching noch begrenzt: Nur Type Pattern und im switch auch konstante
  Muster. Später in C# 8+ kamen weitere Patterns (Property patterns, tuple patterns, etc.). Also C# 7 konnte z.B. noch
  keine List deconstruction Patterns. Aber die Grundlagen kann man mischen: Der `when`-Guard im switch war noch nötig
  für zusätzliche Bed. Au sserden: Pattern Matching in switch erfordert Switch-Fallabdeckung, aber da oft Typhierarchie,
  es war manchmal tricky.
* 🎓 **Lehr-Hinweise:** Zeigen Sie `if(o is Kreis k)` vs altes `if(o is Kreis) { Kreis k=(Kreis)o; ... }`. Dann
  `switch(shape) { case Kreis k: ...; case Rechteck r when r.Breite==r.Hoehe: ...; default: ...}`. Studierende werden
  sehen, es liest sich wie "wenn shape ein Kreis -> k, wenn shape ein Rechteck und quadratisch -> r, sonst...". Weisen
  Sie hin, wie `'_'` fungiert (ersetzt default im Muster switch, je nach Syntax Variation).
* 📌 **Beispielcode:**

  ```csharp
  object obj = GetIrgendwas();
  if(obj is string s && s.StartsWith("X")) {
      Console.WriteLine($"String mit X: {s}");
  } else if(obj is int n && n >= 0) {
      Console.WriteLine($"Positive Zahl: {n}");
  }

  // Pattern Switch:
  Shape form = GetShape();
  switch(form) {
      case Circle c:
          Console.WriteLine($"Kreis mit Radius {c.Radius}");
          break;
      case Rectangle r when r.Width == r.Height:
          Console.WriteLine($"Quadrat mit Seite {r.Width}");
          break;
      case Rectangle r:
          Console.WriteLine($"Rechteck {r.Width}x{r.Height}");
          break;
      default:
          Console.WriteLine("Unbekannte Form");
          break;
  }
  ```

  Hier sieht man `obj is string s && ...`: typed s und nutzbar im Ausdruck. Und im switch: Unterscheidung nach Typ und
  optionaler Bedingung. Ohne Patterns wäre das langwieriger mit `is` + cast intern. So ist es sehr übersichtlich.
  Dieses Pattern Matching wurde in C# 8+ massiv ausgebaut, aber schon 7 war der Start.

### Lokale Funktionen

* 📝 **Beschreibung:** C# 7 erlaubt das Definieren von Funktionen *innerhalb* einer Methode. Syntax:

  ```csharp
  void Outer() {
      int LocalAdd(int a, int b) => a + b;
      Console.WriteLine(LocalAdd(2,3));
  }
  ```

  Die lokale Funktion `LocalAdd` ist nur in Outer sichtbar. Sie kann auf Variablen aus Outer zugreifen (Closures ähnlich
  Lambdas). Anders als Lambdas können lokale Funktionen auch Generics sein, Iteratoren (yield) oder async – flexible.
  Und sie haben keinen Overhead eines Delegate (wenn nicht gebraucht als Delegate).
* ✅ **Motivation:** Erlaubt **strukturieren von Code** ohne die Sichtbarkeit zu vergrö ssern. Früher hat man oft private
  Hilfsmethoden in der Klasse erstellt, die aber nur von einer Methode genutzt wurden – jetzt kann man sie direkt dort
  definieren, wo gebraucht. Erhöht Kapselung und Lesbarkeit (Hilfsfunktionen tauchen im globalen Scope nicht auf). Au
  sserdem kann man rekursive lokale Hilfsfunktionen definieren, was mit Lambdas unschön war (sich selbst referenzieren
  in Lambda war komplexer). Generell, es ist syntactic sugar um methodische Abstraktion auf Block-Ebene zu erlauben.
* ⚠️ **Stolperfallen:** Die lokalen Funktionen folgen scoping – Name collisions mit outer variables können. Und da sie
  auf Outer-Vars zugreifen können, besteht analog zu Lambdas das Capturing. Aber da es im selben Stackframe passiert (
  keine Heap-Allocation es sei denn als Delegate), ist es effizienter als Lambda in den meisten Fällen. Manche
  debattieren Code-Readability – aber wenn klein und purposeful, okay.
* 🎓 **Lehr-Hinweise:** Erklären, wann man es braucht: Hilfslogik, die man nicht überall will. Zeigen Sie z.B.
  Implementation einer rekursiven Fibonacci:

  ```csharp
  int Fib(int n) {
      int Compute(int k) => k <= 1 ? k : Compute(k-1) + Compute(k-2);
      return Compute(n);
  }
  ```

  Hier ist Compute lokal, leichter zu verifizieren als separate global. Oder Quicksort partition-Funktion local.
* 📌 **Beispielcode:**

  ```csharp
  // Beispiel: lokale Hilfsfunktion für Berechnung in einer Methode
  public static int SumOfSquares(int[] numbers) {
      int Square(int x) => x * x;
      int sum = 0;
      foreach(int num in numbers) {
          sum += Square(num);
      }
      return sum;
  }
  ```

  `Square` ist hier nur relevant für die Summenberechnung; man muss sie nicht als separate Method der Klasse haben.
  Macht Code kompakter, logisch zusammenhängend.
  Noch ein:

  ```csharp
  void Process(string input) {
      if(string.IsNullOrEmpty(input)) return;
      // Lokale Funktion für Zwischenschritt
      string Clean(string s) => s.Trim().ToLower();
      string cleaned = Clean(input);
      // ... weiter mit cleaned
  }
  ```

  Hier definieren wir quick Clean-Funktion, anstatt Lamba oder duplizieren Trim/ToLower.
  So lernt man, Methoden logischer zu gruppieren.

### Out-Variables und Discards

* 📝 **Beschreibung:** C# 7 ermöglicht Deklaration von out-Variablen direkt im Aufruf, anstatt vorher extra. Z.B.:

  ```csharp
  if(int.TryParse(str, out int zahl)) {
      Console.WriteLine(zahl * 2);
  }
  ```

  Hier wird `zahl` innerhalb von if-Block deklariert. Vorher musste man `int zahl; if(int.TryParse(str, out zahl)) ...`.
  Wenig revolutionär, aber bequemer. `Discards` sind `_` Platzhalter für Variablen, die man ignorieren will, z.B.:

  ```csharp
  dict.TryGetValue(key, out _); 
  // out _ hei sst: Wert wird verworfen, uns interessiert nur bool-Erfolg
  ```

  Oder in Patterns `if(obj is Person _)` – hier \_ matcht Person, aber ignoriert Zuweisung (d.h. einfach nur Typcheck).
* ✅ **Motivation:** Out-Var: **Scope-Verkleinerung** und Syntax-Kürzung. Spart eine Zeile und potential for misuse (
  manche haben out var vor if deklariert und dann versehentlich vor if genutzt obwohl TryParse fail). Now it's nicely
  limited. Discards: Verdeutlichen, dass wir den Wert nicht brauchen – keine unnötige Var. Und der Compiler wei ss, `_`
  wird nicht genutzt, kann vllt. optimieren oder zumindest Warnungen quellenahe suppressed.
* ⚠️ **Stolperfallen:** Out-var Variation: Der Gültigkeitsbereich der out-Var ist ab dem Aufruf-Statement bis Ende
  Block. Muss man wissen bei Namensgleichheit etc. Aber trivial. Discard: `_` kann beliebig oft benutzt werden (jedes
  `_` ist separate implizite Var).
* 🎓 **Lehr-Hinweise:** Zeigen Sie TryParse alt vs neu. Und was wenn parse fail, alt: value uninteressant; neu: value
  existiert nur in if. Discard:

    * Logging method: `logger.Log(message, out _);` (vllt. hypothetisch).
    * Pattern: `if(o is int _) { ... }` anstatt `if(o is int) { ... }` – tatsächlich kann man in c#7 auch einfach if(o
      is int) nutzen, so discard pattern war anfangs nur in switch relevant. Aber anyway.
* 📌 **Beispielcode:**

  ```csharp
  if(DateTime.TryParse(input, out DateTime datum)) {
      Console.WriteLine($"Tag: {datum.Day}");
  } else {
      Console.WriteLine("Ungültiges Datum");
  }

  // Discard im Dictionary lookup:
  if(cache.TryGetValue(key, out _)) {
      Console.WriteLine("Key ist vorhanden (Wert egal)");
  }
  ```

  Hier ersparen wir uns die separate `DateTime datum;` Deklaration. Und im zweiten, wir signalisieren klar, uns
  interessiert nur, ob key existiert, den Wert ignorieren wir.
  Man kann auch mehrere out discards: e.g. `tuple.Deconstruct(out _, out int y);` – da ignorieren wir erste Komponente,
  nehmen zweite in y.
  Diese Kleinigkeiten polieren die Sprache.

<br>

*(C# 7.1, 7.2, 7.3 fügten noch weitere Verfeinerungen hinzu, z.B. Async Main (7.1), mehr Patterns (7.1 generics in
is), `in`-Parameter und `ref readonly` (7.2) für Performance, `private protected` Access (7.2), feste `Span<T>`-basierte
types (7.2/7.3), neue Compileroptionen und kleinere Syntaxerweiterungen. Diese sind wichtig in speziellen Fällen (
Performance, Unsafe-Code), aber werden hier der Kürze halber nicht im Detail ausgeführt.)*

<br>

## C# 8.0 – Nullable Reference Types und mehr (2019)

*Veröffentlicht mit .NET Core 3.0 und C# 8 Compiler (VS 2019)*

**Überblick:** C# 8.0 führte mehrere gro sse Features ein, allen voran **Nullable Reference Types** (NRT) – eine
drastische Änderung, um NullReferenceExceptions bereits zur Compilezeit zu erkennen. Daneben kamen **Async Streams** (
IAsyncEnumerable + `await foreach`), **Default Interface Methods** (Standardimplementierungen in Interfaces), **Pattern
Matching Erweiterungen** (Switch Expressions, Property Patterns, Tuple Patterns, Positional Patterns), **using
Declarations** (kurze Ressourcennutzung), **Indices und Ranges** (`^`-Index von hinten, `x..y` Slices), *
*Null-Coalescing Assignment** (`??=`), u.a. Au sserdem wurde C# 8 an .NET Core gebunden – manche Features funktionieren
nur dort (z.B. Default Interface). Insgesamt macht C# 8.0 die Sprache nochmals vielseitiger, von besserer
Null-Sicherheit bis hin zu neuen Paradigmen wie Streams und patternbasiertes Programmieren.

### Nullable Reference Types (NRT)

* 📝 **Beschreibung:** Mit NRT wurde das C#-Typensystem erweitert, Referenztypen auch als "nullable" oder "non-nullable"
  zu differenzieren **auf Source-Ebene**. Konkret: In C# 8 ist per Option ein deklarierter Referenztyp wie `string` nun
  standardmä ssig als "NonNull" betrachtet – man sollte ihm keinen null zuweisen. Will man ausdrücken, dass er null sein
  darf, markiert man ihn mit `?`, z.B. `string? name`. Der Compiler warnt nun, wenn man versucht, einer NonNull-Variable
  null zuzuweisen oder wenn man eine Nullable-Var verwendet ohne Nullcheck. Beispiel:

  ```csharp
  string? s = null;
  Console.WriteLine(s.Length); // Warnung: s könnte Null sein
  if(s != null) {
      Console.WriteLine(s.Length); // OK innerhalb Nullprüfung
  }
  ```

  Im Gegensatz zu Nullable Value Types (die es seit C# 2 gibt) ist dies *rein auf Kompiler-Analyse* basierend – zur
  Laufzeit sind string und string? beide vom gleichen CLR-Typ. Der Nutzen liegt in den Warnungen, die Null-Fehler früh
  aufdecken. Man kann mittels Attributen Annotationen im Code (z.B. Library) vornehmen, wo Null erlaubt ist (z.B.
  `[MaybeNull]` in generischen), aber grösstenteils macht es der Compiler automatisch. Für Backwards-Compat ist NRT
  *opt-in* pro Projekt oder Datei (nullable enable).
* ✅ **Motivation:** Der berüchtigte *"billion-dollar mistake"* NullReferenceException ist die häufigste Exception in
  .NET. NRT liefert ein **statisches Analysetool** dagegen: Entwickler sehen beim Kompilieren, wo potentielle Nullrefs
  drohen. Endziel: Besser dokumentierter Code (man sieht `Type?` und wei ss, hier kann null kommen), weniger Nullchecks
  zur Laufzeit (nur wo nötig) und generell robustere Software. Anders als viele statisch typed languages, hatte C# bis
  dahin keine Möglichkeit klar anzugeben, ob z.B. eine Methode `string GetName()` null zurückgeben könnte oder nicht.
  Nun kann man `string? GetName()` schreiben, was dem Aufrufer signalisiert, Achtung, null möglich, bitte prüfen. Das
  ist ein gro sser Gewinn in Selbstdokumentation und Vermeiden von Bugs.
* ⚠️ **Stolperfallen:** Es ist **kein Laufzeit-Feature** – d.h. man kann trotzdem null in NonNull reinschmuggeln via
  Unboxing, Reflection, oder Abschalten der Warnings. Der Schutz ist nicht 100% Garant, aber praktischer. Altes Code hat
  das Problem, dass alle Referenzen erst als NonNull gelten (oder als Nullable?), weshalb es Breaking wäre; daher ist es
  opt-in. Beim Mischen von Code mit und ohne NRT muss man auf attributbasierte Nullability (der Compiler fügt
  `NullableContext` und `[MaybeNull]` etc. im Metadata hinzu). Das kann kompliziert sein. Im Alltagsgebrauch: anfangs
  viele Warnungen in gro ssem Projekt, muss man eventuell quellcode adaptieren (z.B. propertien mit `= null!`
  initialisieren um dem Compiler "ja ist später gesetzt" zu signalisieren). Das `!`-Operator (Null-Forgiving, e.g. `s!`)
  existiert, um bewusst dem Compiler zu sagen "hier bin ich sicher, dass nicht null" (unterdrückt Warnung) – sollte
  sparsam verwendet werden und je mit guten Grund.
* 🎓 **Lehr-Hinweise:** Für Neulinge kann NRT gleich als normal beigebracht werden: "In C#, reference types sind per
  default non-nullable, falls null erlaubt einfach Typ? nutzen." Zeigen Sie, wie Compiler warnt: Code mit
  `string s = null;` – Warnung. Und `s.Length` – Warnung (vielleicht "use of uninitialized (null) var"). Dann
  `string? s = null;` – keine Warnung auf Zuweisung, aber `s.Length` weiterhin Warnung. Nach Nullcheck warnungsfrei.
  Machen Sie deutlich, dass es ein opt-in Feature ist (kann in Playground anfangs disabled sein). Und analog:
  Parameter-Null Handling:

  ```csharp
  void Print(string text) { Console.WriteLine(text.Length); }
  Print(null);
  ```

  Hier warnt Compiler beim Aufruf, dass null als NonNull param übergeben wird. Weist auf Problem.
* 📌 **Beispielcode:**

  ```csharp
  string? eingabe = Console.ReadLine();
  if(string.IsNullOrEmpty(eingabe)) {
      Console.WriteLine("Keine Eingabe");
  } else {
      // Hier wei ss der Compiler eingabe ist nicht null
      Console.WriteLine($"Eingabe hat {eingabe.Length} Zeichen");
  }
  ```

  Ohne NRT würde man vielleicht erst bei Laufzeit NullRef kriegen, wenn man `.Length` auf null macht. Mit NRT warnt der
  Compiler sogar schon bei `Console.WriteLine(eingabe.Length)` falls man die Nullprüfung weglässt. Das zwingt einen,
  bewusst Null abzufangen (wie oben).
  Grö sseres Beispiel:

  ```csharp
  public Person? Suche(string name) { ... } // kann null zurückgeben
  Person? p = Suche("X");
  Console.WriteLine(p.Name); // Warnung: p könnte null (obwohl .Name selbst nonnull ist)
  ```

  Der Entwickler wird angestupst, erst `if(p != null) Console.WriteLine(p.Name);`.
  So reduziert man potentielle Exceptions.

### Asynchrone Streams (IAsyncEnumerable, `await foreach`)

* 📝 **Beschreibung:** Async Streams bauen auf `IAsyncEnumerable<T>` auf, einem Interface ähnlich IEnumerable, aber
  dessen MoveNext asynchron erfolgt (gibt Task<bool> zurück). C# 8 erlaubt es, über solche asynchronen Sequenzen mit
  `await foreach` zu iterieren. Beispiel:

  ```csharp
  async IAsyncEnumerable<int> ZahlenStream() {
      for(int i=0; i<10; i++) {
          await Task.Delay(100);
          yield return i;
      }
  }

  await foreach(int n in ZahlenStream()) {
      Console.WriteLine(n);
  }
  ```

  Hier liefert `ZahlenStream` verzögert Zahlen. Der `await foreach` wartet jeweils, bis nächstes Element bereit ist. Das
  Muster ermöglicht Streams von Daten, die nach und nach asynchron ankommen (z.B. zeilenweises Lesen aus Netz), mit
  bequemer Syntax zu konsumieren.
* ✅ **Motivation:** Wie Async/Await single value vereinfachte, tun Async Streams das für Sequenzen. Vorher hätte man
  entweder alle Ergebnisse sammeln müssen (ineffizient in memory) oder event/callback-basiert Streams verarbeitet. Jetzt
  kann man *pull-based*, asynchron auf eine Datenquelle zugreifen. Das Align mit `yield return` und `await` – man kann
  also in einer Methode asynchron Daten generieren (warten, dann yield, dann wieder). Szenarien: Live-Datenfeeds (z.B.
  UI-Echtzeitupdates), gro sse Datenmengen streamen, reaktive Programmierung. Es ist integraler Teil von gRPC and
  SignalR in .NET (Hub streaming).
* ⚠️ **Stolperfallen:** IAsyncEnumerable muss per `await foreach` enumeriert werden (man kann es auch von Hand, aber
  unschön). Braucht .NET Core 3+ typically. Bei Abbruch (z.B. break aus Loop oder Cancel) sollte man CancelationToken an
  IAsyncEnumerable Methoden optional definieren (via `with Cancellation` pattern). Falls Producer schneller als
  Consumer, staut sich evtl. an – man muss Rate limiting ggf. bedenken. Anfänglich kann es Verwirrung stiften, wie es
  zusammenhängt mit normal IEnumerable – sie sind separate, nicht interoperabel, man muss adaptieren falls nötig.
* 🎓 **Lehr-Hinweise:** Erklären mit realem Bild: "Stell dir vor, du willst 1 Mio. Datensätze aus DB laden und
  verarbeiten, aber nicht erst alle laden dann verarbeiten (speicherlastig), sondern häppchenweise: Async Streams."
  Zeigen Code wie oben. Machen vllt. Simples Bsp:

  ```csharp
  async IAsyncEnumerable<string> ZeilenLesenAsync(string pfad) { 
      using var reader = new StreamReader(pfad);
      string? line;
      while((line = await reader.ReadLineAsync()) != null) {
          yield return line;
      }
  }
  // usage:
  await foreach(var line in ZeilenLesenAsync("data.txt")) { ... }
  ```

  Das leuchtet ein: man kann Zeile für Zeile mit minimalem memory verarbeiten.
* 📌 **Beispielcode:**

  ```csharp
  // Asynchroner Countdown als Stream
  async IAsyncEnumerable<int> CountDown(int start) {
      for(int i = start; i >= 0; i--) {
          yield return i;
          await Task.Delay(1000);
      }
  }

  await foreach(int sec in CountDown(3)) {
      Console.WriteLine($"Noch {sec} Sekunde(n)...");
  }
  Console.WriteLine("Lift-off!");
  ```

  Dieser Code wartet jede Sekunde und gibt Wert zurück, und im Konsum-Loop können wir nach und nach darauf reagieren.
  Die Ausgabe kommt pro Sekunde, nicht erst nach 3 Sekunden alle zusammen.
  Das Crisp: `await foreach` ist analog zu normalen foreach, aber "awaitable".
  Dies war langerwartet (andere Sprachen wie JavaScript hatten `for await` ähnliches, Python `async for`).

### Default Interface Methods

* 📝 **Beschreibung:** C# 8 erlaubt es, in Interfaces einen Standard-Body für Methoden zu definieren. Z.B.:

  ```csharp
  public interface ILogger {
      void Log(string msg) {
          Console.WriteLine($"{DateTime.Now}: {msg}");
      }
  }
  ```

  Klassen, die ILogger implementieren, können nun entweder Log override-n (eigene Implementation) **oder nichts tun**,
  dann gilt die Standardimplementierung. Damit ähneln Interfaces nun mehr abstrakten Klassen mit optionalem
  Implementationsteil. Es geht auch für Properties etc. Hinter den Kulissen benötigt das CLR-Unterstützung (daher .NET
  Core 3).
* ✅ **Motivation:** Hauptgrund war, .NET-APIs entwickeln zu können ohne das Diamantproblem mit Interfaces – also in
  zukünftigen .NET-Versionen Interfaces erweiterbar machen, ohne alle implementierenden Klassen aufbrechen zu müssen. (
  Vorher, um eine neue Methode in ein Interface zu tun, hätte man Breaking changes oder neue Interfacevererbung machen
  müssen; nun kann man Default Implementation als Backfill reintun.) Für Benutzer: es ermöglicht Mixins-ähnliche
  Patterns, wo man Interface Code mitliefern kann. Z.B. Interface IMovable hat Move() und vielleicht Hilfsmethode
  MoveBy(dx,dy) mit default Implementation (die ruft X+=dx, Y+=dy). Dann jede implementing class hat MoveBy automatisch.
* ⚠️ **Stolperfallen:** War/ist leicht kontrovers, da es das klare Konzept "Interface=kein Code" bricht. Und es kann zu
  Diamond (Mehrfachvererbung) Problem kommen: Wenn Klasse 2 Interfaces mit gleichen default method implementiert, gibts
  Conflict – C# erfordert in so Fall, man override explizit oder quell Ambiguity. Die Implementation in IL generiert
  virtuelle Methoden, d.h. es ist auf .NET runtime Ebene recht komplex (vtable dispatch). Braucht neuere runtimes; in
  .NET Framework 4.8 nicht unterstützt, aber man kann compiled libs mit default interface methods, Clients on 4.8
  ignorieren Default (was passiert? Glaube es crasht oder ruft die method nicht...deshalb primär .NET Core).
* 🎓 **Lehr-Hinweise:** Erklären, warum: Evolution bestehender Interfaces. Als Übung: definieren Interface IA mit default
  `void Do() => Console.WriteLine("IA default");`, dann Klasse C : IA aber ohne Do, dann `new C().Do();` zeigt default.
  Dann definieren IB: IA + IB default, und Klasse D : IA, IB, none override – was passiert? (Muss vollqualifizieren?
  Actually C# prohibits not overriding if conflict). Interessant. Aber kann skip if too deep.
* 📌 **Beispielcode:**

  ```csharp
  interface IGreeter {
      void Greet(string name) {
          Console.WriteLine($"Hello, {name}!");
      }
  }
  class GreeterService : IGreeter { }  // keine eigene Implementation
  // Nutzung:
  IGreeter greeter = new GreeterService();
  greeter.Greet("Anne");  // nutzt Default-Implementierung aus Interface
  ```

  Ausgabe: "Hello, Anne!" – Die Klasse GreeterService hat Greet nicht implementiert, aber durch Default-Method im
  Interface funktioniert der Aufruf und nutzt den Interfacecode.
  Wenn GreeterService aber `void Greet(string name) => Console.WriteLine($"Hi, {name}");` definierte, würde diese
  Implementation verwendet.
  In .NET libs hat man das genutzt, um z.B. IEnumerable<T>.GetEnumeratorAsync optional zu machen (Beispiel, nicht 100%
  real).
  Das Feature erfordert gutes Verständnis wann einzusetzen (nicht übermä ssig, sonst lieber abstract classes).

### Weitere Pattern-Matching Erweiterungen (Switch Expressions, Property Patterns, etc.)

* 📝 **Beschreibung:** C# 8 baute Pattern Matching stark aus:

    * **Switch Expressions:** eine neue, expression-basierte Form, z.B.

      ```csharp
      string beschreibung = shape switch {
          Circle c => $"Kreis Radius {c.Radius}",
          Rectangle { Width: var w, Height: var h } when w == h => $"Quadrat {w}",
          Rectangle r => $"Rechteck {r.Width}x{r.Height}",
          _ => "unbekannt"
      };
      ```

      Das ist ein Ausdruck (mit Ergebnis), nicht Statement. Spart Code, kein break etc.
    * **Property Patterns:** Im pattern kann man ein Objekt nach inneren Properties matchen, wie oben
      `{ Width: var w, Height: var h }` oder z.B. `case Person { Address.City: "Berlin" }` (if Person und City == "
      Berlin").
    * **Tuple Patterns:** Patterns können Tuples matchen, z.B.

      ```csharp
      (int x, int y) = coords;
      string quadrant = (x,y) switch {
          (>=0, >=0) => "QI",
          ( <0, >=0) => "QII",
          ...
      };
      ```

        * **Positional Patterns:** Erlauben, über Deconstruct in patterns zu matchen. Etwa

      ```csharp
      Point p = ...
      bool onAxis = p is (0, _) or (_, 0); 
      ```

      Hier ruft er p.Deconstruct(out x,out y) implizit, dann vergleicht.
* ✅ **Motivation:** Noch ausdrucksstärkere, deklarative Mustererkennung. Switch Expressions insbesondere machen Code
  knapper und Fehlermeldungen bei Non-Exhaustive Patterns (neuer, streng optional). Patterns entlasten traditionelle
  if-cascades noch mehr.
* ⚠️ **Stolperfallen:** Das "=>" im Switch Expression oft verwechselt mit Lambda in Syntax. Man muss immer ", ..."
  trennen, und am Ende default via `_ =>`. Pattern matching intensives use kann performance beeinflussen, aber minimal.
  Muss auf Reihenfolge achten, first match counts.
* 🎓 **Lehr-Hinweise:** Zeigen sie obiges shape switch expression. Zeigen Tuple pattern Bsp:

  ```csharp
  static string FizzBuzz(int n) => (n % 3, n % 5) switch {
      (0, 0) => "FizzBuzz",
      (0, _) => "Fizz",
      (_, 0) => "Buzz",
      _ => n.ToString()
  };
  ```

  Das ist modern, knapp, man sieht muster (Divisibility by 3 and 5).
* 📌 **Beispielcode:**

  ```csharp
  string DescribeNumber(int n) => n switch {
      < 0 => "negativ",
      0 => "null",
      > 0 and <= 10 => "klein",
      > 10 => "gro ss"
  };
  ```

  Hier wurde auch ein neues pattern "and" (C# 9 introduced that, but the example indicates how it's used, albeit
  logically part of 9, might fudge that?). It reads elegantly.
  Or property:

  ```csharp
  bool IsAdult(Person person) => person is { Age: >= 18 };
  ```

  True if person.Age >= 18, else false. That's a property pattern.
  These examples illustrate how pattern matching turned more powerful with each release.

*(C# 9, 10, 11, 12 bringen weitere Features: Records (C# 9), `init`-only setters (C# 9), top-level statements (C# 9),
improved pattern matching (Relational, Logical patterns in C# 9; `and`, `or`, `not` in C# 9), `record structs` und
globale using (C# 10), `required` Properties und `file-scoped` types (C# 11), Raw-Strings (C# 11), und in C# 12 Primary
Constructors, Collection Expressions etc. Diese neueren Features werden hier aus Platzgründen nur genannt – die oben
behandelten Versionen bis C# 8 decken bereits die wichtigsten Konzepte ab. Für C# 9–12 siehe entsprechende
Dokumentation.)*

