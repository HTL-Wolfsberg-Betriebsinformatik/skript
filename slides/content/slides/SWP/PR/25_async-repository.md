---
theme: seriph
routerMode: hash
title: Asynchroner Datenzugriff
info: |
  ## Asynchroner Datenzugriff
  Repository und async/await · am Beispiel OnlineShop
background: https://raw.githubusercontent.com/HTL-Wolfsberg-Betriebsinformatik/skript/refs/heads/main/slides/content/slides/background-cover-16-9.webp
class: text-center
drawings:
    persist: false
transition: slide-left
mdc: true
layout: cover
hideInToc: true
download: true
export:
    format: pdf
    dark: false
    withClicks: true
    withToc: true
selectable: true
---

# Asynchroner Datenzugriff

## *Repository · async/await*

---
hideInToc: true
---

# Inhalt

<Toc minDepth="1" maxDepth="1" />

---
layout: section
---

# Aufräumen

## Das Repository

---
hideInToc: true
---

# Das Problem: SQL überall

<v-clicks>

- Bisher steht der Datenzugriff direkt in `Main` oder in Button-Klicks.
- Der Connection String wird an vielen Stellen kopiert.
- Dieselbe Abfrage (z. B. „alle Artikel“) wird mehrmals geschrieben.
- Ändert sich die Datenbank, muss man das ganze Projekt durchsuchen.

</v-clicks>

<div v-click class="mt-6 text-xl font-bold text-center">
Ziel: Ein Ort für die Verbindung, eine Klasse pro Tabelle.
</div>

---
hideInToc: true
---

# DbConfig: ein Ort für die Verbindung

<div style="--slidev-code-font-size: 0.64rem; --slidev-code-line-height: 1.35;">

```csharp {all|3-4|6-11|all} [DbConfig.cs]
public static class DbConfig
{
    private const string ConnectionString =
        "Server=(localdb)\\MSSQLLocalDB;Database=OnlineShop;Integrated Security=true;TrustServerCertificate=true";

    public static SqlConnection VerbindungOeffnen()
    {
        var con = new SqlConnection(ConnectionString);
        con.Open();
        return con;
    }
}
```

</div>

<v-clicks class="text-sm">

- `static class`: Es gibt keine Objekte davon, Aufruf direkt über `DbConfig.VerbindungOeffnen()`.
- Der Connection String ist `private`. Nur `DbConfig` kennt ihn.
- `VerbindungOeffnen()` erzeugt eine Verbindung, öffnet sie und gibt sie zurück.

</v-clicks>

<Merke>

Wer die Verbindung holt, schließt sie auch wieder: `using var con = DbConfig.VerbindungOeffnen();`

</Merke>

<!--
- Wechselt der Server (z. B. von LocalDB auf `.\SQLEXPRESS`), ändert man genau eine Zeile.
- In echten Projekten steht der Connection String in einer Konfigurationsdatei (`appsettings.json`), das Prinzip bleibt gleich.
-->

---
hideInToc: true
---

# Ordnung: das Repository

Kein SQL in `Main` oder in Button-Klicks. Der gesamte Datenzugriff für Artikel steckt in einer Klasse.

<div style="--slidev-code-font-size: 0.64rem; --slidev-code-line-height: 1.35;">

<div class="grid grid-cols-2 gap-4">
<div>

```csharp [ArtikelRepository.cs]
public class ArtikelRepository
{
    public List<Artikel> GetAll() { … }
    public Artikel? GetById(int id) { … }
    public int Insert(Artikel artikel) { … }
    public bool Update(Artikel artikel) { … }
    public bool Delete(int id) { … }
}
```

</div>
<div>

```csharp [Program.cs]
// Das Programm sieht kein SQL mehr
var repo = new ArtikelRepository();
foreach (Artikel a in repo.GetAll())
    Console.WriteLine($"{a.Bezeichnung}: {a.Preis:C}");
```

</div>
</div>

<Merke>

