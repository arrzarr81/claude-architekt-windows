---
name: nowy-projekt
description: Zakłada nowy projekt przerysowania dokumentacji budynku w bieżącym folderze — AGENTS.md z zasadami (CLAUDE.md tylko go wczytuje), foldery, HANDOFF.md, PROGRESS.md, git. Używaj, gdy użytkownik mówi „nowy projekt”, „zaczynamy”, „załóż projekt”, „mam skany domu / teczki”, albo gdy w folderze są skany, a nie ma jeszcze AGENTS.md z zasadami projektu. / EN — Sets up a new project for redrawing building documentation in the current folder — AGENTS.md with rules (CLAUDE.md only imports it), folders, HANDOFF.md, PROGRESS.md, git. Use when the user says “new project”, “let's start”, “set up a project”, “I have scans of the house / permit files”, or when the folder has scans but no project AGENTS.md yet.
---

# Nowy projekt

Projekt = jeden budynek = bieżący folder (ten, w którym uruchomiono Claude Code). Nie zakładaj podfolderu na projekt, chyba że użytkownik o to prosi.

## Kroki

1. Sprawdź `~/.architekt/config.json` (Windows: `%USERPROFILE%\.architekt\config.json`). Brak pliku → najpierw skill `przygotuj-komputer`.
2. Zapytaj krótko (jedno pytanie, wszystko naraz) tylko o to, czego nie widać w plikach: **adres nieruchomości** (obowiązkowo — bez niego nie zakładaj projektu; zamiennie numer działki z obrębem albo link z Map Google), czy to jedna działka czy kilka, **zdjęcia nieruchomości** i **projekt / skany dokumentacji** (jeśli nie leżą jeszcze w folderze), i co jest celem (inwentaryzacja, koncepcja przebudowy, wizualizacje). Jeśli użytkownik już to podał — nie pytaj.
3. Utwórz foldery: `skany/`, `otoczenie/`, `tools/`, `rysunki/`, `model/`, `render/`. Pliki skanów leżące luzem w folderze przenieś do `skany/` (pokaż listę przed przeniesieniem). Nazwy plików zostaw.
4. Skopiuj z folderu tego skilla `szablon_AGENTS.md` jako `AGENTS.md` (tu są zasady; uzupełnij sekcję „Projekt”) i `szablon_CLAUDE.md` jako `CLAUDE.md` (jedna linia `@AGENTS.md`). Jeśli `AGENTS.md` już istnieje — dopisz tylko brakujące sekcje, nie nadpisuj. Jeśli `CLAUDE.md` ma już własne zasady (starszy projekt) — przenieś je w całości do `AGENTS.md`, poprzednią wersję zachowaj jako `CLAUDE_poprzedni.md` i dopiero wtedy zostaw w `CLAUDE.md` jedną linię.
5. Skopiuj `cad_dxf.py` i `przyklad_rzut.py` ze skilla `skan-do-dxf` (folder `scripts/` obok tego skilla: `../skan-do-dxf/scripts/`) do `tools/`. Arkusze importują `cad_dxf` z `tools/`, więc wersja modułu jest zamrożona w projekcie.
6. Utwórz `HANDOFF.md` (nagłówek z datą, „Stan: projekt założony”, „Dalej: rozpoznanie działki, potem spis arkuszy”) i `PROGRESS.md` (pierwszy wpis z datą). Utwórz `.gitignore` z liniami: `__pycache__/`, `*.blend1`, `render/podglad*`.
7. `git init` i pierwszy commit (jeśli jest git). Brak gita → powiedz, że commity w `/handoff` nie zadziałają, i idź dalej.
8. Uruchom z głównego folderu projektu: `"<python>" tools/przyklad_rzut.py` (Python z config.json) — powstaje `rysunki/przyklad_rzut.png`. Obejrzyj go (mała rozdzielczość) i potwierdź użytkownikowi, że rysowanie działa.
9. Od razu przejdź do skilla `rozpoznanie-dzialki` (granice i wymiary działki, sąsiedzi, ortofoto, Street View, zdjęcia elewacji, karta działki). Potem spis arkuszy ze skanów (skill `spis-arkuszy`).
