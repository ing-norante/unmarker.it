# PostHog Web Analytics Doctor

_Run: 2026-09-27T12:30:30.224Z_
_Window analyzed: ultimi 7 giorni, finestra mobile al momento delle query_
_Project: Unmarker.it_

## Summary
- **Warnings:** 1
- **Info:** 2
- **Fixes applied:** 0
- **Checks passed:** 2
- **Checks skipped:** 0

Questo audit di configurazione accompagna [l’indagine sul calo del 18 settembre](docs/analytics/2026-09-27-traffic-drop.md). Le segnalazioni automatiche qui sotto non spiegano il calo: il redirect del dominio apex e l’unica visita via Google Translate sono casi contestualizzati.

## Findings
### Dominio apex autorizzato senza pageview
- **Severity:** warning
- **Check:** dark_authorized_urls
- **Affected:** unmarker.it
- **Evidence:** unmarker.it: 0 pageview; totale progetto 1.2k. www.unmarker.it: 1.2k pageview; il dominio apex reindirizza a www.
- **Outcome:** Manual — La regola segnala il dominio autorizzato senza eventi, ma il redirect pubblico a www spiega il risultato. Nessuna perdita di traffico dimostrata. [Documentazione](https://posthog.com/docs/web-analytics/troubleshooting).

### Pageleave assenti
- **Severity:** info
- **Check:** pageleave_coverage
- **Affected:** www.unmarker.it
- **Evidence:** 1.2k pageview, 0 pageleave, rapporto 0.000.
- **Outcome:** Manual — capture_pageleave è disabilitato; valutare attivazione per i soli consenzienti se servono queste misure. Non è una causa dimostrata del drop. [Documentazione](https://posthog.com/docs/libraries/js#config).

### Pagina / osservata anche nel proxy di Google Translate
- **Severity:** info
- **Check:** duplicate_canonical_urls
- **Affected:** www.unmarker.it, www-unmarker-it.translate.goog
- **Evidence:** / su due host: 1.1k pageview complessive. Host Google Translate: una sola pageview nel progetto.
- **Outcome:** Manual — Volume marginale compatibile con traduzione della pagina; i confronti principali filtrano www.unmarker.it. [Documentazione](https://posthog.com/docs/web-analytics/troubleshooting).

## Fixes applied
Nessuna modifica applicata: la richiesta riguarda l’analisi.

## Manual follow-up
Le tre segnalazioni sono descritte sopra. L’intervento prioritario emerso dall’indagine principale è valutare il ripristino del referrer per i soli utenti consenzienti.

## Checks passed
- ✓ Partial reverse proxy — tutte le 1.2k pageview di www.unmarker.it risultano proxied, nessuna direct.
- ✓ Web Vitals coverage — 2.0k eventi Web Vitals su www.unmarker.it.

## Checks skipped
Nessuno.

## Query e risultati
I risultati completi sono salvati nel [JSON delle evidenze](docs/analytics/2026-09-27-query-evidence.json), chiavi doctor1, doctor2, doctor34 e doctor5.

### doctor1
```sql
SELECT properties.$host AS host, countIf(coalesce(properties.$lib_custom_api_host, '') = '' OR coalesce(properties.$lib_custom_api_host, '') LIKE '%posthog.com%') AS direct, countIf(coalesce(properties.$lib_custom_api_host, '') != '' AND coalesce(properties.$lib_custom_api_host, '') NOT LIKE '%posthog.com%') AS proxied, count() AS total FROM events WHERE event = '$pageview' AND timestamp > now() - INTERVAL 7 DAY AND properties.$host IS NOT NULL AND properties.$host != '' GROUP BY host HAVING total >= 100 ORDER BY total DESC LIMIT 50
```
```text
host|direct|proxied|total
www.unmarker.it|0|1217|1217
```

### doctor2
```sql
SELECT properties.$host AS host, count() AS pageviews FROM events WHERE event = '$pageview' AND timestamp > now() - INTERVAL 7 DAY GROUP BY host ORDER BY pageviews DESC LIMIT 200
```
```text
host|pageviews
www.unmarker.it|1217
www-unmarker-it.translate.goog|1
```

### doctor34
```sql
SELECT properties.$host AS host, countIf(event = '$pageview') AS pageviews, countIf(event = '$pageleave') AS pageleaves, countIf(event = '$web_vitals') AS web_vitals, round(countIf(event = '$pageleave') / nullif(countIf(event = '$pageview'), 0), 3) AS pageleave_ratio FROM events WHERE event IN ('$pageview', '$pageleave', '$web_vitals') AND timestamp > now() - INTERVAL 7 DAY AND properties.$host IS NOT NULL AND properties.$host != '' GROUP BY host HAVING pageviews >= 100 ORDER BY pageviews DESC LIMIT 50
```
```text
host|pageviews|pageleaves|web_vitals|pageleave_ratio
www.unmarker.it|1217|0|1962|0.0
```

### doctor5
```sql
SELECT properties.$pathname AS path, groupUniqArray(properties.$host) AS hosts, count() AS pageviews FROM events WHERE event = '$pageview' AND timestamp > now() - INTERVAL 7 DAY AND properties.$host IS NOT NULL AND properties.$host != '' AND properties.$pathname IS NOT NULL AND properties.$pathname != '' GROUP BY path HAVING length(hosts) >= 2 AND pageviews >= 100 ORDER BY pageviews DESC LIMIT 25
```
```text
path|hosts|pageviews
/|['www.unmarker.it', 'www-unmarker-it.translate.goog']|1121
```

## Next steps
Confrontare l’andamento con Google Search Console e dati hosting/CDN. Non usare il calo delle pageview attribuite a Google per dedurre una perdita SEO, perché il nuovo tracciamento omette il referrer.

