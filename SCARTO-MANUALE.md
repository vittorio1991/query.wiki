Quando scartiamo manualmente dobbiamo cambiare un parametro sul Database Flower Simple Doc: 
ovvero dobbiamo settare a Y il campo FLAG_LAVORATO_IN_CRM come segue:

update [SIMPLEDOC].[dbo].[PROD_DATI_DOCUMENTO]
where riferimento in ('A-0344394696')
and flag_lavorato_in_crm = 'Y'
