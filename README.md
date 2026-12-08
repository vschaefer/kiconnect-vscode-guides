# Agenten in VS Code mit Sprachmodellen von KI:connect.nrw

Schritt-für-Schritt-Anleitungen, um in VS Code (GitHub Copilot Chat, Modus **Agent**) mit Sprachmodellen von
**KI:connect.nrw** zu arbeiten und damit Google Colab oder Figma zu steuern. Für Studierende und Lehrende gibt es als
Alternative eine Anleitung für GitHub Copilot (kostenlos über GitHub Education).

## Wer kann das nutzen?

Benötigt wird ein API-Schlüssel von KI:connect.nrw. An der TH Köln können Beschäftigte und Studierende ihn selbst
erstellen (geprüft 2026-12-08; die Seite [THKI Chat](https://lehrpfade.th-koeln.de/thki-chat) nennt noch den Testbetrieb
nur für Beschäftigte). Ob die Schlüsselverwaltung im eigenen Konto verfügbar ist, zeigt sich nach der Anmeldung im
Benutzermenü. An anderen Hochschulen kann das abweichen.

## Anleitungen

| Anleitung | Inhalt | Voraussetzung |
|---|---|---|
| [KI:connect](ki-connect-vscode-einrichtung.md) | Sprachmodelle über KI:connect.nrw in VS Code einrichten | API-Schlüssel |
| [GitHub Copilot](copilot-education-einrichtung.md) | Alternative für Studierende und Lehrende: Copilot über GitHub Education beantragen und in VS Code nutzen | Hochschul-E-Mail, Nachweis |
| [Google Colab](colab-mcp-einrichtung.md) | Google Colab über den Colab-MCP-Server steuern | KI:connect- oder Copilot-Anleitung |
| [Figma](figma-mcp-einrichtung.md) | Figma über den Figma-MCP-Server steuern | KI:connect- oder Copilot-Anleitung |

1. Die KI:connect-Anleitung vollständig durchgehen, bis die Testfrage in 2.5 beantwortet wird.
   Alternativ: die Copilot-Anleitung bis zur Testfrage in 3.3.
2. Danach je nach Bedarf die Colab- oder die Figma-Anleitung.

## Stand

- KI:connect und Colab: auf macOS vollständig durchlaufen (2026-12-01).
- Figma: auf macOS eingerichtet und erprobt (Stand 2026-11-24).
- GitHub Copilot: Entwurf (2026-12-08), noch nicht mit Studierenden oder Lehrenden durchlaufen.
- **Windows: in allen Anleitungen nicht getestet.**

Die Zeichen in den Anleitungen:

- 📄 belegt durch eine Quelle
- 🔎 selbst getestet
- ❓ nicht getestet

## Hinweise

- Den API-Schlüssel nie in Dateien, Chats oder Git-Repositories eintragen.
- Die beschriebenen Dienste und Programme ändern sich. Angaben zu Menüs und Modellen können veralten.
- Rückmeldungen und Korrekturen sind über die Issues dieses Repositorys willkommen. 😊
- Dies ist eine persönliche Sammlung und keine offizielle Anleitung der TH Köln, von KI:connect.nrw, Google, Figma oder
  Microsoft (GitHub).

## Lizenz

© 2026 Volker Schaefer. Die Anleitungen stehen unter der Lizenz
[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de), siehe
[LICENSE](LICENSE).
