# 🚀 GitHub Crashkurs

## 1. Grundlagen

- **Git** = Versionskontrolle (speichert Änderungen an Code,
  ermöglicht Zusammenarbeit)\
- **GitHub** = Plattform, um Git-Repositories online zu hosten und zu
  teilen\
- Ein **Repository (Repo)** = Projektordner mit Code + Historie

------------------------------------------------------------------------

## 2. Setup

1. [Git installieren](https://git-scm.com/downloads)\

2. GitHub-Account erstellen: [github.com](https://github.com)\

3. Neues Repository **auf der GitHub-Webseite anlegen** ([Neues Repo
   erstellen](https://github.com/new))

    - Name vergeben (z. B. `REPOTest`)\
    - Optional: Beschreibung, privat/öffentlich wählen\
    - NICHT initialisieren mit Readme/License (sonst gibt es
      Merge-Konflikte beim ersten Push)\

4. In Git lokal anmelden:

   ``` bash
   git config --global user.name "DeinName"
   git config --global user.email "deine@email.ch"
   ```

------------------------------------------------------------------------

## 3. Neues Projekt starten (mit main als Standard-Branch)

``` bash
# Neues Repo mit main als Standard-Branch
git init -b main

# Dateien hinzufügen
git add .

# Ersten Commit erstellen
git commit -m "Erster Commit"

# Remote hinzufügen (URL = die von GitHub erstellte)
git remote add origin https://github.com/USERNAME/REPOTest.git

# Hochladen auf GitHub
git push -u origin main
```

> ⚠️ Falls `-b main` nicht unterstützt wird (ältere Git-Version), nutze:
>
> ``` bash
> git init
> git add .
> git commit -m "Erster Commit"
> git branch -M main
> git remote add origin https://github.com/USERNAME/REPO.git
> git push -u origin main
> ```

------------------------------------------------------------------------

## 4. Typischer Workflow

``` bash
# Neue Änderungen holen
git pull

# Dateien zum Commit vormerken
git add <Datei>       # oder "." für alle

# Änderungen committen
git commit -m "Beschreibung der Änderung"

# Änderungen hochladen
git push
```

------------------------------------------------------------------------

## 5. Branches (parallel arbeiten)

``` bash
# Neuen Branch erstellen & wechseln
git checkout -b feature-neuesFeature

# Branch hochladen
git push -u origin feature-neuesFeature

# Zurück zum Haupt-Branch
git checkout main
```

------------------------------------------------------------------------

## 6. Zusammenarbeit

- **Pull Request (PR)**: Änderungen von einem Branch in `main` mergen\
- **Issues**: Aufgaben oder Bugs dokumentieren\
- **Wiki / Readme**: Projektdokumentation

------------------------------------------------------------------------

## 7. Häufige Fehler & Lösungen

- ❌ `error: src refspec master does not match any`\
  → Lösung: Branch heißt `main`, nicht `master`.
  `git push -u origin main`

- ❌ `error: failed to push some refs`\
  → Lösung: Sicherstellen, dass ein Commit existiert
  (`git commit -m "init"`) und die Remote-URL korrekt ist
  (`git remote -v`).

- ❌ `remote: Repository not found.`\
  → Lösung: Repo zuerst **auf der GitHub-Webseite anlegen** und die
  URL exakt übernehmen.

- ❌ Authentifizierungsfehler\
  → GitHub benötigt ein **Personal Access Token** anstelle von
  Passwort.

------------------------------------------------------------------------

## 8. Wichtige Tipps

- Commit-Nachrichten kurz & klar halten\
- Regelmässig pushen, um Arbeit zu sichern\
- Nie direkt im `main`-Branch entwickeln → immer Feature-Branches
  nutzen\
- `.gitignore`-Datei anlegen, um unnötige Dateien (z. B. `bin/`,
  `obj/`, `*.user`) auszuschliessen

------------------------------------------------------------------------

## 🎥 Video-Empfehlung

[Git & GitHub Crashkurs für Anfänger (Deutsch, 2h, super
erklärt)](https://www.youtube.com/watch?v=0fKg7e37bQE)
