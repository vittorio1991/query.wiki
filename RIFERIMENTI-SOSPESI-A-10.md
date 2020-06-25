I riferimenti sospesi a 10 nella coda macro 5199 sono Maschere di Agevolazione di tipo Agevolazioni Industriali GAS. 
Queste attività vengono sospese direttamente nella classe Agevolazione.cs quando la matricola ha un profilo su SFA di documentale semplice. 
Noi manualmente dobbiamo assegnare questi riferimenti ad una matricola avente profilo Documentale Complesso. 
L’informazione relativa al profilo della matricola la trovi sul database SIMPLEDOC tabella dbo.PAR_POOL_MATRICOLE.

Da batman recuperi l’id dello smartbot

Devi assegnare questi riferimenti a questo smartbot con il seguente update:

update [dbsca].[dbo].[PROD_VOLUMI_DA_LAVORARE]
SET ID_OPERATORE = 3174, DATA_BLOCCO = ‘data odierna’, N_STATO = 1, ID_STATO_SOSPENSIONE = 0
  where ID_DETTAGLIO_TIPO_LAVORAZIONE = 5199
and ID_STATO_SOSPENSIONE in (10)
