# Einrichtung: Google Colab mit dem Colab-MCP-Server aus VS Code steuern

Stand: 2026-12-01. Ziel: In VS Code (Copilot Chat, Modus **Agent**) mit einem Sprachmodell von
**KI:connect.nrw** (in dieser Anleitung GPT-5.5) ein Notebook steuern, das im Browser auf
`https://colab.research.google.com` geöffnet ist. Dazu dient der lokale MCP-Server `colab-mcp` von Google.

Voraussetzung: Die Sprachmodelle sind nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) eingerichtet.

Alternative für Studierende: GitHub Copilot nach der
[Copilot-Anleitung für Studierende](copilot-studierende-einrichtung.md) einrichten. Dann überall, wo diese Anleitung
**GPT-5.5 (KI:connect)** nennt, im Chat das Modell **Auto** wählen. ❓ Mit Copilot Student nicht getestet.

Legende:
- 📄 `[n]` laut Dokumentation oder anderer Quelle, die Zahl verweist auf den Eintrag unter „Quellen“
- 🔎 selbst getestet oder geprüft (2026-12-01, macOS, Chrome, VS Code 1.147.0, Copilot-Harness)
- ❓ nicht verifiziert bzw. nicht getestet

Die Anleitung wurde am 2026-12-01 auf macOS vollständig durchlaufen und funktionierte wie beschrieben. 🔎
Alle Schritte für **Windows** sind ❓ nicht getestet.

---

## 1. Bausteine

| Baustein | Zweck |
|---|---|
| VS Code (getestet mit 1.147.0) | MCP-Server |
| Sprachmodell über KI:connect.nrw | eingerichtet nach der [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md) |
| Google-Konto | Anmeldung bei Colab (siehe Kapitel 4) |
| Browser (getestet mit Chrome) | Zeigt das Notebook und stellt die Verbindung zum Server her |
| `uv` und `git` | Laden und starten den Colab-MCP-Server |
| Colab-MCP-Server `colab-mcp` (lokal) | Werkzeuge: `get_cells`, `add_code_cell`, `run_code_cell`, … (8 Tools nach der Verbindung) |
| `.github/copilot-instructions.md` | Arbeitsregeln für den Agenten (siehe Kapitel 3) |

So arbeiten die Teile zusammen: VS Code startet `colab-mcp` auf dem eigenen Rechner. Der Server öffnet einen Colab-Tab.
Nach **Connect** gibt der Tab dem Agenten die Werkzeuge für das Notebook. Der Code selbst läuft in der
Colab-Laufzeit, nicht auf dem eigenen Rechner.

---

## 2. Colab-MCP-Server

### 2.1 `uv` und `git` bereitstellen  📄 [[3]](https://github.com/googlecolab/colab-mcp#setup), [[4]](https://developers.googleblog.com/announcing-the-colab-mcp-server-connect-any-ai-agent-to-google-colab/#install-git)

1. Prüfen, ob beides vorhanden ist (Terminal bzw. PowerShell):

   ```bash
   git --version
   ```

   ```bash
   uv --version
   ```

2. Fehlt `uv`, installieren:

   ```bash
   pip install uv
   ```

3. Fehlt `git`: unter macOS öffnet `git --version` in der Regel die Installation der Entwicklerwerkzeuge ❓;
   unter Windows das Installationsprogramm von `https://git-scm.com` verwenden ❓.
4. Server probeweise starten. Der Befehl lädt den Server und seine Python-Pakete und zeigt nur die Hilfe an:

   ```bash
   uvx --python 3.13 git+https://github.com/googlecolab/colab-mcp --help
   ```

5. Prüfen: Es erscheint ein Hilfetext mit `--log` und `--enable-proxy`.

