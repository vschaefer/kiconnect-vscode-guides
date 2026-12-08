# Einrichtung: GitHub Copilot für Studierende und Lehrende in VS Code

Stand: 2026-12-08. Ziel: In VS Code (Copilot Chat, Modus **Agent**) mit den Sprachmodellen von **GitHub Copilot**
arbeiten. Studierende bekommen dafür kostenlos den Plan **Copilot Student**, Lehrende den Plan **Copilot Pro**.
Diese Anleitung ist eine Alternative zur [KI:connect-Anleitung](ki-connect-vscode-einrichtung.md). Danach geht es mit
den weiteren Anleitungen weiter, siehe [Übersicht](README.md).

Legende:
- 📄 `[n]` laut Dokumentation oder anderer Quelle, die Zahl verweist auf den Eintrag unter „Quellen“
- 🔎 selbst getestet oder geprüft
- ❓ nicht verifiziert bzw. nicht getestet

**Entwurf:** Diese Anleitung ist noch nicht mit Studierenden oder Lehrenden durchlaufen. ❓ Rückmeldungen, wo etwas
abweicht, sind willkommen.

---

## 1. Bausteine

| Baustein | Zweck |
|---|---|
| Persönliches GitHub-Konto | Bewerbung bei GitHub Education und Anmeldung in VS Code |
| Hochschul-E-Mail-Adresse | Nachweis der Zugehörigkeit zur Hochschule (siehe 2.1) |
| Nachweis | Studierende z. B. Immatrikulationsbescheinigung, Lehrende ein Nachweis der Zugehörigkeit zur Hochschule (siehe 2.2) |
| GitHub Education | Prüft den Status als Studierende oder Lehrende und schaltet die Vorteile frei |
| Copilot Student | Kostenloser Copilot-Plan für bestätigte Studierende (siehe 2.3) |
| Copilot Pro | Kostenlos für bestätigte Lehrende (siehe 2.4) |
| VS Code | Copilot Chat im Modus **Agent** (siehe 3.) |

---

## 2. Zugang beantragen

Der Zugang entsteht in zwei getrennten Schritten: Zuerst bestätigt GitHub Education den Status als Studierende oder
Lehrende (2.2), danach wird Copilot aktiviert (Studierende 2.3, Lehrende 2.4). 📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students)

### 2.1 GitHub-Konto und Hochschul-E-Mail  📄

Voraussetzungen laut GitHub: eingeschrieben an einer Hochschule, mindestens 13 Jahre alt, ein **persönliches**
GitHub-Konto. 📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)
Für Lehrende gilt ebenfalls: ein persönliches GitHub-Konto. 📄 [[6]](https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher)

1. Falls noch kein Konto vorhanden ist: auf [github.com](https://github.com) ein Konto anlegen.
2. Die Hochschul-E-Mail-Adresse zum Konto hinzufügen (Studierende der TH Köln:
   `vorname.nachname@smail.th-koeln.de`; Lehrende: die dienstliche Adresse):
   [github.com/settings/emails](https://github.com/settings/emails) öffnen, unter **Add email address** die Adresse
   eintragen und **Add** klicken. ❓
3. Den Bestätigungslink in der E-Mail an die Hochschul-Adresse öffnen.

Hinweise:
- Verlangt die Bewerbung eine akademische E-Mail-Adresse, muss sie **vor** der Bewerbung hinzugefügt und bestätigt
  sein. 📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)
- Das GitHub-Konto bleibt auch nach dem Studium bestehen. Die Hochschul-Adresse muss nicht die Haupt-Adresse des Kontos
  sein.

### 2.2 Bei GitHub Education bewerben  📄

📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)

1. Im Browser bei GitHub angemeldet [github.com/settings/education/benefits](https://github.com/settings/education/benefits) öffnen.
2. Unter **GitHub Education** auf **Start an application** klicken (in der deutschen Dokumentation „Anwendung
   starten“).
3. Das Formular ausfüllen und einen Nachweis beifügen. Lehrende bewerben sich auf demselben Weg.
   📄 [[6]](https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher)
4. Auf **Submit application** klicken.

Als Nachweis für Studierende akzeptiert GitHub zum Beispiel: 📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)
- Foto des Studierendenausweises mit aktuellem Immatrikulationsdatum
- Immatrikulationsbescheinigung
- Kursplan oder Leistungsübersicht (Transkript)

