# Progetto Youth Job Gap Analysis
**Autore**: Giancarlo Tuccio
**Data:** Dicembre 2026
**Strumenti:** Excel(Power Query), Power BI Desktop
---

## 1. Struttura della consegna
* 'README.md: Documentazione tecnica completa del progetto (ETL e pulizia dei flag Eurostat in Power Query, Data Modeling, misure/colonne e trasparenza sull'uso dell'AI).
* 'Report_Youth_Job_Gap_2021.pdf: Relazione socio-economica (6 pagine) con analisi sul perimetro 2021, evoluzione 2014–2021, implicazioni, gradi di confidenza e limiti.
* 'Dashboard/Youth_Job_Gap_Analysis.pbix: File Power BI interattivo contenente il modello dati e le viste del report (mappa europea, serie storica, analisi bivariata, confronto regionale italiano e pagina di sintesi).
* 'Dashboard/Youth_Job_Gap_Analysis.pdf: Esportazione in PDF delle pagine della dashboard BI.
* 'Data/Youth_gap_analysis_merge.xlsx (o .csv / .xlsx): Dataset unificato e ripulito (2.808 righe su 351 regioni NUTS 2 e 8 anni, 2014–2021) con gestione esplicita dei valori mancanti/flag Eurostat come null (BLANK)
---
##2. Fonti dei Dati

Tutti i dati sono stati estratti da **Eurostat** in formato TSV il **20/11/2026**
- **Disoccupazione giovanile (15–24 anni):** Eurostat, *Unemployment rates by sex, age, educational attainment level and NUTS 2 regions* (`lfst_r_lfu3rt`), estrazione personalizzata (sesso: totale; età: 15–24; unità: %), dati consultati il 20/11/2026. Link: `https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/lfst_r_lfu3rt/A.TOTAL.T.Y15-24.PC.?format=TSV&compressed=false`
- **Istruzione terziaria (25–34 anni):** Eurostat, *Population by educational attainment level, sex, age and NUTS 2 regions* (`edat_lfse_04`), estrazione personalizzata (livelli ISCED 2011 da 5 a 8; età: 25–34; sesso: totale; unità: %), dati consultati il 20/11/2026. Link: `https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/edat_lfse_04/A.T.ED5-8.Y25-34.PC.?format=TSV&compressed=false`
- **PIL per abitante (PPS):** Eurostat, *Gross domestic product (GDP) at current market prices by NUTS 2 region* (`nama_10r_2gdp`), estrazione personalizzata (unità: PPS per abitante, base UE27 2020), dati consultati il 20/11/2026. Link: `https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/nama_10r_2gdp/A.PPS_EU27_2020_HAB.?format=TSV&compressed=false`
- **Anagrafica regioni (NUTS 2):** Eurostat, *GEO codelist* (`ESTAT/GEO`), elenco codici e denominazioni ufficiali delle regioni, dati consultati il 20/11/2026. Link: `https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/codelist/ESTAT/GEO?format=TSV`

---
## 3. Scelte Metodologiche e Perimetro di Analisi

