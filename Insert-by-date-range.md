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



***

USE [ERP_SALU]
GO

 DELETE FROM [dbo].[SMR_T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
 DELETE FROM [dbo].[ApiResponseLog]
GO



declare @startDate datetime
declare @endDate datetime

set @startDate = '2024-08-01'
set @endDate = '2024-08-01 23:59:59.998'

--SELECT * FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
 -- WHERE [C_ID] in (select [C_ID] from [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
  --                               WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate)

declare @C_RUCE                                      nvarchar(11),
    @C_ID                                        int         ,
    @C_ID_ITEM                                   int         ,
    @C_COD_PROD_SERV_ITEM                        varchar(30),
    @C_DESRIP_ITEM                               varchar(500),
    @C_COD_UNIDAD_MEDIDA_ITEM                    varchar(3),
    @C_INDICADOR_PS_ITEM                         char,
    @C_INDICADOR_TRANS_GRAT                      bit,
    @C_INDICADOR_AFECTACION_ITEM                 varchar(2),
    @C_VALOR_VENTA_UNITARIA                      decimal(22, 10),
    @C_PRECIO_VENTA_UNITARIO_ITEM                decimal(22, 10),
    @C_CANTIDAD_ITEM                             decimal(22, 10),
    @C_DESCUENTO_ITEM                            decimal(12, 2),
    @C_VALOR_ITEM                                decimal(22, 10),
    @C_IGV_TOTAL_ITEM                            decimal(12, 2),
    @C_TOTAL_ITEM                                decimal(22, 10),
    @C_ISC_TOTAL_ITEM                            decimal(12, 2),
    @C_SISTEMA_CALCULO_ISC                       varchar(2),
    @C_IA_01                                     nvarchar(max),
    @C_IA_02                                     nvarchar(max),
    @C_IA_03                                     nvarchar(max),
    @C_IA_04                                     nvarchar(max),
    @C_IA_05                                     nvarchar(max),
    @C_IA_06                                     nvarchar(max),
    @C_IA_07                                     nvarchar(max),
    @C_IA_08                                     nvarchar(max),
    @C_IA_09                                     nvarchar(max),
    @C_IA_10                                     nvarchar(max),
    @C_IA_11                                     nvarchar(max),
    @C_IA_12                                     nvarchar(max),
    @C_IA_13                                     nvarchar(max),
    @C_IA_14                                     nvarchar(max),
    @C_IA_15                                     nvarchar(max),
    @C_IA_16                                     nvarchar(max),
    @C_IA_17                                     nvarchar(max),
    @C_IA_18                                     nvarchar(max),
    @C_IA_19                                     nvarchar(max),
    @C_IA_20                                     nvarchar(max),
    @C_IA_21                                     nvarchar(max),
    @C_IA_22                                     nvarchar(max),
    @C_IA_23                                     nvarchar(max),
    @C_IA_24                                     nvarchar(max),
    @C_IA_25                                     nvarchar(max),
    @C_IA_26                                     nvarchar(max),
    @C_IA_27                                     nvarchar(max),
    @C_IA_28                                     nvarchar(max),
    @C_IA_29                                     nvarchar(max),
    @C_IA_30                                     nvarchar(max),
    @C_IA_31                                     nvarchar(max),
    @C_IA_32                                     nvarchar(max),
    @C_IA_33                                     nvarchar(max),
    @C_IA_34                                     nvarchar(max),
    @C_IA_35                                     nvarchar(max),
    @C_IA_36                                     nvarchar(max),
    @C_IA_37                                     nvarchar(max),
    @C_IA_38                                     nvarchar(max),
    @C_IA_39                                     nvarchar(max),
    @C_IA_40                                     nvarchar(max),
    @C_IA_41                                     nvarchar(max),
    @C_IA_42                                     nvarchar(max),
    @C_IA_43                                     nvarchar(max),
    @C_IA_44                                     nvarchar(max),
    @C_IA_45                                     nvarchar(max),
    @C_IA_46                                     nvarchar(max),
    @C_IA_47                                     nvarchar(max),
    @C_IA_48                                     nvarchar(max),
    @C_IA_49                                     nvarchar(max),
    @C_IA_50                                     nvarchar(max),
    @C_ISC_UNITARIO_ITEM                         decimal(12, 2),
    @C_COD_SUNAT_PROD_SERV_ITEM                  nvarchar(8),
    @C_PORCENTAJE_DESCUENTO_ITEM                 decimal(12, 5),
    @C_TOTAL_SIN_DESCUENTO_ITEM                  decimal(12, 2),
    @C_PORCENTAJE_IMPUESTO                       decimal(12, 2),
    @C_CARGOS_ITEM                               bit,
    @C_CODIGO_OTROS_CARGOS                       nvarchar(2),
    @C_PORCENTAJE_OTROS_CARGOS                   decimal(12, 2),
    @C_MONTO_OTROS_CARGOS                        decimal(12, 2),
    @C_MONTO_SIN_OTROS_CARGOS                    decimal(12, 2),
    @C_INFORMACION_PLACA                         varchar(10),
    @C_INFORMACION_CATEGORIA                     varchar(10),
    @C_INFORMACION_MARCA                         varchar(30),
    @C_INFORMACION_MODELO                        varchar(30),
    @C_INFORMACION_COLOR                         varchar(50),
    @C_INFORMACION_MOTOR                         varchar(30),
    @C_INFORMACION_COMBUSTIBLE                   varchar(30),
    @C_INFORMACION_FORM_RODANTE                  varchar(10),
    @C_INFORMACION_VIN                           varchar(17),
    @C_INFORMACION_SERIE_CHASIS                  varchar(30),
    @C_INFORMACION_ANIO_FABRICACION              int,
    @C_INFORMACION_ANIO_MODELO                   int,
    @C_INFORMACION_VERSION                       varchar(30),
    @C_INFORMACION_EJES                          int,
    @C_INFORMACION_ASIENTOS                      int,
    @C_INFORMACION_PASAJEROS                     int,
    @C_INFORMACION_RUEDAS                        int,
    @C_INFORMACION_CARROCERIA                    varchar(30),
    @C_INFORMACION_POTENCIA                      varchar(10),
    @C_INFORMACION_CILINDROS                     int,
    @C_INFORMACION_CILINDRADA                    decimal(6, 3),
    @C_INFORMACION_PESO_BRUTO                    decimal(6, 3),
    @C_INFORMACION_PESO_NETO                     decimal(6, 3),
    @C_INFORMACION_CARGA_UTIL                    decimal(6, 3),
    @C_INFORMACION_LONGITUD                      decimal(6, 3),
    @C_INFORMACION_ALTURA                        decimal(6, 3),
    @C_INFORMACION_ANCHO                         decimal(6, 3),
    @C_IB_ICBPER                                 bit,
    @C_TASA_ICBPER                               decimal(10, 2),
    @C_TOTAL_ICBPER                              decimal(10, 2),
    @C_CODIGO_DESCUENTOS_ITEM                    nvarchar(2),
    @C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED   varchar(max),
    @C_INFORMACION_NRO_DOCUMENTO_HUESPED         varchar(20),
    @C_INFORMACION_TIP_DOCUMENTO_HUESPED         varchar(2),
    @C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED varchar(5),
    @C_COD_COMERCIAL_PROD_SERV                   nvarchar(30)

declare cursor_detail cursor for
SELECT TOP (SELECT COUNT(*) FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
 WHERE [C_ID] in (select [C_ID] from [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
                              WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate))
							  [C_RUCE]
      ,[C_ID]
      ,[C_ID_ITEM]
      ,[C_COD_PROD_SERV_ITEM]
      ,[C_DESRIP_ITEM]
      ,[C_COD_UNIDAD_MEDIDA_ITEM]
      ,[C_INDICADOR_PS_ITEM]
      ,[C_INDICADOR_TRANS_GRAT]
      ,[C_INDICADOR_AFECTACION_ITEM]
      ,[C_VALOR_VENTA_UNITARIA]
      ,[C_PRECIO_VENTA_UNITARIO_ITEM]
      ,[C_CANTIDAD_ITEM]
      ,[C_DESCUENTO_ITEM]
      ,[C_VALOR_ITEM]
      ,[C_IGV_TOTAL_ITEM]
      ,[C_TOTAL_ITEM]
      ,[C_ISC_TOTAL_ITEM]
      ,[C_SISTEMA_CALCULO_ISC]
      ,[C_IA_01]
      ,[C_IA_02]
      ,[C_IA_03]
      ,[C_IA_04]
      ,[C_IA_05]
      ,[C_IA_06]
      ,[C_IA_07]
      ,[C_IA_08]
      ,[C_IA_09]
      ,[C_IA_10]
      ,[C_IA_11]
      ,[C_IA_12]
      ,[C_IA_13]
      ,[C_IA_14]
      ,[C_IA_15]
      ,[C_IA_16]
      ,[C_IA_17]
      ,[C_IA_18]
      ,[C_IA_19]
      ,[C_IA_20]
      ,[C_IA_21]
      ,[C_IA_22]
      ,[C_IA_23]
      ,[C_IA_24]
      ,[C_IA_25]
      ,[C_IA_26]
      ,[C_IA_27]
      ,[C_IA_28]
      ,[C_IA_29]
      ,[C_IA_30]
      ,[C_IA_31]
      ,[C_IA_32]
      ,[C_IA_33]
      ,[C_IA_34]
      ,[C_IA_35]
      ,[C_IA_36]
      ,[C_IA_37]
      ,[C_IA_38]
      ,[C_IA_39]
      ,[C_IA_40]
      ,[C_IA_41]
      ,[C_IA_42]
      ,[C_IA_43]
      ,[C_IA_44]
      ,[C_IA_45]
      ,[C_IA_46]
      ,[C_IA_47]
      ,[C_IA_48]
      ,[C_IA_49]
      ,[C_IA_50]
      ,[C_ISC_UNITARIO_ITEM]
      ,[C_COD_SUNAT_PROD_SERV_ITEM]
      ,[C_PORCENTAJE_DESCUENTO_ITEM]
      ,[C_TOTAL_SIN_DESCUENTO_ITEM]
      ,[C_PORCENTAJE_IMPUESTO]
      ,[C_CARGOS_ITEM]
      ,[C_CODIGO_OTROS_CARGOS]
      ,[C_PORCENTAJE_OTROS_CARGOS]
      ,[C_MONTO_OTROS_CARGOS]
      ,[C_MONTO_SIN_OTROS_CARGOS]
      ,[C_INFORMACION_PLACA]
      ,[C_INFORMACION_CATEGORIA]
      ,[C_INFORMACION_MARCA]
      ,[C_INFORMACION_MODELO]
      ,[C_INFORMACION_COLOR]
      ,[C_INFORMACION_MOTOR]
      ,[C_INFORMACION_COMBUSTIBLE]
      ,[C_INFORMACION_FORM_RODANTE]
      ,[C_INFORMACION_VIN]
      ,[C_INFORMACION_SERIE_CHASIS]
      ,[C_INFORMACION_ANIO_FABRICACION]
      ,[C_INFORMACION_ANIO_MODELO]
      ,[C_INFORMACION_VERSION]
      ,[C_INFORMACION_EJES]
      ,[C_INFORMACION_ASIENTOS]
      ,[C_INFORMACION_PASAJEROS]
      ,[C_INFORMACION_RUEDAS]
      ,[C_INFORMACION_CARROCERIA]
      ,[C_INFORMACION_POTENCIA]
      ,[C_INFORMACION_CILINDROS]
      ,[C_INFORMACION_CILINDRADA]
      ,[C_INFORMACION_PESO_BRUTO]
      ,[C_INFORMACION_PESO_NETO]
      ,[C_INFORMACION_CARGA_UTIL]
      ,[C_INFORMACION_LONGITUD]
      ,[C_INFORMACION_ALTURA]
      ,[C_INFORMACION_ANCHO]
      ,[C_IB_ICBPER]
      ,[C_TASA_ICBPER]
      ,[C_TOTAL_ICBPER]
      ,[C_CODIGO_DESCUENTOS_ITEM]
      ,[C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED]
      ,[C_INFORMACION_NRO_DOCUMENTO_HUESPED]
      ,[C_INFORMACION_TIP_DOCUMENTO_HUESPED]
      ,[C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED]
      ,[C_COD_COMERCIAL_PROD_SERV]
  FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
  WHERE [C_ID] in (select [C_ID] from [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
                                 WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate)


open cursor_detail
fetch next from cursor_detail into
    @C_RUCE
      ,@C_ID
      ,@C_ID_ITEM
      ,@C_COD_PROD_SERV_ITEM
      ,@C_DESRIP_ITEM
      ,@C_COD_UNIDAD_MEDIDA_ITEM
      ,@C_INDICADOR_PS_ITEM
      ,@C_INDICADOR_TRANS_GRAT
      ,@C_INDICADOR_AFECTACION_ITEM
      ,@C_VALOR_VENTA_UNITARIA
      ,@C_PRECIO_VENTA_UNITARIO_ITEM
      ,@C_CANTIDAD_ITEM
      ,@C_DESCUENTO_ITEM
      ,@C_VALOR_ITEM
      ,@C_IGV_TOTAL_ITEM
      ,@C_TOTAL_ITEM
      ,@C_ISC_TOTAL_ITEM
      ,@C_SISTEMA_CALCULO_ISC
      ,@C_IA_01
      ,@C_IA_02
      ,@C_IA_03
      ,@C_IA_04
      ,@C_IA_05
      ,@C_IA_06
      ,@C_IA_07
      ,@C_IA_08
      ,@C_IA_09
      ,@C_IA_10
      ,@C_IA_11
      ,@C_IA_12
      ,@C_IA_13
      ,@C_IA_14
      ,@C_IA_15
      ,@C_IA_16
      ,@C_IA_17
      ,@C_IA_18
      ,@C_IA_19
      ,@C_IA_20
      ,@C_IA_21
      ,@C_IA_22
      ,@C_IA_23
      ,@C_IA_24
      ,@C_IA_25
      ,@C_IA_26
      ,@C_IA_27
      ,@C_IA_28
      ,@C_IA_29
      ,@C_IA_30
      ,@C_IA_31
      ,@C_IA_32
      ,@C_IA_33
      ,@C_IA_34
      ,@C_IA_35
      ,@C_IA_36
      ,@C_IA_37
      ,@C_IA_38
      ,@C_IA_39
      ,@C_IA_40
      ,@C_IA_41
      ,@C_IA_42
      ,@C_IA_43
      ,@C_IA_44
      ,@C_IA_45
      ,@C_IA_46
      ,@C_IA_47
      ,@C_IA_48
      ,@C_IA_49
      ,@C_IA_50
      ,@C_ISC_UNITARIO_ITEM
      ,@C_COD_SUNAT_PROD_SERV_ITEM
      ,@C_PORCENTAJE_DESCUENTO_ITEM
      ,@C_TOTAL_SIN_DESCUENTO_ITEM
      ,@C_PORCENTAJE_IMPUESTO
      ,@C_CARGOS_ITEM
      ,@C_CODIGO_OTROS_CARGOS
      ,@C_PORCENTAJE_OTROS_CARGOS
      ,@C_MONTO_OTROS_CARGOS
      ,@C_MONTO_SIN_OTROS_CARGOS
      ,@C_INFORMACION_PLACA
      ,@C_INFORMACION_CATEGORIA
      ,@C_INFORMACION_MARCA
      ,@C_INFORMACION_MODELO
      ,@C_INFORMACION_COLOR
      ,@C_INFORMACION_MOTOR
      ,@C_INFORMACION_COMBUSTIBLE
      ,@C_INFORMACION_FORM_RODANTE
      ,@C_INFORMACION_VIN
      ,@C_INFORMACION_SERIE_CHASIS
      ,@C_INFORMACION_ANIO_FABRICACION
      ,@C_INFORMACION_ANIO_MODELO
      ,@C_INFORMACION_VERSION
      ,@C_INFORMACION_EJES
      ,@C_INFORMACION_ASIENTOS
      ,@C_INFORMACION_PASAJEROS
      ,@C_INFORMACION_RUEDAS
      ,@C_INFORMACION_CARROCERIA
      ,@C_INFORMACION_POTENCIA
      ,@C_INFORMACION_CILINDROS
      ,@C_INFORMACION_CILINDRADA
      ,@C_INFORMACION_PESO_BRUTO
      ,@C_INFORMACION_PESO_NETO
      ,@C_INFORMACION_CARGA_UTIL
      ,@C_INFORMACION_LONGITUD
      ,@C_INFORMACION_ALTURA
      ,@C_INFORMACION_ANCHO
      ,@C_IB_ICBPER
      ,@C_TASA_ICBPER
      ,@C_TOTAL_ICBPER
      ,@C_CODIGO_DESCUENTOS_ITEM
      ,@C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED
      ,@C_INFORMACION_NRO_DOCUMENTO_HUESPED
      ,@C_INFORMACION_TIP_DOCUMENTO_HUESPED
      ,@C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED
      ,@C_COD_COMERCIAL_PROD_SERV
while @@fetch_status = 0
begin
    insert into [dbo].[SMR_T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO]
    (

    [C_RUCE]
      ,[C_ID]
      ,[C_ID_ITEM]
      ,[C_COD_PROD_SERV_ITEM]
      ,[C_DESRIP_ITEM]
      ,[C_COD_UNIDAD_MEDIDA_ITEM]
      ,[C_INDICADOR_PS_ITEM]
      ,[C_INDICADOR_TRANS_GRAT]
      ,[C_INDICADOR_AFECTACION_ITEM]
      ,[C_VALOR_VENTA_UNITARIA]
      ,[C_PRECIO_VENTA_UNITARIO_ITEM]
      ,[C_CANTIDAD_ITEM]
      ,[C_DESCUENTO_ITEM]
      ,[C_VALOR_ITEM]
      ,[C_IGV_TOTAL_ITEM]
      ,[C_TOTAL_ITEM]
      ,[C_ISC_TOTAL_ITEM]
      ,[C_SISTEMA_CALCULO_ISC]
      ,[C_IA_01]
      ,[C_IA_02]
      ,[C_IA_03]
      ,[C_IA_04]
      ,[C_IA_05]
      ,[C_IA_06]
      ,[C_IA_07]
      ,[C_IA_08]
      ,[C_IA_09]
      ,[C_IA_10]
      ,[C_IA_11]
      ,[C_IA_12]
      ,[C_IA_13]
      ,[C_IA_14]
      ,[C_IA_15]
      ,[C_IA_16]
      ,[C_IA_17]
      ,[C_IA_18]
      ,[C_IA_19]
      ,[C_IA_20]
      ,[C_IA_21]
      ,[C_IA_22]
      ,[C_IA_23]
      ,[C_IA_24]
      ,[C_IA_25]
      ,[C_IA_26]
      ,[C_IA_27]
      ,[C_IA_28]
      ,[C_IA_29]
      ,[C_IA_30]
      ,[C_IA_31]
      ,[C_IA_32]
      ,[C_IA_33]
      ,[C_IA_34]
      ,[C_IA_35]
      ,[C_IA_36]
      ,[C_IA_37]
      ,[C_IA_38]
      ,[C_IA_39]
      ,[C_IA_40]
      ,[C_IA_41]
      ,[C_IA_42]
      ,[C_IA_43]
      ,[C_IA_44]
      ,[C_IA_45]
      ,[C_IA_46]
      ,[C_IA_47]
      ,[C_IA_48]
      ,[C_IA_49]
      ,[C_IA_50]
      ,[C_ISC_UNITARIO_ITEM]
      ,[C_COD_SUNAT_PROD_SERV_ITEM]
      ,[C_PORCENTAJE_DESCUENTO_ITEM]
      ,[C_TOTAL_SIN_DESCUENTO_ITEM]
      ,[C_PORCENTAJE_IMPUESTO]
      ,[C_CARGOS_ITEM]
      ,[C_CODIGO_OTROS_CARGOS]
      ,[C_PORCENTAJE_OTROS_CARGOS]
      ,[C_MONTO_OTROS_CARGOS]
      ,[C_MONTO_SIN_OTROS_CARGOS]
      ,[C_INFORMACION_PLACA]
      ,[C_INFORMACION_CATEGORIA]
      ,[C_INFORMACION_MARCA]
      ,[C_INFORMACION_MODELO]
      ,[C_INFORMACION_COLOR]
      ,[C_INFORMACION_MOTOR]
      ,[C_INFORMACION_COMBUSTIBLE]
      ,[C_INFORMACION_FORM_RODANTE]
      ,[C_INFORMACION_VIN]
      ,[C_INFORMACION_SERIE_CHASIS]
      ,[C_INFORMACION_ANIO_FABRICACION]
      ,[C_INFORMACION_ANIO_MODELO]
      ,[C_INFORMACION_VERSION]
      ,[C_INFORMACION_EJES]
      ,[C_INFORMACION_ASIENTOS]
      ,[C_INFORMACION_PASAJEROS]
      ,[C_INFORMACION_RUEDAS]
      ,[C_INFORMACION_CARROCERIA]
      ,[C_INFORMACION_POTENCIA]
      ,[C_INFORMACION_CILINDROS]
      ,[C_INFORMACION_CILINDRADA]
      ,[C_INFORMACION_PESO_BRUTO]
      ,[C_INFORMACION_PESO_NETO]
      ,[C_INFORMACION_CARGA_UTIL]
      ,[C_INFORMACION_LONGITUD]
      ,[C_INFORMACION_ALTURA]
      ,[C_INFORMACION_ANCHO]
      ,[C_IB_ICBPER]
      ,[C_TASA_ICBPER]
      ,[C_TOTAL_ICBPER]
      ,[C_CODIGO_DESCUENTOS_ITEM]
      ,[C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED]
      ,[C_INFORMACION_NRO_DOCUMENTO_HUESPED]
      ,[C_INFORMACION_TIP_DOCUMENTO_HUESPED]
      ,[C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED]
      ,[C_COD_COMERCIAL_PROD_SERV]
    )
    values
    (
        @C_RUCE
      ,@C_ID
      ,@C_ID_ITEM
      ,@C_COD_PROD_SERV_ITEM
      ,@C_DESRIP_ITEM
      ,@C_COD_UNIDAD_MEDIDA_ITEM
      ,@C_INDICADOR_PS_ITEM
      ,@C_INDICADOR_TRANS_GRAT
      ,@C_INDICADOR_AFECTACION_ITEM
      ,@C_VALOR_VENTA_UNITARIA
      ,@C_PRECIO_VENTA_UNITARIO_ITEM
      ,@C_CANTIDAD_ITEM
      ,@C_DESCUENTO_ITEM
      ,@C_VALOR_ITEM
      ,@C_IGV_TOTAL_ITEM
      ,@C_TOTAL_ITEM
      ,@C_ISC_TOTAL_ITEM
      ,@C_SISTEMA_CALCULO_ISC
      ,@C_IA_01
      ,@C_IA_02
      ,@C_IA_03
      ,@C_IA_04
      ,@C_IA_05
      ,@C_IA_06
      ,@C_IA_07
      ,@C_IA_08
      ,@C_IA_09
      ,@C_IA_10
      ,@C_IA_11
      ,@C_IA_12
      ,@C_IA_13
      ,@C_IA_14
      ,@C_IA_15
      ,@C_IA_16
      ,@C_IA_17
      ,@C_IA_18
      ,@C_IA_19
      ,@C_IA_20
      ,@C_IA_21
      ,@C_IA_22
      ,@C_IA_23
      ,@C_IA_24
      ,@C_IA_25
      ,@C_IA_26
      ,@C_IA_27
      ,@C_IA_28
      ,@C_IA_29
      ,@C_IA_30
      ,@C_IA_31
      ,@C_IA_32
      ,@C_IA_33
      ,@C_IA_34
      ,@C_IA_35
      ,@C_IA_36
      ,@C_IA_37
      ,@C_IA_38
      ,@C_IA_39
      ,@C_IA_40
      ,@C_IA_41
      ,@C_IA_42
      ,@C_IA_43
      ,@C_IA_44
      ,@C_IA_45
      ,@C_IA_46
      ,@C_IA_47
      ,@C_IA_48
      ,@C_IA_49
      ,@C_IA_50
      ,@C_ISC_UNITARIO_ITEM
      ,@C_COD_SUNAT_PROD_SERV_ITEM
      ,@C_PORCENTAJE_DESCUENTO_ITEM
      ,@C_TOTAL_SIN_DESCUENTO_ITEM
      ,@C_PORCENTAJE_IMPUESTO
      ,@C_CARGOS_ITEM
      ,@C_CODIGO_OTROS_CARGOS
      ,@C_PORCENTAJE_OTROS_CARGOS
      ,@C_MONTO_OTROS_CARGOS
      ,@C_MONTO_SIN_OTROS_CARGOS
      ,@C_INFORMACION_PLACA
      ,@C_INFORMACION_CATEGORIA
      ,@C_INFORMACION_MARCA
      ,@C_INFORMACION_MODELO
      ,@C_INFORMACION_COLOR
      ,@C_INFORMACION_MOTOR
      ,@C_INFORMACION_COMBUSTIBLE
      ,@C_INFORMACION_FORM_RODANTE
      ,@C_INFORMACION_VIN
      ,@C_INFORMACION_SERIE_CHASIS
      ,@C_INFORMACION_ANIO_FABRICACION
      ,@C_INFORMACION_ANIO_MODELO
      ,@C_INFORMACION_VERSION
      ,@C_INFORMACION_EJES
      ,@C_INFORMACION_ASIENTOS
      ,@C_INFORMACION_PASAJEROS
      ,@C_INFORMACION_RUEDAS
      ,@C_INFORMACION_CARROCERIA
      ,@C_INFORMACION_POTENCIA
      ,@C_INFORMACION_CILINDROS
      ,@C_INFORMACION_CILINDRADA
      ,@C_INFORMACION_PESO_BRUTO
      ,@C_INFORMACION_PESO_NETO
      ,@C_INFORMACION_CARGA_UTIL
      ,@C_INFORMACION_LONGITUD
      ,@C_INFORMACION_ALTURA
      ,@C_INFORMACION_ANCHO
      ,@C_IB_ICBPER
      ,@C_TASA_ICBPER
      ,@C_TOTAL_ICBPER
      ,@C_CODIGO_DESCUENTOS_ITEM
      ,@C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED
      ,@C_INFORMACION_NRO_DOCUMENTO_HUESPED
      ,@C_INFORMACION_TIP_DOCUMENTO_HUESPED
      ,@C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED
      ,@C_COD_COMERCIAL_PROD_SERV
    )

    fetch next from cursor_detail into
         @C_RUCE
      ,@C_ID
      ,@C_ID_ITEM
      ,@C_COD_PROD_SERV_ITEM
      ,@C_DESRIP_ITEM
      ,@C_COD_UNIDAD_MEDIDA_ITEM
      ,@C_INDICADOR_PS_ITEM
      ,@C_INDICADOR_TRANS_GRAT
      ,@C_INDICADOR_AFECTACION_ITEM
      ,@C_VALOR_VENTA_UNITARIA
      ,@C_PRECIO_VENTA_UNITARIO_ITEM
      ,@C_CANTIDAD_ITEM
      ,@C_DESCUENTO_ITEM
      ,@C_VALOR_ITEM
      ,@C_IGV_TOTAL_ITEM
      ,@C_TOTAL_ITEM
      ,@C_ISC_TOTAL_ITEM
      ,@C_SISTEMA_CALCULO_ISC
      ,@C_IA_01
      ,@C_IA_02
      ,@C_IA_03
      ,@C_IA_04
      ,@C_IA_05
      ,@C_IA_06
      ,@C_IA_07
      ,@C_IA_08
      ,@C_IA_09
      ,@C_IA_10
      ,@C_IA_11
      ,@C_IA_12
      ,@C_IA_13
      ,@C_IA_14
      ,@C_IA_15
      ,@C_IA_16
      ,@C_IA_17
      ,@C_IA_18
      ,@C_IA_19
      ,@C_IA_20
      ,@C_IA_21
      ,@C_IA_22
      ,@C_IA_23
      ,@C_IA_24
      ,@C_IA_25
      ,@C_IA_26
      ,@C_IA_27
      ,@C_IA_28
      ,@C_IA_29
      ,@C_IA_30
      ,@C_IA_31
      ,@C_IA_32
      ,@C_IA_33
      ,@C_IA_34
      ,@C_IA_35
      ,@C_IA_36
      ,@C_IA_37
      ,@C_IA_38
      ,@C_IA_39
      ,@C_IA_40
      ,@C_IA_41
      ,@C_IA_42
      ,@C_IA_43
      ,@C_IA_44
      ,@C_IA_45
      ,@C_IA_46
      ,@C_IA_47
      ,@C_IA_48
      ,@C_IA_49
      ,@C_IA_50
      ,@C_ISC_UNITARIO_ITEM
      ,@C_COD_SUNAT_PROD_SERV_ITEM
      ,@C_PORCENTAJE_DESCUENTO_ITEM
      ,@C_TOTAL_SIN_DESCUENTO_ITEM
      ,@C_PORCENTAJE_IMPUESTO
      ,@C_CARGOS_ITEM
      ,@C_CODIGO_OTROS_CARGOS
      ,@C_PORCENTAJE_OTROS_CARGOS
      ,@C_MONTO_OTROS_CARGOS
      ,@C_MONTO_SIN_OTROS_CARGOS
      ,@C_INFORMACION_PLACA
      ,@C_INFORMACION_CATEGORIA
      ,@C_INFORMACION_MARCA
      ,@C_INFORMACION_MODELO
      ,@C_INFORMACION_COLOR
      ,@C_INFORMACION_MOTOR
      ,@C_INFORMACION_COMBUSTIBLE
      ,@C_INFORMACION_FORM_RODANTE
      ,@C_INFORMACION_VIN
      ,@C_INFORMACION_SERIE_CHASIS
      ,@C_INFORMACION_ANIO_FABRICACION
      ,@C_INFORMACION_ANIO_MODELO
      ,@C_INFORMACION_VERSION
      ,@C_INFORMACION_EJES
      ,@C_INFORMACION_ASIENTOS
      ,@C_INFORMACION_PASAJEROS
      ,@C_INFORMACION_RUEDAS
      ,@C_INFORMACION_CARROCERIA
      ,@C_INFORMACION_POTENCIA
      ,@C_INFORMACION_CILINDROS
      ,@C_INFORMACION_CILINDRADA
      ,@C_INFORMACION_PESO_BRUTO
      ,@C_INFORMACION_PESO_NETO
      ,@C_INFORMACION_CARGA_UTIL
      ,@C_INFORMACION_LONGITUD
      ,@C_INFORMACION_ALTURA
      ,@C_INFORMACION_ANCHO
      ,@C_IB_ICBPER
      ,@C_TASA_ICBPER
      ,@C_TOTAL_ICBPER
      ,@C_CODIGO_DESCUENTOS_ITEM
      ,@C_INFORMACION_APAMNO_RAZON_SOCIAL_HUESPED
      ,@C_INFORMACION_NRO_DOCUMENTO_HUESPED
      ,@C_INFORMACION_TIP_DOCUMENTO_HUESPED
      ,@C_INFORMACION_CODIGO_PAIS_PASAPORTE_HUESPED
      ,@C_COD_COMERCIAL_PROD_SERV
end
                  