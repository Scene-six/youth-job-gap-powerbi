--Query_M
//Flusso: query originali (unpivot+separazione flag+sostituzione caratteri con "null")->reference(filtri 2014-2021 e NUTS 2)-->Merge finale+codeliste GEO/Paesi

---QUERY ORIGINALI---

//--- 1A. QUERY ORIGINE: // DISOCCUPAZIONE 15-24 (estat_lfst_r_lfu3rt_filtered 20-11-2026) ---
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_lfst_r_lfu3rt_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=28, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", type text}, {"Column11", type text}, {"Column12", type text}, {"Column13", type text}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}, {"Column27", type text}, {"Column28", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD", type text}, {"1999 ", type text}, {"2000 ", type text}, {"2001 ", type text}, {"2002 ", type text}, {"2003 ", type text}, {"2004 ", type text}, {"2005 ", type text}, {"2006 ", type text}, {"2007 ", type text}, {"2008 ", type text}, {"2009 ", type text}, {"2010 ", type text}, {"2011 ", type text}, {"2012 ", type text}, {"2013 ", type text}, {"2014 ", type text}, {"2015 ", type text}, {"2016 ", type text}, {"2017 ", type text}, {"2018 ", type text}, {"2019 ", type text}, {"2020 ", type text}, {"2021 ", type text}, {"2022 ", type text}, {"2023 ", type text}, {"2024 ", type text}, {"2025 ", type text}}),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Modificato tipo1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", type text}, {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo2", {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2"}, "Attributo", "Valore"),
    #"Testo troncato" = Table.TransformColumns(#"Trasformate altre colonne tramite UnPivot",{{"Valore", Text.Trim, type text}}),
    #"Rinominate colonne" = Table.RenameColumns(#"Testo troncato",{{"Attributo", "Anno"}}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Rinominate colonne", "Valore", Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv), {"Valore.1", "Valore.2"}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", type text}, {"Valore.2", type text}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Modificato tipo3", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Valore.2", "flag"}, {"Valore.1", "%"}}),
    #"Riordinate colonne" = Table.ReorderColumns(#"Rinominate colonne1",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", "Anno", "flag", "%"}),
    #"Filtrate righe" = Table.SelectRows(#"Riordinate colonne", each true),
    #"Rinominate colonne2" = Table.RenameColumns(#"Filtrate righe",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo4" = Table.TransformColumnTypes(#"Rinominate colonne2",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo4",{{"codice_regione", Text.Clean, type text}}),
    #"Errori sostituiti" = Table.ReplaceErrorValues(#"Pulito testo", {{"%", null}}),
    #"Rinominate colonne3" = Table.RenameColumns(#"Errori sostituiti",{{"%", "unemployeed_percentage"}}),
    #"Filtrate righe1" = Table.SelectRows(#"Rinominate colonne3", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Riordinate colonne1" = Table.ReorderColumns(#"Filtrate righe1",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Anno", "unemployeed_percentage", "flag"}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Riordinate colonne1", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne2" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "unemployeed_percentage", "flag"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne2", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe2",{"Personalizzato"}),
    #"Filtrate righe3" = Table.SelectRows(#"Rimosse colonne", each ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013))
in
    #"Filtrate righe3"


//--- 1B QUERY ORIGINE:// ISTRUZIONE TERZIARIA  estat_edat_lfse_04_filtered 20-11-2026 ---
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_edat_lfse_04_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=27, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", type text}, {"Column11", type text}, {"Column12", type text}, {"Column13", type text}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}, {"Column27", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD", type text}, {"2000 ", type text}, {"2001 ", type text}, {"2002 ", type text}, {"2003 ", type text}, {"2004 ", type text}, {"2005 ", type text}, {"2006 ", type text}, {"2007 ", type text}, {"2008 ", type text}, {"2009 ", type text}, {"2010 ", type text}, {"2011 ", type text}, {"2012 ", type text}, {"2013 ", type text}, {"2014 ", type text}, {"2015 ", type text}, {"2016 ", type text}, {"2017 ", type text}, {"2018 ", type text}, {"2019 ", type text}, {"2020 ", type text}, {"2021 ", type text}, {"2022 ", type text}, {"2023 ", type text}, {"2024 ", type text}, {"2025 ", type text}}),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Modificato tipo1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", type text}, {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo2", {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2"}, "Attributo", "Valore"),
    #"Rinominate colonne" = Table.RenameColumns(#"Trasformate altre colonne tramite UnPivot",{{"Attributo", "Anno"}}),
    #"Testo troncato" = Table.TransformColumns(#"Rinominate colonne",{{"Valore", Text.Trim, type text}}),
    #"Sostituito valore" = Table.ReplaceValue(#"Testo troncato",":",null,Replacer.ReplaceValue,{"Valore"}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Sostituito valore", "Valore", Splitter.SplitTextByEachDelimiter({" "}, QuoteStyle.Csv, true), {"Valore.1", "Valore.2"}),
    #"Testo troncato1" = Table.TransformColumns(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", Text.Trim, type text}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Testo troncato1", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Valore.1", "%"}, {"Valore.2", "flag"}}),
    #"Riordinate colonne" = Table.ReorderColumns(#"Rinominate colonne1",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", "Anno", "flag", "%"}),
    #"Filtrate righe1" = Table.SelectRows(#"Riordinate colonne", each true),
    #"Rinominate colonne2" = Table.RenameColumns(#"Filtrate righe1",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Rinominate colonne2",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo3",{{"codice_regione", Text.Clean, type text}}),
    #"Rinominate colonne3" = Table.RenameColumns(#"Pulito testo",{{"%", "istruzione_percentage"}}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Rinominate colonne3", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne1" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "flag", "istruzione_percentage"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne1", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe2",{"Personalizzato"}),
    #"Filtrate righe" = Table.SelectRows(#"Rimosse colonne", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Riordinate colonne2" = Table.ReorderColumns(#"Filtrate righe",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Anno", "istruzione_percentage", "flag"}),
    #"Filtrate righe3" = Table.SelectRows(#"Riordinate colonne2", each ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013)),
    #"Errori sostituiti" = Table.ReplaceErrorValues(#"Filtrate righe3", {{"istruzione_percentage", null}})
in
    #"Errori sostituiti"

//--- 1C. QUERY ORIGINE://PIL // estat_nama_10r_2gdp_filtered 20-11-2026 ---
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_nama_10r_2gdp_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=26, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", Int64.Type}, {"Column11", type text}, {"Column12", Int64.Type}, {"Column13", Int64.Type}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Intestazioni alzate di livello", "freq,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,unit,geo\TIME_PERIOD.1", "freq,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,unit,geo\TIME_PERIOD.1", type text}, {"freq,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo1", {"freq,unit,geo\TIME_PERIOD.2", "freq,unit,geo\TIME_PERIOD.1"}, "Attributo", "Valore"),
    #"Filtrate righe" = Table.SelectRows(#"Trasformate altre colonne tramite UnPivot", each true),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Filtrate righe",{{"Valore", type text}}),
    #"Testo troncato" = Table.TransformColumns(#"Modificato tipo2",{{"Valore", Text.Trim, type text}}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Testo troncato", "Valore", Splitter.SplitTextByEachDelimiter({" "}, QuoteStyle.Csv, true), {"Valore.1", "Valore.2"}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", type text}, {"Valore.2", type text}}),
    #"Sostituito valore" = Table.ReplaceValue(#"Modificato tipo3",":",null,Replacer.ReplaceValue,{"Valore.1"}),
    #"Rinominate colonne" = Table.RenameColumns(#"Sostituito valore",{{"Valore.2", "flag"}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Rinominate colonne", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Attributo", "Anno"}, {"Valore.1", "PIL"}, {"freq,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo4" = Table.TransformColumnTypes(#"Rinominate colonne1",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo4",{{"codice_regione", Text.Clean, type text}}),
    #"Filtrate righe1" = Table.SelectRows(#"Pulito testo", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Filtrate righe1", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "PIL", "flag"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne", each ([Personalizzato] = 4) and ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013))
