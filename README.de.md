# NewLife.Presto — Presto/Trino ADO.NET-Treiber

[![AOT](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/aot.yml/badge.svg?label=AOT)](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/aot.yml)
![GitHub License](https://img.shields.io/github/license/NewLifeX/NewLife.Presto?logo=github)
![NuGet Downloads](https://img.shields.io/nuget/dt/NewLife.Presto?logo=nuget)
![NuGet](https://img.shields.io/nuget/v/NewLife.Presto?logo=nuget)
![NuGet prerelease](https://img.shields.io/nuget/vpre/NewLife.Presto?label=dev%20nuget&logo=nuget)
[![test](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/test.yml)
[![locales](https://img.shields.io/badge/locales-33-2ea44f?logo=dotnet)](Doc/多语言本地化.md)
![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)
![arch](https://img.shields.io/badge/arch-x64%20%7C%20arm64%20%7C%20loongarch64%20%7C%20riscv64-orange)
[![contributors](https://img.shields.io/github/contributors/NewLifeX/NewLife.Presto?logo=github)](https://github.com/NewLifeX/NewLife.Presto/graphs/contributors)

<!-- lang:start -->
🌐 [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [한국어](README.ko.md) | [العربية](README.ar.md)
<!-- lang:end -->

**NewLife.Presto** ist ein reiner C#-ADO.NET-Treiber für PrestoDB und Trino vom NewLife-Team. Er nutzt das offizielle HTTP-REST-v1-Clientprotokoll, hängt nur von `NewLife.Core` ab und hat **keine Abhängigkeiten von Drittanbietern**. Er enthält **33 Laufzeitsprachen**, unterstützt `net45` bis `net11` und ist ab `net8.0` **NativeAOT-fähig**. PrestoDB und Trino teilen sich ein Paket; `Protocol=Trino` (oder `TrinoHeaders=true`) schaltet die Anforderungsheader um.

> **Projektstatus**: implementiert und getestet — Kern-ADO.NET-Treiber plus schreibgeschützte EF-Core- und EF6-Provider, als drei NuGet-Pakete über dieselbe Release-Pipeline ausgeliefert. 574 Kern-Unit-Tests, EF-Provider-Tests und echte Trino/PrestoDB-Integration laufen durch; Spooling deckt unkomprimierte JSON-Segmente ab und fällt sonst auf das direkte Protokoll zurück. Siehe [Funktionsliste](Doc/功能清单.md).

**Inhalt**: [Schnellstart](#schnellstart) · [Warum NewLife.Presto](#warum-newlifepresto) · [Vergleich und Benchmarks](#vergleich-und-benchmarks) · [Hauptfunktionen](#hauptfunktionen) · [Plattformunterstützung](#plattformunterstützung) · [Lokalisierung](#lokalisierung) · [Dokumentation](#dokumentation) · [Mitwirken](#mitwirken) · [Ökosystem-Karte](#ökosystem-karte) · [Team](#team) · [Lizenz](#lizenz)

---

## Schnellstart

```bash
dotnet build NewLife.Presto.slnx -c Release
dotnet test UnitTest/UnitTest.csproj -c Release
dotnet run --project AotSmoke/AotSmoke.csproj -c Release -- --no-db
```

```text
Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test;Password=xxx
```

```csharp
using NewLife.Presto;

using var conn = new PrestoConnection(
    "Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test;Password=xxx");
await conn.OpenAsync();

using var cmd = conn.CreateCommand();
cmd.CommandText = "select count(*) from tpch.tiny.nation where nationkey > @minKey";
cmd.Parameters.Add(new PrestoParameter("@minKey", 0));

var count = await cmd.ExecuteScalarAsync();
```
```csharp
// Entity Framework Core (read-only)
using Microsoft.EntityFrameworkCore;
using NewLife.Presto.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<MyDbContext>()
    .UsePresto("Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test")
    .Options;
```
```csharp
// Entity Framework 6 (read-only)
using System.Data.Entity;
using NewLife.Presto.EntityFramework;

DbConfiguration.SetConfiguration(new PrestoEFConfiguration());
```

---

## Warum NewLife.Presto

- **Ein Paket für PrestoDB und Trino**: dieselbe Protokollimplementierung, `X-Presto-*` / `X-Trino-*`-Header per Konfiguration.
- **XCode zuerst**: Factory, Verbindungszeichenfolgen-Aliase, `@`-Parameter, Metadaten und Fähigkeitsgrenzen sind auf XCodes Presto-Modell zugeschnitten.
- **Keine Drittanbieter-Abhängigkeiten**: nur `NewLife.Core`; JSON, HTTP und Protokollierung stammen aus der BCL oder dem NewLife-Stack.
- **Alle Frameworks und Plattformen**: `net45` ~ `net11`, Windows / Linux / macOS, x64 / arm64, LoongArch64 und musl als beobachtete Builds.
- **33 Laufzeitsprachen**: Ausnahmen, Protokolle und Treibermetadaten sind lokalisiert; Englisch ist Quelle und Fallback.
- **NativeAOT-fähig**: keine Laufzeitreflexion in Protokoll- oder Typcodecs; AOT-Smoke auf jeder unterstützten Plattform.

## Vergleich und Benchmarks

In derselben Benchmark-Runde haben wir diesen Treiber mit den anderen .NET ADO.NET Presto/Trino-Treibern und einer reinen HTTP-v1-Baseline verglichen: ein Prozess, identisches SQL, Median aus drei Läufen, auf Trino 476 und PrestoDB 0.300.

| Aspekt | Ergebnis |
|--------|----------|
| Abfragelatenz | In der ADO-Gruppe in jedem Abfrageszenario am niedrigsten oder gleichauf – von Verbindungsaufbau plus erster Abfrage bis zu 15.000-Zeilen-Scans und 16-spaltigen breiten Tabellen, mit dem größten Vorsprung bei Scans |
| Verwaltete Allokation | In jedem Szenario am niedrigsten und unter der reinen HTTP-Baseline: 9%–52% des schnellsten Wettbewerbers |
| 8-fache Parallelität | Auf Höhe der reinen HTTP-Baseline oder leicht darunter; auf Trino etwas unter, auf PrestoDB etwas über dem schnellsten Wettbewerber |
| Umgebung | Lokales Loopback, Klartext, keine Authentifizierung; die Rangfolge ist über die Runden stabil, Absolutwerte schwanken um 20%–80% |

Diese Zahlen sind unsere eigenen Messungen aus einer Umgebung. Vollständige Tabellen, Methode und Reproduktion stehen in [性能测试](Doc/性能测试.md); Paketversionen und die Funktionsmatrix in [竞品分析](Doc/竞品分析.md).

**Abwägungen und Grenzen**

- Transaktionen, DDL, IDENTITY-Spalten und gespeicherte Prozeduren liegen außerhalb des Treiberumfangs; die EF-Core- und EF6-Provider sind schreibgeschützt und lehnen Schreibvorgänge und Migrationen ab.
- Spooling deckt nur unkomprimierte JSON-Segmente ab; andere Kodierungen fallen auf das direkte Protokoll zurück.
- UTF-8-Streaming-Parsing gibt es nur ab `net6.0+`; `net45`, `net461` und `netstandard2.x` nutzen den Dictionary-Pfad mit höherer Allokation.
- Noch nicht im Benchmark: Durchsatz nach AOT-Veröffentlichung, Zellen über 64 KB und echte JWT/OAuth2-Gateways.
- Der Fokus liegt auf ADO.NET und schreibgeschützten EF-Providern; eine SDK-artige Abfrage-API gibt es nicht.

## Hauptfunktionen

<details>
<summary><b>Verbindung und Protokoll</b> (6 Elemente)</summary>

| Funktion | Nutzen |
|----------|--------|
| Aliase für Verbindungszeichenfolgen | `Host`/`Server`/`Data Source`, `Catalog`/`Database`, `Schema`/`Owner` und XCode-Schreibweisen |
| PrestoDB-/Trino-Header | Standard `Protocol=Presto`; für Trino 351+ `Protocol=Trino` oder `TrinoHeaders=true` |
| Sitzungskontext | Catalog, Schema, Benutzer, Quelle, Zeitzone, Sitzungseigenschaften und benutzerdefinierte Header |
| Authentifizierung | Basic, JWT/Bearer, OAuth2-Client-Anmeldedaten und benutzerdefinierte Gateway-Header; Geheimnisse bleiben aus Protokollen |
| TLS und Proxys | Standardmäßig strenge Zertifikatsprüfung; private CAs nur bei ausdrücklicher Freigabe |
| Gemeinsamer HTTP-Transport | `HttpClient` wird je Endpunkt wiederverwendet, mit Proxy, Komprimierung und Timeouts |

</details>

<details>
<summary><b>Abfrage und Typen</b> (8 Elemente)</summary>

| Funktion | Nutzen |
|----------|--------|
| Anweisungslebenszyklus | `POST /v1/statement`, `nextUri`-Abfrage und Abschlusserkennung |
| Vorwärtskompatible Zustände | Zustände sind Zeichenfolgen, neue Serverzustände brechen die Analyse nicht |
| Wiederholung bei temporären Fehlern | 429/502/503/504 mit `Retry-After` oder exponentiellem Backoff |
| `@name`-Parameter | Clientseitige Ersetzung, die Zeichenfolgen, Bezeichner und Kommentare überspringt |
| Typentreue | Boolean, Ganzzahl, Decimal, Datum/Uhrzeit, timestamp with time zone, UUID, IP und Binär |
| Komplexe Typen | `array`/`map`/`row` standardmäßig als Rohzeichenfolgen; `ComplexTypes=Structured` liefert `object[]` und Dictionaries |
| `DbBatch` (.NET 6+) | Batch-Befehle werden sequenziell ausgeführt, betroffene Zeilen summiert und Abbruch auf den gesamten Batch übertragen |
| Spooling (Trino 466+) | `Spooling=true` fordert unkomprimierte JSON-Segmente an, lädt sie aus dem Objektspeicher und bestätigt sie |

</details>

<details>
<summary><b>Integration und Diagnose</b> (6 Elemente)</summary>

| Funktion | Nutzen |
|----------|--------|
| `GetSchema` | `MetaDataCollections`, `Tables`, `Columns`, `DataTypes` |
| XCode-Integration | Standardtreiberwechsel mit Fallback auf den alten Treiber; keine Transaktions-, DDL- oder Auto-Increment-Zusagen |
| Lokalisierung | 33 Laufzeitsprachen, zur Kompilierzeit erzeugt und AOT-sicher |
| Diagnose | Abfrage-ID, Fehlercode, SQLState und Dauer bleiben in Ausnahmen und Protokollen erhalten; schreibgeschützte Diagnose-API für Abfragen und Knoten |
| OpenTelemetry | `ActivitySource("NewLife.Presto")` in modernen Frameworks |
| Paketierung | Starke Namen, SourceLink, Symbolpaket und README.nuget.md |

</details>

## Plattformunterstützung

| Bereich | Unterstützt |
|---------|-------------|
| Betriebssysteme | Windows, Linux (glibc und musl), macOS |
| Architekturen | x64, arm64; LoongArch64 und riscv64 über beobachtete Builds |
| Ziel Frameworks | net45, net461, netstandard2.0, netstandard2.1, net6.0, net8.0, net10.0, net11.0 |
| NativeAOT | net8.0+ ohne Trimm-/AOT-Analyzerwarnungen; Pflicht-Smoke auf win-x64, linux-x64, linux-arm64 |
| CI-Matrix | Windows, Linux x64, Linux arm64, musl-Container, macOS und Windows arm64 (beobachtet) |

## Lokalisierung

| Umfang | Abdeckung |
|--------|-----------|
| Laufzeitmeldungen | 33 Sprachen einschließlich Englisch; fehlende Übersetzungen fallen auf Englisch zurück |
| README | 11 Sprachen, erzeugt aus `readme-languages.json` |
| Metadaten | Assemblytitel und -beschreibung sind englische Quelltexte und werden bei der Anzeige übersetzt |

> Übersetzungsschlüssel sind der englische Quelltext. Nach dem Hinzufügen einer Meldung im Code muss derselbe Schlüssel in allen Sprachdateien ergänzt werden; `tools/check-locales.ps1 -RequireTranslated` prüft Schlüssel, Platzhalter und Vollständigkeit in CI.

## Dokumentation

- [需求文档](Doc/需求文档.md) — Anforderungen und Umfang
- [功能清单](Doc/功能清单.md) — Implementierungs-/Test-/Kommentarstatus
- [架构设计](Doc/架构设计.md) — Komponenten, Protokollablauf, Typzuordnung, Entscheidungen
- [竞品分析](Doc/竞品分析.md) — Referenzprojekte, Funktionsmatrix, Lücken
- [性能测试](Doc/性能测试.md) — Benchmark derselben Runde gegen ADO-Wettbewerber und eine reine HTTP-Baseline

## Mitwirken

- Build: `dotnet build NewLife.Presto.slnx -c Release`
- Test: `dotnet test UnitTest/UnitTest.csproj -c Release`
- Lokalisierung: `pwsh -File tools/check-locales.ps1 -RequireTranslated`
- NewLife-C#-Konventionen befolgen und jede Laufzeitmeldung in die Sprachdateien aufnehmen.
- `ChangeLog.md` und Paket-Release-Notes außerhalb des Release-Prozesses nicht ändern.

## Ökosystem-Karte

NewLife ist ein geschichtetes Ökosystem aus Open-Source-Projekten, die jeweils eigene Versionen und Release-Zyklen haben. Die folgende Karte ist in allen NewLife-Repositories wortgleich; jedes Projekt verlinkt auf sein Repository und das zugehörige NuGet-Paket.

| Projekt | Funktion | Downloads |
| --- | --- | --- |
| **Grundlagen** | | |
| [NewLife.Core](https://github.com/NewLifeX/X) | Die grundlegende Kernbibliothek des NewLife-Ökosystems: einheitlich für Protokollierung, Konfiguration, Caching, Netzwerk, Serialisierung, Zeitplanung und APM-Tracing – auf hohe Leistung und wenige Allokationen ausgelegt. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Core?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Core) |
| [NewLife.XCode](https://github.com/NewLifeX/NewLife.XCode) | Hochleistungs-Datenmiddleware für .NET: mehrstufiges Caching, automatisches Sharding von Tabellen und Datenbanken sowie stark typisierte Abfragen tragen Einzeltabellen mit Dutzenden Milliarden Zeilen und sind mit Dutzenden Datenbanken kompatibel. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCode?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCode) |
| [NewLife.Net](https://github.com/NewLifeX/NewLife.Net) | Hochleistungs-Netzwerkbibliothek für .NET mit TCP/UDP und SRMP; auf einer Maschine gemessen 1,77 Mio. pps und 4 Mio. langlebige Verbindungen. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Net?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Net) |
| [NewLife.Remoting](https://github.com/NewLifeX/NewLife.Remoting) | Einheitliches .NET-Framework für Fernkommunikation: über SRMP, HTTP und WebSocket für RPC, Streaming-Push, Gerätebefehle und automatische Updates. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Remoting?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Remoting) |
| [NewLife.Agent](https://github.com/NewLifeX/NewLife.Agent) | Plattformübergreifendes Service-Framework für lang laufende .NET-Anwendungen: installiert Programme als Systemdienst und bietet Start/Stopp, Überwachung, Neustart und Selbstheilung aus einer Hand. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Agent?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Agent) |
| [NewLife.Templates](https://github.com/NewLifeX/NewLife.Zero) | dotnet-new-Vorlagen für NewLife-Projekte: Verwaltungsbackend, WebApi, Datenschicht, Hintergrundaufgaben, Systemdienste und Netzwerkdienste. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Templates?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Templates) |
| **Datenspeicher & Messaging** | | |
| [NewLife.Redis](https://github.com/NewLifeX/NewLife.Redis) | Hochleistungs-Redis-Client für .NET: Latenz im Mikrosekundenbereich, integrierter Verbindungspool und Nachrichtenwarteschlangen; angepasst an Redis-Dienste von Alibaba Cloud, Tencent Cloud und Huawei Cloud. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Redis?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Redis) |
| [NewLife.RocketMQ](https://github.com/NewLifeX/NewLife.RocketMQ) | Vollständig verwalteter RocketMQ-Client für .NET: Anbindung über Remoting und gRPC, ohne Abhängigkeiten von Drittanbietern; geeignet für Apache RocketMQ und Message-Queue-Dienste mehrerer Clouds. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.RocketMQ?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.RocketMQ) |
| [NewLife.MQTT](https://github.com/NewLifeX/NewLife.MQTT) | MQTT-Implementierung ohne Abhängigkeiten von Drittanbietern: Client und Broker in einem Paket, MQTT 3.1 bis 5.0, mit Cluster, Bridging und Regelwerk ab Werk. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MQTT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MQTT) |
| [NewLife.NovaDb](https://github.com/NewLifeX/NewLife.NovaDb) | Hybride Datenbank in reinem C#: läuft eingebettet oder im Netzwerk; eine Engine vereint relationale, Zeitreihen-, Nachrichtenwarteschlangen- und Schlüssel-Wert-Speicherung. Für Backup und Umzug genügt eine Ordnerkopie. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.NovaDb?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.NovaDb) |
| [NewLife.MySql](https://github.com/NewLifeX/NewLife.MySql) | MySQL-ADO.NET-Treiber in reinem C#, ohne Abhängigkeiten von Drittanbietern: gepipelte Batch-Schreibvorgänge und durchgängige Asynchronität erhöhen den Durchsatz; Unterstützung für XCode und EF. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MySql?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MySql) |
| [NewLife.TDengine](https://github.com/NewLifeX/NewLife.TDengine) | TDengine-ADO.NET-Treiber in reinem C#: wählt anhand der Adresse automatisch REST, WebSocket oder natives RPC; die beiden erstgenannten Varianten benötigen keine lokalen dynamischen Bibliotheken. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.TDengine?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.TDengine) |
| [NewLife.Presto](https://github.com/NewLifeX/NewLife.Presto) | ADO.NET-Treiber in reinem C#, ohne Abhängigkeiten von Drittanbietern: ein Paket für PrestoDB und Trino, vorrangig an XCode angepasst, mit Unterstützung für schreibgeschütztes EF Core/EF6. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Presto?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Presto) |
| **Web & verteilt** | | |
| [NewLife.Cube](https://github.com/NewLifeX/NewLife.Cube) | Schnelle Infrastruktur für .NET-Verwaltungsbackends: einmal die Entität definiert, erhält man eine Administrationsoberfläche mit Benutzerrechten und Standard-APIs; SSO, OAuth-Server und Mandantenfähigkeit sind integriert. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube) |
| [NewLife.Cube.Vue](https://github.com/NewLifeX/NewLife.Cube/tree/master/NewLife.Cube.Vue) | Frontend-Theme für Cube auf Vue 3 + Element Plus: Sobald das Backend Controller und Feldmetadaten definiert, stehen nutzbare CRUD-Seiten bereit; partielle Überschreibungen und Micro-Frontend-Montage werden unterstützt. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.Vue?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.Vue) |
| [NewLife.Cube.React](https://github.com/NewLifeX/NewLife.Cube.React) | Frontend-Theme für Cube auf React 19 + Ant Design 6: erzeugt Listen und Formulare aus den Feldmetadaten des Backends; zusammen mit NewLife.Cube genügt das Referenzieren der Pakete für ein vollständiges Verwaltungsbackend. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.React?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.React) |
| [Stardust](https://github.com/NewLifeX/Stardust) | Bündelt Registrierung/Discovery, Konfiguration, Überwachung, Releases und Gateway einer verteilten Anwendung in einer Plattform: zwei Zeilen Code in der Anwendung und ein Agent pro Knoten genügen zur Anbindung. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Stardust?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Stardust) |
| [AntJob](https://github.com/NewLifeX/AntJob) | Reine .NET-Plattform für verteilte Aufgabenplanung und Echtzeit-Datenverarbeitung: teilt große Aufgaben in parallele Shards, wiederholt Fehlschläge automatisch; in der Fachlogik genügt ein Handler. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AntJob?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AntJob) |
| **KI, Oberfläche & Vision** | | |
| [NewLife.AI](https://github.com/NewLifeX/NewLife.AI) | Open-Source-KI-Basisbibliothek für .NET: einheitliches IChatClient-Interface für 47 Modellanbieter, mit Funktionsaufrufen, MCP, Multimodalität und Multi-Agent-Unterstützung. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AI) |
| [ChatAI](https://github.com/NewLifeX/NewLife.AI/tree/master/NewLife.ChatAI) | Open-Source-Webchat-System und KI-Gateway auf Basis von NewLife.AI: Unterhaltungen mit mehreren Modellen sowie Skill- und Verbrauchsverwaltung; eigenständig bereitstellbar oder in ASP.NET Core einbettbar. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ChatAI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ChatAI) |
| [NewLife.Imaging](https://github.com/NewLifeX/NewLife.Imaging) | Vollständig verwaltete .NET-Grundbibliothek für Bilder: mehrformatige Kodierung und Dekodierung, Pixelverarbeitung und 2D-Rendering ohne Grafikkomponenten des Systems; NativeAOT-fähig. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Imaging?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Imaging) |
| [NewLife.UI](https://github.com/NewLifeX/NewLife.UI) | Plattformübergreifendes UI-Framework für industrielle HMI, Monitoring-Panels und souveräne Büroanwendungen: Die verwaltete Schicht liefert UI-Baum, Layout, Stile und Eingabe-Routing; native Brücken haben Vorrang, eigenes Zeichnen dient als Rückfallebene. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UI) |
| [NewLife.Vision](https://github.com/NewLifeX/NewLife.Vision) | Bibliothek für visuelles Verstehen in .NET: macht aus Pixeln durchsuchbare und entscheidungsfähige Ergebnisse zu Text, Barcodes, Objekten und Gesichtern; die Erkennungs-Engine ist austauschbar. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Vision?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Vision) |
| [NewLife.ML](https://github.com/NewLifeX/NewLife.ML) | Machine-Learning-Bibliothek für tabellarische und streamende Daten in .NET: In vier Schritten – Daten abrufen, trainieren, speichern, vorhersagen – werden Fachtabellen zu einsatzfähigen Modellen; über ONNX lassen sich extern trainierte Ergebnisse wiederverwenden. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ML?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ML) |
| **Industrie & IoT** | | |
| [NewLife.IoT](https://github.com/NewLifeX/NewLife.IoT) | IoT-Standardbibliothek: definiert einheitliche Treiberschnittstellen, Gerätemodelle und Transportverträge, entkoppelt IoT-Plattformen von Hardwaretreibern und liefert allgemeine Treiber für serielle Schnittstellen, TCP, HTTP und mehr. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IoT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IoT) |
| [NewLife.Modbus](https://github.com/NewLifeX/NewLife.Modbus) | Modbus-Protokollbibliothek für die Industrie: Master und Slave, 19 Funktionscodes und die Übertragungsarten TCP, UDP, RTU und ASCII; aufeinanderfolgende Adressen lassen sich für die Batch-Erfassung zusammenfassen. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Modbus?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Modbus) |
| [NewLife.Siemens](https://github.com/NewLifeX/NewLife.Siemens) | Siemens-S7-Protokollbibliothek: rein verwalteter Zugriff auf die Reihen S7-200 bis S7-1500, Lesen und Schreiben von DB- sowie Ein- und Ausgangsbereichen, integrierter SPS-Simulator und Einsatz als Standard-IoT-Treiber. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Siemens?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Siemens) |
| [NewLife.Omron](https://github.com/NewLifeX/NewLife.Omron) | Omron-SPS-Protokollbibliothek: über FINS/TCP, FINS/UDP und HostLink für Geräte mit Netzwerk- oder serieller Schnittstelle; ohne Abhängigkeiten von Drittanbietern werden Speicherbereiche gelesen, geschrieben und Geräte überwacht. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Omron?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Omron) |
| [NewLife.Melsec](https://github.com/NewLifeX/NewLife.Melsec) | Kommunikationsbibliothek für Mitsubishi-SPS: über serielles FxLinks sowie MC- und SLMP-Ethernet-Frames für die Reihen FX, Q, iQ-R und weitere; rein verwaltet und ohne kommerzielle Lizenzbibliotheken. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Melsec?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Melsec) |
| [NewLife.Schneider](https://github.com/NewLifeX/NewLife.Schneider) | Kommunikationstreiber für Schneider-SPS: liest und schreibt native Adressen wie %MW, %M, %I und %QW über Modbus TCP; tagbasiertes Lesen und Schreiben sowie automatische Typumwandlung kapseln die Protokolldetails. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Schneider?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Schneider) |
| [NewLife.OPC](https://github.com/NewLifeX/NewLife.OPC) | OPC-UA- und OPC-DA-Treiber: vereinheitlicht beide OPC-Servertypen unter einer Schnittstelle zum Lesen und Schreiben von IoT-Punkten; Ergebnisse enthalten Qualitätskennzeichen und Zeitstempel, gedacht für Prozesssteuerung und Datenerfassung in der Fertigung. | [![OPC UA](https://img.shields.io/nuget/dt/NewLife.OpcUa?style=flat-square&logo=nuget&label=OPC%20UA)](https://www.nuget.org/packages/NewLife.OpcUa) [![OPC DA](https://img.shields.io/nuget/dt/NewLife.OpcDa?style=flat-square&logo=nuget&label=OPC%20DA)](https://www.nuget.org/packages/NewLife.OpcDa) |
| [NewLife.BACnet](https://github.com/NewLifeX/NewLife.BACnet) | BACnet/IP-Protokollstack für die Gebäudeautomation: rein verwaltete Geräteerkennung, Eigenschafts-Lese- und Schreibzugriffe, COV-Änderungsabonnements und Alarmbehandlung; Client und Server in einem, einsetzbar als IoT-Plattformtreiber. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.BACnet?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.BACnet) |
| [NewLife.LoRa](https://github.com/NewLifeX/NewLife.LoRa) | Kompletter LoRaWAN-Netzwerk- und Anwendungsserver in reinem C#: bindet Semtech-Gateways an und übernimmt OTAA-/ABP-Registrierung, Downlink-Planung für Class A/C sowie Datenpersistenz. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.LoRa?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.LoRa) |
| [ZeroIoT](https://github.com/NewLifeX/ZeroIoT) | Leichtgewichtige IoT-Plattform und Edge-Gateway: sammelt Gerätedaten über NewLife.IoT-Treiber, meldet per HTTP/MQTT nach oben und sendet Steuerbefehle; dient als Grundgerüst für eigene Plattformen. | — |
| **Fahrzeugtelemetrie** | | |
| [NewLife.JT808](https://github.com/NewLifeX/NewLife.JT808) | Kompletter JT/T-808-Pfad für Fahrzeugortung und -überwachung: alle drei Protokollversionen 2011/2013/2019 mit über 70 Nachrichtenkörpern sowie TCP-Gateway, Web-Verwaltung und konsumierende Dienste. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT808?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT808) |
| [NewLife.JT809](https://github.com/NewLifeX/NewLife.JT809) | JT/T-809-Protokoll für die Kopplung von Transportaufsichtsplattformen: Client und Server für über- und untergeordnete Plattformen, verschlüsselte Verbindungen und Geschäftsnachrichten der drei Versionen 2011/2013/2019. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT809?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT809) |
| [NewLife.JT1078](https://github.com/NewLifeX/NewLife.JT1078) | JT/T-1078-Fahrzeugvideoprotokoll: parst RTP und remuxt zu FLV/fMP4; bietet TCP/UDP-Anbindung, Live-Streaming per HTTP/WebSocket sowie Wiedergabe von Aufzeichnungen. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT1078?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT1078) |
| **Domänenkomponenten** | | |
| [NewLife.Office](https://github.com/NewLifeX/NewLife.Office) | Open-Source-Bibliothek für Office-Dokumente in .NET: liest und schreibt Excel, Word, PPT, PDF und weitere Formate ohne externe Abhängigkeiten; für KI-gestützte Bearbeitung mit Struktur-Snapshots und Anker-Patches. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Office?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Office) |
| [NewLife.Audio](https://github.com/NewLifeX/NewLife.Audio) | Plattformübergreifende Audiobibliothek für .NET: Codecs, DSP, Sprachvorverarbeitung und Container-Lese-/Schreibzugriffe, vorrangig rein verwaltet; die Signalverarbeitungskette lässt sich frei kombinieren. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Audio?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Audio) |
| [NewLife.Video](https://github.com/NewLifeX/NewLife.Video) | .NET-Videobibliothek für IoT-Überwachung und Echtzeit-Streaming: eine Frame-basierte API bündelt Codecs, Container und Streaming-Einspeisung; deckt Szenarien wie ONVIF und GB/T 28181 ab. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Video?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Video) |
| [NewLife.Map](https://github.com/NewLifeX/NewLife.Map) | Ein IMap-Interface vereint geografische Dienste wie Baidu, AMap, Tencent und Tianditu; eingebaut sind Koordinatenumrechnung und ein Circuit-Breaker für mehrere Schlüssel, sodass ein Anbieterwechsel ohne Codeänderung möglich ist. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Map?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Map) |
| [NewLife.IP](https://github.com/NewLifeX/NewLife.IP) | IPv4-Zuordnungsdatenbank für den Servereinsatz: offline per speichergemappter binärer Suche ohne Laden der gesamten Tabelle, online optional mit Cache; die Datendatei wird automatisch aktualisiert. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IP?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IP) |
| [NewLife.Holiday](https://github.com/NewLifeX/NewLife.Holiday) | Offline-Bibliothek chinesischer Feiertage für Anwesenheit, Schichtplanung und Abrechnung: enthält Feiertage und Ausgleichstage vergangener Jahre, kann künftige Jahre ableiten und liefert Mondkalender sowie die 24 Solarterme. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Holiday?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Holiday) |
| **Werkzeuge & Produkte** | | |
| [CrazyCoder](https://github.com/NewLifeX/XCoder) | Plattformübergreifende Offline-Werkzeugkiste für Entwickler und Betrieb: bündelt Codegenerierung, Debuggen von Netzwerk und Industriegeräten, Ver- und Entschlüsselung, reguläre Ausdrücke und Textverarbeitung. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCoder?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCoder) |
| [NewLife.UnitTest](https://github.com/NewLifeX/NewLife.UnitTest) | Bibliothek zur Steuerung der Ausführungsreihenfolge von xUnit-Tests: Tests laufen in Quellcode-Reihenfolge oder nach Priorität über das TestOrder-Attribut, sodass voneinander abhängige Fälle wie vorgesehen ausgeführt werden. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UnitTest?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UnitTest) |
| [XProxy](https://github.com/NewLifeX/XProxy) | Host für Proxyserver: Ein Prozess betreibt gleichzeitig NAT-Portweiterleitung sowie HTTP-Forward- und -Reverse-Proxy; als Systemdienst installierbar, mit Hot Reload der Konfiguration und NativeAOT-Unterstützung. | — |
| [GitCandy](https://github.com/NewLifeX/GitCandy) | Sofort einsetzbare selbst gehostete Git-Plattform: unterstützt öffentliche und private Repositorys sowie Rechte auf Team- und Personenebene; Code-Browser, Blame-Überprüfung und Betriebsprotokollierung sind integriert. | — |
| [LuckyClover](https://github.com/NewLifeX/LuckyClover) | .NET-Laufzeitinstaller, der sich aus älteren Hosts starten lässt: wählt je nach System automatisch eine LTS- oder STS-Version und installiert sie still; deckt auch ältere Windows- und Linux-Systeme ab. | — |

> Die Badges zeigen das Haupt-NuGet-Paket jedes Projekts; bei OPC werden UA und DA nebeneinander aufgeführt. Weitere Theme-, Erweiterungs- und Satellitenpakete stehen auf den jeweiligen NuGet-Seiten. Weitere hier nicht aufgeführte Komponenten (Office-Erweiterungen, Protokolltreiber, Themes und mehr) sind in der [NewLifeX-Organisation](https://github.com/NewLifeX) und auf [newlifex.com](https://newlifex.com) zu finden.

## Team

<img src="https://newlifex.com/logo.png" width="48" align="right" alt="NewLife" />

NewLife wurde 2002 gegründet und widmet sich seit mehr als zwei Jahrzehnten dem .NET-, IoT- und KI-Ökosystem. Das Team verantwortet fast 100 Open-Source-Projekte, davon 48 Hauptprojekte in der Ökosystem-Karte. Unser Leitspruch lautet: „Lernen kennt kein Dienstalter – wer es beherrscht, wird zum Lehrmeister“.

Die Open-Source-Projekte decken die Bereiche Energie, Logistik und Paketzustellung, Gesundheitswesen, Automobilelektronik, Industrieautomation, Bildung, grenzüberschreitenden E-Commerce, Unternehmensführung, Internet, Big Data und souveräne IT ab und liefern für diese Branchen integrierte Hard- und Softwarelösungen.

Die Open-Source-Komponenten wurden auf NuGet insgesamt <!--nuget-total:start-->6.97M<!--nuget-total:end--> Mal heruntergeladen (gesamtes Ökosystem, Stand 2026-12).

Website: https://newlifex.com · Open-Source-Organisation: https://github.com/NewLifeX · NuGet: https://www.nuget.org/profiles/newlife

<details>
<summary>WeChat-Offizieller Account: 智能大石头 (zum Folgen scannen)</summary>

![智能大石头](https://newlifex.com/stone.jpg)

</details>

## Lizenz

[MIT](LICENSE)