**„Repository“** ist ein Entwurfsmuster (*en: Design Pattern*), das den Zugriff auf Datenquellen abstrahiert und eine klare Trennung zwischen Geschäftslogik und Datenzugriffsschicht ermöglicht.

</Merke>

</div>

<!--
- Pro Tabelle ein Repository: `ArtikelRepository`, `KundeRepository`, `BestellungRepository`, …
- Die Methodennamen (GetAll, GetById, Insert, Update, Delete) sind eine verbreitete Konvention (CRUD).
- Ausblick: Mit einem Interface `IArtikelRepository` lässt sich die Implementierung später gegen EF Core tauschen.
- Warum nicht `static`? Eine statische Klasse kann kein Interface implementieren, lässt sich nicht für Tests austauschen (Fake-Repository) und nicht per Konstruktor übergeben (Dependency Injection). Später bekommt das Repository außerdem Zustand, z. B. einen `DbContext`. `DbConfig` ist dagegen reine Konfiguration, die nie ausgetauscht wird. Faustregel: `static` für zustandslose Hilfsfunktionen, Objekte für alles, was man austauschen, testen oder übergeben will.
-->

---
hideInToc: true
---

# ArtikelRepository: GetById

<div style="--slidev-code-font-size: 0.58rem; --slidev-code-line-height: 1.3;">

```csharp {all|5|6-9|11-12|14-20|all} [ArtikelRepository.cs]
public class ArtikelRepository
{
    public Artikel? GetById(int id)
    {
        using var con = DbConfig.VerbindungOeffnen();
        using var cmd = new SqlCommand(
            "SELECT Id, Bezeichnung, Preis, Lagerstand FROM Artikel WHERE Id = @id", con);
        cmd.Parameters.Add("@id", SqlDbType.Int).Value = id;
        using var reader = cmd.ExecuteReader();

        if (!reader.Read())
            return null;   // nicht gefunden

        return new Artikel
        {
            Id          = reader.GetInt32(reader.GetOrdinal("Id")),
            Bezeichnung = reader.GetString(reader.GetOrdinal("Bezeichnung")),
            Preis       = reader.GetDecimal(reader.GetOrdinal("Preis")),
            Lagerstand  = reader.GetInt32(reader.GetOrdinal("Lagerstand"))
        };
    }

    // GetAll, Insert, Update, Delete nach demselben Muster
}
```

</div>

<Merke>

Jede Methode holt sich ihre Verbindung über `DbConfig.VerbindungOeffnen()` und schließt sie mit `using` am Ende der Methode.

</Merke>

<!--
- `using` schließt die Verbindung auch bei einer Exception.
- Bezug zu den Threads: `SqlConnection` ist nicht threadsicher. Darum gilt: pro Vorgang eine eigene Verbindung. Das Connection Pooling sorgt dafür, dass das trotzdem schnell ist.
- `GetAll`, `Insert`, `Update` und `Delete` funktionieren nach demselben Muster (Insert mit `OUTPUT INSERTED.Id` und `ExecuteScalar`, Update/Delete mit `ExecuteNonQuery() > 0`).
- Übungsaufgabe: `ArtikelRepository` vollständig implementieren, danach `KundeRepository` nach demselben Muster.
-->

---
layout: section
---

# async/await

## Warten, ohne zu blockieren

---
hideInToc: true
---

# async/await: Warum?

<v-clicks>

- Eine Datenbankabfrage dauert, das Programm **wartet**.
- In WinForms/WPF friert die Oberfläche ein.
- Ein Webserver blockiert pro Anfrage einen Thread, bei vielen Benutzern wird das zum Problem.
- Mit **async/await** gibt das Programm die Kontrolle ab, während die Datenbank arbeitet.

</v-clicks>

<!--
Wiederholung aus dem Foliensatz „Threads, Tasks und async/await“. Hier genügt das Prinzip: „Während ich warte, darf etwas anderes passieren.“
-->

---
hideInToc: true
---

# Von sync zu async

Eine „langsame Abfrage“, simuliert mit einer Wartezeit:

<div style="--slidev-code-font-size: 0.7rem; --slidev-code-line-height: 1.4;">