in
    #"Filtrate righe2"

//---1D. QUERY ORIGINE: Nomi regioni  ESTAT_GEO_28 1 20-11-2026
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\ESTAT_GEO_28.1 20-11-2026.tsv"),[Delimiter="	", Columns=2, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}})
in
    #"Modificato tipo"


---QUERY DI RIFERIMENTO/PREPARAZIONE (PRE-MERGE)---

//---2A. REF. QUERY DISOCCUPAZIONE


// refDISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026 (2)
let
    Origine = #"DISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026",
    #"Rinominate colonne" = Table.RenameColumns(Origine,{{"unemployeed_percentage", "unemployeed_percentage_15-24"}}),
    #"Rimosse colonne" = Table.RemoveColumns(#"Rinominate colonne",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne"),
    #"Rimossi duplicati1" = Table.Distinct(#"Rimossi duplicati", {"codice_regione", "Anno"})
in
    #"Rimossi duplicati1"

//---2B. REF QUERY ISTRUZIONE TERZIARIA

// refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2)
let
    Origine = #"ISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026",
    #"Rinominate colonne" = Table.RenameColumns(Origine,{{"istruzione_percentage", "istruzione_percentage_25-34"}}),
    #"Rimosse colonne" = Table.RemoveColumns(#"Rinominate colonne",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne"),
    #"Rimossi duplicati1" = Table.Distinct(#"Rimossi duplicati", {"codice_regione", "Anno"})
