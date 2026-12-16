# Framing del progetto: Youth Job Gap Analysis

## 1. Obiettivo e pubblico del rapporto
L'analisi nasce su richiesta di un osservatorio indipendente sulle politiche giovanili per mappare dove, in Europa, i giovani trovano più facilmente occupazione e dove incontrano maggiori ostacoli, esplorando il legame con la ricchezza economica dei territori e il livello di istruzione terziaria.

Il documento finale e la dashboard sono rivolti a **amministratori locali, giornalisti e operatori dell'orientamento al lavoro**: lettori attenti al tema ma non tecnici. Tutte le metriche e le cautele statistiche saranno quindi tradotte in linguaggio chiaro, evitando di spingere le conclusioni oltre ciò che i dati consentono di affermare.

## 2. Domande concrete di analisi
1. **Distribuzione ed estremi territoriali:** Quali regioni europee (NUTS 2) registrano i tassi di disoccupazione giovanile (15–24 anni) più alti e più bassi nell'ultimo anno comune disponibile (2021)?
2. **Relazione tra ricchezza economica e lavoro giovanile:** Le regioni con un PIL per abitante più elevato (in PPS) tendono ad avere una disoccupazione giovanile più bassa? Qual è la forza di questa relazione?
3. **Relazione tra istruzione terziaria e lavoro giovanile:** Una quota maggiore di giovani con istruzione terziaria (25–34 anni) si associa a tassi più contenuti di disoccupazione giovanile?
4. **Regioni "fuori regola":** Quali territori deviano dal pattern generale — in particolare regioni con PIL per abitante superiore alla mediana ma disoccupazione giovanile elevata, oppure regioni con PIL inferiore alla mediana ma disoccupazione giovanile contenuta?
5. **Focus Italia e divari interni:** Come si è evoluta la disoccupazione giovanile in Italia rispetto al resto d'Europa nel periodo 2014–2021, e quali divari emergono tra le sue regioni NUTS 2?

## 3. Periodo di analisi e motivazione
Dall'ispezione dei tre dataset Eurostat emerge un disallineamento sull'ultimo anno disponibile:
- **Disoccupazione giovanile (`lfst_r_lfu3rt`):** disponibile fino al **2025**.
- **PIL per abitante (`nama_10r_2gdp`):** disponibile fino al **2024**.
- **Istruzione terziaria (`edat_lfse_04`):** disponibile fino al **2021**.

L'analisi integrata tra tutti e tre gli indicatori copre l'intervallo **2014–2021 (8 anni)**:
- Il limite superiore al **2021** è determinato dalla disponibilità del dataset sull'istruzione terziaria (`edat_lfse_04`), garantendo che tutti e tre gli indicatori siano presenti sullo stesso perimetro temporale senza colonne vuote.
- La partenza dal **2014** assicura l'omogeneità della classificazione europea dei titoli di studio (ISCED 2011), riducendo le rotture di serie e i dati mancanti degli anni precedenti, pur coprendo un ciclo economico completo (ripresa pre-pandemia 2014–2019, shock COVID-19 del 2020 e rimbalzo 2021).
- L'evoluzione più recente della sola disoccupazione giovanile (fino al 2025) potrà essere mostrata come approfondimento dedicato al singolo indicatore, mantenendo separato il perimetro dell'analisi multivariata.

## 4. Perimetro geografico e Paese di focus
- **Unità territoriale:** Regioni europee di livello **NUTS 2** (identificate dai codici geografici a 4 caratteri, escludendo totali nazionali a 2 caratteri, macro-regioni NUTS 1 a 3 caratteri e aggregati sovranazionali come `EU*` ed `EA*`).
- **Paese di focus:** **Italia**, scelta per la forte eterogeneità territoriale tra le regioni del Centro-Nord e del Mezzogiorno e per la rilevanza strutturale della disoccupazione giovanile nel dibattito sulle politiche del lavoro.

## 5. Indicatori e cautele metodologiche
| Indicatore | Codice Eurostat | Definizione e unità | Cautele interpretative |
| :--- | :--- | :--- | :--- |
| **Disoccupazione giovanile** | `lfst_r_lfu3rt` | % di giovani **15–24 anni** senza lavoro e attivamente in cerca, sul totale delle **forze lavoro** 15–24. | Il denominatore esclude gli inattivi (es. studenti a tempo pieno); i campioni regionali ridotti possono generare oscillazioni. |
| **Istruzione terziaria** | `edat_lfse_04` | % di residenti **25–34 anni** con titolo terziario (ISCED 5–8) sul totale della **popolazione** 25–34. | Fascia d'età e denominatore diversi rispetto alla disoccupazione: non fotografa gli stessi individui nello stesso anno. |
| **PIL per abitante** | `nama_10r_2gdp` | Prodotto Interno Lordo per abitante in **PPS** (base UE27 2020). | Elimina le differenze di livello dei prezzi tra Paesi, ma può essere influenzato da poli produttivi e flussi di pendolari. La correlazione non implica causalità. |

## 6. Rischi di qualità dei dati e strategia di trattamento
- **Valori mancanti (`:` e `:u`):** Sostituzione con `null` reali in fase di pulizia (previa rimozione di spazi con *Trim*) per consentire calcoli numerici corretti senza alterare le medie.
- **Lettere di stato (`b`, `u`, `bu`, `p`, `e`):** Separazione dei flag in colonne dedicate mantenendo il dato numerico, così da non svuotare il campione regionale (in particolare dove `b` segnala rotture di serie e `u` segnala bassa affidabilità campionaria sulla fascia 15–24).
- **Integrazione delle tabelle:** Unione dei tre dataset tramite chiave composta `codice_regione` + `anno`, filtro sulle regioni NUTS 2 e collegamento con la codelist `GEO` per i nomi regionali e con la tabella di decodifica per i nomi estesi dei Paesi.