````md magic-move
```csharp
static int AnzahlArtikel()
{
    Thread.Sleep(2000);   // die Datenbank „arbeitet“, der Thread ist blockiert
    return 42;
}

int anzahl = AnzahlArtikel();
Console.WriteLine($"{anzahl} Artikel");
```
```csharp
static async Task<int> AnzahlArtikelAsync()
{
    await Task.Delay(2000);   // warten, ohne den Thread zu blockieren
    return 42;
}

int anzahl = await AnzahlArtikelAsync();
Console.WriteLine($"{anzahl} Artikel");
```
````

</div>

<!--
- `Thread.Sleep` blockiert, `Task.Delay` wartet asynchron. Genau dasselbe passiert später mit `ExecuteReader` und `ExecuteReaderAsync`.
- Mit Top-Level-Statements darf `await` direkt in `Program.cs` stehen.
-->

---
hideInToc: true
---

# Die Regeln

<v-clicks>

- `async` in der Signatur erlaubt `await` in der Methode.
- Rückgabetyp: `T` wird zu `Task<T>`, `void` wird zu `Task`.
- Der Methodenname endet auf **`Async`**: `GetAll()` wird zu `GetAllAsync()`.
- `await` wartet auf den `Task` und liefert den Wert: `int n = await AnzahlArtikelAsync();`
- async „steckt an“: Wer `await` verwendet, muss selbst `async` sein, bis hinauf zu `Main`.

</v-clicks>

<Achtung v-click>

Kein `.Result` und kein `.Wait()`: Das blockiert wieder und kann zu Deadlocks führen. `async void` nur bei Event-Handlern (Button-Klick).

</Achtung>

---
hideInToc: true
---

# ADO.NET: sync und async

<div class="text-sm">

| sync | async |
|---|---|
| `con.Open()` | `await con.OpenAsync()` |
| `ExecuteScalar()` | `await ExecuteScalarAsync()` |
| `ExecuteNonQuery()` | `await ExecuteNonQueryAsync()` |
| `ExecuteReader()` | `await ExecuteReaderAsync()` |
| `reader.Read()` | `await reader.ReadAsync()` |
| `using var` | `await using var` |
| `List<Artikel>` als Rückgabe | `async Task<List<Artikel>>` |

</div>

<Merke>

Zu jeder Methode, die auf die Datenbank wartet, gibt es eine `…Async`-Variante.

</Merke>

---
layout: section
---

# Refactoring

## Vom sync Repository zum async Repository

---
hideInToc: true
---

# Schritt 1: DbConfig

<div style="--slidev-code-font-size: 0.64rem; --slidev-code-line-height: 1.35;">

````md magic-move
```csharp
public static class DbConfig
{
    private const string ConnectionString =
        "Server=(localdb)\\MSSQLLocalDB;Database=OnlineShop;Integrated Security=true;TrustServerCertificate=true";

    public static SqlConnection VerbindungOeffnen()
    {
        var con = new SqlConnection(ConnectionString);
        con.Open();
        return con;
    }
}
```
```csharp
public static class DbConfig
{
    private const string ConnectionString =
        "Server=(localdb)\\MSSQLLocalDB;Database=OnlineShop;Integrated Security=true;TrustServerCertificate=true";

    public static async Task<SqlConnection> VerbindungOeffnenAsync()
    {
        var con = new SqlConnection(ConnectionString);
        await con.OpenAsync();
        return con;
    }
}
```
````

</div>

<div v-click class="mt-4 text-sm">

Aufruf in den Repositories:

```csharp
await using var con = await DbConfig.VerbindungOeffnenAsync();
```

</div>

<!--
Zwei `await` in einer Zeile: Das erste (`await using`) schließt die Verbindung am Ende asynchron, das zweite wartet auf das Öffnen.
-->

---
hideInToc: true
---

# Schritt 2: GetById

<div style="--slidev-code-font-size: 0.64rem; --slidev-code-line-height: 1.35;">