in
    #"Rimossi duplicati1"


//---2C. REF. QUERY PIL 

// refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2)
let
    Origine = #"PIL estat_nama_10r_2gdp_filtered 20-11-2026",
    #"Rimosse colonne" = Table.RemoveColumns(Origine,{"freq,unit,geo\TIME_PERIOD.1", "Personalizzato"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne")
in
    #"Rimossi duplicati"

// 2D. REF.QUERY GEO

// refESTAT_GEO_28 1 20-11-2026 (2)
let
    Origine = #"ESTAT_GEO_28 1 20-11-2026",
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(Origine, [PromoteAllScalars=true]),
    #"Modificato tipo" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"EUR", type text}, {"Europe", type text}}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Modificato tipo", "Personalizzato", each Text.Length([EUR])),
    #"Filtrate righe" = Table.SelectRows(#"Aggiunta colonna personalizzata", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe",{"Personalizzato"})
in
    #"Rimosse colonne"

---QUERY DI SUPPORTO---

//3.A QUERY PER INSERIRE I NOMI DEI PAESI NELLA TABELLA FINALE 

// Nome_paesi
let
    TabellaPaesi = #table(
        {"codice_paese", "paese"},
        {
            {"AL", "Albania"},
            {"AT", "Austria"},
            {"BE", "Belgio"},
            {"BG", "Bulgaria"},
            {"CH", "Svizzera"},
            {"CY", "Cipro"},
            {"CZ", "Cechia"},
            {"DE", "Germania"},
            {"DK", "Danimarca"},
            {"EE", "Estonia"},
            {"EL", "Grecia"},
            {"ES", "Spagna"},
            {"FI", "Finlandia"},
            {"FR", "Francia"},
            {"HR", "Croazia"},
            {"HU", "Ungheria"},
            {"IE", "Irlanda"},
            {"IS", "Islanda"},
            {"IT", "Italia"},
            {"LI", "Liechtenstein"},
            {"LT", "Lituania"},
            {"LU", "Lussemburgo"},
            {"LV", "Lettonia"},
            {"ME", "Montenegro"},
            {"MK", "Macedonia del Nord"},
            {"MT", "Malta"},
            {"NL", "Paesi Bassi"},
            {"NO", "Norvegia"},
            {"PL", "Polonia"},
            {"PT", "Portogallo"},
            {"RO", "Romania"},
            {"RS", "Serbia"},
            {"SE", "Svezia"},
            {"SI", "Slovenia"},
            {"SK", "Slovacchia"},
            {"TR", "Turchia"},
            {"UK", "Regno Unito"}
        }
    ),
    TipoModificato = Table.TransformColumnTypes(TabellaPaesi, {{"codice_paese", type text}, {"paese", type text}})
in
    TipoModificato

---QUERY FINALE---

//---3. QUERY FINALE UNITA---

// DISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_lfst_r_lfu3rt_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=28, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", type text}, {"Column11", type text}, {"Column12", type text}, {"Column13", type text}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}, {"Column27", type text}, {"Column28", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD", type text}, {"1999 ", type text}, {"2000 ", type text}, {"2001 ", type text}, {"2002 ", type text}, {"2003 ", type text}, {"2004 ", type text}, {"2005 ", type text}, {"2006 ", type text}, {"2007 ", type text}, {"2008 ", type text}, {"2009 ", type text}, {"2010 ", type text}, {"2011 ", type text}, {"2012 ", type text}, {"2013 ", type text}, {"2014 ", type text}, {"2015 ", type text}, {"2016 ", type text}, {"2017 ", type text}, {"2018 ", type text}, {"2019 ", type text}, {"2020 ", type text}, {"2021 ", type text}, {"2022 ", type text}, {"2023 ", type text}, {"2024 ", type text}, {"2025 ", type text}}),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Modificato tipo1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", type text}, {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo2", {"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2"}, "Attributo", "Valore"),
    #"Testo troncato" = Table.TransformColumns(#"Trasformate altre colonne tramite UnPivot",{{"Valore", Text.Trim, type text}}),
    #"Rinominate colonne" = Table.RenameColumns(#"Testo troncato",{{"Attributo", "Anno"}}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Rinominate colonne", "Valore", Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv), {"Valore.1", "Valore.2"}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", type text}, {"Valore.2", type text}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Modificato tipo3", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Valore.2", "flag"}, {"Valore.1", "%"}}),
    #"Riordinate colonne" = Table.ReorderColumns(#"Rinominate colonne1",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", "Anno", "flag", "%"}),
    #"Filtrate righe" = Table.SelectRows(#"Riordinate colonne", each true),
    #"Rinominate colonne2" = Table.RenameColumns(#"Filtrate righe",{{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo4" = Table.TransformColumnTypes(#"Rinominate colonne2",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo4",{{"codice_regione", Text.Clean, type text}}),
    #"Errori sostituiti" = Table.ReplaceErrorValues(#"Pulito testo", {{"%", null}}),
    #"Rinominate colonne3" = Table.RenameColumns(#"Errori sostituiti",{{"%", "unemployeed_percentage"}}),
    #"Filtrate righe1" = Table.SelectRows(#"Rinominate colonne3", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Riordinate colonne1" = Table.ReorderColumns(#"Filtrate righe1",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Anno", "unemployeed_percentage", "flag"}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Riordinate colonne1", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne2" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "unemployeed_percentage", "flag"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne2", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe2",{"Personalizzato"}),
    #"Filtrate righe3" = Table.SelectRows(#"Rimosse colonne", each ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013))
in
    #"Filtrate righe3"

// refDISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026 (2)
let
    Origine = #"DISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026",
    #"Rinominate colonne" = Table.RenameColumns(Origine,{{"unemployeed_percentage", "unemployeed_percentage_15-24"}}),
    #"Rimosse colonne" = Table.RemoveColumns(#"Rinominate colonne",{"freq,isced11,sex,age,unit,geo\TIME_PERIOD.1"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne"),
    #"Rimossi duplicati1" = Table.Distinct(#"Rimossi duplicati", {"codice_regione", "Anno"})
in
    #"Rimossi duplicati1"

// ISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_edat_lfse_04_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=27, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", type text}, {"Column11", type text}, {"Column12", type text}, {"Column13", type text}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}, {"Column27", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD", type text}, {"2000 ", type text}, {"2001 ", type text}, {"2002 ", type text}, {"2003 ", type text}, {"2004 ", type text}, {"2005 ", type text}, {"2006 ", type text}, {"2007 ", type text}, {"2008 ", type text}, {"2009 ", type text}, {"2010 ", type text}, {"2011 ", type text}, {"2012 ", type text}, {"2013 ", type text}, {"2014 ", type text}, {"2015 ", type text}, {"2016 ", type text}, {"2017 ", type text}, {"2018 ", type text}, {"2019 ", type text}, {"2020 ", type text}, {"2021 ", type text}, {"2022 ", type text}, {"2023 ", type text}, {"2024 ", type text}, {"2025 ", type text}}),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Modificato tipo1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", type text}, {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo2", {"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2"}, "Attributo", "Valore"),
    #"Rinominate colonne" = Table.RenameColumns(#"Trasformate altre colonne tramite UnPivot",{{"Attributo", "Anno"}}),
    #"Testo troncato" = Table.TransformColumns(#"Rinominate colonne",{{"Valore", Text.Trim, type text}}),
    #"Sostituito valore" = Table.ReplaceValue(#"Testo troncato",":",null,Replacer.ReplaceValue,{"Valore"}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Sostituito valore", "Valore", Splitter.SplitTextByEachDelimiter({" "}, QuoteStyle.Csv, true), {"Valore.1", "Valore.2"}),
    #"Testo troncato1" = Table.TransformColumns(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", Text.Trim, type text}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Testo troncato1", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Valore.1", "%"}, {"Valore.2", "flag"}}),
    #"Riordinate colonne" = Table.ReorderColumns(#"Rinominate colonne1",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", "Anno", "flag", "%"}),
    #"Filtrate righe1" = Table.SelectRows(#"Riordinate colonne", each true),
    #"Rinominate colonne2" = Table.RenameColumns(#"Filtrate righe1",{{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Rinominate colonne2",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo3",{{"codice_regione", Text.Clean, type text}}),
    #"Rinominate colonne3" = Table.RenameColumns(#"Pulito testo",{{"%", "istruzione_percentage"}}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Rinominate colonne3", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne1" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "flag", "istruzione_percentage"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne1", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe2",{"Personalizzato"}),
    #"Filtrate righe" = Table.SelectRows(#"Rimosse colonne", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Riordinate colonne2" = Table.ReorderColumns(#"Filtrate righe",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1", "codice_regione", "Anno", "istruzione_percentage", "flag"}),
    #"Filtrate righe3" = Table.SelectRows(#"Riordinate colonne2", each ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013)),
    #"Errori sostituiti" = Table.ReplaceErrorValues(#"Filtrate righe3", {{"istruzione_percentage", null}})
