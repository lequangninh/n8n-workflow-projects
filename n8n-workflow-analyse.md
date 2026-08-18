# n8n Workflow-Analyse

Analyse von drei n8n-Workflows: Zweck, Ablauf und gefundene Schwachstellen.

**Datum:** 2026-08-18
**n8n Instance ID:** `206b399a5a6077c3c81b1c9eb4e8378976be8b198da88177ff2efd3275510aed`

> Die Flow-Diagramme sind [Mermaid](https://mermaid.js.org/) und werden von GitHub, GitLab
> und den meisten Markdown-Viewern direkt gerendert.

---

## Inhaltsverzeichnis

1. [Twilio Missed Calls – Inbound_v2](#1-twilio-missed-calls--inbound_v2)
2. [Zoho CRM Leads → Airtable Daily Sync](#2-zoho-crm-leads--airtable-daily-sync)
3. [Set_01_A Sub-wf-static](#3-set_01_a-sub-wf-static)
4. [Übergreifende Erkenntnisse](#4-übergreifende-erkenntnisse)
5. [Offene To-dos](#5-offene-to-dos)

---

## 1. Twilio Missed Calls – Inbound_v2

| | |
|---|---|
| **Workflow-ID** | `pRh6JJ1VmpIx6bsz` |
| **Status** | aktiv |
| **Trigger** | Webhook (POST `/twilio-missed-calls`) |
| **Ziele** | Airtable Base `appL4PpAWoTl3rEzE`, Tabelle `MissedCalls` (`tblA0UYB0Hu2cYoQm`) |

### Zweck

Verpasste Anrufe aus Twilio erkennen und in Airtable protokollieren – über 8 verschiedene Rufnummern/Marken hinweg.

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
    style F fill:#f8d7da,stroke:#721c24
    style G fill:#f8d7da,stroke:#721c24
```

> 🔴 Rot markiert = fehlerhafte Nodes, siehe [Gefundene Probleme](#gefundene-probleme).

### Ablauf

| # | Node | Aufgabe |
|---|------|---------|
| 1 | **Webhook** | Twilio ruft nach jedem Anruf an |
| 2 | **Normalize Fields** | Zieht `CallSid`, `From`, `To`, `CallStatus`, `Duration` aus `body` heraus |
| 3 | **Query Child Calls** | Fragt die Twilio REST-API nach Kind-Anrufen (`ParentCallSid`) |
| 4 | **Classify Missed** (Code) | Entscheidet: verpasst ja/nein |
| 5 | **Is Missed?** (IF) | Verzweigt in zwei Airtable-Pfade |
| 6 | **Route by Brand** (Switch) | Ordnet die `To`-Nummer einer Marke zu (7 Zweige + Fallback) |
| 7/9 | **Save to Airtable** / **…1** | Schreibt Datensatz in `MissedCalls` |
| 8 | **Respond 200 OK** | Antwortet Twilio mit leerem `<Response/>` XML |

### Die Klassifizierungs-Logik (Kernstück)

Drei Fälle im Code-Node `Classify Missed`:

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

### Gefundene Probleme

#### 🔴 1. `Brand` wird nie gesetzt

Beide Airtable-Nodes schreiben `{{ $json.Brand }}`, aber **kein Node erzeugt dieses Feld**. Der Switch *routet* nur, er *setzt* nichts. Das Feld bleibt leer.

#### 🔴 2. Rufnummern im Switch enthalten Leerzeichen

Die Vergleichswerte lauten z. B. `"+4930 75937454"`. Twilio sendet `To` aber immer in striktem E.164-Format ohne Leerzeichen (`+493075937454`). Bei `equals`-Vergleich matcht **kein einziger** Zweig → alles landet im Fallback.

Betroffene Nummern:

```
+4930 75937454    →  +493075937454
+4930 75675784    →  +493075675784
+49234 95313984   →  +4923495313984
+4969 94322356    →  +496994322356
+49211 86942612   →  +4921186942612
+4989 62827954    →  +498962827954
+1 (505) 391-3724 →  +15053913724
```

#### 🟡 3. Falscher Feldzugriff in `Save to Airtable1`

Der „nicht verpasst"-Pfad mappt `CallStatus: {{ $json.body.CallStatus }}`. An dieser Stelle gibt es kein `body`-Objekt mehr – das wurde in Schritt 2 aufgelöst. Ergibt `undefined`. Korrekt wäre `{{ $json.airtableCallStatus }}` wie im anderen Zweig.

#### 🟡 4. Beide Zweige schreiben in dieselbe Tabelle

Auch beantwortete Anrufe landen in `MissedCalls`. Die Tabelle ist faktisch ein **Anruf-Log**, kein reines Verpasst-Log. Falls gewollt: ok, dann sollte sie umbenannt werden. Falls nicht: den zweiten Zweig entfernen oder in eine eigene Tabelle schreiben.

### Lösungsvorschläge für Problem 1 + 2

**Variante A – Lookup-Map im Code-Node** (Switch entfällt komplett):

```js
const BRANDS = {
  '+493075937454': 'stadtdiensteberlin',
  '+493075675784': '...',
  '+4923495313984': 'GHG Bochum',
  '+496994322356': '...',
  '+4921186942612': '...',
  '+498962827954': '...',
  '+15053913724':  'US number',
};
const brand = BRANDS[parent.To?.replace(/\s/g, '')] ?? 'US number';
```

→ Ein Node weniger, Marken an einer Stelle pflegbar. Nachteil: Zuordnung im Code versteckt.

**Variante B – Switch behalten:** Nummern ohne Leerzeichen korrigieren und hinter jeden Zweig einen Set-Node für `Brand` hängen.

→ Visuell nachvollziehbar in der n8n-Oberfläche. Nachteil: 8 zusätzliche Nodes.

**Variante C – Zuordnung in Airtable pflegen:** Eigene Tabelle `Brands` mit Nummer↔Marke, per Lookup abgefragt.

→ Ohne n8n-Änderung erweiterbar. Nachteil: ein API-Call mehr pro Anruf.

**Status:** Entscheidung noch offen.

---

## 2. Zoho CRM Leads → Airtable Daily Sync

| | |
|---|---|
| **Workflow-ID** | `9CuhtD1ZkxoNHryf` |
| **Status** | aktiv |
| **Trigger** | Schedule, täglich 06:00 Uhr (Europe/Berlin) |
| **Quelle** | Zoho CRM API v6 (EU: `zohoapis.eu`), Custom View `461535000000030939` |
| **Ziel** | Airtable Base `appXDGLOYEukEBYi8` „Leads DB", Tabelle `Leads` (`tbldjHmWNogXB52CY`) |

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
    A2 --> M2["Felder mappen 2<br/><i>Code-Duplikat</i>"]
    M2 --> U2["Airtable Upsert 2"]
    U2 --> I2{"Noch mehr?"}
    I2 -->|"nein"| E2["🏁 Ende"]
    I2 -->|"ja"| K2["Token weiter"]
    K2 -->|"Schleife"| A2

    style M1 fill:#fff3cd,stroke:#856404
    style M2 fill:#fff3cd,stroke:#856404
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
| `Street` / `Zip_Code` / `City` / `Country` | `Straße` / `PLZ` / `Stadt` / `Land` | |
| `Stadt_aus_der_Sie_Auftr_ge_brauchen` | `Stadt Aufträge` | Custom Field |
| `Welche_Auftr_ge_sind_besonders_wichtig_f_r_dich` | `Wichtige Aufträge` | Custom Field |
| `Mitarbeiter` | `Mitarbeiter` | Custom Field |
| `Umsatz_pro_Monat` | `Umsatz pro Monat` | Custom Field |
| `Websiteadresse` | `Websiteadresse` | nur mit `http`/`www` Präfix |
| `Owner.name` | `Lead Owner` | |
| `Created_Time` / `Modified_Time` / `Last_Activity_Time` | `Erstellt am` / `Geändert am` / `Letzte Aktivität` | |
| – | `Synced at` | `new Date().toISOString()` |

### Warum die Nodes doppelt existieren

Seite 1 nutzt `page=1`, alle Folgeseiten `page_token`. Das sind zwei unterschiedliche API-Aufrufe, deshalb der duplizierte Zweig (`Zoho API Fetch Leads` vs. `Nächste Seite API`, `Felder mappen` vs. `Felder mappen 2`). Erst ab Seite 2 schließt sich die Schleife und wiederverwendet dieselben Nodes.

### Wichtige Konfigurationsdetails

- **`typecast: true`** bei Airtable ist hier entscheidend: Ohne diese Option würde ein neuer Wert in einem Single-Select-Feld (z. B. ein Lead-Status, den es in Airtable noch nicht gibt) einen Fehler werfen. Mit Typecast legt Airtable die Option automatisch an.
- **Upsert statt Create** macht den Workflow idempotent – er kann beliebig oft laufen, ohne die Tabelle zu verschmutzen.
- **`autoMapInputData`**: Die Airtable-Nodes übernehmen die Feldnamen 1:1 aus dem Code-Node. Deshalb müssen die Airtable-Spalten exakt so heißen wie im Mapping.

### Gefundene Probleme

#### 🟡 1. `Synced at` wird bei jedem Lauf neu gesetzt

Auch bei unveränderten Leads. Das ist gewollt als „zuletzt geprüft", macht aber die Airtable-Änderungshistorie unbrauchbar, weil jeder Datensatz täglich als geändert gilt.

#### 🟡 2. Mapping-Nodes mischen zwei Code-Node-Modi

Beide Mapping-Nodes greifen auf `$input.item.json` zu **und** geben ein Array zurück:

- `$input.item` gehört in den Modus „Run Once for Each Item"
- `return leads.map(...)` gehört in „Run Once for All Items"

Es läuft hier vermutlich nur durch, weil genau ein Input-Item ankommt. Sauberer wäre `$input.first().json` im All-Items-Modus.

#### 🟡 3. Code-Duplikat

`Felder mappen` und `Felder mappen 2` sind zeichengleich. Jede Mapping-Änderung muss an zwei Stellen gepflegt werden. Auslagern in einen Sub-Workflow oder Umbau auf eine echte Loop-Struktur würde das beseitigen.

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

Ein **Sub-Workflow**, der die sieben „statischen" Sektionen einer Landingpage erzeugt – also die Blöcke, die keinen KI-Review-Durchlauf brauchen. Ergebnis ist ein einziges JSON-Objekt, das der aufrufende Haupt-Workflow weiterverarbeiten kann.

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
    style G fill:#f8d7da,stroke:#721c24
    style IMG fill:#e9ecef,stroke:#adb5bd,stroke-dasharray: 4 4
```

> Alle sieben `Execute Static`-Nodes rufen **denselben** Sub-Workflow auf:
> „Static section template" (`izbQT9flEp7q05Ux`). Unterschied ist nur die `record_id`.
>
> 🔴 Der Gemini-Node läuft aktuell **7×** statt 1× – siehe [Problem 1](#-1-der-gemini-node-läuft-vermutlich-siebenmal).

### Datenfluss der Parameter

```mermaid
flowchart LR
    subgraph IN["Vom Aufrufer"]
        P1["dienstleistung"]
        P2["stadt"]
        P3["spezialisierung"]
        P4["systemintroduction"]
        P5["systeminstruction_review<br/><i>ungenutzt</i>"]
        P6["marktanalyse_output"]
        P7["marketingid"]
    end

    IN --> CTX["Set Context B"]
    CTX --> SEC["Set Section - X<br/>+ record_id<br/>+ section_name<br/>+ set_id"]
    SEC --> TPL["Static section template<br/>holt Prompt aus Airtable<br/>via record_id"]
    TPL --> OUT["Sektions-Text"]

    style P5 fill:#e9ecef,stroke:#adb5bd
```

### Ablauf

Der Workflow wird von außen gestartet und bekommt sieben Werte durchgereicht:

`dienstleistung`, `stadt`, `spezialisierung`, `systemintroduction`, `systeminstruction_review`, `marktanalyse_output`, `marketingid`

`Set Context B` friert diese Werte ein, damit alle folgenden Nodes darauf zugreifen können.

Von dort fächert der Weg in **sieben parallele Stränge** auf – einer pro Sektion. Jeder Strang besteht aus zwei Nodes:

1. Ein **Set-Node** ergänzt den gemeinsamen Kontext um drei sektionsspezifische Werte: eine feste Airtable-`record_id` (dort liegt der Prompt für diese Sektion), den `section_name` und `set_id: Set_01_A`.
2. Ein **Execute-Workflow-Node** ruft **immer denselben** Sub-Workflow „Static section template" auf, der den Text tatsächlich generiert. Alle sieben warten auf ihr Ergebnis (`waitForSubWorkflow: true`).

Die sieben Ergebnisse laufen in einen Merge-Node mit sieben Eingängen zusammen. Ein Gemini-Node bekommt den zusammengeklebten Text und hat nur eine Aufgabe: ihn in ein **fest vorgegebenes JSON-Schema einsortieren**.

Zum Schluss zieht ein Set-Node den Text aus der Gemini-Antwort in das Feld `static_sections_output`, ein NoOp-Node schließt ab und gibt das Ergebnis an den Aufrufer zurück.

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

### Architektur-Muster: „ein Template, sieben Konfigurationen"

Die eigentliche Textgenerierung existiert nur einmal als Sub-Workflow. Was eine Sektion ausmacht, steckt komplett in der `record_id` – also in einem Airtable-Datensatz, nicht im n8n-Graphen.

**Neue Sektion hinzufügen** = neuer Airtable-Record + zwei Nodes + ein Merge-Eingang. Kein Umbau der Logik.

`waitForSubWorkflow: true` ist die Bedingung dafür, dass der Merge funktioniert. Ohne dieses Flag würden die Execute-Nodes sofort weiterlaufen und der Merge bekäme leere Daten.

### Gefundene Probleme

#### 🔴 1. Der Gemini-Node läuft vermutlich siebenmal

Der Merge gibt sieben Items aus, und n8n führt einen Node pro Item aus. Da der Prompt mit `$items()` ohnehin *alle* Sektionen einsammelt, entstehen **sieben nahezu identische API-Calls** – und sieben Outputs, von denen sechs überflüssig sind.

**Fix:** Einen Aggregate- oder Code-Node zwischen Merge und Gemini setzen, der die sieben Items zu einem zusammenfasst. Reduziert Kosten und Laufzeit um Faktor 7.

#### 🔴 2. Die Zuordnung Sektion → Schema-Key ist Ratearbeit

Die sieben Texte werden nur mit `---SECTION BREAK---` verkettet; der `section_name` wird **nicht mitgeschickt**. Das Modell muss allein am Inhalt erkennen, welcher Block `kontakt_v2` und welcher `footer_v2` ist.

**Fix:** Pro Block ein Label voranstellen, z. B.:

```
### SECTION: kontakt_v2
<Text>
```

Billigster Zuverlässigkeitsgewinn im ganzen Workflow.

#### 🟡 3. Die Negativ-Liste im System-Prompt ist ein Symptom

Der Prompt verbietet namentlich ~20 Keys (`extracted_details`, `intro_paragraph`, `call_to_action`, …), die das Modell früher offenbar erfunden hat. Ein LLM als Formatierer ist unzuverlässig, wenn das Schema nur in Prosa steht.

**Fix:** Gemini unterstützt strukturierten Output per `responseSchema`. Damit wäre die Verbotsliste überflüssig und das Schema hart erzwungen.

#### 🟡 4. `workflowInputs` ist bei allen Execute-Nodes leer

Alle sieben Execute-Workflow-Nodes haben `mappingMode: "defineBelow"` mit leerem `value: {}` und leerem `schema: []`. Ob Daten ankommen, hängt allein davon ab, dass der Ziel-Workflow im Passthrough-Modus läuft. Sollte der Ziel-Workflow jemals auf definierte Felder umgestellt werden, bricht alles still.

#### 🟢 5. `systeminstruction_review` wird durchgereicht, aber nie benutzt

Konsequent, denn dieser Workflow ist genau der Zweig *ohne* Review. Der Wert ist toter Ballast aus dem gemeinsamen Aufruf-Schema – kein Fehler, aber verwirrend.

#### ℹ️ 6. Deaktivierter Node

`Call 'Reference Images Before After'` (`3UlY8BpfaSlUzrd3`) hängt hinter `Execute Static - reference_v2` und ist auf `disabled: true` gesetzt.

### Test-Daten (pinData)

Der Trigger hat Pin-Daten für einen kompletten Testfall hinterlegt:

- **Dienstleistung:** Gastronomiereinigung
- **Stadt:** Frankfurt am Main
- **Spezialisierung:** Trockendampf
- **marketingid:** `reccQdriTCxPJG2Yi`
- plus vollständige System-Prompts und eine ausformulierte Marktanalyse

---

## 4. Übergreifende Erkenntnisse

### Wiederkehrende Muster

**Code-Duplikate statt Wiederverwendung.** In Workflow 2 sind die beiden Mapping-Nodes zeichengleich; in Workflow 1 sind es die beiden Airtable-Nodes (die zudem auseinandergelaufen sind – siehe `body.CallStatus`-Bug). Duplikate driften auseinander, das ist hier bereits passiert.

**Felder werden referenziert, aber nie erzeugt.** `Brand` in Workflow 1 ist das klarste Beispiel. n8n meldet so etwas nicht – der Ausdruck liefert einfach `undefined` und der Datensatz wird trotzdem geschrieben.

**Formatstrenge per Prompt statt per Schema.** Workflow 3 versucht, JSON-Struktur durch Verbote im Prompt zu erzwingen. Strukturierter Output wäre der robustere Weg.

**Item-Anzahl wird nicht mitgedacht.** In n8n läuft jeder Node einmal pro Item. Workflow 3 zahlt das mit siebenfachen LLM-Kosten. Bei jedem teuren Node (API, LLM) lohnt die Frage: „Wie viele Items kommen hier an?"

### Prioritätenliste

| Prio | Workflow | Problem |
|---|---|---|
| 🔴 hoch | Twilio | `Brand` wird nie gesetzt |
| 🔴 hoch | Twilio | Leerzeichen in Rufnummern → kein Switch-Match |
| 🔴 hoch | Set_01_A | Gemini läuft 7× statt 1× |
| 🔴 hoch | Set_01_A | Sektions-Labels fehlen im Prompt |
| 🟡 mittel | Twilio | `$json.body.CallStatus` in `Save to Airtable1` |
| 🟡 mittel | Set_01_A | `responseSchema` statt Verbotsliste |
| 🟡 mittel | Zoho Sync | Code-Node-Modus inkonsistent |
| 🟡 mittel | Zoho Sync | Mapping-Code doppelt gepflegt |
| 🟢 niedrig | Zoho Sync | `Synced at` verschmutzt Änderungshistorie |
| 🟢 niedrig | Set_01_A | `systeminstruction_review` ungenutzt |

---

## 5. Offene To-dos

- [ ] **Twilio:** Entscheidung Variante A / B / C für die Marken-Zuordnung
- [ ] **Twilio:** Rufnummern auf E.164 ohne Leerzeichen normalisieren
- [ ] **Twilio:** `Save to Airtable1` auf `$json.airtableCallStatus` korrigieren
- [ ] **Twilio:** Klären, ob beantwortete Anrufe wirklich in `MissedCalls` gehören
- [ ] **Set_01_A:** Aggregate-Node vor Gemini einbauen
- [ ] **Set_01_A:** `section_name` als Label in den Prompt aufnehmen
- [ ] **Set_01_A:** Auf `responseSchema` umstellen
- [ ] **Zoho Sync:** Mapping-Code entduplizieren
- [ ] **Zoho Sync:** Code-Node-Modus vereinheitlichen

---

*Erstellt mit Claude Code.*