````md magic-move
```csharp
public class ArtikelRepository
{
    public Artikel? GetById(int id)
    {
        using var con = DbConfig.VerbindungOeffnen();
        using var cmd = new SqlCommand(
            "SELECT Id, Bezeichnung, Preis, Lagerstand FROM Artikel WHERE Id = @id", con);
        cmd.Parameters.Add("@id", SqlDbType.Int).Value = id;
        using var reader = cmd.ExecuteReader();

        if (!reader.Read())
            return null;

        return new Artikel { /* Mapping unverändert */ };
    }
}
```
```csharp
public class ArtikelRepository
{
    public async Task<Artikel?> GetByIdAsync(int id)
    {
        await using var con = await DbConfig.VerbindungOeffnenAsync();
        await using var cmd = new SqlCommand(
            "SELECT Id, Bezeichnung, Preis, Lagerstand FROM Artikel WHERE Id = @id", con);
        cmd.Parameters.Add("@id", SqlDbType.Int).Value = id;
        await using var reader = await cmd.ExecuteReaderAsync();

        if (!await reader.ReadAsync())
            return null;

        return new Artikel { /* Mapping unverändert */ };
    }
}
```
````

</div>

<div v-click class="mt-4 text-sm">

Die anderen Methoden genauso: Signatur auf `async Task<…>`, jede wartende Methode auf `await …Async()` umstellen (siehe Tabelle).

</div>

<!--
- Das Mapping (`reader.GetInt32(...)` usw.) bleibt synchron: Die Daten der aktuellen Zeile sind nach `ReadAsync` schon im Speicher.
- `Parameters.Add` bleibt synchron, es wird nichts an die Datenbank geschickt.
-->

---
hideInToc: true
---

# Das Ergebnis: async Repository

<div style="--slidev-code-font-size: 0.64rem; --slidev-code-line-height: 1.35;">

<div class="grid grid-cols-2 gap-4">
<div>

```csharp [ArtikelRepository.cs]
public class ArtikelRepository
{
    public async Task<List<Artikel>> GetAllAsync() { … }
    public async Task<Artikel?> GetByIdAsync(int id) { … }
    public async Task<int> InsertAsync(Artikel artikel) { … }
    public async Task<bool> UpdateAsync(Artikel artikel) { … }
    public async Task<bool> DeleteAsync(int id) { … }
}
```

</div>
<div>

```csharp [Program.cs]
var repo = new ArtikelRepository();

int id = await repo.InsertAsync(new Artikel
{
    Bezeichnung = "Zahnbürste", Preis = 29.90m, Lagerstand = 10
});

foreach (Artikel a in await repo.GetAllAsync())
    Console.WriteLine($"{a.Bezeichnung}: {a.Preis:C}");
```

</div>
</div>

<Merke>

Die Struktur bleibt gleich, nur Signaturen und Aufrufe ändern sich. Ab jetzt schreiben wir den Datenzugriff asynchron.

</Merke>

</div>

<!--
Übungsaufgabe: `ArtikelRepository` und `KundeRepository` vollständig auf async umstellen.
-->

---
hideInToc: true
---

# Was nervt?

<div class="text-sm">

<v-clicks>

- 😩 Für jede Tabelle dieselben Zeilen: Verbindung, Command, Parameter, Schleife.
- 😩 **Mapping von Hand:** `reader.GetString(reader.GetOrdinal("Bezeichnung"))` für jede Spalte.
- 😩 **SQL steht in Strings.** Ein Tippfehler (`Bezeichung`) fällt erst zur Laufzeit auf.
- 😩 Wird eine Spalte umbenannt, muss man jedes SQL im Projekt suchen.

</v-clicks>

</div>

<div v-click class="mt-6 text-3xl font-bold text-center">
„Geht das nicht besser?“
</div>

<!--
- Zum Zeilenvergleich: Die Methode `GetByIdAsync` hat rund 20 Zeilen, davon eine Zeile SQL.
- Den Schmerz bewusst stehen lassen, er ist die Motivation für den Foliensatz „ORM & Entity Framework Core“.
-->
