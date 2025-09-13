# Git-Historie sicher löschen (History resetten, Codezustand behalten)

Dieser Leitfaden beschreibt, wie du die gesamte Commit-Historie eines Repos entfernst, den aktuellen Codezustand jedoch
beibehältst. Die Methode basiert auf einem „orphan“-Branch und ist die sicherste Variante, um wirklich bei null zu
starten.

Wichtig: Das Löschen der .git-Ordnerstruktur ist keine gute Idee – es kann zu Problemen führen (z. B. mit Remotes, LFS,
Submodules, Hooks). Nutze stattdessen die untenstehenden Schritte.

**Hinweis zu Codeblöcken:** Alle folgenden Befehle sind in Codeblöcken als Bash/Shell ausgezeichnet. Unter Windows
funktionieren sie in PowerShell oder Git Bash identisch.

## Wann ist das sinnvoll?

- Du möchtest ein historisch gewachsenes Repository „säubern“, ohne die aktuelle Codebasis zu verlieren.
- Rechtliche/Compliance-Gründe (z. B. versehentlich committete Secrets wurden bereits entfernt, doch die Historie soll
  neu aufgesetzt werden). Hinweis: Für echte Geheimnisse nutze immer zusätzlich Ersetzungs-Tools wie `git filter-repo`.
- Du willst ein öffentliches Projekt mit einem frischen Start neu veröffentlichen.

## Risiken und Auswirkungen (bitte lesen!)

- Die alte Commit-Historie ist nachher nicht mehr erreichbar. Sorge für ein Offline-Backup oder einen Archiv-Clone,
  falls du später noch nachschlagen musst.
- Force-Push überschreibt die Remote-Historie. Alle Mitwirkenden müssen ihre lokalen Klone neu ausrichten (siehe
  „Hinweise für Mitwirkende“).
- Tags, Releases und Pull Requests beziehen sich auf alte Commits und können damit obsolet werden.
- CI/CD, Branch-Schutzregeln und Trunk-Policies können den Force-Push verhindern. Prüfe die Einstellungen vorab.

## Voraussetzungen

- Sauberer Arbeitsbaum (keine uncommitteten Änderungen). Prüfen mit:

```bash
git status
```

- Berechtigung zum Force-Push auf den Ziel-Branch (typisch: `main` oder `master`).
- Optional: Backup der alten Historie (empfohlen):
    - Lokales Bare-Backup:

```bash
git clone --mirror <REMOTE_URL> repo-backup.git
```

- Oder vollständiger Archiv-Clone in separaten Ordner.

## Schritt-für-Schritt: Historie neu aufsetzen

1) Orphan-Branch erstellen (zeigt keine Historie an)

```bash
git checkout --orphan latest_branch
```

2) Alle Dateien zum neuen Branch hinzufügen

```bash
git add -A
```

3) Initialen Commit erzeugen

```bash
git commit -m "Initialer Commit nach History-Reset"
```

4) Standard-Branch lokal löschen (Achtung: dauerhaft, nur lokal!)

```bash
git branch -D main
```

- Falls dein Standard-Branch anders heisst (z. B. `master`), passe den Namen an.

5) Orphan-Branch in `main` umbenennen

```bash
git branch -m main
```

6) Remote aktualisieren (Force-Push)

```bash
git push -f origin main
```

Hinweise:

- Wenn der Remote-Default-Branch nicht `main` ist, passe alle Befehle an (z. B. `master`).
- Auf GitHub/GitLab/DevOps ggf. Branch-Schutzregeln temporär deaktivieren oder anpassen, sonst schlägt der Force-Push
  fehl.

## Überprüfung

```bash
git log --oneline
```

- Auf dem Remote (z. B. GitHub) sollte die Historie ebenfalls nur den neuen Commit enthalten.

## Hinweise für Mitwirkende (Teamkommunikation)

- Nach dem Reset müssen lokale Klone neu synchronisiert werden. Optionen:
    - Am einfachsten: Repository neu klonen.
    - Alternativ: Lokalen `main` an Remote-`main` hard resetten:

```bash
git fetch
git checkout main
git reset --hard origin/main
```

- Eigene Feature-Branches, die auf der alten Historie basieren, müssen neu aufgebaut oder re-geplant werden.

## Häufige Fehler und Lösungen

- Fehler: „[remote rejected] due to branch protection“ –> Temporär Branch-Schutz deaktivieren oder Regel anpassen;
  danach Force-Push erneut.
- Fehler: „non-fast-forward“ –> Der Force-Push (`-f`) ist erforderlich. Prüfe, ob du wirklich auf den korrekten Branch
  pushst.
- Fehler: CI/CD schlägt nach Reset fehl –> Prüfe Build-Pipelines, Secrets, Default-Branch-Einstellungen und ggf.
  Badge/Status-Checks.

## Alternative (selektives Umschreiben statt Total-Reset)

Wenn nur einzelne Dateien/Ordner aus der Historie entfernt werden sollen (z. B. versehentliche Secrets), ist
`git filter-repo` die bessere Wahl, da es gezielt Historie neu schreibt statt alles zu verwerfen.

- Installation und Beispiele: https://github.com/newren/git-filter-repo
- Beispiel: Eine Datei aus gesamter Historie entfernen

```bash
git filter-repo --path sensitive.txt --invert-paths
```

- Danach wie gewohnt testen und Force-Pushen:

```bash
git push -f origin main
```

## Aufräumen und Nachbereitung

- Alte Tags/Release-Notes überprüfen und ggf. löschen/aktualisieren.
- Repository-Beschreibung/README anpassen, um auf den Neustart hinzuweisen.
- Optional: Einen „Archiv-Backup“-Link dokumentieren, falls historisches Nachschlagen gewünscht ist.

## Warum nicht einfach den .git-Ordner löschen?

- Das Entfernen von `.git` zerstört alle Metadaten und Verbindungen zum Remote. Du verlierst Remotes, LFS-Konfiguration,
  Submodule, Hooks usw. Der hier beschriebene Weg ist kontrolliert, reproduzierbar und sicher.

---
Kurzfassung der Kernschritte:

```bash
git checkout --orphan latest_branch
git add -A
git commit -m "Initialer Commit nach History-Reset"
git branch -D main
git branch -m main
git push -f origin main
```

PS: Die alte Historie bleibt nicht erhalten. Du wirst nur noch den einen, neuen Commit in der Historie sehen. Sorge
vorher für ein Backup, falls benötigt.