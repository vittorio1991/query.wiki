SELECT *
FROM [SIMPLEDOC].[dbo].[PROD_DATI_DOCUMENTO]
where id_tipo_documento in (select id from [SIMPLEDOC].[dbo].[PAR_TIPI_DOC] where nome like '%carta%')
and data_inserimento >= '08/07/2020'
--and flag_lavorato_in_crm = 'N'
and len(titolarita) >0