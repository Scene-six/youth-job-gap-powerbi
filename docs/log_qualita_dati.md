# Log di qualita dei dati - Analisi Regionale NUTS 2 (2014-2021)

## 1. Perimetro e fonti dati
- Periodo analizzato: 2014-2021 (8 annualita), allineato alla classificazione ISCED 2011 e alla disponibilita dei dati.
- Ambito geografico: 351 regioni NUTS 2 (codici a 4 caratteri), con esclusione degli aggregati sovranazionali/codici non regionali (es. EA21).
- Dataset sorgente (Eurostat TSV):
  - Disoccupazione giovanile (15-24 anni): estat_lfst_r_lfu3rt_filtered 20-11-2026.tsv (unemployeed_percentage_15-24)
  - Istruzione terziaria (25-34 anni): estat_edat_lfse_04_filtered 20-11-2026.tsv (istruzione_percentage_25-34)
  - PIL per abitante (PPS): estat_nama_10r_2gdp_filtered 20-11-2026.tsv (pil_per_abitante)
  - Decodifica geografica regioni: ESTAT_GEO_28.1 20-11-2026.tsv (nome_regione)
  - Tabella di supporto paesi: Nome_paesi (mappatura dei primi 2 caratteri del codice NUTS 2 su paese)

## 2. Pulizia e trasformazioni in Power Query
- Unpivot e tipizzazione: conversione delle colonne degli anni in righe (Anno come intero) e parsing numerico con locale en-US per gestire correttamente il separatore decimale.
- Separazione dei flag: estrazione delle lettere di stato in colonne dedicate (unemployed_flag, istruzione_flag, pil_pps_flag) per mantenere pulite le colonne numeriche.
- Gestione valori mancanti: conversione dei simboli di dato non disponibile (: / : u) e degli errori di conversione numerica in null sulle colonne metriche, preservando le righe nel dataset finale cosi da non alterare medie o confronti temporali in Power BI.
- Filtro geografico e temporale: mantenimento dei soli codici regione di lunghezza pari a 4 caratteri (NUTS 2), rimozione di EA21 e filtraggio del periodo 2014-2021.
- Deduplicazione e merge: rimozione dei duplicati sulle chiavi codice_regione e Anno nelle query di riferimento prima del LeftOuter join finale.

## 3. Esito e verifica finale del dataset (merge)
- Numero totale di righe: 2.808
- Numero di regioni NUTS 2 distinte: 351 (351 regioni x 8 anni = 2.808 righe)
- Note sulle avvertenze residue: alcuni valori presentano flag di rottura di serie (b), bassa affidabilita campionaria (u, ad esempio su territori piccoli come Ciudad de Ceuta, Corse, Aland e Luxembourg), combinazioni di flag (bu, bd, bdu) o provvisorieta (p), documentati in glossario_simboli.md.