# GitHub Copilot Instructions for Project ME

Tento dokument slúži ako primárny kontext pre AI asistenta pri vývoji projektu ME.

## 1. Definícia Projektu

**Názov:** ME (Personal Data Aggregator & Analyzer)

**Cieľ:** Komplexné zhromažďovanie, kategorizácia a analýza osobných údajov (zdravie, fitness, práca, financie) za účelom tvorby štatistík a personalizovaných odporúčaní.

**Hlavné piliere:** Bezpečnosť, ochrana súkromia, modularita dátových zdrojov a prehľadná vizualizácia.

## 2. Technické smernice (Tech Stack)

**Poznámka:** Ak už máš vybrané technológie, doplň ich sem (napr. React, Node.js, Python, PostgreSQL). Ak nie, ponechaj toto ako usmernenie pre výber.

- **Frontend:** Moderná webová aplikácia (priorita: čistý UI/UX, responzivita)
- **Backend:** Robustné API schopné spracovávať asynchrónne importy dát
- **Databáza:** Šifrované úložisko s podporou pre časové rady (Time-series data)

## 3. Pravidlá pre generovanie kódu

Pri písaní kódu pre projekt ME dodržuj tieto zásady:

### Privacy First
- Vždy navrhuj kód s ohľadom na ochranu osobných údajov (GDPR compliant)
- Nikdy nehardkóduj citlivé údaje

### Modularita
- Každý dátový modul (napr. medical_records, fitness_logs) musí byť oddelený a ľahko rozšíriteľný

### Typová bezpečnosť
- Preferuj TypeScript (ak ide o JS/TS prostredie) kvôli prehľadnosti dátových modelov

### Dokumentácia
- Každá funkcia a trieda musí mať stručný JSDoc/Docstring popisujúci účel

### Clean Code
- Používaj jasné názvy premenných v angličtine (napr. calculateUserHealthScore namiesto calcStats)

## 4. Štruktúra dátových modelov

Asistent musí brať do úvahy, že dáta do systému prúdia z rôznych zdrojov:

- **Struktúrované:** API z fitness hodiniek, JSON exporty
- **Nestruktúrované:** Textové poznámky, lekárske správy (budú vyžadovať parsing)

---

**Last Updated:** February 15, 2026
