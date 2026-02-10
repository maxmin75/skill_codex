---
name: prd-pisto
description: Crea Product Requirements Document (PRD) in italiano per applicazioni mobile e web app. Usa quando l'utente chiede di scrivere un PRD, un documento requisiti di prodotto, o una specifica prodotto per app e/o web.
---

# PRD App + Web

## Obiettivo
Generare un PRD completo e chiaro per un prodotto fruibile sia in app mobile sia in web app, con requisiti funzionali e non funzionali, metriche di successo e rischi.

## Flusso di lavoro
1. Chiarire il contesto minimo: nome prodotto, problema, utenti target, obiettivi, piattaforme prioritarie.
2. Se mancano info, fare assunzioni esplicite e segnalarle prima del PRD.
3. Compilare il PRD in Markdown usando il template in `assets/prd-template.md` come base.
4. Evidenziare differenze app vs web (capability, UX, performance, limiti tecnici).

## Domande minime (se non fornite)
- Qual e il problema principale che il prodotto risolve?
- Chi sono gli utenti target e il loro contesto d'uso?
- Qual e la priorita tra app e web app?
- Ci sono vincoli tecnici, legali o di business?
- Quali sono le metriche di successo principali?

## Regole di output
- Restituire il PRD in Markdown.
- Usare sezioni chiare e numerate come nel template.
- Per i requisiti funzionali, assegnare un ID (es. FR-01) e priorita (Must/Should/Could).
- Includere criteri di accettazione sintetici per i requisiti Must.
- Inserire una sezione dedicata a: app mobile, web app, parita funzionale, differenze intenzionali.
- Includere tabella eventi analytics con nome evento, descrizione, proprieta, piattaforma.

## Focus cross-platform
- Evidenziare feature native (push, offline, biometria, sensori) e alternative web.
- Specificare requisiti di responsive design e performance su web.
- Considerare accessibilita e localizzazione come requisiti non funzionali.
- Definire una strategia di parita: cosa deve essere uguale, cosa puo differire.

## Output atteso
PRD completo e pronto per essere condiviso con team prodotto, design e engineering.
