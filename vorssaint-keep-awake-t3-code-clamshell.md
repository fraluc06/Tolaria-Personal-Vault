---
type: Note
status: Active
related_to: "[[macos]]"
_organized: true
---

# Vorssaint — Keep Awake per T3 Code (clamshell con schermo esterno)

Configurazione di **Keep Awake** in Vorssaint per tenere il Mac sveglio e raggiungibile da telefono con T3 Code, senza VPS. Setup: Mac alimentato a corrente, collegato a schermo esterno, in clamshell (coperchio chiuso).

## Screenshot della configurazione

![Pannello Keep Awake di Vorssaint con la configurazione attuale](attachments/vorssaint-keep-awake-settings.png)

## Impostazioni attive

| Impostazione | Valore | A cosa serve |
| --- | --- | --- |
| Consenti lo spegnimento dello schermo | **ON** | Tiene sveglio solo il sistema, lo schermo segue il normale risparmio energetico e si spegne. Mac attivo, display nero: meno consumo, meno calore, meno usura del pannello. |
| Mantieni attivo all'apertura di Vorssaint | **ON** | Keep Awake parte da solo quando si apre Vorssaint, senza intervento manuale. |
| Automazione → Schermo esterno | **ON** | Keep Awake si attiva quando è collegato un monitor esterno. |
| Automazione → Alimentazione | **ON** | Keep Awake si attiva quando il Mac è attaccato alla corrente. |
| Automazione → App | **ON** (T3 Code Beta) | Keep Awake resta attivo finché T3 Code è aperto, anche in background. |
| Automazione → modalità | **Qualsiasi** | Basta una sola condizione vera (non tutte) per tenere attiva la sessione. |
| Metti in pausa quando il Mac è bloccato | **OFF** | Se fosse attivo, a schermo bloccato il Mac andrebbe in stop e non sarebbe più raggiungibile da telefono. Spento = resta raggiungibile anche a schermo bloccato. |
| Muovi leggermente il puntatore | **OFF** | Non necessario: le asserzioni di sistema bastano, non serve simulare input. |
| Continua con il coperchio chiuso | **OFF** | Non necessaria: con alimentazione + schermo esterno, macOS gestisce il clamshell nativamente e il Mac resta sveglio a coperchio chiuso da solo. Attivarla serve solo in clamshell **senza** schermo esterno (richiede la password di amministratore una volta). |

## Durata

I chip (15 min, 30 min, 1 h, 2 h, 4 h, 8 h, ∞, Fino a…) servono per avvio manuale: con l'automazione attiva e il Mac sempre alimentato, la sessione si avvia da sola e resta attiva finché una condizione vale. Il chip "Fino a…" imposta un'ora di fine (la prossima occorrenza di quell'orario), ma con l'automazione attiva una sessione timer che scade **prosegue comunque** se le condizioni valgono ancora.

## Note

- Con "Qualsiasi" e Alimentazione attiva, il Mac resta sveglio finché è attaccato alla corrente: comportamento voluto per l'accesso remoto.
- Se si passa a clamshell **senza** schermo esterno, attivare "Continua con il coperchio chiuso", altrimenti il Mac va in stop alla chiusura del coperchio.
- Attenzione a calore (tenere il Mac su supporto rigido e ventilato) e alla batteria sempre al 100% ("Ottimizzazione ricarica batteria" nelle Impostazioni di Sistema).
