`USE [ERP_SALU]
GO

-- DELETE FROM [dbo].[SMR_T_FACTURA_BOLETA_ELECTRONICA_INFO]
-- DELETE FROM [dbo].[ApiResponseLog]
GO




declare @startDate datetime
declare @endDate datetime

set @startDate = '2024-08-01'
set @endDate = '2024-08-01 23:59:59.998'

SELECT * FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate

-- Declare a cursor to iterate over the first 10 records from SMR_T_FACTURA_BOLETA_ELECTRONICA_DETALLE_INFO2
declare @C_RUCE                                 nvarchar(11),
    @C_ID                                   int,
    @C_FEC_ED                               datetime,
    @C_TIP_DOC_EMISOR                       varchar(2),
    @C_APAMNO_RAZON_SOCIAL_EMISOR           varchar(100),
    @C_UBIGEO_EMISOR                        varchar(6),
    @C_DIRECCION_EMISOR                     varchar(100),
    @C_URBANIZACION_EMISOR                  varchar(100),
    @C_DEPARTAMENTO_EMISOR                  varchar(30),
    @C_PROVINCIA_EMISOR                     varchar(30),
    @C_DISTRITO_EMISOR                      varchar(30),
    @C_CODIGO_PAIS_EMISOR                   varchar(2),
    @C_NOMBRE_COMERCIAL_EMISOR              varchar(100),
    @C_TIP_DOC                              varchar(2),
    @C_NRO_SERIE                            varchar(4),
    @C_NRO_DOC                              varchar(8),
    @C_NRO_DOC_ADQUIRIENTE                  varchar(15),
    @C_TIP_DOC_ADQUIRIENTE                  varchar,
    @C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE      varchar(100),
    @C_MONEDA                               varchar(3),
    @C_TOTAL_OPERACIONES_GRAV               decimal(12, 2),
    @C_TOTAL_OPERACIONES_INF                decimal(12, 2),
    @C_TOTAL_OPERACIONES_EXONERADAS         decimal(12, 2),
    @C_TOTAL_OPERACIONES_EXPORTACION        decimal(12, 2),
    @C_MONTO_TOTAL_OPERACIONES_GRAT         decimal(12, 2),
    @C_MONTO_DESCUENTOS_GLOBALES            decimal(12, 2),
    @C_MONTO_TOTAL_IGV                      decimal(12, 2),
    @C_MONTO_PAGAR                          decimal(12, 2),
    @C_MONTO_PERCEPCION                     decimal(12, 2),
    @C_MONTO_TOTAL_PERCEP                   decimal(12, 2),
    @C_LEYENDA                              varchar(100),
    @C_CD_CRT_FACE                          int,
    @C_FEC_CREA_FACE                        datetime,
    @C_NOMBRE_ARCHIVO                       varchar(35),
    @C_FECHA_ENVIO                          datetime,
    @C_CODIGO_RESPUESTA                     varchar(4),
    @C_DESCRIP_RESPUESTA                    varchar(500),
    @C_NOMBRE_ARCHIVO_RESPUESTA             varchar(35),
    @C_ERROR_MSJ_ENVIO_CORREO               varchar(500),
    @C_COMUNICACION_BAJA                    bit,
    @C_NOMBRE_ARCHIVO_PDF                   varchar(35),
    @C_CODIGOHASH                           varchar(40),
    @C_CORREO_CLIENTE                       varchar(500),
    @C_MONTO_DETRACC                        decimal(15, 2),
    @C_PORCENTAJE_DETRACC                   decimal(15, 2),
    @C_BB_SS_SUJETO_A_DETRACC               varchar(100),
    @C_NUMERO_CTA_BANCO_NACION_DETRACC      char(11),
    @C_RECUR_HIDRO_MATR_EMBAR_DETRACC       varchar(100),
    @C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC varchar(150),
    @C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC   varchar(100),
    @C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC   datetime,
    @C_MONTO_TOTAL_ISC                      decimal(12, 2),
    @C_UBIGEO_ENTREGA                       varchar(6),
    @C_DIRECCION_ENTREGA                    varchar(100),
    @C_URBANIZACION_ENTREGA                 varchar(100),
    @C_DEPARTAMENTO_ENTREGA                 varchar(30),
    @C_PROVINCIA_ENTREGA                    varchar(30),
    @C_DISTRITO_ENTREGA                     varchar(30),
    @C_CODIGO_PAIS_ENTREGA                  varchar(2),
    @C_TIP_DOC_TRANSPORTISTA                varchar,
    @C_NRO_DOC_TRANSPORTISTA                varchar(15),
    @C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA    varchar(100),
    @C_NRO_DOC_CHOFER                       varchar(15),
    @C_PLACA                                varchar(10),
    @C_CODIGO_AUTORIZACION                  varchar(2),
    @C_MARCA                                varchar(30),
    @C_MODALIDAD_TRASLADO                   varchar(2),
    @C_PESO_TOTAL                           decimal(12, 2),
    @C_UNIDAD_MEDIDA_PESO                   varchar(3),
    @C_VENTA_EMISOR_ITINERANTE              bit,
    @C_ANTICIPO                             bit,
    @C_MONTO_TOTAL_ANTICIPO                 decimal(12, 2),
    @C_MONEDA_MONTO_TOTAL_ANTICIPO          varchar(3),
    @C_ORDEN_COMPRA                         varchar(20),
    @C_TIP_DOC_MODF                         varchar(2),
    @C_SERIE_DOC_MODF                       varchar(30),
    @C_NRO_DOC_MODF                         varchar(30),
    @C_COD_TIP_NOTA                         varchar(2),
    @C_DESCRIP_TIP_NOTA                     varchar(40),
    @C_NRO_SERIE_GUIA_REL                   varchar(8),
    @C_NRO_DOCUMENTO_GUIA_REL               varchar(20),
    @C_IA_01                                nvarchar(max),
    @C_IA_02                                nvarchar(max),
    @C_IA_03                                nvarchar(max),
    @C_IA_04                                nvarchar(max),
    @C_IA_05                                nvarchar(max),
    @C_IA_06                                nvarchar(max),
    @C_IA_07                                nvarchar(max),
    @C_IA_08                                nvarchar(max),
    @C_IA_09                                nvarchar(max),
    @C_IA_10                                nvarchar(max),
    @C_IA_11                                nvarchar(max),
    @C_IA_12                                nvarchar(max),
    @C_IA_13                                nvarchar(max),
    @C_IA_14                                nvarchar(max),
    @C_IA_15                                nvarchar(max),
    @C_IA_16                                nvarchar(max),
    @C_IA_17                                nvarchar(max),
    @C_IA_18                                nvarchar(max),
    @C_IA_19                                nvarchar(max),
    @C_IA_20                                nvarchar(max),
    @C_IA_21                                nvarchar(max),
    @C_IA_22                                nvarchar(max),
    @C_IA_23                                nvarchar(max),
    @C_IA_24                                nvarchar(max),
    @C_IA_25                                nvarchar(max),
    @C_IA_26                                nvarchar(max),
    @C_IA_27                                nvarchar(max),
    @C_IA_28                                nvarchar(max),
    @C_IA_29                                nvarchar(max),
    @C_IA_30                                nvarchar(max),
    @C_IA_31                                nvarchar(max),
    @C_IA_32                                nvarchar(max),
    @C_IA_33                                nvarchar(max),
    @C_IA_34                                nvarchar(max),
    @C_IA_35                                nvarchar(max),
    @C_IA_36                                nvarchar(max),
    @C_IA_37                                nvarchar(max),
    @C_IA_38                                nvarchar(max),
    @C_IA_39                                nvarchar(max),
    @C_IA_40                                nvarchar(max),
    @C_IA_41                                nvarchar(max),
    @C_IA_42                                nvarchar(max),
    @C_IA_43                                nvarchar(max),
    @C_IA_44                                nvarchar(max),
    @C_IA_45                                nvarchar(max),
    @C_IA_46                                nvarchar(max),
    @C_IA_47                                nvarchar(max),
    @C_IA_48                                nvarchar(max),
    @C_IA_49                                nvarchar(max),
    @C_IA_50                                nvarchar(max),
    @C_ES_EXTERNO                           bit,
    @C_SERVIDOR_SUNAT                       nvarchar(20),
    @C_CD_REGIMEN_PERCEP                    varchar(2),
    @C_INDICADOR_PERCEP                     bit,
    @C_BASE_IMPONIBLE_PERCEP                decimal(12, 2),
    @C_FEC_ENVIO_CORREO                     datetime,
    @C_USU_ENVIO_CORREO                     varchar(20),
    @C_CORREOS_ENVIO_CORREO                 varchar(max),
    @C_FAELCT_FIBOX                         bit,
    @C_FAELCT_FIBOX_RUTA                    nvarchar(max),
    @C_ANULADO                              bit,
    @C_COD_ESTABLECIMIENTO_ANEXO_SUNAT      nvarchar(4),
    @C_MOTIVO_DESCUENTO_GLOBAL              nvarchar(2),
    @C_FACTOR_DESCUENTO_GLOBAL              decimal(12, 2),
    @C_PORCENTAJE_PERCEPCION                decimal(12, 2),
    @C_OTROS_TRIBUTOS                       decimal(12, 2),
    @C_TIPO_OPERACION                       nvarchar(4),
    @C_FECHA_VENCIMIENTO                    datetime,
    @C_MONTO_ANTICIPADO                     decimal(12, 2),
    @C_MODIFICAR_BOLETA                     bit,
    @C_UBL_ENVIO                            varchar(5),
    @C_TOTAL_RECARGO_CONSUMO_P              decimal(12, 5),
    @C_TOTAL_RECARGO_CONSUMO_I              decimal(12, 2),
    @C_CODIGO_PAIS_EXPORTACION              varchar(5),
    @C_COD_SUNAT_PAGO_DETRACC               varchar(3),
    @C_TOTAL_ICBPER                         decimal(10, 2),
    @C_TOTAL_OTROS_CARGOS                   decimal(12, 2),
    @C_TOTAL_DESCUENTOS                     decimal(12, 2),
    @C_RUC_OSE_ENVIO                        char(11),
    @C_VALOR_VENTA                          decimal(12, 2),
    @C_PRECIO_VENTA                         decimal(12, 2),
    @C_BASE_DESCUENTO_GLOBALES              decimal(12, 2),
    @C_BASE_DESCUENTO_ANTICIPO              decimal(12, 2),
    @C_MOTIVO_DESCUENTO_ANTICIPO            nvarchar(2),
    @C_FACTOR_DESCUENTO_ANTICIPO            decimal(12, 2),
    @C_MONTO_DESCUENTOS_ANTICIPO            decimal(12, 2),
    @C_EXISTE_GRAVADA                       bit,
    @C_EXISTE_INAFECTA                      bit,
    @C_EXISTE_EXONERADA                     bit,
    @C_EXISTE_EXPORTACION                   bit,
    @C_EXISTE_GRATUITA                      bit,
    @C_TIPO_FORMA_PAGO                      varchar(5),
    @C_MONTO_PENDIENTE_PAGO                 decimal(12, 2)

declare cursor_detail cursor for
SELECT [C_RUCE]
      ,[C_ID]
      ,[C_FEC_ED]
      ,[C_TIP_DOC_EMISOR]
      ,[C_APAMNO_RAZON_SOCIAL_EMISOR]
      ,[C_UBIGEO_EMISOR]
      ,[C_DIRECCION_EMISOR]
      ,[C_URBANIZACION_EMISOR]
      ,[C_DEPARTAMENTO_EMISOR]
      ,[C_PROVINCIA_EMISOR]
      ,[C_DISTRITO_EMISOR]
      ,[C_CODIGO_PAIS_EMISOR]
      ,[C_NOMBRE_COMERCIAL_EMISOR]
      ,[C_TIP_DOC]
      ,[C_NRO_SERIE]
      ,[C_NRO_DOC]
      ,[C_NRO_DOC_ADQUIRIENTE]
      ,[C_TIP_DOC_ADQUIRIENTE]
      ,[C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE]
      ,[C_MONEDA]
      ,[C_TOTAL_OPERACIONES_GRAV]
      ,[C_TOTAL_OPERACIONES_INF]
      ,[C_TOTAL_OPERACIONES_EXONERADAS]
      ,[C_TOTAL_OPERACIONES_EXPORTACION]
      ,[C_MONTO_TOTAL_OPERACIONES_GRAT]
      ,[C_MONTO_DESCUENTOS_GLOBALES]
      ,[C_MONTO_TOTAL_IGV]
      ,[C_MONTO_PAGAR]
      ,[C_MONTO_PERCEPCION]
      ,[C_MONTO_TOTAL_PERCEP]
      ,[C_LEYENDA]
      ,[C_CD_CRT_FACE]
      ,[C_FEC_CREA_FACE]
      ,[C_NOMBRE_ARCHIVO]
      ,[C_FECHA_ENVIO]
      ,[C_CODIGO_RESPUESTA]
      ,[C_DESCRIP_RESPUESTA]
      ,[C_NOMBRE_ARCHIVO_RESPUESTA]
      ,[C_ERROR_MSJ_ENVIO_CORREO]
      ,[C_COMUNICACION_BAJA]
      ,[C_NOMBRE_ARCHIVO_PDF]
      ,[C_CODIGOHASH]
      ,[C_CORREO_CLIENTE]
      ,[C_MONTO_DETRACC]
      ,[C_PORCENTAJE_DETRACC]
      ,[C_BB_SS_SUJETO_A_DETRACC]
      ,[C_NUMERO_CTA_BANCO_NACION_DETRACC]
      ,[C_RECUR_HIDRO_MATR_EMBAR_DETRACC]
      ,[C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC]
      ,[C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC]
      ,[C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC]
      ,[C_MONTO_TOTAL_ISC]
      ,[C_UBIGEO_ENTREGA]
      ,[C_DIRECCION_ENTREGA]
      ,[C_URBANIZACION_ENTREGA]
      ,[C_DEPARTAMENTO_ENTREGA]
      ,[C_PROVINCIA_ENTREGA]
      ,[C_DISTRITO_ENTREGA]
      ,[C_CODIGO_PAIS_ENTREGA]
      ,[C_TIP_DOC_TRANSPORTISTA]
      ,[C_NRO_DOC_TRANSPORTISTA]
      ,[C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA]
      ,[C_NRO_DOC_CHOFER]
      ,[C_PLACA]
      ,[C_CODIGO_AUTORIZACION]
      ,[C_MARCA]
      ,[C_MODALIDAD_TRASLADO]
      ,[C_PESO_TOTAL]
      ,[C_UNIDAD_MEDIDA_PESO]
      ,[C_VENTA_EMISOR_ITINERANTE]
      ,[C_ANTICIPO]
      ,[C_MONTO_TOTAL_ANTICIPO]
      ,[C_MONEDA_MONTO_TOTAL_ANTICIPO]
      ,[C_ORDEN_COMPRA]
      ,[C_TIP_DOC_MODF]
      ,[C_SERIE_DOC_MODF]
      ,[C_NRO_DOC_MODF]
      ,[C_COD_TIP_NOTA]
      ,[C_DESCRIP_TIP_NOTA]
      ,[C_NRO_SERIE_GUIA_REL]
      ,[C_NRO_DOCUMENTO_GUIA_REL]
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
      ,[C_ES_EXTERNO]
      ,[C_SERVIDOR_SUNAT]
      ,[C_CD_REGIMEN_PERCEP]
      ,[C_INDICADOR_PERCEP]
      ,[C_BASE_IMPONIBLE_PERCEP]
      ,[C_FEC_ENVIO_CORREO]
      ,[C_USU_ENVIO_CORREO]
      ,[C_CORREOS_ENVIO_CORREO]
      ,[C_FAELCT_FIBOX]
      ,[C_FAELCT_FIBOX_RUTA]
      ,[C_ANULADO]
      ,[C_COD_ESTABLECIMIENTO_ANEXO_SUNAT]
      ,[C_MOTIVO_DESCUENTO_GLOBAL]
      ,[C_FACTOR_DESCUENTO_GLOBAL]
      ,[C_PORCENTAJE_PERCEPCION]
      ,[C_OTROS_TRIBUTOS]
      ,[C_TIPO_OPERACION]
      ,[C_FECHA_VENCIMIENTO]
      ,[C_MONTO_ANTICIPADO]
      ,[C_MODIFICAR_BOLETA]
      ,[C_UBL_ENVIO]
      ,[C_TOTAL_RECARGO_CONSUMO_P]
      ,[C_TOTAL_RECARGO_CONSUMO_I]
      ,[C_CODIGO_PAIS_EXPORTACION]
      ,[C_COD_SUNAT_PAGO_DETRACC]
      ,[C_TOTAL_ICBPER]
      ,[C_TOTAL_OTROS_CARGOS]
      ,[C_TOTAL_DESCUENTOS]
      ,[C_RUC_OSE_ENVIO]
      ,[C_VALOR_VENTA]
      ,[C_PRECIO_VENTA]
      ,[C_BASE_DESCUENTO_GLOBALES]
      ,[C_BASE_DESCUENTO_ANTICIPO]
      ,[C_MOTIVO_DESCUENTO_ANTICIPO]
      ,[C_FACTOR_DESCUENTO_ANTICIPO]
      ,[C_MONTO_DESCUENTOS_ANTICIPO]
      ,[C_EXISTE_GRAVADA]
      ,[C_EXISTE_INAFECTA]
      ,[C_EXISTE_EXONERADA]
      ,[C_EXISTE_EXPORTACION]
      ,[C_EXISTE_GRATUITA]
      ,[C_TIPO_FORMA_PAGO]
      ,[C_MONTO_PENDIENTE_PAGO]
  FROM [dbo].[T_FACTURA_BOLETA_ELECTRONICA_INFO]
  WHERE [C_FEC_CREA_FACE] between @startDate AND @endDate

open cursor_detail
fetch next from cursor_detail into
    @C_RUCE
      ,@C_ID
      ,@C_FEC_ED
      ,@C_TIP_DOC_EMISOR
      ,@C_APAMNO_RAZON_SOCIAL_EMISOR
      ,@C_UBIGEO_EMISOR
      ,@C_DIRECCION_EMISOR
      ,@C_URBANIZACION_EMISOR
      ,@C_DEPARTAMENTO_EMISOR
      ,@C_PROVINCIA_EMISOR
      ,@C_DISTRITO_EMISOR
      ,@C_CODIGO_PAIS_EMISOR
      ,@C_NOMBRE_COMERCIAL_EMISOR
      ,@C_TIP_DOC
      ,@C_NRO_SERIE
      ,@C_NRO_DOC
      ,@C_NRO_DOC_ADQUIRIENTE
      ,@C_TIP_DOC_ADQUIRIENTE
      ,@C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE
      ,@C_MONEDA
      ,@C_TOTAL_OPERACIONES_GRAV
      ,@C_TOTAL_OPERACIONES_INF
      ,@C_TOTAL_OPERACIONES_EXONERADAS
      ,@C_TOTAL_OPERACIONES_EXPORTACION
      ,@C_MONTO_TOTAL_OPERACIONES_GRAT
      ,@C_MONTO_DESCUENTOS_GLOBALES
      ,@C_MONTO_TOTAL_IGV
      ,@C_MONTO_PAGAR
      ,@C_MONTO_PERCEPCION
      ,@C_MONTO_TOTAL_PERCEP
      ,@C_LEYENDA
      ,@C_CD_CRT_FACE
      ,@C_FEC_CREA_FACE
      ,@C_NOMBRE_ARCHIVO
      ,@C_FECHA_ENVIO
      ,@C_CODIGO_RESPUESTA
      ,@C_DESCRIP_RESPUESTA
      ,@C_NOMBRE_ARCHIVO_RESPUESTA
      ,@C_ERROR_MSJ_ENVIO_CORREO
      ,@C_COMUNICACION_BAJA
      ,@C_NOMBRE_ARCHIVO_PDF
      ,@C_CODIGOHASH
      ,@C_CORREO_CLIENTE
      ,@C_MONTO_DETRACC
      ,@C_PORCENTAJE_DETRACC
      ,@C_BB_SS_SUJETO_A_DETRACC
      ,@C_NUMERO_CTA_BANCO_NACION_DETRACC
      ,@C_RECUR_HIDRO_MATR_EMBAR_DETRACC
      ,@C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC
      ,@C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC
      ,@C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC
      ,@C_MONTO_TOTAL_ISC
      ,@C_UBIGEO_ENTREGA
      ,@C_DIRECCION_ENTREGA
      ,@C_URBANIZACION_ENTREGA
      ,@C_DEPARTAMENTO_ENTREGA
      ,@C_PROVINCIA_ENTREGA
      ,@C_DISTRITO_ENTREGA
      ,@C_CODIGO_PAIS_ENTREGA
      ,@C_TIP_DOC_TRANSPORTISTA
      ,@C_NRO_DOC_TRANSPORTISTA
      ,@C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA
      ,@C_NRO_DOC_CHOFER
      ,@C_PLACA
      ,@C_CODIGO_AUTORIZACION
      ,@C_MARCA
      ,@C_MODALIDAD_TRASLADO
      ,@C_PESO_TOTAL
      ,@C_UNIDAD_MEDIDA_PESO
      ,@C_VENTA_EMISOR_ITINERANTE
      ,@C_ANTICIPO
      ,@C_MONTO_TOTAL_ANTICIPO
      ,@C_MONEDA_MONTO_TOTAL_ANTICIPO
      ,@C_ORDEN_COMPRA
      ,@C_TIP_DOC_MODF
      ,@C_SERIE_DOC_MODF
      ,@C_NRO_DOC_MODF
      ,@C_COD_TIP_NOTA
      ,@C_DESCRIP_TIP_NOTA
      ,@C_NRO_SERIE_GUIA_REL
      ,@C_NRO_DOCUMENTO_GUIA_REL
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
      ,@C_ES_EXTERNO
      ,@C_SERVIDOR_SUNAT
      ,@C_CD_REGIMEN_PERCEP
      ,@C_INDICADOR_PERCEP
      ,@C_BASE_IMPONIBLE_PERCEP
      ,@C_FEC_ENVIO_CORREO
      ,@C_USU_ENVIO_CORREO
      ,@C_CORREOS_ENVIO_CORREO
      ,@C_FAELCT_FIBOX
      ,@C_FAELCT_FIBOX_RUTA
      ,@C_ANULADO
      ,@C_COD_ESTABLECIMIENTO_ANEXO_SUNAT
      ,@C_MOTIVO_DESCUENTO_GLOBAL
      ,@C_FACTOR_DESCUENTO_GLOBAL
      ,@C_PORCENTAJE_PERCEPCION
      ,@C_OTROS_TRIBUTOS
      ,@C_TIPO_OPERACION
      ,@C_FECHA_VENCIMIENTO
      ,@C_MONTO_ANTICIPADO
      ,@C_MODIFICAR_BOLETA
      ,@C_UBL_ENVIO
      ,@C_TOTAL_RECARGO_CONSUMO_P
      ,@C_TOTAL_RECARGO_CONSUMO_I
      ,@C_CODIGO_PAIS_EXPORTACION
      ,@C_COD_SUNAT_PAGO_DETRACC
      ,@C_TOTAL_ICBPER
      ,@C_TOTAL_OTROS_CARGOS
      ,@C_TOTAL_DESCUENTOS
      ,@C_RUC_OSE_ENVIO
      ,@C_VALOR_VENTA
      ,@C_PRECIO_VENTA
      ,@C_BASE_DESCUENTO_GLOBALES
      ,@C_BASE_DESCUENTO_ANTICIPO
      ,@C_MOTIVO_DESCUENTO_ANTICIPO
      ,@C_FACTOR_DESCUENTO_ANTICIPO
      ,@C_MONTO_DESCUENTOS_ANTICIPO
      ,@C_EXISTE_GRAVADA
      ,@C_EXISTE_INAFECTA
      ,@C_EXISTE_EXONERADA
      ,@C_EXISTE_EXPORTACION
      ,@C_EXISTE_GRATUITA
      ,@C_TIPO_FORMA_PAGO
      ,@C_MONTO_PENDIENTE_PAGO

while @@fetch_status = 0
begin
    insert into [dbo].[SMR_T_FACTURA_BOLETA_ELECTRONICA_INFO]
    (
        [C_RUCE]
           ,[C_ID]
           ,[C_FEC_ED]
           ,[C_TIP_DOC_EMISOR]
           ,[C_APAMNO_RAZON_SOCIAL_EMISOR]
           ,[C_UBIGEO_EMISOR]
           ,[C_DIRECCION_EMISOR]
           ,[C_URBANIZACION_EMISOR]
           ,[C_DEPARTAMENTO_EMISOR]
           ,[C_PROVINCIA_EMISOR]
           ,[C_DISTRITO_EMISOR]
           ,[C_CODIGO_PAIS_EMISOR]
           ,[C_NOMBRE_COMERCIAL_EMISOR]
           ,[C_TIP_DOC]
           ,[C_NRO_SERIE]
           ,[C_NRO_DOC]
           ,[C_NRO_DOC_ADQUIRIENTE]
           ,[C_TIP_DOC_ADQUIRIENTE]
           ,[C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE]
           ,[C_MONEDA]
           ,[C_TOTAL_OPERACIONES_GRAV]
           ,[C_TOTAL_OPERACIONES_INF]
           ,[C_TOTAL_OPERACIONES_EXONERADAS]
           ,[C_TOTAL_OPERACIONES_EXPORTACION]
           ,[C_MONTO_TOTAL_OPERACIONES_GRAT]
           ,[C_MONTO_DESCUENTOS_GLOBALES]
           ,[C_MONTO_TOTAL_IGV]
           ,[C_MONTO_PAGAR]
           ,[C_MONTO_PERCEPCION]
           ,[C_MONTO_TOTAL_PERCEP]
           ,[C_LEYENDA]
           ,[C_CD_CRT_FACE]
           ,[C_FEC_CREA_FACE]
           ,[C_NOMBRE_ARCHIVO]
           ,[C_FECHA_ENVIO]
           ,[C_CODIGO_RESPUESTA]
           ,[C_DESCRIP_RESPUESTA]
           ,[C_NOMBRE_ARCHIVO_RESPUESTA]
           ,[C_ERROR_MSJ_ENVIO_CORREO]
           ,[C_COMUNICACION_BAJA]
           ,[C_NOMBRE_ARCHIVO_PDF]
           ,[C_CODIGOHASH]
           ,[C_CORREO_CLIENTE]
           ,[C_MONTO_DETRACC]
           ,[C_PORCENTAJE_DETRACC]
           ,[C_BB_SS_SUJETO_A_DETRACC]
           ,[C_NUMERO_CTA_BANCO_NACION_DETRACC]
           ,[C_RECUR_HIDRO_MATR_EMBAR_DETRACC]
           ,[C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC]
           ,[C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC]
           ,[C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC]
           ,[C_MONTO_TOTAL_ISC]
           ,[C_UBIGEO_ENTREGA]
           ,[C_DIRECCION_ENTREGA]
           ,[C_URBANIZACION_ENTREGA]
           ,[C_DEPARTAMENTO_ENTREGA]
           ,[C_PROVINCIA_ENTREGA]
           ,[C_DISTRITO_ENTREGA]
           ,[C_CODIGO_PAIS_ENTREGA]
           ,[C_TIP_DOC_TRANSPORTISTA]
           ,[C_NRO_DOC_TRANSPORTISTA]
           ,[C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA]
           ,[C_NRO_DOC_CHOFER]
           ,[C_PLACA]
           ,[C_CODIGO_AUTORIZACION]
           ,[C_MARCA]
           ,[C_MODALIDAD_TRASLADO]
           ,[C_PESO_TOTAL]
           ,[C_UNIDAD_MEDIDA_PESO]
           ,[C_VENTA_EMISOR_ITINERANTE]
           ,[C_ANTICIPO]
           ,[C_MONTO_TOTAL_ANTICIPO]
           ,[C_MONEDA_MONTO_TOTAL_ANTICIPO]
           ,[C_ORDEN_COMPRA]
           ,[C_TIP_DOC_MODF]
           ,[C_SERIE_DOC_MODF]
           ,[C_NRO_DOC_MODF]
           ,[C_COD_TIP_NOTA]
           ,[C_DESCRIP_TIP_NOTA]
           ,[C_NRO_SERIE_GUIA_REL]
           ,[C_NRO_DOCUMENTO_GUIA_REL]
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
           ,[C_ES_EXTERNO]
           ,[C_SERVIDOR_SUNAT]
           ,[C_CD_REGIMEN_PERCEP]
           ,[C_INDICADOR_PERCEP]
           ,[C_BASE_IMPONIBLE_PERCEP]
           ,[C_FEC_ENVIO_CORREO]
           ,[C_USU_ENVIO_CORREO]
           ,[C_CORREOS_ENVIO_CORREO]
           ,[C_FAELCT_FIBOX]
           ,[C_FAELCT_FIBOX_RUTA]
           ,[C_ANULADO]
           ,[C_COD_ESTABLECIMIENTO_ANEXO_SUNAT]
           ,[C_MOTIVO_DESCUENTO_GLOBAL]
           ,[C_FACTOR_DESCUENTO_GLOBAL]
           ,[C_PORCENTAJE_PERCEPCION]
           ,[C_OTROS_TRIBUTOS]
           ,[C_TIPO_OPERACION]
           ,[C_FECHA_VENCIMIENTO]
           ,[C_MONTO_ANTICIPADO]
           ,[C_MODIFICAR_BOLETA]
           ,[C_UBL_ENVIO]
           ,[C_TOTAL_RECARGO_CONSUMO_P]
           ,[C_TOTAL_RECARGO_CONSUMO_I]
           ,[C_CODIGO_PAIS_EXPORTACION]
           ,[C_COD_SUNAT_PAGO_DETRACC]
           ,[C_TOTAL_ICBPER]
           ,[C_TOTAL_OTROS_CARGOS]
           ,[C_TOTAL_DESCUENTOS]
           ,[C_RUC_OSE_ENVIO]
           ,[C_VALOR_VENTA]
           ,[C_PRECIO_VENTA]
           ,[C_BASE_DESCUENTO_GLOBALES]
           ,[C_BASE_DESCUENTO_ANTICIPO]
           ,[C_MOTIVO_DESCUENTO_ANTICIPO]
           ,[C_FACTOR_DESCUENTO_ANTICIPO]
           ,[C_MONTO_DESCUENTOS_ANTICIPO]
           ,[C_EXISTE_GRAVADA]
           ,[C_EXISTE_INAFECTA]
           ,[C_EXISTE_EXONERADA]
           ,[C_EXISTE_EXPORTACION]
           ,[C_EXISTE_GRATUITA]
           ,[C_TIPO_FORMA_PAGO]
           ,[C_MONTO_PENDIENTE_PAGO]
    )
    values
    (
        @C_RUCE
      ,@C_ID
      ,@C_FEC_ED
      ,@C_TIP_DOC_EMISOR
      ,@C_APAMNO_RAZON_SOCIAL_EMISOR
      ,@C_UBIGEO_EMISOR
      ,@C_DIRECCION_EMISOR
      ,@C_URBANIZACION_EMISOR
      ,@C_DEPARTAMENTO_EMISOR
      ,@C_PROVINCIA_EMISOR
      ,@C_DISTRITO_EMISOR
      ,@C_CODIGO_PAIS_EMISOR
      ,@C_NOMBRE_COMERCIAL_EMISOR
      ,@C_TIP_DOC
      ,@C_NRO_SERIE
      ,@C_NRO_DOC
      ,@C_NRO_DOC_ADQUIRIENTE
      ,@C_TIP_DOC_ADQUIRIENTE
      ,@C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE
      ,@C_MONEDA
      ,@C_TOTAL_OPERACIONES_GRAV
      ,@C_TOTAL_OPERACIONES_INF
      ,@C_TOTAL_OPERACIONES_EXONERADAS
      ,@C_TOTAL_OPERACIONES_EXPORTACION
      ,@C_MONTO_TOTAL_OPERACIONES_GRAT
      ,@C_MONTO_DESCUENTOS_GLOBALES
      ,@C_MONTO_TOTAL_IGV
      ,@C_MONTO_PAGAR
      ,@C_MONTO_PERCEPCION
      ,@C_MONTO_TOTAL_PERCEP
      ,@C_LEYENDA
      ,@C_CD_CRT_FACE
      ,@C_FEC_CREA_FACE
      ,@C_NOMBRE_ARCHIVO
      ,@C_FECHA_ENVIO
      ,@C_CODIGO_RESPUESTA
      ,@C_DESCRIP_RESPUESTA
      ,@C_NOMBRE_ARCHIVO_RESPUESTA
      ,@C_ERROR_MSJ_ENVIO_CORREO
      ,@C_COMUNICACION_BAJA
      ,@C_NOMBRE_ARCHIVO_PDF
      ,@C_CODIGOHASH
      ,@C_CORREO_CLIENTE
      ,@C_MONTO_DETRACC
      ,@C_PORCENTAJE_DETRACC
      ,@C_BB_SS_SUJETO_A_DETRACC
      ,@C_NUMERO_CTA_BANCO_NACION_DETRACC
      ,@C_RECUR_HIDRO_MATR_EMBAR_DETRACC
      ,@C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC
      ,@C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC
      ,@C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC
      ,@C_MONTO_TOTAL_ISC
      ,@C_UBIGEO_ENTREGA
      ,@C_DIRECCION_ENTREGA
      ,@C_URBANIZACION_ENTREGA
      ,@C_DEPARTAMENTO_ENTREGA
      ,@C_PROVINCIA_ENTREGA
      ,@C_DISTRITO_ENTREGA
      ,@C_CODIGO_PAIS_ENTREGA
      ,@C_TIP_DOC_TRANSPORTISTA
      ,@C_NRO_DOC_TRANSPORTISTA
      ,@C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA
      ,@C_NRO_DOC_CHOFER
      ,@C_PLACA
      ,@C_CODIGO_AUTORIZACION
      ,@C_MARCA
      ,@C_MODALIDAD_TRASLADO
      ,@C_PESO_TOTAL
      ,@C_UNIDAD_MEDIDA_PESO
      ,@C_VENTA_EMISOR_ITINERANTE
      ,@C_ANTICIPO
      ,@C_MONTO_TOTAL_ANTICIPO
      ,@C_MONEDA_MONTO_TOTAL_ANTICIPO
      ,@C_ORDEN_COMPRA
      ,@C_TIP_DOC_MODF
      ,@C_SERIE_DOC_MODF
      ,@C_NRO_DOC_MODF
      ,@C_COD_TIP_NOTA
      ,@C_DESCRIP_TIP_NOTA
      ,@C_NRO_SERIE_GUIA_REL
      ,@C_NRO_DOCUMENTO_GUIA_REL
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
      ,@C_ES_EXTERNO
      ,@C_SERVIDOR_SUNAT
      ,@C_CD_REGIMEN_PERCEP
      ,@C_INDICADOR_PERCEP
      ,@C_BASE_IMPONIBLE_PERCEP
      ,@C_FEC_ENVIO_CORREO
      ,@C_USU_ENVIO_CORREO
      ,@C_CORREOS_ENVIO_CORREO
      ,@C_FAELCT_FIBOX
      ,@C_FAELCT_FIBOX_RUTA
      ,@C_ANULADO
      ,@C_COD_ESTABLECIMIENTO_ANEXO_SUNAT
      ,@C_MOTIVO_DESCUENTO_GLOBAL
      ,@C_FACTOR_DESCUENTO_GLOBAL
      ,@C_PORCENTAJE_PERCEPCION
      ,@C_OTROS_TRIBUTOS
      ,@C_TIPO_OPERACION
      ,@C_FECHA_VENCIMIENTO
      ,@C_MONTO_ANTICIPADO
      ,@C_MODIFICAR_BOLETA
      ,@C_UBL_ENVIO
      ,@C_TOTAL_RECARGO_CONSUMO_P
      ,@C_TOTAL_RECARGO_CONSUMO_I
      ,@C_CODIGO_PAIS_EXPORTACION
      ,@C_COD_SUNAT_PAGO_DETRACC
      ,@C_TOTAL_ICBPER
      ,@C_TOTAL_OTROS_CARGOS
      ,@C_TOTAL_DESCUENTOS
      ,@C_RUC_OSE_ENVIO
      ,@C_VALOR_VENTA
      ,@C_PRECIO_VENTA
      ,@C_BASE_DESCUENTO_GLOBALES
      ,@C_BASE_DESCUENTO_ANTICIPO
      ,@C_MOTIVO_DESCUENTO_ANTICIPO
      ,@C_FACTOR_DESCUENTO_ANTICIPO
      ,@C_MONTO_DESCUENTOS_ANTICIPO
      ,@C_EXISTE_GRAVADA
      ,@C_EXISTE_INAFECTA
      ,@C_EXISTE_EXONERADA
      ,@C_EXISTE_EXPORTACION
      ,@C_EXISTE_GRATUITA
      ,@C_TIPO_FORMA_PAGO
      ,@C_MONTO_PENDIENTE_PAGO
    )

    fetch next from cursor_detail into
        @C_RUCE
      ,@C_ID
      ,@C_FEC_ED
      ,@C_TIP_DOC_EMISOR
      ,@C_APAMNO_RAZON_SOCIAL_EMISOR
      ,@C_UBIGEO_EMISOR
      ,@C_DIRECCION_EMISOR
      ,@C_URBANIZACION_EMISOR
      ,@C_DEPARTAMENTO_EMISOR
      ,@C_PROVINCIA_EMISOR
      ,@C_DISTRITO_EMISOR
      ,@C_CODIGO_PAIS_EMISOR
      ,@C_NOMBRE_COMERCIAL_EMISOR
      ,@C_TIP_DOC
      ,@C_NRO_SERIE
      ,@C_NRO_DOC
      ,@C_NRO_DOC_ADQUIRIENTE
      ,@C_TIP_DOC_ADQUIRIENTE
      ,@C_APAMNO_RAZON_SOCIAL_ADQUIRIENTE
      ,@C_MONEDA
      ,@C_TOTAL_OPERACIONES_GRAV
      ,@C_TOTAL_OPERACIONES_INF
      ,@C_TOTAL_OPERACIONES_EXONERADAS
      ,@C_TOTAL_OPERACIONES_EXPORTACION
      ,@C_MONTO_TOTAL_OPERACIONES_GRAT
      ,@C_MONTO_DESCUENTOS_GLOBALES
      ,@C_MONTO_TOTAL_IGV
      ,@C_MONTO_PAGAR
      ,@C_MONTO_PERCEPCION
      ,@C_MONTO_TOTAL_PERCEP
      ,@C_LEYENDA
      ,@C_CD_CRT_FACE
      ,@C_FEC_CREA_FACE
      ,@C_NOMBRE_ARCHIVO
      ,@C_FECHA_ENVIO
      ,@C_CODIGO_RESPUESTA
      ,@C_DESCRIP_RESPUESTA
      ,@C_NOMBRE_ARCHIVO_RESPUESTA
      ,@C_ERROR_MSJ_ENVIO_CORREO
      ,@C_COMUNICACION_BAJA
      ,@C_NOMBRE_ARCHIVO_PDF
      ,@C_CODIGOHASH
      ,@C_CORREO_CLIENTE
      ,@C_MONTO_DETRACC
      ,@C_PORCENTAJE_DETRACC
      ,@C_BB_SS_SUJETO_A_DETRACC
      ,@C_NUMERO_CTA_BANCO_NACION_DETRACC
      ,@C_RECUR_HIDRO_MATR_EMBAR_DETRACC
      ,@C_RECUR_HIDRO_NOMBRE_PROD_SERV_DETRACC
      ,@C_RECUR_HIDRO_LUGAR_DESCARGA_DETRACC
      ,@C_RECUR_HIDRO_FECHA_DESCARGA_DETRACC
      ,@C_MONTO_TOTAL_ISC
      ,@C_UBIGEO_ENTREGA
      ,@C_DIRECCION_ENTREGA
      ,@C_URBANIZACION_ENTREGA
      ,@C_DEPARTAMENTO_ENTREGA
      ,@C_PROVINCIA_ENTREGA
      ,@C_DISTRITO_ENTREGA
      ,@C_CODIGO_PAIS_ENTREGA
      ,@C_TIP_DOC_TRANSPORTISTA
      ,@C_NRO_DOC_TRANSPORTISTA
      ,@C_APAMNO_RAZON_SOCIAL_TRANSPORTISTA
      ,@C_NRO_DOC_CHOFER
      ,@C_PLACA
      ,@C_CODIGO_AUTORIZACION
      ,@C_MARCA
      ,@C_MODALIDAD_TRASLADO
      ,@C_PESO_TOTAL
      ,@C_UNIDAD_MEDIDA_PESO
      ,@C_VENTA_EMISOR_ITINERANTE
      ,@C_ANTICIPO
      ,@C_MONTO_TOTAL_ANTICIPO
      ,@C_MONEDA_MONTO_TOTAL_ANTICIPO
      ,@C_ORDEN_COMPRA
      ,@C_TIP_DOC_MODF
      ,@C_SERIE_DOC_MODF
      ,@C_NRO_DOC_MODF
      ,@C_COD_TIP_NOTA
      ,@C_DESCRIP_TIP_NOTA
      ,@C_NRO_SERIE_GUIA_REL
      ,@C_NRO_DOCUMENTO_GUIA_REL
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
      ,@C_ES_EXTERNO
      ,@C_SERVIDOR_SUNAT
      ,@C_CD_REGIMEN_PERCEP
      ,@C_INDICADOR_PERCEP
      ,@C_BASE_IMPONIBLE_PERCEP
      ,@C_FEC_ENVIO_CORREO
      ,@C_USU_ENVIO_CORREO
      ,@C_CORREOS_ENVIO_CORREO
      ,@C_FAELCT_FIBOX
      ,@C_FAELCT_FIBOX_RUTA
      ,@C_ANULADO
      ,@C_COD_ESTABLECIMIENTO_ANEXO_SUNAT
      ,@C_MOTIVO_DESCUENTO_GLOBAL
      ,@C_FACTOR_DESCUENTO_GLOBAL
      ,@C_PORCENTAJE_PERCEPCION
      ,@C_OTROS_TRIBUTOS
      ,@C_TIPO_OPERACION
      ,@C_FECHA_VENCIMIENTO
      ,@C_MONTO_ANTICIPADO
      ,@C_MODIFICAR_BOLETA
      ,@C_UBL_ENVIO
      ,@C_TOTAL_RECARGO_CONSUMO_P
      ,@C_TOTAL_RECARGO_CONSUMO_I
      ,@C_CODIGO_PAIS_EXPORTACION
      ,@C_COD_SUNAT_PAGO_DETRACC
      ,@C_TOTAL_ICBPER
      ,@C_TOTAL_OTROS_CARGOS
      ,@C_TOTAL_DESCUENTOS
      ,@C_RUC_OSE_ENVIO
      ,@C_VALOR_VENTA
      ,@C_PRECIO_VENTA
      ,@C_BASE_DESCUENTO_GLOBALES
      ,@C_BASE_DESCUENTO_ANTICIPO
      ,@C_MOTIVO_DESCUENTO_ANTICIPO
      ,@C_FACTOR_DESCUENTO_ANTICIPO
      ,@C_MONTO_DESCUENTOS_ANTICIPO
      ,@C_EXISTE_GRAVADA
      ,@C_EXISTE_INAFECTA
      ,@C_EXISTE_EXONERADA
      ,@C_EXISTE_EXPORTACION
      ,@C_EXISTE_GRATUITA
      ,@C_TIPO_FORMA_PAGO
      ,@C_MONTO_PENDIENTE_PAGO
end

close cursor_detail
deallocate cursor_detail`