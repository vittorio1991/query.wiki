SELECT *
FROM [SIMPLEDOC].[dbo].[PROD_DATI_DOCUMENTO]
where id_tipo_documento in (select id from [SIMPLEDOC].[dbo].[PAR_TIPI_DOC] where recapiti like '%Validazione RVC conforme%')
and data_inserimento >= '13/07/2020'
and flag_lavorato_in_crm = 'N'