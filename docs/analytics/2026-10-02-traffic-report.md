# Unmarker.it - Report traffico e sponsor

**Periodo:** 2 settembre - 1 ottobre 2026 inclusi (30 giorni completi, UTC). Report generato il 2 ottobre 2026. Fonte: PostHog, progetto Unmarker.it (104940).

## KPI principali

| KPI | Valore registrato |
|---|---:|
| Visitatori unici nel periodo | **3.798** |
| Pageview | 12.078 |
| Impression sponsor, desktop + mobile | **5.625** |
| Clic sponsor, desktop + mobile | **19** |
| CTR (clic / impression) | **0,34%** |
| Visitatori raggiunti dagli sponsor | 507 |
| Visitatori che hanno cliccato uno sponsor | 12 |

**Copertura sponsor:** gli eventi disponibili iniziano il 18 settembre alle 10:40:38 UTC. Nessun dato sponsor osservato dal 2 al 17 settembre: assenza di misurazione, non prova di zero esposizioni. Tutti gli eventi sponsor risultano `house`, cioè promozioni dei progetti proprietari; non sono risultati di campagne pagate di clienti.

## Risultati per sponsor

| Sponsor | Impression | Clic | CTR | Visitatori raggiunti | Visitatori con clic |
|---|---:|---:|---:|---:|---:|
| Mycodosing.WTF | 1.882 | 6 | 0,32% | 505 | 5 |
| Stickering.com | 1.879 | 8 | 0,43% | 506 | 8 |
| Sloliday.com | 1.864 | 5 | 0,27% | 503 | 5 |

Le audience dei singoli sponsor si sovrappongono: non sommare i visitatori raggiunti o quelli con clic delle diverse righe.

## Card desktop e barre mobile

| Posizionamento | Impression | Clic | CTR |
|---|---:|---:|---:|
| Card desktop (sinistra + destra) | 2.637 | 10 | 0,38% |
| Barre mobile (mobile_top) | 2.988 | 9 | 0,30% |
| Totale | 5.625 | 19 | 0,34% |

Il CTR usa tutti i clic, inclusi quelli ripetuti. Come controllo aggiuntivo, 18 impression distinte hanno ricevuto almeno un clic: 18 / 5.625 = **0,32%**. Tutti i clic sono associati a un ID impression presente nel periodo; nessun clic orfano. Il volume di 19 clic è piccolo: differenze fra sponsor non bastano per stabilire un vincitore.

## Geografia del pubblico

Ogni visitatore è assegnato al paese dell’ultima pageview osservata nel periodo, includendo “non disponibile”; così le quote sommano al 100%. La geolocalizzazione è approssimata.

| Paese | Visitatori unici | Quota |
|---|---:|---:|
| Stati Uniti | 677 | 17,83% |
| India | 404 | 10,64% |
| Germania | 168 | 4,42% |
| Italia | 157 | 4,13% |
| Regno Unito | 152 | 4,00% |
| Brasile | 118 | 3,11% |
| Romania | 113 | 2,98% |
| Canada | 106 | 2,79% |
| Indonesia | 97 | 2,55% |
| Australia | 78 | 2,05% |
| Altri paesi/territori | 1.726 | 45,44% |
| Non disponibile | 2 | 0,05% |

**134 paesi/territori** rilevati; 2 visitatori senza paese. Italia: 157 visitatori (4,13%). Fra i soli 507 visitatori con almeno un’impression sponsor, Stati Uniti 82 (16,17%), India 46 (9,07%), Italia 35 (6,90%), Regno Unito 27 (5,33%), Brasile 22 (4,34%).

## Andamento e limiti della misurazione

![Visitatori giornalieri](2026-10-02-traffic-daily.png)

- Dal 18 settembre il consenso cambia la popolazione misurata: chi non accetta non viene osservato. Il totale mensile combina due regimi di raccolta e non è una stima del traffico reale complessivo. Il ripristino del referrer del 27 settembre non recupera visite non misurate.
- Visitatori unici = `uniqExact(person_id)` sulle pageview nell’intero periodo, non somma dei valori giornalieri. Sono identità analytics, non persone fisiche certe; cambi di browser, cancellazione storage o reset del consenso possono creare nuove identità.
- Impression qualificata: almeno il 50% della card visibile per un secondo continuo, pagina in primo piano; una per sponsor + posizione + faccia per pageview. Sono compresi desktop e barre mobile. Non è una certificazione pubblicitaria indipendente.
- Filtri: host di produzione www.unmarker.it e unmarker.it, classificazione traffico Regular. Esclusi 12 eventi pageview classificati Bot e i due identificativi sintetici del test del 27 settembre. Altri test non identificabili potrebbero restare; la classificazione non riconosce necessariamente ogni bot.
- Le prime 16 giornate non hanno eventi sponsor disponibili; gli zeri grezzi nel CSV giornaliero non dimostrano assenza di esposizione.
- KPI calcolate per questo report; non sono definizioni certificate del catalogo PostHog, che non è accessibile con gli scope della connessione.

## Fonti e file

- [Dati aggregati e query riproducibili](2026-10-02-traffic-report-data.json)
- [Serie giornaliera CSV](2026-10-02-daily.csv)
- [Geografia completa CSV](2026-10-02-geography.csv)
- [Sponsor per posizionamento CSV](2026-10-02-sponsors.csv)
- [Sponsor totali CSV](2026-10-02-sponsorTotals.csv)
- [Geografia audience sponsor CSV](2026-10-02-sponsorGeography.csv)
- Definizione impression verificata in src/lib/sponsorViewability.ts e src/lib/sponsorTracking.ts.
- [PostHog: differenze nei conteggi e geografia](https://posthog.com/docs/web-analytics/troubleshooting)