Lehrende brauchen Unterlagen, die ihre Zugehörigkeit zur Hochschule belegen; welche genau, nennt GitHub nicht.
📄 [[6]](https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher)

Hinweise:
- Eine Bearbeitungsdauer nennt GitHub nicht.
- Wird die E-Mail-Domäne der Hochschule nicht erkannt, empfiehlt GitHub, den GitHub-Education-Support zu kontaktieren
  (mit vollem Namen der Hochschule, Website und E-Mail-Domäne). 📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)

### 2.3 Studierende: Copilot Student aktivieren  📄

📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students)

1. Nach der Bestätigung durch GitHub Education wieder [github.com/settings/education/benefits](https://github.com/settings/education/benefits) öffnen.
2. Unter „Kostenlose GitHub Entwicklerressourcen für Schüler und Lehrer“ auf **Weitere Informationen** klicken.
   (Bezeichnungen laut deutscher Dokumentation; die Seite selbst kann englisch beschriftet sein. ❓)
3. Den Anweisungen zum Aktivieren von **Copilot Student** folgen.
4. Die Copilot-Richtlinien nach Bedarf einstellen.

Hinweise:
- Nach der Bestätigung kann es noch **einige Tage** dauern, bis Copilot Student verfügbar ist.
  📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students)
- Werden nur kostenpflichtige Pläne angeboten: **nichts kaufen**, einige Tage warten und es erneut versuchen.
  📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students)
- GitHub prüft die Berechtigung jeden Monat neu. Endet das Studium, endet auch der kostenlose Zugang.
  📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students)

### 2.4 Lehrende: Copilot Pro aktivieren  📄

Bestätigte Lehrende bekommen **Copilot Pro** kostenlos. 📄 [[7]](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-teachers-and-os-maintainers)
Bewerben können sich laut GitHub „educator, faculty member, or researcher“ mit einer überprüfbaren Hochschul-E-Mail-Adresse
und einem Nachweis der Zugehörigkeit zur Hochschule. 📄 [[6]](https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher)

1. Wie in 2.1 und 2.2 bei GitHub Education bewerben.
2. Nach der Bestätigung oben rechts auf das eigene Profilbild klicken und **Copilot settings** öffnen.
   📄 [[7]](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-teachers-and-os-maintainers)
3. Auf der Seite **GitHub Copilot Pro** auf **Get access to GitHub Copilot** klicken.
4. Die Copilot-Richtlinien nach Bedarf einstellen und **Save and complete** klicken.

Hinweise:
- Ob auch Beschäftigte ohne Lehre (z. B. Verwaltung, IT) berechtigt sind, sagt GitHub nicht. ❓
- GitHub prüft die Berechtigung jeden Monat neu. Ein kostenlos gewährter Plan lässt sich nicht kündigen.
  📄 [[7]](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-teachers-and-os-maintainers)
- Anders als Copilot Student bietet Copilot Pro neben **Auto** auch eine Auswahl einzelner Modelle.
  📄 [[4]](https://docs.github.com/de/copilot/get-started/plans)

---

## 3. Copilot in VS Code

### 3.1 In VS Code anmelden  📄

Erst anmelden, wenn Copilot Student (2.3) bzw. Copilot Pro (2.4) aktiviert ist. Ein Konto ohne Plan wird bei der
Anmeldung in **Copilot Free** eingetragen. 📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_before-you-start)

1. VS Code öffnen.
2. In der Titelleiste auf **Sign In** klicken.\
   Alternativ links unten in der Activity Bar das Menü **Accounts** öffnen und **Sign in to use GitHub Copilot** wählen.
   📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_set-up-github-copilot)
3. Als Anmeldemethode **GitHub** wählen.
4. Im Browser mit dem GitHub-Konto aus 2.1 anmelden und den Zugriff für VS Code bestätigen. ❓
5. Zurück in VS Code prüfen, ob das Copilot-Symbol in der Statusleiste (unten) den aktiven Status zeigt.
   📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_set-up-github-copilot)

Hinweise:
- Mit dem falschen GitHub-Konto angemeldet: Menü **Accounts** öffnen, das Konto wählen, **Sign Out** klicken und
  Schritt 2 wiederholen. 📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_use-a-different-github-account-with-copilot)
- Fordert VS Code dazu auf, eine Copilot-Erweiterung zu installieren oder zu aktivieren, das bestätigen. ❓

### 3.2 Plan und Verbrauch prüfen

