# Lorein Print Engineering

Bienvenue sur l'organisation **Lorein Print Engineering**, le pôle d'ingénierie logicielle et matérielle dédié aux systèmes d'impression industrielle, de découpe textile (flocage/plotter) et de sérigraphie de l'entreprise **Lorein**.

---

## Architecture de l'Écosystème

Nos projets suivent une architecture modulaire stricte basée sur la séparation des responsabilités (`[domain]-[capability]-[type]`) et le **Readme Driven Development (RDD)** :

- **Gouvernance & Spécifications**
  - [`print-governance-master`](https://github.com/Lorein-Print-Engineering/print-governance-master) — Standards d'ingénierie, décisions d'architecture (ADR), runbooks terrain et base de connaissances.
  - `print-protocol-spec` — Modélisation des protocoles de communication matérielle (`HPGL`, `DMPL`, `ESC/P`) et profils machines.
- **Découpe & Flocage (Plotters)**
  - `print-plotter-core` — Moteur vectoriel métier : mise en miroir automatique, compensation d'angle de lame (*blade offset*) et optimisation de laize.
  - `print-plotter-worker` — Pilote applicatif bas niveau pour ports série USB (`CH340`/`FTDI`) et exécution temps réel.
- **Sérigraphie & Impression Textile (DTF / DTG)**
  - `print-screenprint-core` — Séparation colorimétrique, tramage et gestion des sous-couches blanches.
  - `print-screenprint-worker` — File d'attente d'impression (*spooler*) et pilotage RIP.
- **Pré-presse & Conception**
  - `print-drawing-core` — Canevas vectoriel unifié (SVG/DXF) et gestion typographique.

---

## Principes Directeurs
1. **Indépendance Matérielle :** S'affranchir des logiciels propriétaires obsolètes et supports optiques en standardisant le dialogue direct via protocoles ouverts.
2. **Traçabilité Totale :** Chaque retour terrain alimente notre base de connaissances et nos spécifications avant toute évolution logicielle.
3. **Sécurité & Intégrité :** Commits signés par clé SSH et validation systématique sur banc d'essai matériel.
