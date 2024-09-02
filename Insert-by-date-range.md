`USE [ERP_SALU]
GO

DECLARE	@return_value int



EXEC	@return_value = [dbo].[SMR_searchFacturaBoletaElectronicaDetalleInfoByDateRange]
		@startDate = N'2024-08-21',
		@endDate = N'2024-08-28 23:59:59.998'

SELECT	'Return Value' = @return_value

GO`