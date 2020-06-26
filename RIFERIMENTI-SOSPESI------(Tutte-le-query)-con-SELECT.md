--RIFERIMENTI SOSPESI A 51

--I riferimenti sospesi a 51 nella coda macro 5199 sono Maschera EBOT di tipo Bolletta Web. Questi vanno fatti scartare nella coda 5209 con il seguente update:

--update [dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
--SET ID_DETTAGLIO_TIPO_LAVORAZIONE = 5209, ID_OPERATORE = NULL, ID_OPERATORE_IMPORT = 5217, DATA_BLOCCO = NULL, N_STATO = 0, NOTE = 'Gestire Bolletta Web', ID_DETT_TIPO_LAV_PROVENIENZA = 5199, ID_STATO_SOSPENSIONE = 0
SELECT *
FROM [172.23.0.43].[dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
where ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199
and ID_STATO_SOSPENSIONE in (51)

***************************************************************************************************************************************************************************************************************************************

--RIFERIMENTI SOSPESI A 4

--I riferimenti sospesi a 4 nella coda macro 5199 sono Maschera EBOT di tipo Copia Fattura. Questi vanno fatti scartare nella coda 5209 con il seguente update:

--update [dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
--SET ID_DETTAGLIO_TIPO_LAVORAZIONE = 5209, ID_OPERATORE = NULL, ID_OPERATORE_IMPORT = 5217, DATA_BLOCCO = NULL, N_STATO = 0, NOTE = 'Copia Fattura', ID_DETT_TIPO_LAV_PROVENIENZA = 5199, ID_STATO_SOSPENSIONE = 0
SELECT *
FROM [172.23.0.43].[dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
where ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199
and ID_STATO_SOSPENSIONE in (51)

***************************************************************************************************************************************************************************************************************************************

--RIFERIMENTI SOSPESI A 60

--I riferimenti sospesi a 60 nella coda macro 5199 sono attività legate alla macro Istanza326PianoCasaSFA.cs. Questi vanno fatti scartare nella coda 18215, devi eseguire una select mettendoti in modalità Modifica, perché nel campo note sarà presente un’attività che devi lasciare.
--Quindi io eseguo la query

SELECT ID, ID_DETTAGLIO_TIPO_LAVORAZIONE, ID_OPERATORE, ID_OPERATORE_IMPORT, DATA_IMPORT, DETTAGLIO, DATA_BLOCCO, N_STATO, DATA_RIC_ACQ_DOC, NOTE, N_CONTENITORE, PRIORITA, 
       ID_DETT_TIPO_LAV_PROVENIENZA, ID_LAVORAZIONE_BOL, NUMERO_CLIENTE, DATA_RIC_ACQ_DOC_DTIME, ID_STATO_SOSPENSIONE, ID_PROFILO
FROM [172.23.0.43].[dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
WHERE (ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199) AND (ID_STATO_SOSPENSIONE IN (60))

--E poi modifico manualmente i campi: 
---	ID_DETTAGLIO_TIPO_LAVORAZIONE = 18215, 
---	ID_OPERATORE = NULL, 
---	ID_OPERATORE_IMPORT = 5217, 
---	DATA_BLOCCO = NULL, 
---	N_STATO = 0, 
---	NOTE = 'Attività di incident da gestire: (qui lasci l’attività che trovavi)', 
---	ID_DETT_TIPO_LAV_PROVENIENZA = 5199, 
---	ID_STATO_SOSPENSIONE = 0


***************************************************************************************************************************************************************************************************************************************

--RIFERIMENTI SOSPESI A 10

--I riferimenti sospesi a 10 nella coda macro 5199 sono Maschere di Agevolazione di tipo Agevolazioni Industriali GAS. Queste attività vengono sospese direttamente nella classe Agevolazione.cs quando la matricola ha un profilo su SFA di documentale semplice. Noi manualemnte dobbiamo assegnare questi riferimenti ad una matricola avente profilo Documentale Complesso. 
--L’informazione relativa al profilo della matricola la trovi sul database SIMPLEDOC tabella dbo.PAR_POOL_MATRICOLE.

--Quindi devi scegliere una matricola che ha il profilo documentale complesso, come ad esempio A490660, andare sul pannellino delle macro e recuperare lo smartbot (in questo caso smartbot2054)

--Da batman recuperi l’id dello smartbot

--Devi assegnare questi riferimenti a questo smartbot con il seguente update:

--update [dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
--SET ID_OPERATORE = 3174, DATA_BLOCCO = ‘data odierna’, N_STATO = 1, ID_STATO_SOSPENSIONE = 0
SELECT *
FROM [172.23.0.43].[dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
where ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199
and ID_STATO_SOSPENSIONE in (10)


***************************************************************************************************************************************************************************************************************************************

--RIFERIMENTI SOSPESI A 17
--I riferimenti sospesi a 17 nella coda macro 5199 sono Maschere di RID sospese. Queste attività vanno fatte lavorare dalla macro VerificaRidSospesi.xaml. Puoi avviare la macro sulla seguente macchina virtuale:
--Per avviare la macro ricordati di usare lo smartbot indicato, ovvero smartbot2041.

--Seleziona la macro Verifica Rid Sospesi

--Scegli la coda (EE253), inserisci ordine di scodamento ASC e come matricola puoi usare quella di Michele De Nicola A490387 e poi clicca su Start