1. In der Statusleiste auf das **Copilot-Symbol** klicken.
2. Das Statusdashboard zeigt, wie viel vom Monatskontingent schon verbraucht ist.
   📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_before-you-start)

Hinweise:
- Ob das Dashboard den Plan-Namen (**Copilot Student** bzw. **Copilot Pro**) anzeigt, ist ❓ nicht geprüft. Den
  aktiven Plan zeigt auch [github.com/settings/copilot](https://github.com/settings/copilot) im Browser. ❓
- Steht dort **Copilot Free** oder ein Testzeitraum, siehe 4. Fehlersuche.

### 3.3 Modell im Chat auswählen  📄

Copilot Student bietet die Modelle nur über die automatische Modellauswahl **Auto** an. Copilot wählt dann je Anfrage ein
Modell aus. Mit Copilot Pro lassen sich auch einzelne Modelle wählen; **Auto** funktioniert dort ebenso. 📄 [[4]](https://docs.github.com/de/copilot/get-started/plans)

1. Chat öffnen und den Modus **Agent** wählen.
2. Die Modellauswahl öffnen und **Auto** wählen.
   📄 [[5]](https://code.visualstudio.com/docs/agent-customization/automatic-model-selection#_use-auto-model-selection)
3. Eine Testfrage stellen.
4. Mit der Maus über die Antwort fahren: VS Code zeigt an, welches Modell geantwortet hat.
   📄 [[5]](https://code.visualstudio.com/docs/agent-customization/automatic-model-selection#_use-auto-model-selection)

Hinweise:
- Je nach Dienst bietet die Modellauswahl unter **Optimize for** die Stufen **Efficiency**, **Balance** und
  **Intelligence** an. 📄 [[5]](https://code.visualstudio.com/docs/agent-customization/automatic-model-selection#_use-auto-model-selection)
  Welche Stufen Copilot Student anbietet, ist ❓ nicht geprüft.
- **Auto** aktiv lassen, damit Qualität und Verbrauch im Gleichgewicht bleiben.
  📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_before-you-start)

---

## 4. Fehlersuche

| Symptom | Ursache / Maßnahme |
|---|---|
| Nach der Bestätigung zeigt das Konto **Copilot Free**, eine Testversion oder eine Kaufseite | In [github.com/settings/copilot](https://github.com/settings/copilot) den Anweisungen folgen oder [github.com/github-copilot/free_signup](https://github.com/github-copilot/free_signup) öffnen 📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) |
| Es werden nur kostenpflichtige Pläne angeboten | Nichts kaufen, einige Tage warten und erneut versuchen; bleibt es so, den [GitHub-Support](https://support.github.com) kontaktieren 📄 [[1]](https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) |
| E-Mail-Domäne der Hochschule wird bei der Bewerbung nicht erkannt | GitHub-Education-Support kontaktieren (Name der Hochschule, Website, E-Mail-Domäne) 📄 [[2]](https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student) |
| VS Code ist mit dem falschen GitHub-Konto angemeldet | Menü **Accounts** → Konto → **Sign Out**, dann neu anmelden (3.1) 📄 [[3]](https://code.visualstudio.com/docs/copilot/setup#_use-a-different-github-account-with-copilot) |
| In der Modellauswahl steht nur **Auto** | Mit Copilot Student kein Fehler: Der Plan bietet die Modelle nur über **Auto** an. Mit Copilot Pro in 3.2 prüfen, ob wirklich Copilot Pro aktiv ist 📄 [[4]](https://docs.github.com/de/copilot/get-started/plans) |

---

## Quellen

- [1] GitHub Docs: Copilot für Studierende einrichten – https://docs.github.com/de/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students
- [2] GitHub Docs: Bewerbung bei GitHub Education als Studierende – https://docs.github.com/de/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student
- [3] VS Code Docs: Set up GitHub Copilot in VS Code – https://code.visualstudio.com/docs/copilot/setup
- [4] GitHub Docs: Pläne für GitHub Copilot – https://docs.github.com/de/copilot/get-started/plans
- [5] VS Code Docs: Auto model selection – https://code.visualstudio.com/docs/agent-customization/automatic-model-selection
- [6] GitHub Docs: Apply to GitHub Education as a teacher – https://docs.github.com/en/education/about-github-education/github-education-for-teachers/apply-to-github-education-as-a-teacher
- [7] GitHub Docs: Access Copilot Pro for free as a teacher or open source maintainer – https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-teachers-and-os-maintainers
