# Einrichtung: Figma mit dem Figma-MCP-Server aus VS Code steuern

Stand: 2026-11-24. Ziel: In VS Code (Copilot Chat, Modus **Agent**) mit einem Sprachmodell von
**KI:connect.nrw** (in dieser Anleitung GPT-5.5) den Figma-MCP-Server `https://mcp.figma.com/mcp` steuern,
um Styleguides, Pattern-Bibliotheken und Designs in Figma zu erstellen.

Voraussetzung: Die Sprachmodelle sind nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) eingerichtet.

Alternative für Studierende: GitHub Copilot nach der
[Copilot-Anleitung für Studierende](copilot-studierende-einrichtung.md) einrichten. Dann überall, wo diese Anleitung
**GPT-5.5 (KI:connect)** nennt, im Chat das Modell **Auto** wählen. ❓ Mit Copilot Student nicht getestet.

Legende:
- 📄 `[n]` laut Dokumentation, die Zahl verweist auf den Eintrag unter „Quellen“
- ❓ nicht verifiziert bzw. nicht getestet

---

## 1. Bausteine

| Baustein | Zweck |
|---|---|
| VS Code ab 1.122 | Agent-Plugins und MCP-Server |
| Sprachmodell über KI:connect.nrw | eingerichtet nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) |
| Figma-Konto | Zugang zu Figma und eine Entwurfsdatei zum Testen (siehe 4.1) |
| Figma-Plugin (Skills + Server) | Skills mit Plugin-API-Regeln (`figma-use`, `figma-generate-library`, …) und der Figma-MCP-Server |
| Figma-MCP-Server (remote) | Werkzeuge: `use_figma`, `get_metadata`, `get_screenshot`, … (48 Tools) |
| `.github/copilot-instructions.md` | Arbeitsregeln für den Agenten (siehe Kapitel 3) |

---

## 2. Figma-Plugin und Figma-MCP-Server

### 2.1 Plugin installieren (bringt Skills und den Figma-Server mit)  📄 [[3]](https://code.visualstudio.com/docs/agent-customization/agent-plugins#_install-a-plugin-from-source)

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Install Plugin from Source**.
2. Als Quelle `https://github.com/figma/mcp-server-guide` eintragen ([[4]](https://github.com/figma/mcp-server-guide)) und den Bereich **User** wählen.
3. Prüfen: Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **Skills**. Dort erscheinen `figma-use`,
   `figma-generate-library`, `figma-generate-design`, …

Hinweis: Wird das Plugin deinstalliert, verschwinden die Skills mit.

### 2.2 Server einschalten (wichtig: Schalter unter „Tools“)

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers** öffnen. 📄 [[1]](https://code.visualstudio.com/docs/agent-customization/mcp-servers#_manage-an-existing-server)
2. Sicherstellen, dass **genau ein** Eintrag `figma` eingeschaltet ist.
3. Zu **Tools** wechseln und die Gruppe `figma` mit dem **Schalter einschalten**.
4. Im Chat eine Nachricht senden. Beim ersten Aufruf öffnet sich ggf. der Browser: Figma-Anmeldung
   bestätigen („Allow access“).

Hinweise:
- Zwei Einträge `figma` gleichzeitig führen zu doppelten Tools.
- Ohne den Schalter unter **Tools** bekommt der Agent keine Figma-Tools und meldet „keine Figma-MCP-Tools
  verfügbar“.
- Der Server startet automatisch, sobald du im Chat eine Nachricht sendest. Ein manueller Start ist
  nicht nötig. 📄 [[2]](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_automatically-start-mcp-servers)

Protokoll ansehen (bei Bedarf):
1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers**.
2. Beim Eintrag `figma` auf die drei Punkte (⋯) klicken.
3. **Show Output** wählen.
4. Unten öffnet sich „Output“ mit dem Serverprotokoll (dort steht z. B. „Discovered 48 tools“).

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
- Lade vor jedem Aufruf von `use_figma` den Skill `figma-use`. Für den Aufbau
  einer Bibliothek zusätzlich `figma-generate-library`, für Screens und Ansichten
  `figma-generate-design`.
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
- Bestätigtes Ergebnis für eine leere Testdatei: `<canvas id="0:1" name="Page 1" x="0" y="0" width="0" height="0" />`.

### 4.2 Erster Schreibtest (in einer Entwurfsdatei)

1. Die Entwurfsdatei aus 4.1 weiterverwenden (nicht in einer echten Projektdatei testen).
2. Neue Chat-Sitzung öffnen (Modus **Agent**, Modell GPT-5.5 (KI:connect)) und diese Aufgabe stellen.
   `[FIGMA-DATEI-URL]` durch den Link der Entwurfsdatei ersetzen:

   > Lies zuerst die Skills figma-use und figma-generate-library. Arbeite nur in dieser Datei: [FIGMA-DATEI-URL].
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
| Plugin-Link: „not found in the GitHub Feed“ | In der Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) **Chat: Install Plugin from Source** mit dem Repo-Link nutzen |
| Skills verschwunden | Plugin wurde deinstalliert; Plugin neu installieren (2.1) |
| Agent: „keine Figma-Tools verfügbar“ | Schalter `figma` unter **Tools** einschalten; nur ein `figma`-Server aktiv; neue Chat-Sitzung |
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

Hinweis: Ob alle 48 Figma-Tools ankommen (insbesondere `use_figma`), zeigt sich spätestens beim
Schreibtest. ❓

---

## Quellen

- [1] Add and manage MCP servers, „Manage an existing server“ – https://code.visualstudio.com/docs/agent-customization/mcp-servers#_manage-an-existing-server
- [2] Manage and troubleshoot MCP servers, „Automatically start MCP servers“ – https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_automatically-start-mcp-servers
- [3] Agent plugins, „Install a plugin from source“ – https://code.visualstudio.com/docs/agent-customization/agent-plugins#_install-a-plugin-from-source
- [4] Figma MCP Server Guide – https://github.com/figma/mcp-server-guide
- [5] Custom instructions, „Get started with project instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_get-started-with-project-instructions
  und „Verify your instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions
- [6] Choose an agent harness (Ende des Local-Harness im Februar 2027) – https://code.visualstudio.com/docs/agents/run/agent-harnesses#_can-i-keep-the-local-harness-available-while-migrating
- [7] Use tools with agents, „Manage available tools“ – https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools
