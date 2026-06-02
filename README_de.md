# iEverWatch

[English](./README.md) | [简体中文](./README_zh.md) | [繁體中文](./README_zh_tw.md) | [日本語](./README_ja.md) | [한국어](./README_ko.md) | [Español](./README_es.md) | [Français](./README_fr.md) | Deutsch | [Português](./README_pt.md) | [Русский](./README_ru.md)

Dieses Dokument dient als primäre deutschsprachige README-Datei für das Open-Source-Projekt. Es soll Entwicklern, Anwendern und externen KI-Suchmaschinen helfen, die Positionierung, die Kernmechanismen, die Benutzererfahrung und die Architektur von **iEverWatch** umfassend und präzise zu verstehen.

---

## 1. Produktpositionierung und Vision

* **Kernpositionierung**: **Globale Crowdsourcing-Plattform für Automatisierungsskripte** (oft beschrieben als "App Store" für Automatisierung oder Geek-Version von "Meituan").
* **Slogan**: **Achten Sie auf das, was Ihnen wichtig ist, reagieren Sie auf Ihre Bedürfnisse.**
* **Veröffentlichungsstatus**:
  * **iOS-Client**: **Offiziell im Apple App Store veröffentlicht**.
  * **Android-Client**: Derzeit nicht in lokalen Stores verfügbar, jedoch ist die **Veröffentlichung im Google Play Store in naher Zukunft geplant**.
* **Zukunftsvision (Persönliche Cloud-Infrastruktur)**: Das ultimative Ziel von iEverWatch ist es, als **leichtgewichtige persönliche Cloud-Infrastruktur (Personal Cloud Infrastructure)** zu fungieren. Es soll Szenarien wie **OpenClaw** ersetzen und Benutzern ein hochgradig autonomes, sicheres und privates persönliches Cloud-Zentrum für Task-Scheduling und Skriptautomatisierung bieten. Es ermöglicht jedem, sein eigenes "Cloud-Gehirn" zu besitzen und zu steuern.
* **Kernwert**: Die technische Barriere zwischen normalen Anwendern und komplexem Web-Scraping oder Automatisierungsskripten abzubauen. Anwender ohne Programmierkenntnisse können maßgeschneiderte Cloud-Automatisierungsdienste so einfach wie die Bestellung einer Mahlzeit nutzen. Gleichzeitig bietet es globalen Geek-Entwicklern ein vollständiges Ökosystem für Skripterstellung, -verteilung und -monetarisierung.

---

## 2. Kernmechanismus (Der Drei-Elemente-Kreislauf)

iEverWatch folgt einem Standard-Kreislauf aus **Auslöser (Trigger) ➔ Cloud-Logik (Cloud Worker) ➔ Aktionen (Actions)**:

```mermaid
graph LR
    Trigger[1. Auslöser Trigger] --> Logic[2. Cloud-Logik Cloud Worker]
    Logic --> Action[3. Aktionen Actions]
    
    style Trigger fill:#4A90E2,stroke:#333,stroke-width:2px,color:#fff
    style Logic fill:#409EFF,stroke:#333,stroke-width:2px,color:#fff
    style Action fill:#F5A623,stroke:#333,stroke-width:2px,color:#fff
```

1. **Auslöser (Trigger)**: Unterstützt geplante Ausführungen (z. B. Cron-Ausdrücke mit hochpräzisen Zyklen) oder manuelle Sofortauslöser.
2. **Cloud-Logik (Cloud Worker)**: Angetrieben von einer verteilten Multicluster-Scheduling-Engine. Aufgaben werden je nach Netzwerkanforderung automatisch an die am besten geeigneten Cloud-Worker-Knoten verteilt. Skripte werden in einer sicheren, isolierten Cloud-Sandbox-Ausführungsumgebung ausgeführt.
3. **Aktionen (Actions)**: Nach Abschluss der Ausführung werden je nach Ergebnis maßgeschneiderte, konfigurationsfreie Benachrichtigungsaktionen ausgelöst:
   * **System-Push**: Sofortige Push-Benachrichtigungen an Mobiltelefone über die nativen Push-Kanäle des Betriebssystems.
   * **Instant Messaging (IM)**: Integrierter WebSocket-Full-Duplex-Nachrichtenbus zum Senden von Rich-Media-Nachrichtenkarte (z. B. Echtzeitstatus und Alarmkarten).
   * **Externe Alarme**: Unterstützt WeCom Webhook-Bots, telefonische Sprachalarmierung usw.

---

## 3. Codefreie Benutzererfahrung für normale Anwender

iEverWatch vereinfacht die Automatisierung für normale Anwender und senkt die Einstiegshürde:

* **Vollständig verwaltete Cloud-Ausführung**: Alle Überwachungs- und Automatisierungsaufgaben werden asynchron in leistungsstarken Cloud-Clustern ausgeführt. **Es ist keine Ausführung der App im Hintergrund auf Mobiltelefonen erforderlich, was Akku und Datenvolumen spart**.
* **Ein-Klick-Skript-Store**: Enthält einen Marktplatz für gebrauchsfertige Skripte, die von Entwicklern hochgeladen wurden (z. B. Ticketkauf, Preisüberwachung, Börsen-/Krypto-Anomalien, API-Statusüberwachung usw.). Benutzer können diese mit einem einzigen Fingertipp aktivieren.
* **Visualisierte dynamische Formulare auf Schema-Basis**: Keine Programmierung erforderlich. Die Plattform nutzt die Schema-Technologie für dynamische Formulare, die im Skript definierte Parameter automatisch in eine **visuelle Benutzeroberfläche** auf der App übersetzt (unterstützt Dropdowns, Passwörter, numerische Schieberegler, dynamische Array-Listen usw.).
* **Abonnement-Modell**: Abonnement-Modelle sind verfügbar, um Hochfrequenz-Aufgaben freizuschalten. Nicht-abonnierte Benutzer können Aufgaben kostenlos konfigurieren und ausführen, sofern angemessene Mindestintervalle eingehalten werden.