- **Orizzonte temporale:** Il **2021** è stato scelto come anno di riferimento trasversale (ultimo anno comune completo sui tre indicatori) per confrontare le regioni europee (N = 214 su 351 NUTS 2 con copertura completa) e le regioni italiane (N = 20, esclusa la Valle d'Aosta per dati mancanti). La serie **2014–2021** è stata utilizzata per l'analisi longitudinale dell'andamento e dei divari interni (IQR).
- **Metriche e misure quantitative:**
  - *Mediana e Quartili (Q1, Q3, IQR)* per misurare posizionamento centrale e dispersione senza distorsioni dovute agli estremi.
  - *Coefficiente di correlazione lineare di Pearson (r) per quantificare l'intensità della relazione lineare tra PIL-Disoccupazione e Istruzione-Disoccupazione giovanile in Europa (r = -0,42 e r = -0,24) e in Italia (r = -0,85 e r = -0,62, calcolati su Excel per il 2021), interpretati esclusivamente in chiave descrittiva.

---
## 4. Pipeline ETL e Riproducibilità (Excel & Power Query)

Il processo di trasformazione dei dati grezzi (in `data/raw/`) fino alla tabella integrata (in `data/processed/`) è stato gestito in **Power Query (Excel)**, con codice esportato in `query_M.txt`:

1. **Importazione e struttura iniziale:** Caricamento dei file TSV, promozione delle intestazioni, pulizia degli spazi (*Trim*) e separazione della colonna composita iniziale per isolare il codice territoriale.
2. **Unpivoting e separazione dei flag:** Trasformazione delle colonne degli anni in righe (*Unpivot*), separazione del valore numerico dagli eventuali flag Eurostat (conservati per la documentazione in `docs/glossario_simboli.md`) e filtraggio sul perimetro temporale di interesse.
3. **Standardizzazione numerica, codice paese e filtri geografici:** Conversione dei valori numerici tramite impostazioni locali **English (United States)** per gestire correttamente separatori decimali/migliaia, conversione dell'anno in formato numerico, sostituzione degli errori con `null`, estrazione del prefisso di 2 caratteri per il codice paese collegato alla tabella di supporto `Nome_paesi` (`codice_paese` -> `paese`), filtraggio dei soli codici **NUTS 2** (4 caratteri) tramite verifica della lunghezza/conteggio e rimozione delle colonne di supporto.
4. **Integrazione (Merge) e preparazione finale:** Unione (*merge*) delle tre tabelle (disoccupazione giovanile, istruzione terziaria e PIL pro capite) e abbinamento con l'anagrafica regionale, esportando il risultato finale in `data/processed/` per l'analisi su Excel e la visualizzazione in Power BI.
5. **Creazione di una colonna calcolata** Inserimento di una colonna nella query principale per distinguere le regioni italiane a quelle appartenenti ad altri paesi europei.
   **dax**
Gruppo geografico = IF(TRIM(Youth_gap_analysis_merge[codice_paese]) = "IT", "Italia", "Resto d'Europa")
---

## 5. MISURE DAX PRINCIPALI

//1. Media disoccupazione giovanile nelle regioni NUTS 2
AVG_disoccupazione_giovanile = AVERAGE(Youth_gap_analysis_merge[unemployeed_percentage_15-24])

//2. Media PIL PPS
AVG_PIL_pps = AVERAGE(Youth_gap_analysis_merge[pil_per_abitante])

//3. Media istruzione terziaria
AVG_istruzione = AVERAGE(Youth_gap_analysis_merge[istruzione_percentage_25-34])

//4. Mediana disoccupazione giovanile
Mediana disoccupazione = 
MEDIANX(
    VALUES('Youth_gap_analysis_merge'[codice_regione]),
    CALCULATE(AVERAGE('Youth_gap_analysis_merge'[unemployeed_percentage_15-24]))

//5. Mediana PIL PPS
Mediana_PIL = MEDIANX(VALUES(Youth_gap_analysis_merge[codice_regione]),CALCULATE(AVERAGE(Youth_gap_analysis_merge[pil_per_abitante])))

//6. Mediana istruzione terziaria
Mediana_istruzione = 
MEDIANX(
    VALUES('Youth_gap_analysis_merge'[codice_regione]),
    CALCULATE(AVERAGE(Youth_gap_analysis_merge[istruzione_percentage_25-34]))
)

//7. Disoccupazione massima nel 2021
Max_disoccupazione_2021 = CALCULATE(MAX(Youth_gap_analysis_merge[unemployeed_percentage_15-24]),Youth_gap_analysis_merge[Anno]=2021)

//8. Disoccupazione minima nel 2021
Min_disoccupazione_2021 = CALCULATE(MIN(Youth_gap_analysis_merge[unemployeed_percentage_15-24]),Youth_gap_analysis_merge[Anno]=2021)

//9. Variazione % disoccupazione in italia (2014-2021)
VAR_Disoccupazione_Italia = CALCULATE([VAR_2014-2021],Youth_gap_analysis_merge[Gruppo geografico]="Italia")

//10. Variazione % disoccupazione nel Resto d'Europa (2014-2021)
VAR_Disoccupazione_Resto_UE = CALCULATE([VAR_2014-2021],Youth_gap_analysis_merge[Gruppo geografico]="Resto d'Europa")

//11. Intervallo Interquartile: 25% delle regioni italiane con la percentuale di disoccupazione più bassa (Q1)
Q1_disoccupazione_Italia = PERCENTILEX.EXC(FILTER(VALUES(Youth_gap_analysis_merge[codice_regione]),CALCULATE([AVG_disoccupazione_giovanile])<>BLANK()),CALCULATE([AVG_disoccupazione_giovanile]), 0.25) 

//12. Intervallo Interquartile: 25% delle regioni italiane con la percentuale di disoccupazione più alta(Q3)
Q3_disoccupazione_Italia = PERCENTILEX.EXC(FILTER(VALUES(Youth_gap_analysis_merge[codice_regione]),CALCULATE([AVG_disoccupazione_giovanile])<>BLANK()),CALCULATE([AVG_disoccupazione_giovanile]), 0.75) 

//13. Intervalo Interquartile: distanza fra i confini (Q3-Q1) che comprende il 50% delle regioni italiane 
IQR_disoccupazione_Italia = [Q3_disoccupazione_Italia]-[Q1_disoccupazione_Italia]

//14. Disoccupazione media in Italia
AVG_disocc_Italia = CALCULATE([AVG_disoccupazione_giovanile],Youth_gap_analysis_merge[paese]="Italia")

//15. Disoccupazione media nel resto d'Europa
AVG_disocc_resto_europa = CALCULATE([AVG_disoccupazione_giovanile],Youth_gap_analysis_merge[paese]<>"Italia")

//16. Disoccupazione media nel 2014
Disoccupazione_2014 = CALCULATE([AVG_disoccupazione_giovanile],Youth_gap_analysis_merge[Anno]=2014)

//17. Disoccupazione media nel 2021
Disoccupazione_2021 = CALCULATE([AVG_disoccupazione_giovanile],Youth_gap_analysis_merge[Anno]=2021)

//18. Variazione disoccupazione 2014-2021
VAR_2014-2021 = [Disoccupazione_2021]-[Disoccupazione_2014]

//19. Conteggio numero regioni
numero_regioni = DISTINCTCOUNT(Youth_gap_analysis_merge[codice_regione])

### 5.2 Coefficienti di Correlazione di Pearson (Calcolo su Excel)

I coefficienti di correlazione lineare di Pearson (r) sono stati calcolati su **Excel** (tramite funzione `CORRELAZIONE`) sul perimetro trasversale del **2021** e poi riportati come valori statici nelle schede/card della dashboard per mantenere allineamento con i grafici a dispersione di quell'anno:

- **Europa (2021, N = 214 regioni NUTS 2 con dati completi):**
  - PIL pro capite (PPS) vs Disoccupazione giovanile (15–24 anni): **r = -0,42**
  - Istruzione terziaria (25–34 anni) vs Disoccupazione giovanile (15–24 anni): **r = -0,24**
- **Italia — Focus regionale (2021, N = 20 regioni NUTS 2, esclusa Valle d'Aosta):**
  - PIL pro capite (PPS) vs Disoccupazione giovanile (15–24 anni): **r = -0,85**
  - Istruzione terziaria (25–34 anni) vs Disoccupazione giovanile (15–24 anni): **r = -0,62**

*Nota:* trattandosi di valori calcolati esternamente su Excel per il solo anno 2021 e caricati come misure/valori fissi in Power BI, sono coerenti con le viste bloccate al 2021 e non si ricalcolano dinamicamente al variare di eventuali filtri temporali.

## 6. Uso strumenti AI
| Strumento | Fase / operazione | Perché | Verifica applicata |
| :--- | :--- | :--- | :--- |
| Gemini | Fase 1 (Framing): impostazione del framing (`docs/framing.md`), formulazione delle domande concrete e definizione del perimetro temporale (2021 trasversale + 2014–2021) | Strutturare in modo chiaro le domande del committente e chiarire i criteri di selezione di periodo e paese focus (Italia) | Riletto e adattato il testo confrontandolo con la traccia del project work e con i dataset effettivamente scaricati |
| Gemini | Fase 2 (ETL/preparazione dati): supporto a trasformazioni/logiche in Power Query ed Excel (estrazione flag, gestione formati/locale, impostazione decodifica paese e calcoli di supporto/correlazione) | Accelerare la scrittura di formule/passaggi ripetitivi e verificare le logiche di pulizia dati | Controllato il conteggio righe/regioni (NUTS 2 a 4 caratteri, esclusa Valle d'Aosta), verificando l'ottenimento di 2808 righe, ovvero 351 (regioni NUTS 2) moltiplicati per gli anni presi in esame (8).
| Gemini | Fase 3 (Esplorazione e analisi): scelta e lettura di mediana, quartili/IQR e Pearson (r), scelta delle misure dax, individuazione delle regioni che sfuggono alla relazione e confronto tra regioni italiane | Avere un supporto nella lettura dei numeri e nel commentare i risultati senza forzare l'interpretazione | Controllati a vista i risultati ottenuti dai calcoli e la coerenza di `r` con il grafico su Excel |
| Chatgpt| Fase 4 (Dashboard e report): definizione di uno scheletro iniziale per la struttura delle pagine/slide della dashboard| Avere una traccia da cui partire per organzizare le viste| Scheletro rivisto, modificato e adattato ai dati reali e alle richieste del progetto|
| Gemini | Fase 4 (Dashboard e report): supporto per impostare le mappe in Power BI, rivedere tooltip ed etichette delle card (incluso IQR/Q1/Q3), sistemare l'impaginazione e impostare i testi di commento | Risolvere dubbi pratici sulle visualizzazioni Power BI e rendere le viste più chiare e leggibili | Controllato visivamente le viste e le pagine esportate in PDF verificando che dati, etichette e citazioni Eurostat corrispondessero ai risultati |
| Gemini | Fase 4 (Dashboard e report): revisione redazionale delle sezioni metodologiche e analitiche, sintesi dei risultati sul campione bivariato (N = 214) e strutturazione della sezione sull'uso degli strumenti AI | Scrivere il report controllando rapidamente le corrispondenze coi risultati ottenuti nella dashboard| Rilettura continua, molteplici aggiustamenti e controllo di ogni metrica e valore presente sulla dashboard