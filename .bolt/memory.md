# Project memory

## Product intent & audience

- Nutriplan è una PWA italiana per gestire diete multi-settimana, pasti, nutrizione avanzata, integratori, micronutrienti, metriche di salute e liste della spesa dinamiche.
- Il catalogo alimentare è centrale e deve coprire alimenti italiani e mediterranei, prodotti quotidiani, piatti internazionali, prodotti moderni, fast food e piatti pronti commerciali.
- Obiettivo di crescita: circa 4.000 alimenti nel breve periodo, con direzione futura verso almeno 10.000, mantenendo qualità e affidabilità.
- Include una sezione dedicata a piatti pronti e menu commerciali standard e sempre disponibili sul mercato (non promozioni a rotazione): zuppe, risotti, lasagne, insalatone, poke, surgelati, menu hamburger, pronti da microonde, sushi confezionato.
- Gli utenti gestiscono dati personali e sanitari: isolamento tra account, amministrazione sicura e protezione dei dati sono prioritari.
- L’accessibilità per persone non vedenti è importante, soprattutto per controlli icon-only e contenuti dinamici.

## Brand personality & voice

- Italiano chiaro, diretto e comprensibile nell’interfaccia, negli errori, nella privacy, nell’accessibilità e negli stati di sincronizzazione.
- Nomi degli alimenti naturali, coerenti e facilmente ricercabili; evitare traduzioni automatiche innaturali.
- Rendere riconoscibili provenienza e affidabilità dei valori nutrizionali, distinguendo dati verificati, medi o stimati.
- Le stime IA sono indicative e devono invitare esplicitamente alla verifica sull’etichetta.
- Il tono visivo è energico, moderno e curato, senza perdere chiarezza, affidabilità o senso di controllo.

## Visual design & UX direction

- Direzione visiva attuale: tema **Fresh Organic & Neon**, con sfondi puliti ma profondi, verde neon come accento principale e arancione caldo come secondario.
- Superfici glassmorphism, trasparenze controllate, bordi morbidi, sfumature verde menta/arancio; in modalità scura il fondo tende al verde profondo.
- Card alimenti, catalogo e barra inferiore condividono il linguaggio “vetro”; evitare superfici piatte e l’aspetto da dashboard clinica generica.
- Le 19 macro-categorie e i sottomenu devono essere piacevoli da esplorare: icone riconoscibili, riquadri morbidi, stato aperto evidente, animazioni fluide al tap.
- Animazioni senza rallentare l’uso; rispettare `prefers-reduced-motion`.
- Contrasto prioritario: verde sui pulsanti corretto per testo bianco leggibile.
- Fresh Organic & Neon è predefinita per i nuovi utenti; palette esistenti (inclusa Smeraldo) restano selezionabili.
- Totale alimenti visibile anche nella vista ad albero; ricerca con conteggio risultati e chiara distinzione nome, famiglia/categoria e valori per 100 g anche con migliaia di risultati.
- Picker per categoria con tabella nutrizionale per 100 g espandibile prima dell’aggiunta; tabella condivisa con il database alimenti.
- Feedback esplicito per aggiunta, espansione, copia, errore, alimento assente, sincronizzazione; controlli icon-only con nomi accessibili e stati annunciabili.
- Scanner, risultati Gemini e dati stimati devono distinguersi dai dati verificati e richiedere conferma prima del salvataggio.
- Nel manuale, le novità hanno un tag “Nuovo” che scompare dopo l’espansione e resta nascosto dopo il reload per la versione consultata.

## Decisions, constraints & rationale

- Stack: Vite + React; dati statici degli alimenti nel frontend, una riga per alimento con valori per 100 g e famiglia/categoria.
- Catalogo cresciuto: ~1.102 → ~1.196 → **~2.426 alimenti**; target 4.000 non ancora raggiunto.
- Aggiunta sezione piatti pronti commerciali: 85 nuovi prodotti in 7 sottofamiglie nella categoria “Sushi / Piatti Misti” (zuppe, primi pronti, secondi/surgelati, insalatone/bowl, sushi/orientali commerciali, menu hamburger confezionati, pronti da microonde).
- Valori per 100 g dei piatti pronti sono medi da etichette diffuse sul mercato italiano; per porzioni intere l’utente inserisce il peso della porzione.
- Icone categorie esistenti; icone famiglie derivate da parole chiave con fallback coerente, copertura da verificare.
- Typecheck e build passano (warning non bloccante su dimensione bundle); aspetto non ancora verificato nel browser.
- Barcode: validazione EAN/UPC, due letture coerenti, conferma esplicita; fallback catalogo locale → Open Food Facts → Gemini server-side; in assenza del servizio, inserimento manuale.
- Supabase per persistenza, account e segnalazioni (isolate per utente, aggregate per admin); offline-first via IndexedDB con import automatico dalla vecchia memoria browser.
- Sync con salvataggio condizionale sulla versione letta; merge per identificativi di pasti/giorni/settimane, anti-duplicati, prevalenza all’ultima sincronizzazione. Merge verificato con sei prove isolate.
- Logout, reset locale e recupero da crash preservano i dati non ancora inviati.
- Tag “Nuovo” del manuale implementato e persistito per versione/contesto.

## Open questions & assumptions

- Verificare visivamente il tema in browser (chiaro, scuro, AMOLED): contrasto, trasparenze, leggibilità delle card.
- Testare su telefono reale tap, animazioni, scrolling, prestazioni, movimento ridotto; il glassmorphism non deve compromettere contrasto o consumi.
- Verificare icone famiglie, tutte le 19 categorie, tabella nutrizionale mobile, grafici Corpo, unità micronutrienti, stati senza dati.
- Testare il tag del manuale (apertura, reload, cambio versione, multi-dispositivo).
- Testare sync reale: due dispositivi, offline prolungato, riconnessione simultanea, crash, retry falliti.
- Definire conflitti fini: cancellazione vs modifica, campi diversi dello stesso pasto, logout/cambio account su dispositivo condiviso.
- Valutare retention, cifratura, cancellazione dati locali non sincronizzati, migrazioni IndexedDB, compatibilità vecchi client.
- Configurare e verificare Gemini: contratto JSON, unità, valori mancanti, confidenza, fonte, timeout, rate limiting, indisponibilità.
- Completare audit tastiera e screen reader: focus, pannelli dinamici, controlli icon-only, messaggi live.
- Definire fonti, licenze, normalizzazione, deduplicazione semantica e controlli nutrizionali per 4.000 → ~10.000 alimenti.
- Verificare in ambiente reale RLS, ruoli admin, segnalazioni, audit logging, retention e cancellazione associata all’account.