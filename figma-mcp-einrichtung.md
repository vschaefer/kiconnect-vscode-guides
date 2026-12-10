# Einrichtung: Figma mit dem Figma-MCP-Server aus VS Code steuern

Stand: 2026-12-10. Ziel: In VS Code (Copilot Chat, Modus **Agent**) mit einem Sprachmodell von
**KI:connect.nrw** (in dieser Anleitung GPT-5.5) den Figma-MCP-Server `https://mcp.figma.com/mcp` steuern,
um Styleguides, Pattern-Bibliotheken und Designs in Figma zu erstellen.

Voraussetzung: Die Sprachmodelle sind nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) eingerichtet.

Alternative für Studierende und Lehrende: GitHub Copilot nach der
[Copilot-Anleitung](copilot-education-einrichtung.md) einrichten. Dann überall, wo diese Anleitung
**GPT-5.5 (KI:connect)** nennt, im Chat das Modell **Auto** wählen. ❓ Mit Copilot nicht getestet.

Legende:
- 📄 `[n]` laut Dokumentation, die Zahl verweist auf den Eintrag unter „Quellen“
- 🔎 selbst getestet (2026-12-10, macOS)
- ❓ nicht verifiziert bzw. nicht getestet

Die Einrichtung (Kapitel 2.1 und 2.2) wurde am 2026-12-10 auf macOS durchlaufen und funktionierte wie beschrieben. 🔎
Alle Schritte für **Windows** sind ❓ nicht getestet.

---

## 1. Bausteine

| Baustein | Zweck |
|---|---|
| VS Code (aktuelle Version) | MCP-Server |
| GitHub Copilot im GitHub-Konto aktiviert | Voraussetzung für MCP in VS Code laut Figma 📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code) |
| Sprachmodell über KI:connect.nrw | eingerichtet nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) |
| Figma-Konto | Zugang zu Figma und eine Entwurfsdatei zum Testen (siehe 4.1); Kontingent beachten (siehe 1.1) |
| Figma-MCP-Server (remote) | Werkzeuge: `use_figma`, `get_design_context`, `get_metadata`, `get_screenshot`, … |
| `.github/copilot-instructions.md` | Arbeitsregeln für den Agenten (siehe Kapitel 3) |

### 1.1 Kontingent und Kosten  📄 [[4]](https://github.com/figma/mcp-server-guide#figma-mcp-server-guide)

- Konten mit **Starter**-Plan sowie **View**- oder **Collab**-Seats in bezahlten Plänen: höchstens **6 Tool-Aufrufe
  pro Monat**. Das reicht nur zum Ausprobieren.
- **Dev**- oder **Full**-Seat in den Plänen Professional, Organization oder Enterprise: Begrenzung pro Minute
  (wie Tier 1 der Figma-REST-API).
- Die Grenzen gelten für Werkzeuge, die aus Figma **lesen** (z. B. `get_metadata`, `get_screenshot`). Werkzeuge, die
  in Figma **schreiben**, sind ausgenommen.
- Das Schreiben auf die Arbeitsfläche („Write to the canvas“) geht nur mit dem Remote-Server und ist während der
  Beta-Phase kostenlos. Figma kündigt an, es später nach Nutzung abzurechnen.
- Welcher Seat mit dem Figma-Bildungsplan (Education) verbunden ist, ist ❓ nicht geprüft.

---

## 2. Figma-MCP-Server

### 2.1 Server hinzufügen  🔎 📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code), [[3]](https://code.visualstudio.com/docs/copilot/chat/mcp-servers)

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **MCP: Add Server**.
2. **HTTP** wählen.
3. Die Server-Adresse `https://mcp.figma.com/mcp` in das Eingabefeld einfügen und mit `Enter` bestätigen.
4. Als Server-ID `figma` eingeben.
5. Wählen, ob der Server **global** (für alle Projekte) oder nur für den aktuellen **Workspace** gilt.
   Empfehlung: global.
6. VS Code öffnet danach die Datei `mcp.json`. Sie muss diesen Eintrag enthalten:

   ```json
   {
     "servers": {
       "figma": {
         "type": "http",
         "url": "https://mcp.figma.com/mcp"
       }
     }
   }
   ```

   Stehen dort schon andere Server (z. B. `colab-mcp`), bleiben sie erhalten. `figma` steht dann als weiterer Eintrag
   unter `servers`.

### 2.2 Anmelden und prüfen  🔎

1. Chat öffnen (macOS `Ctrl+Cmd+I`, Windows `Strg+Alt+I`) und den Modus **Agent** wählen. 📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code)
2. Eine Nachricht senden. Der Server startet dabei von selbst. 📄 [[2]](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_automatically-start-mcp-servers)
   Beim ersten Start öffnet sich der Browser: bei Figma anmelden und den Zugriff erlauben („Allow access“).
