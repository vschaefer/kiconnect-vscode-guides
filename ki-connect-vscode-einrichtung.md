# Einrichtung: Sprachmodelle über KI:connect.nrw in VS Code

Stand: 2026-12-01. Ziel: In VS Code (Copilot Chat, Modus **Agent**) Sprachmodelle von **KI:connect.nrw** nutzen
(in dieser Anleitung GPT-5.5). Diese Anleitung ist die Grundlage für die weiteren Anleitungen, siehe
[Übersicht](README.md).

Legende:
- 📄 `[n]` laut Dokumentation oder anderer Quelle, die Zahl verweist auf den Eintrag unter „Quellen“
- 🔎 selbst getestet oder geprüft (2026-12-01, macOS, VS Code 1.147.0, Copilot-Harness)
- ❓ nicht verifiziert bzw. nicht getestet

Die Anleitung wurde am 2026-12-01 auf macOS vollständig durchlaufen und funktionierte wie beschrieben. 🔎
Alle Schritte für **Windows** sind ❓ nicht getestet.

---

## 1. Bausteine

| Baustein | Zweck |
|---|---|
| VS Code (getestet mit 1.147.0) | Custom-Endpoint-Modelle (BYOK) |
| KI:connect.nrw (`https://chat.kiconnect.nrw/api/v1`) | OpenAI-kompatible API mit mehreren Sprachmodellen, z. B. `openai-gpt5.5` |
| KI:connect-API-Key | Persönlicher Schlüssel für die API (siehe 2.1) |

---

## 2. Sprachmodelle über KI:connect.nrw

### 2.1 API-Key (virtueller Schlüssel) erstellen  📄

