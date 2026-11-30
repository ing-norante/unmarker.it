# Ripristino dell’attribuzione: verifica in produzione

27 settembre 2026. Commit pubblicato su `main`: [61215e7](https://github.com/ing-norante/unmarker.it/commit/61215e7). Deployment Vercel `dpl_9E21uiegoKCxMnB6zJvokHhznoFP`, stato READY, target production, alias `https://www.unmarker.it` e `https://unmarker.it`. Creato alle 14:47:38 CEST.

## Modifica

- `save_referrer: true` nell’istanza PostHog che viene creata solo dopo il consenso.
- Conservazione del valore PostHog `$direct` nella pulizia degli URL, anche nei referrer iniziali e annidati.
- Query e frammenti continuano a essere rimossi dagli URL inviati. Rifiuto e revoca continuano a bloccare gli analytics.
- Ambito: provenienza/referrer, inclusi accessi diretti. `save_campaign_params` resta false: la raccolta automatica delle campagne UTM non è stata riattivata.

## Verifica locale

29 test superati nei quattro file analytics, analyticsConsent, cookieConsent e sponsorApiConsent. Lint dei due file modificati e build completa superati, inclusi prerender, verifica localizzazione e controllo dei bundle. I nuovi test coprono referrer Google con query, `$direct`, proprietà annidate e blocco dopo revoca.

## Test ad hoc con Computer in Chrome

Azioni eseguite tramite l’interfaccia del sito pubblicato. Nessun evento è stato iniettato tramite SDK, console o API. Una pagina HTML temporanea su localhost è stata usata esclusivamente come sorgente del link per ottenere un referrer riconoscibile.

| Caso | Evidenza osservata in PostHog |
|---|---|
| Prima dell’accettazione | Analytics disattivati nelle preferenze; nessuna pageview del test osservata prima dell’accettazione. |
| Accettazione dalla pagina raggiunta tramite link | Pageview alle 12:49:08.007 UTC, referrer `http://localhost:8767/attribution-61215e7.html`, dominio `localhost:8767`. |
| Pulizia URL | URL di arrivo conteneva query e frammento sintetici; evento ricevuto con `$current_url=https://www.unmarker.it/`. La query sintetica della pagina sorgente è assente anche da `$referrer`. |
| Navigazione con consenso | Pageview `/zh-hans/` alle 12:49:18.235 e `/` alle 12:49:37.695 UTC: entrambe conservano il referrer sorgente. Anche eventi lingua e sponsor riportano la stessa provenienza. |
| Revoca | Dopo Reject analytics, effettuati due cambi di lingua. Nessun evento del visitatore o del referrer di test nella finestra 12:49:58–12:50:30 UTC. |
| Nuova visita diretta e accettazione | Pageview alle 12:50:38.849 UTC con `$referrer=$direct` e `$referring_domain=$direct`. |

Le interrogazioni finali identificano **4 pageview** di test con attribuzione corretta: tre da link, una diretta. Il confronto su tutti gli eventi dei due identificativi sintetici restituisce 24 eventi. Le prime letture hanno preceduto l’ingestione; la verifica positiva si basa sulle righe successivamente ricevute.

Identificativi di test per eventuale esclusione dalle analisi:
- Referral: `01a0e2e9-7c76-72a7-9449-e421f7747a6c`.
- Diretto: `01a0e2ea-dfde-7f19-92c7-886a93a9a0a5`.

Al termine è stato ripristinato il rifiuto analytics presente inizialmente nel browser e la lingua inglese. Nessuna immagine o informazione di pagamento è stata utilizzata.

![Consenso attivo durante il test in produzione](2026-09-27-production-consent-test.png)

## Limiti

La prova riguarda Chrome e questa finestra di produzione. L’assenza di eventi nella finestra negativa supporta il funzionamento del blocco, ma non dimostra ogni possibile comportamento dei browser. Le visite prive di consenso restano non misurate e i dati mancanti storici non vengono recuperati. Il ripristino della provenienza non riporta i conteggi al livello precedente al consenso.

[Query ed evidenze PostHog](2026-09-27-attribution-production-evidence.json). Riferimento: [configurazione PostHog JS](https://posthog.com/docs/references/posthog-js/types/PostHogConfig).