Hinweise:
- Der Server verlangt Python ab 3.13. 📄 [[5]](https://github.com/googlecolab/colab-mcp/blob/b9ab3899e0f1fa493390b1fd6d54aa2e464ecdf1/pyproject.toml#L10)
- Das Programm läuft mit den eigenen Benutzerrechten. Die Adresse ist wie in der README nicht auf eine Version
  festgelegt, ein späterer Start kann also einen neueren Stand laden. Wer das nicht möchte, hängt `@` und den
  Commit-Hash an die Adresse an. 📄 [[6]](https://github.com/googlecolab/colab-mcp/discussions/102)

### 2.2 Pfad zu `uvx` ermitteln

Mit dem vollständigen Pfad ist man unabhängig davon, ob VS Code `uvx` selbst findet.

**macOS**

1. Pfad anzeigen:

   ```bash
   command -v uvx
   ```

2. Endet der Pfad auf `.pyenv/shims/uvx`, stattdessen den echten Pfad anzeigen und verwenden:

   ```bash
   pyenv which uvx
   ```

**Windows (PowerShell)** ❓ nicht getestet

1. Pfad anzeigen:

   ```powershell
   (Get-Command uvx).Source
   ```

### 2.3 Server eintragen

1. Einen Projektordner anlegen (z. B. `colab-agent`) und in VS Code öffnen: **File** → **Open Folder…**.
2. Im Ordner eine Datei `.mcp.json` anlegen.
3. Den passenden Inhalt einfügen und `[PFAD-ZU-UVX]` durch den Pfad aus 2.2 ersetzen.

   **macOS**

   ```json
   {
     "mcpServers": {
       "colabNotebook": {
         "type": "stdio",
         "command": "[PFAD-ZU-UVX]",
         "args": [
           "--python", "3.13",
           "git+https://github.com/googlecolab/colab-mcp"
         ],
         "env": { "BROWSER": "open -a \"Google Chrome\" %s" },
         "tools": ["*"],
         "timeout": 90000
       }
     }
   }
   ```

   **Windows** ❓ nicht getestet (im Pfad jeden `\` verdoppeln)

   ```json
   {
     "mcpServers": {
       "colabNotebook": {
         "type": "stdio",
         "command": "[PFAD-ZU-UVX]",
         "args": [
           "--python", "3.13",
           "git+https://github.com/googlecolab/colab-mcp"
         ],
         "tools": ["*"],
         "timeout": 90000
       }
     }
   }
   ```

4. Datei speichern.
5. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Developer: Reload Window**.

Hinweise:
- Die `.mcp.json` gilt nur für den Projektordner, in dem sie liegt. Soll der Server in allen eigenen VS-Code-Projekten
  verfügbar sein, gehört der Eintrag stattdessen in die Datei `~/.copilot/mcp-config.json` im Benutzerordner (gleiches
  Format). 📄 [[7]](https://code.visualstudio.com/docs/agents/reference/mcp-configuration#_configuration-file)
- `BROWSER` legt unter macOS fest, dass der Server Chrome öffnet, auch wenn ein anderer Browser Standard ist. 🔎
  Ohne diese Zeile öffnet er den Standardbrowser. Ob die Verbindung in Safari funktioniert, ist ❓ ungeprüft.
- Unter Windows öffnet der Server den Standardbrowser ❓. Am besten Chrome als Standard einstellen.
- Der Server wartet bis zu 60 Sekunden auf die Verbindung. 🔎 Die README nennt `timeout: 30000` [[3]](https://github.com/googlecolab/colab-mcp#setup); hier stehen
  90000, damit VS Code den Aufruf nicht vorher abbricht ❓ (90000 reichte im Test).

### 2.4 Server einschalten (wichtig: Schalter unter „Tools“)

1. Im Chat als **Session Target** den Eintrag **Copilot** wählen. 📄 [[1]](https://code.visualstudio.com/docs/agent-customization/mcp-servers#_before-you-start)
2. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers**
   öffnen: `colabNotebook` muss eingeschaltet sein.
3. Zu **Tools** wechseln und die Gruppe `colabNotebook` einschalten.
4. Andere, nicht benötigte Gruppen ausschalten (siehe 5.1).

Hinweise:
- Vor der Verbindung bietet der Server nur ein Tool an: `open_colab_browser_connection`. Die übrigen erscheinen erst nach
  **Connect**. Das ist kein Fehler.
- Die Gruppe `colabNotebook` unter **Tools** muss eingeschaltet bleiben, sonst bekommt der Agent die Tools nicht.

Protokoll ansehen (bei Bedarf): 📄 [[2]](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_view-server-output)
1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers**.
2. Bei `colabNotebook` auf die drei Punkte (⋯) klicken.
3. **Show Output** wählen.

---

## 3. Arbeitsregeln für den Agenten (`.github/copilot-instructions.md`)

Die Datei ist eine Textdatei mit Regeln, die VS Code dem Agenten im Projekt mitgibt (Projekt-Anweisungen). 📄 [[8]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_get-started-with-project-instructions)
Sie ist eine Leitlinie, keine Garantie: Der Agent kann einzelne Regeln trotzdem missachten.

### 3.1 Datei anlegen

1. Den Projektordner (z. B. `colab-agent`) in VS Code öffnen: **File** → **Open Folder…**.
2. Im Explorer einen Ordner `.github` anlegen (falls noch nicht vorhanden).
3. In `.github` eine neue Datei `copilot-instructions.md` anlegen.
4. Den Inhalt der Vorlage aus 3.2 einfügen und die Datei speichern.

### 3.2 Vorlage zum Kopieren

Den gesamten Inhalt des folgenden Blocks kopieren und in die Datei `copilot-instructions.md` einfügen.
Die Vorlage wurde im Durchlauf verwendet.

````markdown
# Anweisungen für den Agenten: Google Colab über den MCP-Server steuern

Diese Regeln gelten für Aufgaben, bei denen du in einem verbundenen
Colab-Notebook liest, schreibst oder Code ausführst.

## Verbindung
- Nutze nur den Server `colabNotebook`. Fehlen die Notebook-Tools, rufe
  `open_colab_browser_connection` auf. Liefert der Aufruf `false`, melde das und
  bitte mich, die Verbindung zu prüfen. Rufe ihn nicht mehrfach hintereinander auf.
- Arbeite nur in dem verbundenen Notebook. Lege keine lokalen Notebooks an und
  bearbeite keine.
- Prüfe nach einem Notebook-Wechsel mit `get_cells`, ob das richtige Notebook
  verbunden ist, bevor du etwas änderst.

## Vor jeder Änderung
- Lies zuerst mit `get_cells`, was das Notebook enthält. Antworte nicht aus dem
  Chatverlauf, wenn ich nach dem aktuellen Inhalt frage.
- Nenne vor dem Ändern oder Löschen bestehender Zellen kurz, welche Zellen
  betroffen sind, und warte auf meine Zustimmung. Neue Zellen darfst du im Rahmen
  der Aufgabe anlegen.

## Arbeitsweise
- Arbeite in kleinen Schritten: eine Zelle anlegen, ausführen, Ausgabe prüfen,
  dann die nächste.
- Gliedere das Notebook mit Textzellen (Überschrift, kurze Erklärung).
- Gib Ausgaben und Fehlermeldungen wörtlich wieder. Erfinde keine Ergebnisse.
- Erscheint ein Fehler, behebe die Ursache in der betroffenen Zelle und führe sie
  erneut aus. Nach zwei erfolglosen Versuchen halte an und frage nach.
- Installiere Pakete nur, wenn sie nötig sind, mit `%pip install` in einer eigenen
  Zelle, und nenne sie mir.

## Sicherheit
- Schreibe keine Passwörter, API-Schlüssel oder Tokens in Zellen. Frage nach, wenn
  ein Zugang nötig ist.
- Führe nichts aus, das Daten in Google Drive oder an anderen Orten ändert oder
  löscht, ohne dass ich es ausdrücklich verlangt habe.
- Fordere keine GPU oder TPU an, wenn ich sie nicht verlangt habe.

## Sprache
- Antworte auf Deutsch. Kommentare im Code ebenfalls auf Deutsch.
````

### 3.3 Prüfen, ob die Datei geladen wird

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **Instructions**
   öffnen. Die Datei muss dort aufgeführt sein. 📄 [[8]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)
2. Eine neue Chat-Sitzung öffnen und eine beliebige Frage stellen. In der Antwort unter **References**
   die Datei suchen, falls dieser Bereich angezeigt wird. 📄 [[8]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)

Hinweise:
- Beide Prüfungen zeigen nur, dass die Datei gefunden wird, nicht, dass der Agent die Regeln befolgt. 📄 [[8]](https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions)
- Befolgung testen: Vorübergehend eine Regel wie „Beginne jede
  Antwort mit dem Wort ‚Regelcheck‘.“ in die Datei schreiben, neue Chat-Sitzung öffnen, Frage stellen,
  danach die Regel wieder entfernen. 🔎

---

## 4. Tests: Verbindung und Schreibtest

### 4.1 Verbindungstest (ohne Änderung)

1. In Chrome bei Google anmelden und alle Colab-Tabs schließen.
2. Eine neue Chat-Sitzung öffnen (Agent, GPT-5.5 (KI:connect)) und diese Aufgabe stellen:

   > Rufe open_colab_browser_connection vom Server colabNotebook auf. Nenne danach wörtlich alle Tools, die dir dieser
   > Server jetzt anbietet. Ändere nichts.

3. Den Tool-Aufruf in VS Code bestätigen. Ab jetzt laufen 60 Sekunden.
4. Zu Chrome wechseln. Im Dialog zum lokalen MCP-Server auf **Connect** klicken. Fragt Chrome nach Zugriff auf lokale
   Geräte oder das lokale Netzwerk, erlauben. 🔎
5. In VS Code die Antwort abwarten.
6. Prüfen: Der Aufruf liefert `true`, und der Agent nennt diese 8 Tools:
   `add_code_cell`, `add_text_cell`, `delete_cell`, `get_cells`, `move_cell`, `run_code_cell`, `update_cell`,
   `open_colab_browser_connection`.

Hinweise:
- **Connect** im Dialog ist nicht der Knopf zum Verbinden der Laufzeit. Die Anzeige von RAM/Laufwerk mit grünem Haken
  zeigt nur, dass die Colab-Laufzeit läuft. 🔎
- Nennt der Agent nur ein Tool, in derselben Sitzung nachfragen: „Welche Tools bietet dir der Server colabNotebook jetzt
  an?“ In anderen Programmen berichten Nutzer, dass die Tools nicht nachgeladen werden. 📄 [[9]](https://github.com/googlecolab/colab-mcp/issues/83), [[10]](https://github.com/googlecolab/colab-mcp/issues/50)
  In VS Code mit dem Copilot-Harness klappte es im Test.
- Bei `false` siehe Kapitel 5.

### 4.2 Erster Schreibtest

1. Den Colab-Tab aus 4.1 offen lassen und in derselben Chat-Sitzung bleiben.
2. Diese Aufgabe stellen:

   > Arbeite nur im verbundenen Colab-Notebook. Lege eine Textzelle mit der Überschrift „Test“ und darunter eine
   > Codezelle an, die die Python-Version und die Summe der Zahlen 1 bis 100 ausgibt. Führe die Codezelle aus und nenne
   > mir die Ausgabe wörtlich. Arbeite Schritt für Schritt.

3. Die Tool-Aufrufe prüfen und bestätigen.
4. Startet die Codezelle nicht oder fragt Colab nach einer Laufzeit: in Chrome oben rechts im Notebook auf **Verbinden**
   klicken und warten, bis RAM/Laufwerk mit grünem Haken erscheinen.
5. Prüfen: In Chrome erscheinen Textzelle, Codezelle und die Ausgabe `5050`. Die Python-Version in der Antwort muss mit der
   im Notebook übereinstimmen.

Bestätigtes Ergebnis: `3.13.18 (main, Oct 26 2026, 15:28:15) [GCC 13.3.0]` und `5050`. Die Version kann sich ändern.

### 4.3 Aufräumen

1. In Colab **Laufzeit** → Trennen und Löschen der Laufzeit (englisch **Disconnect and delete runtime**) wählen.
2. Den Tab schließen.
3. In VS Code den Server `colabNotebook` anhalten, wenn er nicht mehr gebraucht wird.

Hinweise:
- Colab hat Nutzungsgrenzen, die Google nicht genau veröffentlicht. 📄 [[15]](https://research.google.com/colaboratory/faq.html#usage-limits)\
  Eine nicht mehr benötigte Laufzeit sollte man daher beenden, statt sie weiterlaufen zu lassen.
- Nach der Arbeit den Tab schließen und GPUs nur bei Bedarf verwenden. 📄 [[16]](https://research.google.com/colaboratory/faq.html#most-from-colab)\
  So stößt man seltener an die Nutzungsgrenzen. 📄 [[16]](https://research.google.com/colaboratory/faq.html#most-from-colab)
- Das Löschen setzt die Laufzeit auf den Ausgangszustand zurück. 📄 [[17]](https://research.google.com/colaboratory/faq.html#forced-availability) Dateien und
  Variablen in der Laufzeit gehen dabei verloren.\
  Der nächste Versuch beginnt dadurch ohne Reste aus dem vorigen, z. B. ohne installierte Pakete.

---

## 5. Fehlersuche

Fehler beim Sprachmodell (`400`, `429`, Modell fehlt): siehe [KI:connect-Anleitung, Kapitel 3](ki-connect-vscode-einrichtung.md#3-fehlersuche).

| Symptom | Ursache / Maßnahme |
|---|---|
| `open_colab_browser_connection` liefert `false` | **Connect** nicht innerhalb von 60 Sekunden bestätigt. Server neu starten (siehe unten), Colab-Tab schließen, neu versuchen. Ein zweiter Versuch ohne Neustart klappt laut Issue nicht. 📄 [[11]](https://github.com/googlecolab/colab-mcp/issues/121) |
| Falscher Browser öffnet sich (macOS) | `BROWSER`-Zeile in `.mcp.json` prüfen, VS Code neu laden, Server neu starten 🔎 |
| Agent liest das falsche Notebook | Nur eine Colab-Seite kann verbunden sein: den alten Tab schließen, dann im richtigen Notebook verbinden 🔎 |
| „A client is already connected“ bzw. Colab meldet eine aktive Verbindung | wie oben 🔎 |
| Keine Verbindung, mehrere `colab-mcp`-Prozesse | Alte Prozesse stören laut Nutzerberichten. Server und Programme beenden, dann neu starten. 📄 [[12]](https://github.com/googlecolab/colab-mcp/discussions/84#discussioncomment-16907337), [[13]](https://github.com/googlecolab/colab-mcp/discussions/100) ❓ |
| Server fehlt unter **MCP Servers** | JSON prüfen, Pfad zu `uvx` prüfen, in der Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) **Developer: Reload Window** ausführen |
| `ImportError`/`ModuleNotFoundError` zu `fakeredis` | In `args` vor der Adresse `"--with", "fakeredis==2.34.1"` ergänzen. 📄 [[14]](https://github.com/googlecolab/colab-mcp/issues/73#issuecomment-4226840033) ❓ (trat im Test nicht auf) |
| Agent: „keine Colab-Tools verfügbar“ | Schalter `colabNotebook` unter **Tools** einschalten; erneut verbinden |
| Warnung „model only supports 128 tools“ | Nicht benötigte Tool-Gruppen ausschalten (5.1) |

Server neu starten:
1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **MCP Servers**.
2. Bei `colabNotebook` auf ⋯ klicken und neu starten (oder stoppen und starten).

### 5.1 Tools ausdünnen (Obergrenze 128)

Der Colab-Server bringt nur 8 Tools mit, zusammen mit anderen Gruppen kann die Grenze trotzdem überschritten werden.

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Open Customizations** → **Tools**. 📄 [[18]](https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools)
2. Nicht benötigte Gruppen **ausschalten**, z. B. GitKraken, Container Tools, GitHub Pull Requests, github-mcp-server,
   Integrated Browser, Jupyter Notebooks, Tasks and Problems, VS Code und andere MCP-Server wie `figma`.
   (Die Gruppe „Copilot“ ist fest eingebaut und nicht änderbar.)
3. `colabNotebook` bleibt eingeschaltet.
4. Neue Chat-Sitzung öffnen und den Verbindungstest (4.1) wiederholen.

---

## Quellen

- [1] Add and manage MCP servers, „Before you start“ – https://code.visualstudio.com/docs/agent-customization/mcp-servers#_before-you-start
- [2] Manage and troubleshoot MCP servers, Abschnitt „View server output“ – https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#_view-server-output
- [3] colab-mcp README, „Setup“ – https://github.com/googlecolab/colab-mcp#setup
- [4] Google Developers Blog: Announcing the Colab MCP Server, „Install git“ und folgende – https://developers.googleblog.com/announcing-the-colab-mcp-server-connect-any-ai-agent-to-google-colab/#install-git
- [5] colab-mcp, `pyproject.toml` (Commit `b9ab389`) – https://github.com/googlecolab/colab-mcp/blob/b9ab3899e0f1fa493390b1fd6d54aa2e464ecdf1/pyproject.toml#L10
- [6] Diskussion #102 (Version festlegen) – https://github.com/googlecolab/colab-mcp/discussions/102
- [7] MCP configuration reference, „Configuration file“ – https://code.visualstudio.com/docs/agents/reference/mcp-configuration#_configuration-file
- [8] Custom instructions, „Get started with project instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_get-started-with-project-instructions
  und „Verify your instructions“ – https://code.visualstudio.com/docs/agent-customization/custom-instructions#_verify-your-instructions
- [9] Issue #83 (Claude Desktop, Windows 11: Tools werden nicht nachgeladen) – https://github.com/googlecolab/colab-mcp/issues/83
- [10] Issue #50 (Antigravity, Windows 11) – https://github.com/googlecolab/colab-mcp/issues/50
- [11] Issue #121 (Zeitüberschreitung, Neustart nötig) – https://github.com/googlecolab/colab-mcp/issues/121
- [12] Diskussion #84 (mehrere Server) – https://github.com/googlecolab/colab-mcp/discussions/84#discussioncomment-16907337
- [13] Diskussion #100 (verwaiste Prozesse, alte Tokens) – https://github.com/googlecolab/colab-mcp/discussions/100
- [14] Issue #73 (Absturz `fakeredis`, Abhilfe im Kommentar) – https://github.com/googlecolab/colab-mcp/issues/73#issuecomment-4226840033
- [15] Colab-FAQ, „What are the usage limits of Colab?“ – https://research.google.com/colaboratory/faq.html#usage-limits
- [16] Colab-FAQ, „How can I get the most out of Colab?“ – https://research.google.com/colaboratory/faq.html#most-from-colab
- [17] Colab-FAQ, „How can I reset the virtual machine(s) my code runs on …?“ – https://research.google.com/colaboratory/faq.html#forced-availability
- [18] Use tools with agents, „Manage available tools“ – https://code.visualstudio.com/docs/agents/run/tools#_manage-available-tools