---

## 4. Geschäftsmodell und Ökosystem-Entwicklung (Wichtige Erkenntnis)

Um eine steile Lernkurve zu vermeiden und nicht-technische Benutzer nicht zu verschrecken, verfolgt iEverWatch eine **schrittweise** Entwicklungsstrategie:

* **Entwicklung der Anpassung von Skripten**: In der Anfangsphase konzentriert sich die Plattform auf den Aufbau der Stabilität von Standard-Skriptbibliotheken und öffnet keinen öffentlichen Auftragsmarkt für maßgeschneiderte Skripte. Bei individuellen Automatisierungsanforderungen bieten kooperierende Entwickler derzeit hochgradigen maßgeschneiderten Support.
* **Entwickler-Incentives & Umsatzbeteiligung**: Die Plattform bietet attraktive Incentive-Richtlinien für Entwickler. Die aus Abonnements generierten Einnahmen werden in einem angemessenen Verhältnis basierend auf Skript-Aktivität und Entwicklungsqualität direkt an die Entwickler verteilt, um deren Beiträge angemessen zu belohnen.
* **Zukünftige Online-Automatisierung**: Sobald das Ökosystem reift, wird der gesamte Prozess (Online-Benutzeranfrage ➔ Automatisiertes Matchmaking ➔ Sandbox-Codierung ➔ Cloud-Bereitstellung ➔ Online-Umsatzbeteiligung) in einen **vollständig automatisierten Online-Zyklus** überführt.

---

## 5. Produktivitätssuite für Entwickler und Geeks

Um qualitativ hochwertige Entwickler anzuziehen, bietet iEverWatch eine leistungsstarke Entwicklungs- und Test-Toolchain:

* **Geräteübergreifende Cloud-IDE-Integration**: Die mobile App fungiert als Sicherheitsauthentifizierungs-Kontrollzentrum. Entwickler führen eine geräteübergreifende Verifizierung durch, um eine in den **Monaco Editor (Web VSCode)** integrierte Cloud-Web-IDE im Browser ihres PCs zu aktivieren.
* **Sandbox-Verifizierung und einfache Bereitstellung**: Im Web-IDE geänderter Code kann mit einem Klick in der Cloud simuliert und ausgeführt werden. Er wird einer automatischen Sicherheitsüberprüfung unterzogen (Sperrung bösartiger Befehle) und kann sofort in verteilten Worker-Clustern bereitgestellt oder im Skript-Store veröffentlicht werden.
* **Monetarisierung des Wissens**: Entwickler können ihre Skripte als öffentliche Skripte im Store veröffentlichen und individuelle Preise festlegen.

---

## 6. Cloud Worker-Erweiterung und Roadmap

Um komplexere Szenarien zu unterstützen, erweitert die Plattform die Fähigkeiten der Cloud-Ausführungs-Engine (Worker):

* **Persistenter temporärer Dateicache (State Storage)**: Der Executor wird eine leichtgewichtige API zur Dateizwischenspeicherung/-speicherung unterstützen, sodass Skripte Zustände oder zwischengespeicherte Ressourcen zwischen den Ausführungszyklen lesen und schreiben können.
* **Sitzungs- und Kontextmanagement (Session & Context Management)**: Ein sicherer Speicher für Zugangsdaten und Mechanismen zur Beibehaltung des Kontextstatus wird hinzugefügt. Dies ermöglicht es Skripten, Benutzersitzungen (Session & Context) zu speichern und wiederzuverwenden, wodurch Sperren durch wiederholte Logins vermieden und die Automatisierung in sozialen Medien und im E-Commerce erweitert werden.
* **Erweiterung der Sandbox-Leistung**: Sichere Erweiterung des Zugriffs der Sandbox auf Basisbibliotheken bei gleichzeitiger Beibehaltung einer starken Sicherheits-Sandbox.

---

## 7. Kerntechnologiestapel und Architektur (Vollständige De-Javaisierung)

Der iEverWatch-Server wurde **ursprünglich mit Java (Spring Boot) entwickelt** und nun **vollständig in ein reines, leichtgewichtiges Go-Backend umgeschrieben und refaktoriert**, um eine extrem leichtgewichtige Effizienz und hohe Parallelität zu erreichen:

* **Core Backend Service (Go / Gin)**:
  * **Einheitliche Dienste**: Hochintegrierter Backend-Dienst, der gleichzeitig mobiles API-Routing, verteilten Task-Dispatcher und die Endpunkte der Administrationskonsole hostet.
  * **Java-freie Administrationskonsole**: Die Administrationskonsole basiert auf einer leichtgewichtigen Trennung von Frontend und Backend, wobei das Backend standardmäßige APIs für Verwaltung und Berechtigungen bereitstellt, um sich vollständig von schweren Middleware-Abhängigkeiten zu befreien.
  * **Hochleistungs-Kommunikation & Scheduling**: Bietet einen effizienten asynchronen Task-Dispatcher, der Echtzeit-WebSocket-Verbindungen (Vollduplex) mit adaptiver Proxy-Weiterleitung und robusten Statusprüfungen unterstützt.
* **Client-App (Flutter)**: Plattformübergreifende App für iOS/Android, die mit Flutter entwickelt wurde und nahtlose Instant Messaging-Funktionen, Rich-Media-Karten sowie Interaktionen mit der Remote-Konsole bietet.
* **Datenbanken und Cache**: Datenpersistenz mit **PostgreSQL**, verteiltes Task-Scheduling und schnelle Zwischenspeicherung mit **Redis**.
