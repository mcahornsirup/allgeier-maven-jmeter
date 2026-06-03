# allgeier-maven-jmeter

Lasttestprojekt für die öffentliche Restful-Booker-API mittels Apache JMeter, gesteuert über das Lazerycode JMeter Maven Plugin. Der Testplan deckt die Kern-Endpunkte der API ab und demonstriert das Vorgehen bei Lasttests gegen eine freigegebene Demo-Instanz.

## Zweck im Assessment

Dieses Projekt gehört zum Prüfpunkt **P04 – Testtools und Pipeline-Integration** und demonstriert den Einsatz von Apache JMeter als Lasttest-Werkzeug im Maven-Build-Lifecycle.

## Technischer Stack

| Komponente | Version |
|---|---|
| Apache JMeter | 5.6.2 (via Plugin) |
| jmeter-maven-plugin (Lazerycode) | 3.8.0 |
| Java | 25 |
| Build-Tool | Maven 3.9+ |

## Zielsystem

**URL:** https://restful-booker.herokuapp.com

Restful Booker ist eine öffentlich verfügbare, ausdrücklich zum Testen freigegebene REST-API. Die Instanz setzt sich periodisch zurück.

> **Hinweis:** Diese Demo-Instanz ist eine geteilte, limitierte Ressource. Die konfigurierten Lastwerte sind moderat gewählt und dienen der Demonstration des Vorgehens — keine belastbare Performance-Aussage.

## Voraussetzungen

- JDK 25+
- Maven 3.9+
- Internetzugang (für den Download von JMeter beim ersten Build)

## Ausführen

```bash
mvn verify
```

Mit angepasster Lastkurve:

```bash
mvn verify -Dthreads=5 -Drampup=15 -Dloops=5
```

| Parameter | Standardwert | Beschreibung |
|---|---|---|
| `threads` | 3 | Anzahl gleichzeitiger Benutzer |
| `rampup` | 10 | Hochlaufzeit in Sekunden |
| `loops` | 3 | Anzahl Wiederholungen pro Thread |

## Reports

Nach dem Build liegt der JMeter HTML Dashboard Report unter:

```
target/jmeter/reports/restful-booker-load-test/index.html
```

Im Browser öffnen: `open target/jmeter/reports/restful-booker-load-test/index.html`

Die Rohdaten (JTL/CSV) finden sich unter:

```
target/jmeter/results/restful-booker-load-test.csv
```

## Projektstruktur

```
src/test/jmeter/
  restful-booker-load-test.jmx   # JMeter-Testplan
pom.xml                          # Plugin-Konfiguration und Properties
```

## Abgedeckte Endpunkte

| Sampler | Methode | Endpunkt | Assertions |
|---|---|---|---|
| Token holen | POST | /auth | HTTP 200, Antwortzeit < 3 s |
| Buchungsliste | GET | /booking | HTTP 200, Antwortzeit < 3 s |
| Buchungsdetail | GET | /booking/1 | HTTP 200, Antwortzeit < 3 s, Body enthält `firstname` |