in
    #"Errori sostituiti"

// refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2)
let
    Origine = #"ISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026",
    #"Rinominate colonne" = Table.RenameColumns(Origine,{{"istruzione_percentage", "istruzione_percentage_25-34"}}),
    #"Rimosse colonne" = Table.RemoveColumns(#"Rinominate colonne",{"freq,sex,isced11,age,unit,geo\TIME_PERIOD.1"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne"),
    #"Rimossi duplicati1" = Table.Distinct(#"Rimossi duplicati", {"codice_regione", "Anno"})
in
    #"Rimossi duplicati1"

// merge
let
    Origine = Table.NestedJoin(#"refDISOCCestat_lfst_r_lfu3rt_filtered 20-11-2026 (2)", {"codice_regione", "Anno"}, #"refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2)", {"codice_regione", "Anno"}, "refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2)", JoinKind.LeftOuter),
    #"Tabella refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2) espansa" = Table.ExpandTableColumn(Origine, "refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2)", {"istruzione_percentage_25-34", "flag"}, {"istruzione_percentage_25-34", "flag.1"}),
    #"Merge di query eseguito" = Table.NestedJoin(#"Tabella refISTRUZIONE TERZ estat_edat_lfse_04_filtered 20-11-2026 (2) espansa", {"codice_regione", "Anno"}, #"refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2)", {"codice_regione", "Anno"}, "refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2)", JoinKind.LeftOuter),
    #"Tabella refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2) espansa" = Table.ExpandTableColumn(#"Merge di query eseguito", "refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2)", {"PIL", "flag"}, {"PIL", "flag.2"}),
    #"Filtrate righe" = Table.SelectRows(#"Tabella refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2) espansa", each true),
    #"Merge di query eseguito1" = Table.NestedJoin(#"Filtrate righe", {"codice_regione"}, #"refESTAT_GEO_28 1 20-11-2026 (2)", {"EUR"}, "refESTAT_GEO_28 1 20-11-2026 (2)", JoinKind.LeftOuter),
    #"Tabella refESTAT_GEO_28 1 20-11-2026 (2) espansa" = Table.ExpandTableColumn(#"Merge di query eseguito1", "refESTAT_GEO_28 1 20-11-2026 (2)", {"Europe"}, {"Europe"}),
    #"Riordinate colonne" = Table.ReorderColumns(#"Tabella refESTAT_GEO_28 1 20-11-2026 (2) espansa",{"codice_regione", "Europe", "Anno", "unemployeed_percentage_15-24", "flag", "istruzione_percentage_25-34", "flag.1", "PIL", "flag.2"}),
    #"Rinominate colonne" = Table.RenameColumns(#"Riordinate colonne",{{"flag", "unemployed_flag"}, {"flag.1", "istruzione_flag"}, {"PIL", "pil_pps"}, {"flag.2", "pil_pps_flag"}}),
    #"Filtrate righe1" = Table.SelectRows(#"Rinominate colonne", each true),
    #"Rinominate colonne1" = Table.RenameColumns(#"Filtrate righe1",{{"Europe", "nome_regione"}}),
    #"Caratteri iniziali inseriti" = Table.AddColumn(#"Rinominate colonne1", "Caratteri iniziali", each Text.Start([codice_regione], 2), type text),
    #"Merge di query eseguito2" = Table.NestedJoin(#"Caratteri iniziali inseriti", {"Caratteri iniziali"}, Nome_paesi, {"codice_paese"}, "Nome_paesi", JoinKind.LeftOuter),
    #"Tabella Nome_paesi espansa" = Table.ExpandTableColumn(#"Merge di query eseguito2", "Nome_paesi", {"paese"}, {"paese"}),
    #"Filtrate righe2" = Table.SelectRows(#"Tabella Nome_paesi espansa", each ([codice_regione] <> "EA21")),
    #"Riordinate colonne1" = Table.ReorderColumns(#"Filtrate righe2",{"codice_regione", "nome_regione", "paese", "Anno", "unemployeed_percentage_15-24", "unemployed_flag", "istruzione_percentage_25-34", "istruzione_flag", "pil_pps", "pil_pps_flag", "Caratteri iniziali"}),
    #"Rimosse colonne" = Table.RemoveColumns(#"Riordinate colonne1",{"Caratteri iniziali"}),
    #"Rinominate colonne2" = Table.RenameColumns(#"Rimosse colonne",{{"pil_pps", "pil_per_abitante"}})
in
    #"Rinominate colonne2"

// PIL estat_nama_10r_2gdp_filtered 20-11-2026
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\estat_nama_10r_2gdp_filtered 20-11-2026.tsv"),[Delimiter="	", Columns=26, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", Int64.Type}, {"Column11", type text}, {"Column12", Int64.Type}, {"Column13", Int64.Type}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", type text}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}}),
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(#"Modificato tipo", [PromoteAllScalars=true]),
    #"Suddividi colonna in base al delimitatore" = Table.SplitColumn(#"Intestazioni alzate di livello", "freq,unit,geo\TIME_PERIOD", Splitter.SplitTextByEachDelimiter({","}, QuoteStyle.Csv, true), {"freq,unit,geo\TIME_PERIOD.1", "freq,unit,geo\TIME_PERIOD.2"}),
    #"Modificato tipo1" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore",{{"freq,unit,geo\TIME_PERIOD.1", type text}, {"freq,unit,geo\TIME_PERIOD.2", type text}}),
    #"Trasformate altre colonne tramite UnPivot" = Table.UnpivotOtherColumns(#"Modificato tipo1", {"freq,unit,geo\TIME_PERIOD.2", "freq,unit,geo\TIME_PERIOD.1"}, "Attributo", "Valore"),
    #"Filtrate righe" = Table.SelectRows(#"Trasformate altre colonne tramite UnPivot", each true),
    #"Modificato tipo2" = Table.TransformColumnTypes(#"Filtrate righe",{{"Valore", type text}}),
    #"Testo troncato" = Table.TransformColumns(#"Modificato tipo2",{{"Valore", Text.Trim, type text}}),
    #"Suddividi colonna in base al delimitatore1" = Table.SplitColumn(#"Testo troncato", "Valore", Splitter.SplitTextByEachDelimiter({" "}, QuoteStyle.Csv, true), {"Valore.1", "Valore.2"}),
    #"Modificato tipo3" = Table.TransformColumnTypes(#"Suddividi colonna in base al delimitatore1",{{"Valore.1", type text}, {"Valore.2", type text}}),
    #"Sostituito valore" = Table.ReplaceValue(#"Modificato tipo3",":",null,Replacer.ReplaceValue,{"Valore.1"}),
    #"Rinominate colonne" = Table.RenameColumns(#"Sostituito valore",{{"Valore.2", "flag"}}),
    #"Modificato tipo con impostazioni locali" = Table.TransformColumnTypes(#"Rinominate colonne", {{"Valore.1", type number}}, "en-US"),
    #"Rinominate colonne1" = Table.RenameColumns(#"Modificato tipo con impostazioni locali",{{"Attributo", "Anno"}, {"Valore.1", "PIL"}, {"freq,unit,geo\TIME_PERIOD.2", "codice_regione"}}),
    #"Modificato tipo4" = Table.TransformColumnTypes(#"Rinominate colonne1",{{"Anno", Int64.Type}}),
    #"Pulito testo" = Table.TransformColumns(#"Modificato tipo4",{{"codice_regione", Text.Clean, type text}}),
    #"Filtrate righe1" = Table.SelectRows(#"Pulito testo", each ([Anno] = 2011 or [Anno] = 2012 or [Anno] = 2013 or [Anno] = 2014 or [Anno] = 2015 or [Anno] = 2016 or [Anno] = 2017 or [Anno] = 2018 or [Anno] = 2019 or [Anno] = 2020 or [Anno] = 2021)),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Filtrate righe1", "Personalizzato", each Text.Length([codice_regione])),
    #"Riordinate colonne" = Table.ReorderColumns(#"Aggiunta colonna personalizzata",{"freq,unit,geo\TIME_PERIOD.1", "codice_regione", "Personalizzato", "Anno", "PIL", "flag"}),
    #"Filtrate righe2" = Table.SelectRows(#"Riordinate colonne", each ([Personalizzato] = 4) and ([Anno] <> 2011 and [Anno] <> 2012 and [Anno] <> 2013))
in
    #"Filtrate righe2"

// refPIL estat_nama_10r_2gdp_filtered 20-11-2026 (2)
let
    Origine = #"PIL estat_nama_10r_2gdp_filtered 20-11-2026",
    #"Rimosse colonne" = Table.RemoveColumns(Origine,{"freq,unit,geo\TIME_PERIOD.1", "Personalizzato"}),
    #"Rimossi duplicati" = Table.Distinct(#"Rimosse colonne")
in
    #"Rimossi duplicati"

// ESTAT_GEO_28 1 20-11-2026
let
    Origine = Csv.Document(File.Contents("C:\Users\portn\OneDrive\Desktop\Datamasters\Project work consegna 10-12-27\data\raw\ESTAT_GEO_28.1 20-11-2026.tsv"),[Delimiter="	", Columns=2, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Modificato tipo" = Table.TransformColumnTypes(Origine,{{"Column1", type text}, {"Column2", type text}})
in
    #"Modificato tipo"

// refESTAT_GEO_28 1 20-11-2026 (2)
let
    Origine = #"ESTAT_GEO_28 1 20-11-2026",
    #"Intestazioni alzate di livello" = Table.PromoteHeaders(Origine, [PromoteAllScalars=true]),
    #"Modificato tipo" = Table.TransformColumnTypes(#"Intestazioni alzate di livello",{{"EUR", type text}, {"Europe", type text}}),
    #"Aggiunta colonna personalizzata" = Table.AddColumn(#"Modificato tipo", "Personalizzato", each Text.Length([EUR])),
    #"Filtrate righe" = Table.SelectRows(#"Aggiunta colonna personalizzata", each ([Personalizzato] = 4)),
    #"Rimosse colonne" = Table.RemoveColumns(#"Filtrate righe",{"Personalizzato"})
in
    #"Rimosse colonne"

// Nome_paesi
let
    TabellaPaesi = #table(
        {"codice_paese", "paese"},
        {
            {"AL", "Albania"},
            {"AT", "Austria"},
            {"BE", "Belgio"},
            {"BG", "Bulgaria"},
            {"CH", "Svizzera"},
            {"CY", "Cipro"},
            {"CZ", "Cechia"},
            {"DE", "Germania"},
            {"DK", "Danimarca"},
            {"EE", "Estonia"},
            {"EL", "Grecia"},
            {"ES", "Spagna"},
            {"FI", "Finlandia"},
            {"FR", "Francia"},
            {"HR", "Croazia"},
            {"HU", "Ungheria"},
            {"IE", "Irlanda"},
            {"IS", "Islanda"},
            {"IT", "Italia"},
            {"LI", "Liechtenstein"},
            {"LT", "Lituania"},
            {"LU", "Lussemburgo"},
            {"LV", "Lettonia"},
            {"ME", "Montenegro"},
            {"MK", "Macedonia del Nord"},
            {"MT", "Malta"},
            {"NL", "Paesi Bassi"},
            {"NO", "Norvegia"},
            {"PL", "Polonia"},
            {"PT", "Portogallo"},
            {"RO", "Romania"},
            {"RS", "Serbia"},
            {"SE", "Svezia"},
            {"SI", "Slovenia"},
            {"SK", "Slovacchia"},
            {"TR", "Turchia"},
            {"UK", "Regno Unito"}
        }
    ),
    TipoModificato = Table.TransformColumnTypes(TabellaPaesi, {{"codice_paese", type text}, {"paese", type text}})
in
    TipoModificato