3. Prüfen: Im Chat-Eingabefeld `#get_design_context` tippen. Erscheint das Werkzeug in der Vorschlagsliste, ist der
   Server verbunden. Erscheint nichts, VS Code neu starten. 📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code)
4. Befehlspalette → **Chat: Open Customizations** → **Tools**: Die Gruppe `figma` muss **eingeschaltet** sein.
   📄 [[7]](https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools)

Hinweise:
- Zwei Einträge `figma` gleichzeitig führen zu doppelten Tools. Übersicht: Befehlspalette → **Chat: Open
  Customizations** → **MCP Servers**. 📄 [[1]](https://code.visualstudio.com/docs/agent-customization/mcp-servers#_manage-an-existing-server)
- Ohne den Schalter unter **Tools** bekommt der Agent keine Figma-Tools und meldet „keine Figma-MCP-Tools
  verfügbar“.

Protokoll ansehen (bei Bedarf):
1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers**.
2. Beim Eintrag `figma` auf die drei Punkte (⋯) klicken.
3. **Show Output** wählen.
4. Unten öffnet sich „Output“ mit dem Serverprotokoll (dort steht z. B. „Discovered … tools“).

### 2.3 Skills (optional)  ❓

Die Figma-Skills (`figma-use`, `figma-generate-library`, `figma-generate-design`, …) enthalten Regeln für das
Schreiben in Figma. Die offizielle Anleitung richtet in VS Code nur den Server ein, ohne Skills.
📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code) Der Figma-Server stellt sie aber als MCP-Ressourcen bereit (z. B. `skill://figma/figma-use/SKILL.md`). ❓ In VS Code nicht getestet.

So lässt sich ein Skill dem Chat mitgeben ❓:
1. Im Chat auf **Add Context…** (Büroklammer) klicken → **MCP Resources…**.
2. Den Eintrag `figma-use` (bzw. `figma-generate-library`) wählen.

Ohne Skills funktioniert der Server ebenfalls. Die Regeln in Kapitel 3 decken die häufigsten Fehlerquellen ab.

---

## 3. Arbeitsregeln für den Agenten (`.github/copilot-instructions.md`)

Die Datei ist eine Textdatei mit Regeln, die VS Code dem Agenten im Projekt mitgibt (Projekt-Anweisungen). 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_get-started-with-project-instructions)
Sie ist eine Leitlinie, keine Garantie: Der Agent kann einzelne Regeln trotzdem missachten.

### 3.1 Datei anlegen

1. Den Projektordner (z. B. `figma-agent`) in VS Code öffnen: **File** → **Open Folder…**.
2. Im Explorer einen Ordner `.github` anlegen (falls noch nicht vorhanden).
3. In `.github` eine neue Datei `copilot-instructions.md` anlegen.
4. Den Inhalt der Vorlage aus 3.2 einfügen und die Datei speichern.

### 3.2 Vorlage zum Kopieren

Den gesamten Inhalt des folgenden Blocks kopieren und in die Datei `copilot-instructions.md` einfügen:

````markdown
# Anweisungen für den Agenten: Figma über den MCP-Server steuern

Diese Regeln gelten für Aufgaben, bei denen du in Figma liest oder schreibst
(Styleguides, Pattern-Bibliotheken, Designs). Passe sie an dein Projekt an.

## Vor jedem Schreibzugriff
- Lies vor jedem Aufruf von `use_figma` den Skill `figma-use`, wenn er dir
  vorliegt (als Skill oder als MCP-Ressource des Figma-Servers, z. B.
  `skill://figma/figma-use/SKILL.md`). Für den Aufbau einer Bibliothek
  zusätzlich `figma-generate-library`, für Screens und Ansichten
  `figma-generate-design`. Liegt er nicht vor, sag es kurz und halte dich an
  die Regeln in dieser Datei.
- Arbeite nur in der Datei oder Auswahl, die ich per Link nenne. Fehlt der Link,
  frage danach.
- Prüfe zuerst, was die Datei schon enthält (Seiten, Variablen, Komponenten,
  Styles), und nutze vorhandene Bibliotheken über `search_design_system`,
  bevor du etwas neu anlegst.

## Arbeitsweise
- Arbeite in kleinen Schritten, nie alles in einem Aufruf. Ein Styleguide oder
  eine Bibliothek entsteht in mehreren Phasen mit vielen Aufrufen.
- Führe `use_figma`-Aufrufe immer nacheinander aus, nie parallel.
- Halte jeden Aufruf unter 48.000 Bytes.
- Prüfe nach jedem Schritt das Ergebnis mit `get_metadata` und, bei Komponenten
  und Screens, mit `get_screenshot`. Melde, was du siehst.
