# Unmarker.it: verifica del calo al 12 ottobre 2026

La discontinuità del 18 settembre è principalmente compatibile con il passaggio ad analytics subordinati al consenso. I dati non supportano una perdita reale di circa l’80% del traffico Google. Non è dimostrabile che tutto il traffico reale sia rimasto invariato.

## Verifica live attorno al 18 settembre

Lettura in Chrome del progetto PostHog Unmarker.it (104940) e della proprietà dominio Search Console unmarker.it. La CLI ha negato l’accesso al progetto; non sono stati interrogati eventi di altri progetti.

| Metrica | 12–17 settembre | 19–24 settembre | Variazione |
|---|---:|---:|---:|
| Visitatori PostHog | 1,41 mila, arrotondato dalla UI | 291 | circa −79% |
| Pageview PostHog | 3,69 mila, arrotondato dalla UI | 980 | circa −73% |
| Clic Google | 692 | 824 | +19,1% |
| Impressioni Google | 8.939 | 5.742 | −35,8% |

Il confronto PostHog della tabella è ricostruito da due finestre selezionate separatamente; il “previous period” automatico del secondo intervallo confronta giorni diversi e non è stato usato per questa tabella. Filtri PostHog: All domains, Filter test accounts disattivato. Le piccole differenze rispetto al report del 27 settembre dipendono dal diverso perimetro dei filtri; non sono nuovi cali.

## Meccanismo nel codice

In src/lib/analytics.ts, getPostHog restituisce null senza consenso. La raccolta inizia dopo l’accettazione; gli eventi precedenti non vengono recuperati. In src/components/CookieConsent.tsx, la X invoca choose(false). Anche ignorare il banner lascia gli analytics disattivati. Quindi un utente può utilizzare il prodotto e restare completamente invisibile a PostHog.

La cronologia Git mostra il commit 678a8b8 del 17 settembre che introduce il consenso. Il report storico del 27 settembre individua la prima pageview con consent_version=2026-09-17 il 18 settembre alle 10:38:58 UTC; questo timestamp non è stato ricalcolato oggi. Prima del cambiamento la serie storica registra 357 visitatori giornalieri il 17, 210 il 18 (giorno misto), 66 il 19.

Il report storico documenta anche la perdita di referrer: 1.122 pageview con il marcatore di consenso su 1.201 erano tutte senza referring_domain nella settimana 20–26 settembre. Il commit 61215e7 del 27 settembre abilita save_referrer; il codice attuale conserva questa impostazione e la verifica di produzione archiviata documenta la correzione. La correzione non recupera le visite senza consenso né i referrer storici persi. I confronti per canale attraverso queste date sono discontinui.

## Situazione recente, su due settimane complete

| Metrica | 26 settembre–2 ottobre | 3–9 ottobre | Variazione |
|---|---:|---:|---:|
| Visitatori PostHog | 306 | 310 | +1,3% |
| Sessioni PostHog | 545 | 535 | −1,8% |
| Pageview PostHog | 920 | 1,11 mila, arrotondato | circa +21% |
| Clic Google | 877 | 752 | −14,3% |
| Impressioni Google | 5.978 | 5.909 | −1,2% |
| Posizione media Google | 6,8 | 6,7 | sostanzialmente stabile |

La query “unmark it” passa da 146 a 16 clic (−130) e da 164 a 22 impressioni. La sua perdita è superiore alla riduzione netta totale di 125 clic. Non è una prova della causa: domanda, visibilità e composizione del pubblico possono contribuire. Altre query hanno andamenti diversi: “hidden ai watermark remover” 37→23 clic; “remove ai watermark from image” 6→17; “unmarker” 38→53.

Il −58% mostrato inizialmente da PostHog sugli ultimi 30 giorni confronta una finestra che attraversa il cambio di raccolta con una precedente: non rappresenta una stima affidabile del calo reale.

## Segnale SEO storico e limiti

Il report del 27 settembre, riutilizzato come evidenza storica, documenta un calo del 14% dei clic delle query che non contengono “unmark” nel confronto 12–17 contro 19–24 settembre, con posizione media 8,3→10,8. Quel filtro non è stato rieseguito oggi. Il totale dei clic in crescita non esclude problemi SEO in segmenti specifici; non è provato un nesso causale con il banner.

PostHog conta identità analytics consenzienti, non persone fisiche certe. I clic Search Console non equivalgono a visite completate e i giorni GSC hanno confini diversi dal fuso UTC del progetto. Non ci sono in questa indagine log CDN/hosting o un denominatore delle esposizioni al banner: il rapporto fra conteggi prima/dopo non è un tasso di accettazione. Le KPI della UI non sono state ricertificate via catalogo e il campionamento non è stato verificato indipendentemente.

## Azioni utili

1. Usare una baseline PostHog successiva al 18 settembre per volumi, e successiva al 27 per la provenienza, annotando le due discontinuità.
2. Usare Search Console per l’acquisizione Google e i log del provider per verificare il volume totale degli accessi, distinguendo bot, documenti HTML, asset e API.
3. Approfondire la query “unmark it” e i segmenti generici per paese, dispositivo e posizione su un periodo più lungo, prima di attribuire la perdita al banner.

Nessuna modifica applicata al codice, al consenso o alle impostazioni PostHog. Le tab sono state usate per consultazione e selezione dei periodi.

## Fonti

- [PostHog Web Analytics](https://eu.posthog.com/project/104940/web)
- [Search Console, confronto settembre](https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Aunmarker.it&start_date=20260919&end_date=20260924&compare_start_date=20260912&compare_end_date=20260917)
- [Search Console, confronto ottobre](https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Aunmarker.it&start_date=20261003&end_date=20261009&compare_start_date=20260926&compare_end_date=20261002)
- [Controllo raccolta PostHog](https://posthog.com/docs/privacy/data-collection)
- Dati della verifica: 2026-10-12-traffic-investigation-data.json.
- Report storici: 2026-09-27-traffic-drop.md e 2026-09-27-attribution-production-verification.md.
