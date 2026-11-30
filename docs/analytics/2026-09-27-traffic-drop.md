# Unmarker.it: calo del traffico e nuovo consenso analytics
Analisi del 27 settembre 2026. Progetto verificato: Unmarker.it, organizzazione Sloliday. Dati PostHog via connessione dell’app autorizzata dall’utente. Verifica indipendente tramite Google Search Console in Chrome, proprietà dominio `unmarker.it`, account richiesto dall’utente.

## Conclusione
Confidenza alta che il rilascio del consenso abbia introdotto una discontinuità nella misurazione. È la spiegazione principale supportata dai dati per il calo osservato. La verifica indipendente rafforza questa conclusione: confrontando il 12–17 con il 19–24 settembre, i clic totali da Google aumentano del **19,1%**, mentre la media dei visitatori giornalieri registrati da PostHog scende del **78,7%**.

Esiste però anche un segnale SEO distinto: nel sottoinsieme delle query che non contengono `unmark`, i clic diminuiscono del **14,0%** e la posizione media passa da 8,3 a 10,8. Quindi non è dimostrabile che tutto il calo sia dovuto al banner, né che ogni canale di traffico o l’esperienza dopo il clic siano rimasti invariati.

La prima pageview con `consent_version=2026-09-17` è del **18 settembre 2026 alle 10:38:58 UTC, 12:38:58 in Italia**. Il codice era stato introdotto nel commit `678a8b8` del 17 settembre alle 18:38 CEST. Il timestamp dell’evento indica la prima osservazione della nuova versione, non l’istante esatto del deploy.

## Metodo
- Le finestre del confronto indipendente Search Console sono 12–17 e 19–24 settembre: l’ultimo giorno disponibile nell’interfaccia è il 24. I due intervalli contengono gli stessi sei giorni della settimana. Non vanno confusi con il confronto settimanale PostHog sotto riportato.
- Andamento: 1–26 settembre 2026; il giorno 27 è escluso perché incompleto.
- Confronto: 10–16 settembre e 20–26 settembre, due finestre di sette giorni con tutti i giorni della settimana; si evitano la transizione del 18 e il suo primo giorno successivo.
- Fuso del progetto: UTC. Host: `www.unmarker.it`; filtri test attivi nella serie Trends. Le query SQL diagnostiche filtrano esplicitamente l’host di produzione.
- Visitatori: persone uniche con `$pageview` nel periodo. Sessioni: identificativi di sessione distinti sulle pageview. Sono calcoli per questa indagine, non nuove definizioni salvate nel catalogo.
- I visitatori settimanali sono deduplicati sull’intera settimana; non sono la somma dei visitatori giornalieri. Analogamente le sessioni che attraversano mezzanotte possono figurare in due conteggi giornalieri.
- Nessun campionamento richiesto. Identificativi analytics non equivalgono a persone fisiche certe.
- Query ed evidenze aggregate: [JSON](2026-09-27-query-evidence.json). [Serie giornaliera CSV](2026-09-27-daily-traffic.csv).

## Numeri
| Indicatore registrato | 10–16 settembre | 20–26 settembre | Variazione |
|---|---:|---:|---:|
| Visitatori unici settimanali | 1.548 | 307 | −80,2% |
| Sessioni con pageview | 2.672 | 613 | −77,1% |
| Pageview | 4.283 | 1.201 | −72,0% |
| Utenti con upload_selected | 1.109 | 228 | −79,4% |
| Utenti con processed_image_downloaded | 727 | 166 | −77,2% |
| Eventi processed_image_downloaded | 4.271 | 2.150 | −49,7% |

Media dei visitatori giornalieri: 301,4 → 63,1 (−79,1%). Prima del 18 non emerge un declino progressivo: dal 1 al 17 settembre i valori restano fra 234 e 357. Il 17 sono 357, il 18 sono 210, il 19 sono 66. Il 18 è un giorno misto.

![Visitatori giornalieri](2026-09-27-traffic-drop.png)

## Verifica indipendente: Google Search Console
Dati letti nell’interfaccia autenticata, proprietà dominio `unmarker.it`, tipo di ricerca Web (testo), senza filtro query nei totali. [Apri il confronto](https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Aunmarker.it&start_date=20260919&end_date=20260924&compare_start_date=20260912&compare_end_date=20260917).

| Indicatore | 12–17 settembre | 19–24 settembre | Variazione |
|---|---:|---:|---:|
| Clic Google, totale proprietà | 692 | 824 | +19,1% |
| Impressioni Google | 8.939 | 5.742 | −35,8% |
| CTR Google | 7,7% | 14,4% | +6,7 punti percentuali |
| Posizione media Google | 7,3 | 7,8 | +0,5 |
| PostHog: media visitatori giornalieri | 308,2 | 65,7 | −78,7% |
| PostHog: pageview | 3.684 | 978 | −73,5% |

