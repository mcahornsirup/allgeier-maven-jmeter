# Assessment-Lösung: allgeier-maven-jmeter

> **ACHTUNG:** Diese Datei ist ausschliesslich für Prüfer bestimmt und darf nicht an Kandidaten weitergegeben werden.

## Erwartete Bewertung

Das Projekt prüft praktische Kenntnisse zu Apache JMeter, Maven-Integration und Report-Artefakten im Rahmen von **P04 - Testtools und Pipeline-Integration**.

## Prüfschwerpunkte

### Testplan und Zielsystem

Der Kandidat soll erkennen, dass der JMeter-Testplan unter `src/test/jmeter/restful-booker-load-test.jmx` liegt und gegen die freigegebene Restful-Booker-Demo-API ausgeführt wird. Die moderate Lastkonfiguration ist bewusst für ein öffentliches Testziel gewählt und nicht als belastbarer Performance-Benchmark zu interpretieren.

### Thread Group und Parameterisierung

Der Kandidat soll die Parameter `threads`, `rampup` und `loops` einordnen können. Erwartet wird, dass eine Änderung der Lastkurve über Maven-Properties erklärt werden kann, zum Beispiel:

```bash
mvn verify -Dthreads=5 -Drampup=15 -Dloops=5
```

### Assertions und Ergebnisbewertung

Der Kandidat soll die fachliche Bedeutung der HTTP-Status-Assertions, Antwortzeit-Assertions und Body-Prüfungen erläutern. Ein erfolgreicher Testlauf ist nicht nur ein Maven-Erfolg, sondern muss anhand des JMeter-Dashboards und der Rohdaten plausibilisiert werden.

### Reports und Pipeline-Artefakte

Der Kandidat soll wissen, dass der HTML Dashboard Report unter `target/jmeter/reports/restful-booker-load-test/index.html` erzeugt wird und die Rohdaten unter `target/jmeter/results/restful-booker-load-test.csv` liegen. In einer Pipeline sollen diese Artefakte archiviert und für Review oder Trendanalyse bereitgestellt werden.

## Erwartetes Ergebnis

Ein Professional-SDET-Kandidat kann den Testplan lesen, die Lastparameter erklären, die wichtigsten Dashboard-Kennzahlen bewerten und nachvollziehbar beschreiben, wie JMeter-Ergebnisse als CI-Artefakte genutzt werden.
