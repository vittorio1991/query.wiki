SELECT TOP 1000 [ID]
      ,[ID_USER]
      ,[DATA_CAMBIO_PASSWORD]
      ,[MATRICOLA_ENEL]
      ,[VECCHIA_PASS_CRYPT]
      ,[NUOVA_PASS_CRYPT]
         ,convert(nvarchar(200), DecryptByPassPhrase('Smar7P@93r!#aA15', [VECCHIA_PASS_CRYPT], 1, convert(nvarchar(100), [MATRICOLA_ENEL])))
         ,convert(nvarchar(200), DecryptByPassPhrase('Smar7P@93r!#aA15', [NUOVA_PASS_CRYPT], 1, convert(nvarchar(100), [MATRICOLA_ENEL])))
  FROM [DBSCA].[dbo].[USER_PASSWORD_RISORSE]
  where [MATRICOLA_ENEL] = 'A490387'


--UPDATE [DBSCA].[dbo].[USER_PASSWORD_RISORSE]
--   SET [VECCHIA_PASS_CRYPT] = EncryptByPassPhrase('Smar7P@93r!#aA15', convert(nvarchar(100),'Samuele6'), 1, convert(nvarchar(100), 'A490256'))
--      ,[NUOVA_PASS_CRYPT] = EncryptByPassPhrase('Smar7P@93r!#aA15', convert(nvarchar(100),'Samuele7'), 1, convert(nvarchar(100), 'A490256'))
-- WHERE ID = 25


--INSERT INTO [DBSCA].[dbo].[USER_PASSWORD_RISORSE] ([ID_USER] ,[DATA_CAMBIO_PASSWORD] ,[MATRICOLA_ENEL],[VECCHIA_PASS_CRYPT],[NUOVA_PASS_CRYPT]) 
--VALUES (
--       665 , --id user agente
--       '05/06/2015', --data di cambio password
--       'A490536', --matricola enel dell'utente
--       EncryptByPassPhrase('Smar7P@93r!#aA15', convert(nvarchar(100),'Estate2015'), 1, convert(nvarchar(100), 'A490536')), -- vecchia password (cambiare anche la matricola)
--       EncryptByPassPhrase('Smar7P@93r!#aA15', convert(nvarchar(100),'Estate2015'), 1, convert(nvarchar(100), 'A490536')) --nuova password (cambiare anche la matricola)
--       )
	      
	   
SELECT  [ID]
      ,P.[ID_USER]
      ,[MATRICOLA_ENEL]
      	  ,dominio
		  ,U.cognome
         ,convert(nvarchar(200), DecryptByPassPhrase('Smar7P@93r!#aA15', [VECCHIA_PASS_CRYPT], 1, convert(nvarchar(100), [MATRICOLA_ENEL])))
         ,convert(nvarchar(200), DecryptByPassPhrase('Smar7P@93r!#aA15', [NUOVA_PASS_CRYPT], 1, convert(nvarchar(100), [MATRICOLA_ENEL])))
  FROM [DBSCA].[dbo].[USER_PASSWORD_RISORSE] as P
  left join dbo.[User] as U on U.id_User = P.id_user 
  where U.[COGNOME] like 'C%' or U.[COGNOME] like 'D%' or U.[COGNOME] like 'E%' or U.[COGNOME] like 'F%' or U.[COGNOME] like 'G%' 