![Confronto degli andamenti Google e PostHog](2026-09-27-gsc-vs-posthog.png)

I clic su Google e i visitatori PostHog sono metriche diverse: non calcolo da questi valori né una conversione né un tasso di consenso. Search Console usa il fuso Pacific Time per i dati giornalieri; PostHog usa UTC. Le date sono confrontabili come finestre aggregate ma non hanno confini orari identici. I clic Google non garantiscono che la pagina venga caricata o utilizzata: non escludono abbandoni dopo il clic. [Documentazione Google su fuso e discrepanze](https://support.google.com/webmasters/answer/17010575?hl=en).

### La crescita totale nasconde differenze fra segmenti
- La query `unmark it` passa da **6 a 212 clic**. `unmarker` passa da 23 a 44, `unmarker it` da 20 a 30.
- Il Regno Unito passa da **36 a 248 clic**. La crescita britannica supera quella netta dell’intera proprietà; gli altri paesi insieme diminuiscono di 80 clic. Questo non identifica la causa della crescita o la provenienza di un’eventuale campagna.
- I clic mobile crescono da **391 a 563**; desktop scende da **292 a 247**; tablet passa da 9 a 14.
- La homepage `https://www.unmarker.it/` passa da **678 a 803 clic**. Le somme per pagina possono differire dai totali aggregati per proprietà.

Per verificare le ricerche generiche è stato applicato il filtro esplicito **“Query che non contengono unmark”**:

| Sottoinsieme delle query | 12–17 settembre | 19–24 settembre |
|---|---:|---:|
| Clic | 293 | 252 (−14,0%) |
| Impressioni, valori arrotondati nell’interfaccia | 4,99 mila | 2,64 mila (circa −47%) |
| Posizione media | 8,3 | 10,8 |

Questo filtro è una proxy trasparente per le ricerche generiche, non una separazione completa fra brand e non brand: le query anonimizzate non compaiono nei totali filtrati. Non si può sottrarre il sottoinsieme dai clic totali per ricavare tutti i clic di brand. Il filtro automatico Google “non correlate al brand” includeva erroneamente `unmark it`, quindi non è stato usato come classificazione affidabile. [Documentazione Google sui filtri](https://support.google.com/webmasters/answer/17011165?hl=en).

Esempi di query in calo: `remove ai watermark` 19→7 clic, `hidden ai watermark remover` 21→11, `ai invisible watermark remover` 17→7. La posizione media dipende anche dalla composizione delle query e delle impressioni: il suo peggioramento non dimostra da solo una perdita uniforme di ranking. Inoltre il 17 e il 18 presentano picchi di impressioni (2.682 e 2.915): il confronto delle impressioni è sensibile a questa variabilità.

La conclusione supportata è una perdita di visibilità in una parte delle ricerche generiche, compensata nel totale da altre ricerche. **Non c’è evidenza di un crollo complessivo dei clic Google paragonabile al −80% di PostHog**, né questi dati dimostrano che il banner abbia causato il peggioramento SEO.

Evidenze: [dati aggregati e filtri JSON](2026-09-27-gsc-evidence.json), [serie giornaliera Google CSV](2026-09-27-gsc-daily.csv). L’esportazione CSV dell’interfaccia è stata bloccata dal browser; i valori sono stati letti nelle tabelle visibili. Le somme giornaliere di clic e impressioni sono coerenti con i totali del confronto. Nessuna protezione del browser è stata modificata.

## Meccanismo verificato nel codice e nel sito pubblicato
`src/lib/analytics.ts:225`: getPostHog termina senza inizializzare l’SDK in assenza di consenso. `before_send` ricontrolla il consenso e scarta gli eventi se revocato.
`src/components/CookieConsent.tsx:112`: la X salva analytics=false. Anche ignorare il banner lascia analytics disabilitato. Le scelte valide durano sei mesi.
La libreria parte dopo l’accettazione; gli eventi precedenti non vengono ricostruiti. Il sito può essere usato senza accettare: le visite e le operazioni di questi utenti restano fuori da PostHog.
Le impostazioni sono state riscontrate nel bundle pubblico `/assets/index-DcZ0-aLn.js`. I 16 test esistenti su consenso/cookie passano; sono test locali, non una prova completa del comportamento di ogni browser reale.
Gli identificativi analytics precedenti vengono eliminati in assenza di consenso: anche confronti fra nuovi e ritornanti sono discontinui.

## Perdita dell’attribuzione: un secondo problema certo
Nel periodo 20–26 settembre:
- 1.122 pageview su 1.201 (93,4%) hanno il nuovo marcatore del consenso.
- **Tutte le 1.122 sono prive di $referring_domain.**
- Le altre 79 pageview hanno il campo valorizzato, includendo il valore esplicito $direct.
- Le pageview attribuite a www.google.com passano da 1.546 a 8: questo confronto non è interpretabile come andamento del traffico Google reale.

Nel codice sono impostati `save_referrer:false` e `save_campaign_params:false`. Il codice locale dell’SDK conferma che update_referrer_info viene eseguito solo se save_referrer è true. Non è una normale conseguenza inevitabile del consenso: è una scelta di configurazione ulteriore. È possibile progettare il ripristino dell’attribuzione per i soli consenzienti, mantenendo la minimizzazione dei dati e la rimozione dei parametri sensibili.

Fonte di riferimento: [configurazione SDK PostHog](https://posthog.com/docs/libraries/js/config).

## Controlli incrociati
Il calo non è confinato a un singolo browser:
- Chrome desktop: 575 → 93 visitatori unici.
- Chrome mobile: 324 → 88.
- Mobile Safari: 248 → 49.

Neppure a un singolo paese:
- Stati Uniti: 287 → 54.
- India: 190 → 28.
- Germania: 79 → 16.
- Italia: 55 → 21.

I bot identificati da PostHog rappresentano solo 12 pageview su 4.283 prima del cambiamento, e zero dopo: non spiegano la differenza. La classificazione non garantisce di riconoscere ogni bot.

Tutte le 1.201 pageview della settimana successiva risultano ingerite entro un’ora dal timestamp dell’evento. Questo non mostra un accumulo prolungato fra gli eventi arrivati; non può rilevare eventi persi prima dell’ingestione.

Nell’audit su finestra mobile degli ultimi sette giorni, tutte le 1.217 pageview di www.unmarker.it espongono un API host proxy, nessuna un invio diretto a PostHog. Ciò non dimostra l’assenza di ogni problema del proxy, ma non segnala una regressione di configurazione tra host.

## Utilizzo del prodotto
Il caricamento e il download continuano fra gli utenti osservati. Nella settimana successiva ci sono 2.150 eventi di download, di cui 1.426 con il nuovo marcatore e 724 senza. Questo contrasta con l’ipotesi di un blocco totale del prodotto per chi accetta, ma non dimostra la qualità dell’esperienza per chi non accetta.

I conteggi di eventi e le conversioni richiedono cautela: il 19 settembre ci sono stati anche refactoring del workflow; sono presenti utenti intensivi, eventi compatibili con client precedenti e cambiamenti nella tassonomia. Non interpreto il rapporto download/pageview come una conversione o come prova che il prodotto sia migliorato.

Le 3.809 autocapture residue della settimana successiva sono tutte prive del nuovo marcatore, coerentemente con client precedenti o una diversa strumentazione residua. Nel nuovo codice autocapture e session replay sono disabilitati. Per pageleave non risultavano eventi nemmeno nella settimana di confronto: non attribuisco quindi al rilascio un calo di pageleave dimostrato.

## Limiti e prossimi passi
Non ci sono tabelle o viste di data warehouse esposte nel progetto. La misura indipendente ottenuta da Search Console copre i clic da Google, non gli altri canali né il comportamento dopo il clic.
Non è misurato il denominatore delle persone che hanno visto/ignorato/rifiutato il banner: **307/1.548 non è il tasso di accettazione**.
Per separare il calo reale da quello di misurazione:
1. Confronto Search Console completato nelle finestre disponibili, separando query, pagina, paese e dispositivo. Approfondire ora le query generiche in calo su un periodo più lungo, considerando contenuti, modifiche del sito e composizione delle ricerche: la causa SEO non è ancora isolata.
2. Confrontare richieste HTML/visite nei dati del provider hosting o CDN, distinguendo bot, asset e richieste API.
3. Ripristinare la provenienza per i soli consenzienti con una modifica mirata e verificata; evitare di disabilitare il consenso per recuperare numeri.
4. Annotare il 18 settembre alle 10:38 UTC come prima osservazione del cambio di misurazione nei grafici.

Non sono state modificate impostazioni PostHog o codice applicativo. L’annotazione e la correzione dell’attribuzione sono proposte, non operazioni già eseguite.

[Apri Web Analytics del progetto](https://eu.posthog.com/project/104940/web).