📄 [[1]](https://lehrpfade.th-koeln.de/thki-chat) Die Schlüsselverwaltung ist laut dieser Quelle für
Hochschulbeschäftigte freigeschaltet (Testbetrieb), nicht für Studierende. Ob sie im eigenen Konto verfügbar ist, zeigt
sich nach der Anmeldung im Benutzermenü (Schritte 2 und 3).

1. Im Browser bei KI:connect.nrw anmelden: `https://ki.th-koeln.de` (Login mit der Campus-ID)
   bzw. `https://chat.kiconnect.nrw/` mit Auswahl der Hochschule.
2. Unten links auf den **eigenen Namen** klicken (Benutzermenü).
3. **API-Schlüsselverwaltung** („API Key Management“) wählen.
4. Einen **Schlüsselnamen** vergeben (z. B. `vscode`).
5. **Schlüssel erstellen** („Create key“) klicken.
6. Den erzeugten Schlüssel **sofort kopieren** und an einem sicheren Ort speichern
   (z. B. in einem Passwortmanager).

Hinweise:
- KI:connect zeigt den Schlüssel **nicht erneut an**. Geht er verloren, muss ein neuer Schlüssel
  erstellt werden. Vorhandene Schlüssel lassen sich in der Verwaltung löschen.
- Endpunkt der Schnittstelle: `https://chat.kiconnect.nrw/api/v1` (OpenAI-kompatibel; Chat Completions und
  Embeddings). 📄 [[2]](https://help.itc.rwth-aachen.de/en/service/1808737e10424937b76e564ed15d8028/article/4f07ebbbc8c4477a8db9baa441494941/), [[3]](https://help.itc.rwth-aachen.de/service/5a9d03f1675f4f85ac9b3fd7bb853d44/article/80525f9e55c443af86d2698d0cbed743/#Access_NRW)
- Es gelten dieselben Limits wie in der Weboberfläche. Eine Gültigkeitsdauer nennt die Quelle nicht.
- Den Schlüssel nur in VS Code über die Eingabemaske eintragen (siehe 2.3), **nie** in Dateien im
  Ordner oder in Git.

### 2.2 Verfügbare Modelle auflisten

Die Modell-IDs für die JSON-Datei liefert der OpenAI-kompatible Endpunkt `/models`.

**macOS**

1. Terminal öffnen (z. B. mit Spotlight: `Cmd+Leertaste`, „Terminal“ eingeben).
2. Schlüssel einlesen: Befehl ausführen, Schlüssel einfügen, Enter drücken (die Eingabe bleibt unsichtbar):

   ```bash
   read -rs KI_KEY
   ```

3. Modelle abfragen:

   ```bash
   curl -s https://chat.kiconnect.nrw/api/v1/models -H "Authorization: Bearer $KI_KEY" | python3 -m json.tool
   ```

**Windows (PowerShell)** ❓ nicht getestet

1. PowerShell öffnen (Startmenü, „PowerShell“ eingeben).
2. Schlüssel einlesen: Befehl ausführen, Schlüssel einfügen, Enter drücken (die Eingabe bleibt unsichtbar):

   ```powershell
   $KI_KEY = Read-Host "API-Key" -MaskInput
   ```

   Bei älteren PowerShell-Versionen (Windows PowerShell 5.1) kennt `Read-Host` die Option `-MaskInput` nicht.
   Dann stattdessen diese zwei Zeilen verwenden:

   ```powershell
   $sec = Read-Host "API-Key" -AsSecureString
   $KI_KEY = [System.Net.NetworkCredential]::new("", $sec).Password
   ```

3. Modelle abfragen:

   ```powershell
   (Invoke-RestMethod -Uri "https://chat.kiconnect.nrw/api/v1/models" -Headers @{ Authorization = "Bearer $KI_KEY" }).data | Select-Object id, owned_by
   ```

Ergebnis (Stand 2026-11-24, TH Köln; eigener Aufruf, siehe [4]):
- Modelle: `openai-gpt5.5`, `openai-gpt5.4-mini`, `openai-gpt-oss-120b`,
  `mistralai-mistral-small-4-119b-2603`, `glm-4.7`, `qwen3.5-397b-a17b`, `qwen3-omni-30b-a3b-instruct`
- Embedding-Modelle (laut Namen): `qwen-qwen3-embedding-8b`, `e5-mistral-7b-instruct`

Hinweise:
- Die Liste kann sich ändern.
- Den Schlüssel nie direkt in den Befehl schreiben.

### 2.3 Modell in VS Code eintragen

1. Befehlspalette (macOS `Cmd+Shift+P`, Windows `Strg+Shift+P`) → **Chat: Manage Language Models**.
2. Oben auf **Add Models** klicken und dann **Custom Endpoint** wählen.
3. Als **Group Name** einen frei wählbaren Namen eingeben, z. B. `KI:connect`.
4. Als **API-Key** den Schlüssel aus 2.1 einfügen.
   (VS Code legt ihn sicher ab und schreibt nur einen Verweis `${input:chat.lm.secret.…}` in die JSON.)
5. API Type **Chat Completions** wählen.
6. `chatLanguageModels.json` öffnen (z. B. über das Zahnrad-/Konfigurationsmenü in
   „Manage Language Models“ oder die Befehlspalette).
7. Im `models`-Block die Modelle ergänzen. `name`, `vendor` und `apiKey` hat VS Code in den Schritten 3
   und 4 aus deinen Eingaben bereits angelegt; **diese Werte nicht ändern**. Gesamtbild:

```json
[
  {
    "name": "https://chat.kiconnect.nrw/api/v1",
    "vendor": "customendpoint",
    "apiKey": "${input:chat.lm.secret.XXXXX}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "openai-gpt5.5",
        "name": "GPT-5.5 (KI:connect)",
        "url": "https://chat.kiconnect.nrw/api/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "maxInputTokens": 128000,
        "maxOutputTokens": 16000,
        "modelOptions": { "temperature": 1 }
      },
      {
        "id": "openai-gpt5.4-mini",
        "name": "GPT-5.4 mini (KI:connect)",
        "url": "https://chat.kiconnect.nrw/api/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "maxInputTokens": 128000,
        "maxOutputTokens": 16000,
        "modelOptions": { "temperature": 1 }
      }
    ]
  }
]
```

8. Datei speichern.

Hinweise zur JSON:
- `toolCalling: true` ist nötig, sonst erscheint das Modell nicht für Agenten.
- `modelOptions.temperature = 1` ist nötig: GPT-5.5 lehnt andere Werte ab. Ohne diese Zeile kommt
  `400 … 'temperature' does not support 0.1 with this model. Only the default (1) value is supported.`
- `openai-gpt5.4-mini` (zweiter Eintrag) dient nur für die Hilfsaufgaben aus 2.4. Ob es ebenfalls
  `temperature: 1` verlangt, ist ❓ ungeprüft; die Zeile schadet nicht. Kommt ein 400-Fehler zur
  Temperatur oder zu anderen Parametern, den Eintrag entsprechend anpassen.
- `name` und `apiKey` im Beispiel sind Platzhalter: die eigenen, von VS Code angelegten Werte behalten.

### 2.4 Hilfsmodelle für Hintergrundaufgaben setzen  📄

📄 [[5]](https://code.visualstudio.com/docs/agent-customization/language-models#_change-the-model-for-utility-tasks), [[6]](https://code.visualstudio.com/blogs/2026/06/18/byok-vscode#_leveraging-utility-models), [[7]](https://github.com/microsoft/vscode/issues/324007)

1. Einstellungen öffnen (macOS `Cmd+,`, Windows `Strg+,`).
2. Oben ins Suchfeld `Utility` eingeben.
3. Bei **Chat: Utility Model** (`chat.utilityModel`) im Dropdown **GPT-5.4 mini (KI:connect)** auswählen.
4. Bei **Chat: Utility Small Model** (`chat.utilitySmallModel`) ebenfalls **GPT-5.4 mini (KI:connect)**
   auswählen.
5. Bei **Chat: Byok Utility Model Default** (`chat.byokUtilityModelDefault`) **Main Agent Model** auswählen.

Hinweise:
- VS Code nutzt im Hintergrund kleine Modelle für Hilfsaufgaben wie Chat-Titel, Commit-Messages,
  Umbenennungsvorschläge und Intent-Erkennung. Standardmäßig sind das eingebaute Copilot-Modelle.
- Die VS-Code-Doku (Blog „Use your own language model key“) empfiehlt, beide Einstellungen auf ein
  eigenes BYOK-Modell zu setzen.
- Ist keines gesetzt, meldet VS Code laut einem GitHub-Issue den Fehler „No utility model is configured …
  while the selected main model is BYOK“.
- Das kleinere `openai-gpt5.4-mini` passt dafür besser als GPT-5.5. ❓
  Hilfsweise geht auch **GPT-5.5 (KI:connect)**.
- **Chat: Byok Utility Model Default** legt fest, welches Modell die Hilfsaufgaben verwenden, wenn im Chat ein eigenes
  Modell (BYOK) gewählt ist. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/language-models#_configure-the-default-utility-model-for-byok-models) Werte: **None** (kein Modell), **Main Agent Model** (das im Chat gewählte Modell),
  **GitHub Copilot** (Copilot-Hilfsmodelle, Voreinstellung).
- Die Modelle aus den Schritten 3 und 4 haben Vorrang. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/language-models#_configure-the-default-utility-model-for-byok-models) Schritt 5 greift also nur, wenn dort nichts eingetragen ist.
  **Main Agent Model** ist die Empfehlung dieser Anleitung, damit die Hilfsaufgaben auch dann beim KI:connect-Modell
  bleiben. ❓
- Bei einem Copilot-Modell im Chat hat die Einstellung keine Wirkung. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/language-models#_configure-the-default-utility-model-for-byok-models)

### 2.5 Modell im Chat auswählen

1. Chat öffnen und den Modus **Agent** wählen.
2. Die Modellauswahl öffnen.
3. Oben im Auswahlfenster den Tab wechseln: Standardmäßig ist der Tab **Copilot** aktiv. Daneben liegt ein
   zweiter Tab (Symbol mit dem Tooltip **KI:connect**, also dem Group Name).
4. **GPT-5.5 (KI:connect)** wählen.
5. Eine Testfrage stellen.

### 2.6 Weitere Modelle ergänzen

Jedes Modell aus 2.2 lässt sich zusätzlich eintragen:

1. `chatLanguageModels.json` öffnen (wie in 2.3, Schritt 6).
2. Im `models`-Block einen vorhandenen Eintrag kopieren und direkt dahinter einfügen
   (zwischen beiden Einträgen ein Komma).
3. `id` auf die Modell-ID aus 2.2 setzen, z. B. `openai-gpt-oss-120b`.
4. `name` frei wählen (so erscheint das Modell in der Auswahl).
5. `url` unverändert lassen.
6. Datei speichern. Das Modell erscheint in der Modellauswahl im Tab **KI:connect**.

Hinweise:
- Die Liste aus 2.2 sagt nicht, ob ein Modell Tool-Aufrufe (`toolCalling`), Bilder (`vision`) oder andere
  Temperaturwerte unterstützt. Für Agenten mit MCP-Tools ist `toolCalling: true` nötig. Neue Modelle deshalb kurz testen. ❓
- Embedding-Modelle (`qwen-qwen3-embedding-8b`, `e5-mistral-7b-instruct`) sind keine Chat-Modelle
  und gehören nicht in den `models`-Block.

---

## 3. Fehlersuche

| Symptom | Ursache / Maßnahme |
|---|---|
| `400 … temperature does not support 0.1` | `"modelOptions": { "temperature": 1 }` beim Modell ergänzen |
| Modell fehlt in der Auswahl | Im Modell-Popup den Anbieter-Tab (Symbol neben „Copilot“) öffnen; `toolCalling: true`; JSON gespeichert |
| `429` | Nutzungslimit der OpenAI-Modelle (GWDG/Azure). Warten, kleinere Schritte |

---

## Quellen

- [1] TH Köln: THKI Chat (Zugang, API-Schlüssel für Beschäftigte) – https://lehrpfade.th-koeln.de/thki-chat
- [2] RWTH Aachen: API keys and access (KI:connect / RWTHgpt) – https://help.itc.rwth-aachen.de/en/service/1808737e10424937b76e564ed15d8028/article/4f07ebbbc8c4477a8db9baa441494941/
- [3] RWTH Aachen: Accessing LLMs (API-Zugang über KI:connect) – https://help.itc.rwth-aachen.de/service/5a9d03f1675f4f85ac9b3fd7bb853d44/article/80525f9e55c443af86d2698d0cbed743/#Access_NRW
- [4] Modellliste: eigener Aufruf von `GET /api/v1/models` (Stand 2026-11-24, siehe 2.2)
- [5] Language models, „Change the model for utility tasks“ – https://code.visualstudio.com/docs/agent-customization/language-models#_change-the-model-for-utility-tasks
  und „Configure the default utility model for BYOK models“ – https://code.visualstudio.com/docs/agent-customization/language-models#_configure-the-default-utility-model-for-byok-models
- [6] Use your own language model key in VS Code (Blog), „Leveraging utility models“ – https://code.visualstudio.com/blogs/2026/06/18/byok-vscode#_leveraging-utility-models
- [7] GitHub-Issue #324007 „No utility model is configured … BYOK“ – https://github.com/microsoft/vscode/issues/324007
