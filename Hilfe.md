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
## Apassung der Darstellung
## Einschränkungen und Fehlerbehandlung
## Beispiele im Internet


## Fehler oder Erweiterungen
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