- Nenne nach jeder Phase kurz, was angelegt wurde, und frage, ob du zur nächsten
  Phase übergehen sollst. Ein "sieht gut aus" gilt nur für die Phase, nach der
  du gefragt hast.

## Plugin-API-Regeln (häufige Fehlerquellen)
- Farben liegen im Bereich 0 bis 1, nicht 0 bis 255.
- Lade jede Schrift mit `figma.loadFontAsync` vor dem Schreiben von Text.
  Schriften müssen im Figma-Konto verfügbar sein; prüfe sie mit
  `figma.listAvailableFontsAsync()`.
- Setze zu Beginn jedes Aufrufs die Seite mit `figma.setCurrentPageAsync`.
- Verwende `figma.notify()` nicht, es löst einen Fehler aus.
- Für Bilder `upload_assets` oder `generate_image` verwenden, nicht `use_figma`.

## Design-System-Regeln
- Lege Farben, Abstände, Radien und Typografie als Variablen und Styles an und
  verwende sie, statt feste Werte einzutragen.
- Gib Variablen, Komponenten und Styles klare, konsistente Namen und
  gruppiere sie sinnvoll (z. B. Primitives, Semantik, Komponenten).
- Erzeuge keine Variante pro Icon; nutze Instanz-Austausch (INSTANCE_SWAP).
  Halte Variantenmatrizen klein (Größe × Stil × Zustand höchstens ca. 30).
- Erfinde keine Werte. Fehlt eine Angabe (Farbcode, Schrift, Abstand), frage nach
  oder kennzeichne sie als Annahme.

## Struktur von Bibliotheken
- Lege keine feste Gliederung (z. B. Atomic Design) von dir aus fest. Frage vor
  dem Aufbau einer Bibliothek, welche Struktur gewünscht ist.
- Eine spätere Pattern-Lab-Bibliothek soll möglich bleiben: Halte Namen und
  Gruppen sauber und konsistent, damit sie sich später zuordnen lassen.

## Sicherheit
- Teste Änderungen zuerst in einer Draft-Datei oder auf einer Kopie.
- Ändere oder lösche bestehende Inhalte nur auf meine ausdrückliche Anweisung
  und nenne vorher kurz, was betroffen ist.
- Liefert ein Werkzeug einen Fehler (Anmeldung, Berechtigung, Rate Limit),
  gib die Meldung wieder und mache nicht mit geratenen Daten weiter.

## Sprache
- Antworte auf Deutsch.
````

### 3.3 Prüfen, ob die Datei geladen wird

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **Instructions** öffnen. Die Datei muss dort aufgeführt sein. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)
2. Eine neue Chat-Sitzung öffnen und eine beliebige Frage stellen. In der Antwort unter **References**
   die Datei suchen, falls dieser Bereich angezeigt wird. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)

Hinweise:
- Beide Prüfungen zeigen nur, dass die Datei gefunden wird, nicht, dass der Agent die Regeln befolgt. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)
- Befolgung testen: Vorübergehend eine Regel wie „Beginne jede
  Antwort mit dem Wort ‚Regelcheck‘.“ in die Datei schreiben, neue Chat-Sitzung öffnen, Frage stellen,
  danach die Regel wieder entfernen. ❓

---

## 4. Tests: Funktionstest und erster Schreibtest

### 4.1 Funktionstest (ohne Schreiben)

1. In Figma in **Drafts** eine neue Designdatei anlegen (z. B. `figma-mcp-test`). Die leere Datei genügt.
2. Link der Datei kopieren (z. B. aus der Adresszeile des Browsers oder in Figma über
   **Share** → **Copy link**).
3. Neue Chat-Sitzung öffnen (Agent, GPT-5.5 (KI:connect)).
4. Diese Frage stellen und `[FIGMA-DATEI-URL]` durch den kopierten Link ersetzen:

   > Rufe mit dem figma-Server get_metadata für diese Datei auf und nenne mir die Seiten: [FIGMA-DATEI-URL]

5. Prüfen: Der Tool-Aufruf muss im Chat als ausgeführt erscheinen.

Hinweise:
- Eine plausible Antwort ohne Aufruf beweist nichts.
- `get_metadata` liest aus Figma und zählt zum Kontingent (siehe 1.1). Mit Starter-Plan oder View-/Collab-Seat
  sind nur 6 Aufrufe pro Monat möglich.
- Bestätigtes Ergebnis für eine leere Testdatei: `<canvas id="0:1" name="Page 1" x="0" y="0" width="0" height="0" />`.

### 4.2 Erster Schreibtest (in einer Entwurfsdatei)

