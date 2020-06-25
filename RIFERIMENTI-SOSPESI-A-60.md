I riferimenti sospesi a 60 nella coda macro 5199 sono attività legate alla macro Istanza326PianoCasaSFA.cs. Questi vanno fatti scartare nella coda 18215, devi eseguire una select mettendoti in modalità Modifica, perché nel campo note sarà presente un’attività che devi lasciare.
Quindi io eseguo la query

SELECT        ID, ID_DETTAGLIO_TIPO_LAVORAZIONE, ID_OPERATORE, ID_OPERATORE_IMPORT, DATA_IMPORT, DETTAGLIO, DATA_BLOCCO, N_STATO, DATA_RIC_ACQ_DOC, NOTE, N_CONTENITORE, PRIORITA, 
                         ID_DETT_TIPO_LAV_PROVENIENZA, ID_LAVORAZIONE_BOL, NUMERO_CLIENTE, DATA_RIC_ACQ_DOC_DTIME, ID_STATO_SOSPENSIONE, ID_PROFILO
FROM            PROD_VOLUMI_DA_LAVORARE
WHERE        (ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199) AND (ID_STATO_SOSPENSIONE IN (60))

E poi modifico manualmente i campi: 
-	ID_DETTAGLIO_TIPO_LAVORAZIONE = 18215, 
-	ID_OPERATORE = NULL, 
-	ID_OPERATORE_IMPORT = 5217, 
-	DATA_BLOCCO = NULL, 
-	N_STATO = 0, 
-	NOTE = 'Attività di incident da gestire: (qui lasci l’attività che trovavi)', 
-	ID_DETT_TIPO_LAV_PROVENIENZA = 5199, 
-	ID_STATO_SOSPENSIONE = 0

