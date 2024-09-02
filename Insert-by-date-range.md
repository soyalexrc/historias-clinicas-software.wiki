USE [ERP_SALU]
GO

DECLARE	@return_value int



EXEC	@return_value = [dbo].[SMR_searchFacturaBoletaElectronicaDetalleInfoByDateRange]
		@startDate = N'2024-08-21',
		@endDate = N'2024-08-28 23:59:59.998'

SELECT	'Return Value' = @return_value

GO



***
SELECT COUNT(*) FROM [SMR_T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]




declare @startDate datetime
declare @endDate datetime

set @startDate = '2024-08-01'
set @endDate = '2024-08-01 23:59:59.998'

SELECT TOP (SELECT COUNT(*) FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
 WHERE [C_ID] in (select [C_ID] from [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
                              WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate)) * FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
 WHERE [C_ID] in (select [C_ID] from [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
                              WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate)                           