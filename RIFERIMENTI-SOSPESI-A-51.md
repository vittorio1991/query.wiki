I riferimenti sospesi a 4 nella coda macro 5199 sono Maschera EBOT di tipo Copia Fattura. Questi vanno fatti scartare nella coda 5209 con il seguente update:

update [dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
SET ID_DETTAGLIO_TIPO_LAVORAZIONE = 5209, ID_OPERATORE = NULL, ID_OPERATORE_IMPORT = 5217, DATA_BLOCCO = NULL, N_STATO = 0, NOTE = 'Gestire Bolletta Web', ID_DETT_TIPO_LAV_PROVENIENZA = 5199, ID_STATO_SOSPENSIONE = 0
  where ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199
and ID_STATO_SOSPENSIONE in (51)