1. Die Entwurfsdatei aus 4.1 weiterverwenden (nicht in einer echten Projektdatei testen).
2. Neue Chat-Sitzung öffnen (Modus **Agent**, Modell GPT-5.5 (KI:connect)) und diese Aufgabe stellen.
   `[FIGMA-DATEI-URL]` durch den Link der Entwurfsdatei ersetzen:

   > Lies zuerst die Skills figma-use und figma-generate-library, falls sie dir vorliegen. Arbeite nur in dieser Datei: [FIGMA-DATEI-URL].
   > Lege eine Variablen-Collection „Primitives“ mit fünf Farben an und auf einer Seite „Styleguide“
   > einen Frame mit je einem Farbfeld pro Variable. Gehe in kleinen Schritten vor und prüfe das
   > Ergebnis mit get_screenshot.

3. VS Code fragt wegen „Manual permissions“ bei Tool-Aufrufen nach: Datei prüfen, bestätigen.
4. Ergebnis **in Figma selbst** kontrollieren (Anzahl Farben, Variablen verknüpft, Seitenname).

---

## 5. Fehlersuche

Fehler beim Sprachmodell (`400`, `429`, Modell fehlt): siehe [KI:connect-Anleitung, Kapitel 3](ki-connect-vscode-einrichtung.md#3-fehlersuche).

| Symptom | Ursache / Maßnahme |
|---|---|
| `#get_design_context` erscheint nicht | VS Code neu starten 📄 [[4]](https://github.com/figma/mcp-server-guide#vs-code); Eintrag in `mcp.json` prüfen (2.1) |
| Agent: „keine Figma-Tools verfügbar“ | Schalter `figma` unter **Tools** einschalten; nur ein `figma`-Server aktiv; neue Chat-Sitzung |
| Rate-Limit-Meldung bei Lese-Werkzeugen | Kontingent des Figma-Kontos erschöpft (siehe 1.1) |
| Warnung „model only supports 128 tools“ | Nicht benötigte Tool-Gruppen ausschalten (siehe 5.1 unten) |
| Server-Eintrag steht auf „Disabled (Globally/Workspace)“ | Schalter einschalten; Zustand wird unter dem Servernamen gespeichert ❓ |
| OAuth-/Anmeldefehler (401/403) im Protokoll | Anmeldung wiederholen; Meldung notieren. Forenberichte zeigen 403 bei der Client-Registrierung einzelner Programme ❓ |
| Start-Schaltfläche tut nichts | Aktion liegt im **...**-Menü (**Start Server**); Server starten auch beim Senden einer Chat-Nachricht von selbst. 📄 [[2]](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_automatically-start-mcp-servers) |

Ausweichweg ❓: Session Target auf **Local** stellen. Der Local-Harness gilt als veraltet und
entfällt im Februar 2027. 📄 [[6]](https://code.visualstudio.com/docs/agents/run/agent-harnesses#_can-i-keep-the-local-harness-available-while-migrating)

### 5.1 Tools ausdünnen (Obergrenze 128)

Der Chat meldete: „The model only supports 128 tools, 47 tools were not provided to the model.“
Das Modell bekommt also nicht alle aktiven Tools. Außerdem verbrauchen die Tool-Beschreibungen
viele Eingabe-Tokens (im Test ca. 165K für eine kleine Anfrage).

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **Tools**. 📄 [[7]](https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools)
2. Nicht benötigte Gruppen **ausschalten**: GitKraken, Container Tools, GitHub Pull Requests,
   github-mcp-server, Integrated Browser, Jupyter Notebooks, Tasks and Problems, VS Code.
   (Die Gruppe „Copilot“ ist fest eingebaut und nicht änderbar.)
3. `figma` bleibt komplett eingeschaltet.
4. Neue Chat-Sitzung öffnen und den Funktionstest (4.1) wiederholen. Die Warnung muss verschwunden sein.

Hinweis: Ob alle Figma-Tools ankommen (insbesondere `use_figma`), zeigt sich spätestens beim
Schreibtest. ❓

---

## Quellen

- [1] Add and manage MCP servers, „Manage an existing server“ – https://code.visualstudio.com/docs/agent-customization/mcp-servers#_manage-an-existing-server
- [2] Manage and troubleshoot MCP servers, „Automatically start MCP servers“ – https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_automatically-start-mcp-servers
- [3] Use MCP servers in VS Code – https://code.visualstudio.com/docs/copilot/chat/mcp-servers
- [4] Figma MCP Server Guide (abgerufen 2026-12-10) – https://github.com/figma/mcp-server-guide
- [5] Custom instructions, „Get started with project instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_get-started-with-project-instructions
  und „Verify your instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions
- [6] Choose an agent harness (Ende des Local-Harness im Februar 2027) – https://code.visualstudio.com/docs/agents/run/agent-harnesses#_can-i-keep-the-local-harness-available-while-migrating
- [7] Use tools with agents, „Manage available tools“ – https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools
