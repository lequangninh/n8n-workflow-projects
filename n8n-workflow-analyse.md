# n8n Workflow-Dokumentation

Zweck und Ablauf von drei n8n-Workflows.

**Stand:** 2026-08-18
**n8n Instance ID:** `206b399a5a6077c3c81b1c9eb4e8378976be8b198da88177ff2efd3275510aed`

> Die Flow-Diagramme sind [Mermaid](https://mermaid.js.org/) und werden von GitHub, GitLab
> und den meisten Markdown-Viewern direkt gerendert.

---

## Inhaltsverzeichnis

1. [Twilio Missed Calls – Inbound_v2](#1-twilio-missed-calls--inbound_v2)
2. [Zoho CRM Leads → Airtable Daily Sync](#2-zoho-crm-leads--airtable-daily-sync)
3. [Set_01_A Sub-wf-static](#3-set_01_a-sub-wf-static)

---

## 1. Twilio Missed Calls – Inbound_v2

| | |
|---|---|
| **Workflow-ID** | `pRh6JJ1VmpIx6bsz` |
| **Status** | aktiv |
| **Trigger** | Webhook (POST `/twilio-missed-calls`) |
| **Quelle** | Twilio REST API `2010-04-01` |
| **Ziel** | Airtable Base `appL4PpAWoTl3rEzE`, Tabelle `MissedCalls` (`tblA0UYB0Hu2cYoQm`) |
| **Credentials** | Twilio Basic Auth, Airtable Token API |

### Zweck

Verpasste Anrufe aus Twilio erkennen und in Airtable protokollieren – über 8 verschiedene Rufnummern beziehungsweise Marken hinweg.

### Flow-Diagramm

```mermaid
flowchart LR
    A["📞 Webhook<br/>POST /twilio-missed-calls"] --> B["Normalize Fields<br/>CallSid · From · To · Duration"]
    B --> C["Query Child Calls<br/>Twilio REST API"]
    C --> D["Classify Missed<br/>Code-Node"]
    D --> E{"Is Missed?"}
    E -->|"true"| F["Route by Brand<br/>Switch · 7 Zweige + Fallback"]
    E -->|"false"| G["Save to Airtable1"]
    F --> H["Save to Airtable"]
    H --> I["Respond 200 OK<br/>leeres TwiML"]
    G --> I

    style E fill:#fff3cd,stroke:#856404
    style I fill:#d4edda,stroke:#155724
```

### Ablauf

Twilio schickt nach jedem Anruf einen POST an den Webhook. Der Workflow räumt die Daten auf und holt sich dann bei der Twilio-API die Kind-Anrufe zum selben Anruf – also die Weiterleitungs-Versuche.

Aus diesen Kind-Anrufen entscheidet ein Code-Node, ob der Anruf wirklich verpasst wurde. Danach teilt sich der Weg: Verpasste Anrufe laufen über einen Switch, der die angerufene Nummer einer von acht Marken zuordnet, und landen in der Airtable-Tabelle `MissedCalls`. Nicht verpasste Anrufe gehen über einen zweiten Airtable-Node in dieselbe Tabelle.

Zum Schluss antwortet der Workflow Twilio mit einem leeren `<Response/>` als XML, damit die Leitung sauber geschlossen wird.

### Node-Übersicht

| # | Node | Typ | Aufgabe |
|---|------|-----|---------|
| 1 | **Webhook** | `webhook` | Empfängt den Twilio-Callback |
| 2 | **Normalize Fields** | `set` | Zieht `CallSid`, `AccountSid`, `From`, `To`, `CallStatus`, `FriendlyName`, `Duration` aus `body` heraus |
| 3 | **Query Child Calls** | `httpRequest` | `GET /Accounts/{AccountSid}/Calls.json?ParentCallSid={CallSid}` |
| 4 | **Classify Missed** | `code` | Entscheidet: verpasst ja/nein, setzt `isMissed`, `missedReason`, `airtableCallStatus` |
| 5 | **Is Missed?** | `if` | Verzweigt in zwei Airtable-Pfade |
| 6 | **Route by Brand** | `switch` | Ordnet die `To`-Nummer einer Marke zu (7 Zweige + Fallback) |
| 7 | **Save to Airtable** | `airtable` | Datensatz anlegen (verpasst-Pfad) |
| 8 | **Save to Airtable1** | `airtable` | Datensatz anlegen (nicht-verpasst-Pfad) |
| 9 | **Respond 200 OK** | `respondToWebhook` | Antwortet mit `<Response/>`, Content-Type `application/xml` |

### Die Klassifizierungs-Logik

Der Code-Node `Classify Missed` prüft drei Fälle:

1. Ein Kind-Anruf mit Status `completed` **und** Dauer > 5 s → **angenommen**
2. Kind-Anrufe existieren, aber keiner angenommen → **`missed-forward`** (Weiterleitung lief ins Leere)
3. Gar kein Kind-Anruf → Bewertung des Parent:
   - `no-answer` / `busy` / `failed` / `canceled` → verpasst
   - `completed` mit Dauer < 5 s → `short-call`
   - sonst → nicht verpasst

```mermaid
flowchart TD
    S["Twilio-Antwort<br/>Liste der Kind-Anrufe"] --> Q1{"Kind-Anruf mit<br/>status = completed<br/>UND duration über 5 s?"}
    Q1 -->|"ja"| R1["✅ angenommen<br/>isMissed = false"]
    Q1 -->|"nein"| Q2{"Gibt es überhaupt<br/>Kind-Anrufe?"}
    Q2 -->|"ja"| R2["❌ missed-forward<br/>CallStatus = no-answer"]
    Q2 -->|"nein"| Q3{"Parent-CallStatus?"}
    Q3 -->|"no-answer · busy<br/>failed · canceled"| R3["❌ parent-STATUS"]
    Q3 -->|"completed<br/>unter 5 s"| R4["❌ short-call"]
    Q3 -->|"completed<br/>ab 5 s"| R5["✅ completed-no-issue"]

    style R1 fill:#d4edda,stroke:#155724
    style R5 fill:#d4edda,stroke:#155724
    style R2 fill:#f8d7da,stroke:#721c24
    style R3 fill:#f8d7da,stroke:#721c24
    style R4 fill:#f8d7da,stroke:#721c24
```

### Warum der zusätzliche API-Call nötig ist

Twilio meldet beim Parent-Call oft `completed`, obwohl niemand abgehoben hat – denn „completed" heißt nur, dass das TwiML-Skript sauber durchlief. Die Wahrheit steckt im Kind-Anruf, den `<Dial>` erzeugt. Ohne diesen Extra-Request würde jede verpasste Weiterleitung als beantwortet gezählt.

Die **5-Sekunden-Schwelle** ist eine Heuristik gegen Voicemail und Fehlklicks – ein Anruf, der nach 3 s endet, war praktisch kein Gespräch.

`fallbackOutput: "extra"` im Switch erzeugt einen 8. Ausgang für unbekannte Nummern, damit kein Anruf still verloren geht, wenn eine neue Rufnummer dazukommt.

### Airtable-Felder

| Feld | Typ | Quelle |
|---|---|---|
| `CallSid` | string | `$json.CallSid` |
| `From` | string | `$json.From` |
| `To` | string | `$json.To` |
| `ToFriendlyName` | string | `$json.FriendlyName` |
| `Brand` | options | `$json.Brand` |
| `CallStatus` | options | `$json.airtableCallStatus` |
| `Duration` | number | `$json.Duration` |
| `Timestamp` | dateTime | `new Date().toISOString()` |
| `Backfilled` | boolean | `false` |
| `Notes` | string | `$json.missedReason` |

**Marken im `Brand`-Feld:** stadtdiensteberlin, Lumena Reinigung, GHG Bochum, Brilliant Clean, Gebauede Stoyanov, RTCLEAN, US number, MerjaReinigung

---

## 2. Zoho CRM Leads → Airtable Daily Sync

| | |
|---|---|
| **Workflow-ID** | `9CuhtD1ZkxoNHryf` |
| **Status** | aktiv |
| **Trigger** | Schedule, täglich 06:00 Uhr (Europe/Berlin) |
| **Quelle** | Zoho CRM API v6 (EU: `zohoapis.eu`), Custom View `461535000000030939` |
| **Ziel** | Airtable Base `appXDGLOYEukEBYi8` „Leads DB", Tabelle `Leads` (`tbldjHmWNogXB52CY`) |
| **Credentials** | Zoho OAuth2, Airtable Token API |

### Zweck

Einmal täglich alle Leads aus Zoho CRM nach Airtable spiegeln – damit die Airtable-Basis immer den aktuellen CRM-Stand hat, inklusive der deutschen Custom-Felder (Bedarf, Umsatz pro Monat, Stadt Aufträge usw.).

### Flow-Diagramm

```mermaid
flowchart TD
    T["⏰ Täglich 06:00 Uhr<br/>Europe/Berlin"] --> A1["Zoho API Fetch Leads<br/>page=1 · per_page=200 · cvid"]
    A1 --> M1["Felder mappen<br/>Zoho → Airtable-Spalten"]
    M1 --> U1["Airtable Upsert<br/>match: Zoho ID"]
    U1 --> I1{"Mehr Seiten?<br/>info.more_records"}
    I1 -->|"nein"| E1["🏁 Ende"]
    I1 -->|"ja"| K1["Nächste Seite<br/>liest next_page_token"]
    K1 --> A2["Nächste Seite API<br/>page_token"]
    A2 --> M2["Felder mappen 2"]
    M2 --> U2["Airtable Upsert 2"]
    U2 --> I2{"Noch mehr?"}
    I2 -->|"nein"| E2["🏁 Ende"]
    I2 -->|"ja"| K2["Token weiter"]
    K2 -->|"Schleife"| A2

    style E1 fill:#d4edda,stroke:#155724
    style E2 fill:#d4edda,stroke:#155724
```

> Der obere Strang ist **Seite 1** (`page=1`), der untere **Seite 2+** (`page_token`).
> Ab `Token weiter` schließt sich die Schleife auf `Nächste Seite API`.

### Ablauf

Um 06:00 Uhr startet der Zeitplan-Trigger. Der Workflow holt die erste Seite Leads von der Zoho-API – 200 Stück, gefiltert über eine gespeicherte CRM-Ansicht (`cvid`), mit einer festen Liste von 26 Feldern.

Ein Code-Node übersetzt jeden Zoho-Datensatz in die deutschen Airtable-Spaltennamen. Dabei wird aufgeräumt:

- leere Werte fliegen raus (`delete fields[k]` bei `''`)
- E-Mails ohne `@` werden verworfen
- Websites ohne `http`/`www` werden verworfen
- fehlt `Full_Name`, wird er aus Vor- und Nachname zusammengesetzt – notfalls `"Unbekannt"`

Die fertigen Datensätze gehen als **Upsert** nach Airtable, abgeglichen über die `Zoho ID`. Vorhandene Leads werden aktualisiert, neue angelegt – keine Duplikate.

Danach prüft ein IF-Node, ob Zoho `more_records: true` gemeldet hat. Falls ja, wird der `next_page_token` ausgelesen und die nächste Seite abgerufen, wieder gemappt, wieder upgesertet. Ein zweiter IF prüft erneut und schickt den Token zurück an denselben API-Node – ab da läuft es als Schleife, bis Zoho keine weiteren Seiten mehr meldet.

### Feld-Mapping (Zoho → Airtable)

| Zoho | Airtable | Anmerkung |
|---|---|---|
| `Full_Name` / `First_Name`+`Last_Name` | `Name` | Fallback-Kette, sonst `"Unbekannt"` |
| `id` | `Zoho ID` | **Matching-Spalte für Upsert** |
| `First_Name` | `Vorname` | |
| `Last_Name` | `Nachname` | |
| `Company` | `Firma` | |
| `Phone` | `Tel.` | |
| `Email` | `E-Mail` | nur wenn `@` enthalten |
| `Converted__s` | `Ist konvertiert` | Boolean |
| `Lead_Status` | `Lead Status` | |
| `Industry` | `Branche` | |
| `Bedarf` | `Bedarf` | Custom Field |
| `Geschlecht` | `Geschlecht` | Custom Field |
| `E_Mail_Status` | `E-Mail-Status` | Custom Field |
| `Street` | `Straße` | |
| `Zip_Code` | `PLZ` | |
| `City` | `Stadt` | |
| `Country` | `Land` | |
| `Stadt_aus_der_Sie_Auftr_ge_brauchen` | `Stadt Aufträge` | Custom Field |
| `Welche_Auftr_ge_sind_besonders_wichtig_f_r_dich` | `Wichtige Aufträge` | Custom Field |
| `Mitarbeiter` | `Mitarbeiter` | Custom Field |
| `Umsatz_pro_Monat` | `Umsatz pro Monat` | Custom Field |
| `Websiteadresse` | `Websiteadresse` | nur mit `http`/`www` Präfix |
| `Owner.name` | `Lead Owner` | |
| `Created_Time` | `Erstellt am` | |
| `Modified_Time` | `Geändert am` | |
| `Last_Activity_Time` | `Letzte Aktivität` | |
| – | `Synced at` | `new Date().toISOString()` |

### Warum die Nodes doppelt existieren

Seite 1 nutzt `page=1`, alle Folgeseiten `page_token`. Das sind zwei unterschiedliche API-Aufrufe, deshalb der duplizierte Zweig (`Zoho API Fetch Leads` vs. `Nächste Seite API`, `Felder mappen` vs. `Felder mappen 2`). Erst ab Seite 2 schließt sich die Schleife und wiederverwendet dieselben Nodes.

### Wichtige Konfigurationsdetails

- **`typecast: true`** bei Airtable ist hier entscheidend: Ohne diese Option würde ein neuer Wert in einem Single-Select-Feld (z. B. ein Lead-Status, den es in Airtable noch nicht gibt) einen Fehler werfen. Mit Typecast legt Airtable die Option automatisch an.
- **Upsert statt Create** macht den Workflow idempotent – er kann beliebig oft laufen, ohne die Tabelle zu verschmutzen.
- **`autoMapInputData`**: Die Airtable-Nodes übernehmen die Feldnamen 1:1 aus dem Code-Node. Deshalb müssen die Airtable-Spalten exakt so heißen wie im Mapping.
- **Zeitzone `Europe/Berlin`** ist in den Workflow-Settings gesetzt, damit 06:00 auch wirklich 06:00 deutscher Zeit ist.

---

## 3. Set_01_A Sub-wf-static

| | |
|---|---|
| **Workflow-ID** | `qN2fZm4OaSMhx2MU` |
| **Status** | aktiv |
| **Trigger** | Execute Workflow Trigger (`inputSource: passthrough`) |
| **Aufgerufener Sub-WF** | „Static section template" (`izbQT9flEp7q05Ux`) |
| **LLM** | Google Gemini `models/gemini-3-flash-preview`, `temperature: 0.1` |

### Zweck

Ein **Sub-Workflow**, der die sieben „statischen" Sektionen einer Landingpage erzeugt – also die Blöcke, die keinen KI-Review-Durchlauf brauchen: Referenzen, Ablauf, Testimonials, Kontakt, Footer und SEO-Meta. Ergebnis ist ein einziges JSON-Objekt, das der aufrufende Haupt-Workflow weiterverarbeiten kann.

### Flow-Diagramm

```mermaid
flowchart LR
    T["▶ Sub-WF B Trigger<br/>passthrough"] --> C["Set Context B<br/>7 Parameter einfrieren"]

    C --> S1["Set reference_v1"]
    C --> S2["Set reference_v2"]
    C --> S3["Set process_v1"]
    C --> S4["Set testimonial_v2"]
    C --> S5["Set kontakt_v2"]
    C --> S6["Set footer_v2"]
    C --> S7["Set seo"]

    S1 --> X1["Execute Static"]
    S2 --> X2["Execute Static"]
    S3 --> X3["Execute Static"]
    S4 --> X4["Execute Static"]
    S5 --> X5["Execute Static"]
    S6 --> X6["Execute Static"]
    S7 --> X7["Execute Static"]

    X1 --> MG["Merge<br/>7 Eingänge"]
    X2 --> MG
    X3 --> MG
    X4 --> MG
    X5 --> MG
    X6 --> MG
    X7 --> MG

    X2 -.->|"deaktiviert"| IMG["Reference Images<br/>Before After"]

    MG --> G["🤖 Gemini 3 Flash<br/>JSON-Assembler · temp 0.1"]
    G --> R["Set static_sections_output"]
    R --> N["NoOp → Rückgabe an Aufrufer"]

    style MG fill:#fff3cd,stroke:#856404
    style N fill:#d4edda,stroke:#155724
    style IMG fill:#e9ecef,stroke:#adb5bd,stroke-dasharray: 4 4
```

> Alle sieben `Execute Static`-Nodes rufen **denselben** Sub-Workflow auf:
> „Static section template" (`izbQT9flEp7q05Ux`). Unterschied ist nur die `record_id`.

### Ablauf

Der Workflow wird von außen gestartet und bekommt sieben Werte durchgereicht:

`dienstleistung`, `stadt`, `spezialisierung`, `systemintroduction`, `systeminstruction_review`, `marktanalyse_output`, `marketingid`

`Set Context B` friert diese Werte ein, damit alle folgenden Nodes darauf zugreifen können.

Von dort fächert der Weg in **sieben parallele Stränge** auf – einer pro Sektion. Jeder Strang besteht aus zwei Nodes:

1. Ein **Set-Node** ergänzt den gemeinsamen Kontext um drei sektionsspezifische Werte: eine feste Airtable-`record_id` (dort liegt der Prompt für diese Sektion), den `section_name` und `set_id: Set_01_A`.
2. Ein **Execute-Workflow-Node** ruft immer denselben Sub-Workflow „Static section template" auf, der den Text tatsächlich generiert. Alle sieben warten auf ihr Ergebnis (`waitForSubWorkflow: true`).

Die sieben Ergebnisse laufen in einen Merge-Node mit sieben Eingängen zusammen. Ein Gemini-Node bekommt den zusammengeklebten Text und hat nur eine Aufgabe: ihn in ein fest vorgegebenes JSON-Schema einsortieren.

Zum Schluss zieht ein Set-Node den Text aus der Gemini-Antwort in das Feld `static_sections_output`, ein NoOp-Node schließt ab und gibt das Ergebnis an den Aufrufer zurück.

### Datenfluss der Parameter

```mermaid
flowchart LR
    subgraph IN["Vom Aufrufer"]
        P1["dienstleistung"]
        P2["stadt"]
        P3["spezialisierung"]
        P4["systemintroduction"]
        P5["systeminstruction_review"]
        P6["marktanalyse_output"]
        P7["marketingid"]
    end

    IN --> CTX["Set Context B"]
    CTX --> SEC["Set Section - X<br/>+ record_id<br/>+ section_name<br/>+ set_id"]
    SEC --> TPL["Static section template<br/>holt Prompt aus Airtable<br/>via record_id"]
    TPL --> OUT["Sektions-Text"]
```

### Die sieben Sektionen

| Merge-Index | `section_name` | `record_id` |
|---|---|---|
| 0 | `reference_v1` | `reciJ63TxqpfB92kV` |
| 1 | `reference_v2` | `rec2uKpjGSqV7Uu1I` |
| 2 | `process_v1` | `recBdEwKqqaR6lQSM` |
| 3 | `testimonial_v2` | `recTEOYYKjSbO5NI5` |
| 4 | `kontakt_v2` | `recNwPodYNO0hHzWw` |
| 5 | `footer_v2` | `recIocZ7PfQv5KHNS` |
| 6 | `seo` | `recclTHQN9pTsWNeV` |

### Ziel-Schema des Gemini-Nodes

```json
{
  "reference_v1":   { "h2": [{"html": "..."}] },
  "reference_v2":   { "h2": "...", "intro": "..." },
  "process_v1":     { "h2": "...", "step1": "...", "step2": "...", "step3": "..." },
  "testimonial_v2": { "h2": "...", "testimonials": [{"heading": "...", "description": "...", "author": "..."}] },
  "kontakt_v2":     { "h2": "...", "description": [{"html": "..."}] },
  "footer_v2":      { "description": [{"html": "..."}] },
  "seo":            { "title": "...", "description": "..." }
}
```

Der System-Prompt weist das Modell an, ausschließlich diese Keys zu verwenden, HTML-Tags wie `<strong class="keyword-name">` unverändert zu erhalten und nur rohes JSON ohne Markdown-Fences zurückzugeben.

### Architektur-Muster: „ein Template, sieben Konfigurationen"

Die eigentliche Textgenerierung existiert nur einmal als Sub-Workflow. Was eine Sektion ausmacht, steckt komplett in der `record_id` – also in einem Airtable-Datensatz, nicht im n8n-Graphen.

**Neue Sektion hinzufügen** = neuer Airtable-Record + zwei Nodes + ein Merge-Eingang. Kein Umbau der Logik.

`waitForSubWorkflow: true` ist die Bedingung dafür, dass der Merge funktioniert. Ohne dieses Flag würden die Execute-Nodes sofort weiterlaufen und der Merge bekäme leere Daten.

### Deaktivierter Node

`Call 'Reference Images Before After'` (`3UlY8BpfaSlUzrd3`) hängt hinter `Execute Static - reference_v2` und ist auf `disabled: true` gesetzt.

### Test-Daten (pinData)

Der Trigger hat Pin-Daten für einen kompletten Testfall hinterlegt:

| Parameter | Wert |
|---|---|
| `dienstleistung` | Gastronomiereinigung |
| `stadt` | Frankfurt am Main |
| `spezialisierung` | Trockendampf |
| `marketingid` | `reccQdriTCxPJG2Yi` |
| `systemintroduction` | Vollständiger Copywriter-/SEO-System-Prompt |
| `systeminstruction_review` | QA-Reviewer-Prompt (in diesem Zweig nicht genutzt) |
| `marktanalyse_output` | Ausformulierter Marktanalyse-Report |

---

