# AGENTS.md

Rules for coding agents working on this repository, whatever the tool or model. `CLAUDE.md` only imports this file.
Zasady dla agentów pracujących nad tym repozytorium. `CLAUDE.md` tylko wczytuje ten plik.

- This repository is generated from a shared source (`zbuduj.py`). Do not edit files here by hand: the next build overwrites them. / Repozytorium powstaje ze wspólnego źródła, ręczne zmiany nadpisze następna budowa.
- Skills, scripts and hooks: `plugins/architekt/`. Installation: `README.md`, `README.en.md`.
- Raise `version` with every release (`plugin.json`, `marketplace.json`) and run `claude plugin validate .` first. / Przy wydaniu podnieś wersję i sprawdź plugin.
- No client data, addresses, scans or keys in this repository. / Bez danych klientów, adresów, skanów i kluczy.
