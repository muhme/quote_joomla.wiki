# Joomla-Modul zitat-service.de 🇩🇪
Das Joomla-Modul zeigt ein zufälliges Zitat aus der Sammlung der Benutzergemeinschaft [www.zitat-service.de](https://www.zitat-service.de/de) an. Die Auswahl der Zitate kann eingeschränkt werden. Auf eine der fünf Sprachen, einen der über 500 Autoren, eine der über 500 Kategorien oder aus den selbst eingestellten Zitaten. Wir sind seit 2007 Kosten- und Werbefrei Online.

Demo-Seite: [https://joomla.zitat-service.de/index.php/de/](https://joomla.zitat-service.de/index.php/de/)

## Installation
Das Joomla-Modul unterstützt die Joomla-Versionen 3, 4 und 5. Für die Installation im Joomla Backend als Administrator:
* das Modul mod_zitat_service_de über „Erweiterungen installieren” von der URL installieren: https://github.com/muhme/quote_joomla/blob/development/dist/mod_zitat_service_de_2.0.1.zip,
* das Modul auf „Veröffentlicht” setzen,
* die gewünschte Position im Template einstellen (z.B. „Seitenleiste-rechts”) und
* das Modul den gewünschten Menüs zuordnen (typischerweise „Auf allen Seiten”).

## Konfiguration

:bulb: Die Felder des Moduls sind mit kurzen Hinweisen versehen, diese können mit der Inline-Hilfe eingeblendet werden.

### Basis-Konfiguration
Wie bei jedem neu installierten Joomla-Modul ist die Basis-Konfiguration durchzuführen. Als Joomla-Administrator unter `System` | `Site Module` | `zitat-service.de`:
1. Position: z.B. Seitenleiste-rechts
1. Status: Veröffentlicht
3. Menüzuweisung: Auf allen Seiten
### Modul-Parameter
Mit den Basisoptionen des Moduls ist es möglich die angezeigten Zitate:
* auf einen Autor (z.B. Goethe),
* eine Kategorie (z.B. Fussball) oder
* einen Benutzer einzuschränken.

Benutzer sind die Login-Namen der Mitglieder in der Gemeinschaft, die die Zitate erstellt haben. `*` steht jeweils für alle Zitate.

Bei der Sprache für das Zitat gibt es die Wahlmöglichkeiten:
* z.B. `Deutsch` – als gewünschte Sprache auswählen,
* `frontend` – für Zitate in der von Joomla verwendeten Sprache (oder Englisch, wenn die Sprache nicht unterstützt ist) oder
* `all` – um Zitate aus allen Sprachen anzuzeigen.

### Erweiterte Modul-Parameter

Die Zitate sind verlinkt und wenn vorhanden auch der Autor und die Quelle. Diese Links öffnen sich im gleichen Browserfenster/Tab. Wenn sich die Links in einem anderen Browserfenster/Tab öffnen sollen, dann ist ein Name, wie z.B. `quote_links` in `Vorgabe für HTML-Links` einzutragen.

Mit der `Abfragemethode` wird eingestellt, wie das Zitat geholt wird. Die empfohlende Abfragemethode ist `Asynchron mit JavaScript im Web-Browser`. Der Seitenaufbau wird beschleunigt indem das Zitat parallel zum Seitenaufbau geholt wird.

Da bei der asynchronen Abfragemethode das Zitat geholt wird nachdem die Seite schon aufgebaut wurde können nachfolgende Module springen. Das Modul sollte daher das letzte in einer Reihe sein (damit nach unten Platz ist) oder ein horizontaler Platz freigehalten werden. Die minimale Höhe des Moduls kann mit dem Parameter `Höhe` angegeben werden, wenn keine eigenes CSS existiert. Die Höhe kann z.B. mit `20ex` oder `200px` angegeben werden. Zum Testen der Höhe ist die Kategorie `WebDesignTest` gut geeignet da sie die kürzesten und längsten Zitate enthält.

## Apassung der Darstellung
## Einschränkungen und Fehlerbehandlung
## Beispiele im Internet


## Fehler oder Erweiterungen

<details>
  <summary>404 No quote found for given parameters</summary>
Werden die Parameter ungünstig kombiniert, dann bleibt kein Zitat mehr übrig. Im folgenden Beispiel wurde die Sprache `Spanisch` und der Autor `Douglas Adams` konfiguriert. Aber es gab kein Zitat in Spanisch von Douglas Adams:

``` 
404 No quote found for given parameters: language=es (Spanish), authorId=345 (Douglas Adams). "https://api.zitat-service.de/v1/quote_html?contentOnly=true&V_2.0.1_5.0.0_S&language=es&authorId=345"
```

Bitte die Parameter so wählen, dass noch Zitate gefunden werden.
</details>

<details>
  <summary>Error: Failed to fetch (refused to connect)</summary>
Wenn [CSP](https://content-security-policy.com/) (Content Security Policy) aktiviert ist und eine Fehlermeldung auftritt, wie z.B.

```
Error: Failed to fetch "https://api.zitat-service.de/v1/quote_html?contentOnly=true&language=de"
```

Bitte die JavaScript-Console des Browsers überprüfen. Wenn dort folgendes zu finden ist:

```
zitatservice.js:32 Refused to connect to 'https://api.zitat-service.de/v1/quote_html?contentOnly=true&language=de' because it violates the document's Content Security Policy.
```

Dann muss die [CSP](https://content-security-policy.com/) (Content Security Policy) Konfiguration der Website um `connect-src` für die API ergänzt werden, um von dort die Zitate holen zu können. Zum Beispiel in einer Apache-Konfiguration:

```
# CSP
Header set Content-Security-Policy "connect-src 'self' api.zitat-service.de;"
```

Alternativ kann für das Modul die Abfragenethode von `Asynchron mit JavaScript im Web-Browser` auf `Aus Joomla` umgestellt werden. 
</details>