**PASOS A SEGUIR**

El script adjunto debe ejecutarse en la base de datos PULMARI_SCVIC en ambiente de producción.
Información de la base de datos:

Nombre: PULMARI_SCVIC
IP del servicio: 10.0.19.130 
SCRIPT a ejecutar


<pre><code>BEGIN TRY
	BEGIN TRANSACTION;

	update [PULMARI_SCVIC].[dbo].[declarations_stocks]
	set [date_creation] = cast([date_creation] as date)
	where
	cast([date_creation] as date) = cast('2022-09-04' as date);

	COMMIT TRANSACTION;

	PRINT 'SCRIPT ejecutado correctamente';

END TRY
BEGIN CATCH
	PRINT 'La ejecución del SCRIPT tuvo problemas';
	PRINT 'ERROR_NUMBER: ' + cast(ERROR_NUMBER() as varchar(max));
    PRINT 'ERROR_SEVERITY: ' + cast(ERROR_SEVERITY() as varchar(max)); 
    PRINT 'ERROR_STATE: ' + cast(ERROR_STATE() as varchar(max)) ;
    PRINT 'ERROR_PROCEDURE: ' + cast(ERROR_PROCEDURE() as varchar(max)) ;
    PRINT 'ERROR_LINE: ' + cast(ERROR_LINE()  as varchar(max)) ;
    PRINT 'ERROR_MESSAGE: ' + cast(ERROR_MESSAGE() as varchar(max)) ;

	ROLLBACK TRANSACTION;
	
END CATCH
</code></pre>

**Resultado esperado:**

Al ejecutar el SCRIPT se espera leer en pantalla el resultado “SCRIPT ejecutado correctamente”. En caso de que el mensaje en pantalla sea “La ejecución del SCRIPT tuvo problemas” significa que la ejecución ha fallado y se ha realizado de forma automática el ROLLBACK correspondiente. En caso de falla, favor enviarnos el detalle escrito en el mensaje de salida.
