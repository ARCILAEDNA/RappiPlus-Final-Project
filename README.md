# RappiPlus-Final-Project
 End-to-end analysis covering data quality, KPIs, funnel, cohorts, and A/B testing
 
[![Open In Colab](https://google.com)](https://colab.research.google.com/drive/1KevN2Vu9pLvNDD56HfU-QtzLd1bV2Wmj)

# RappiPlus: de datos a decisiones de negocio

Análisis de ventas, rentabilidad, conversión y retención del servicio RappiPlus, desarrollado con Python, SQL y Power BI.

## Python: limpieza y análisis

Con pandas revisé nulos, duplicados, fechas, valores negativos y categorías; los pedidos pasaron de 25.100 a 24.896 registros. Calculé los KPIs del negocio, exploré valores atípicos con seaborn y evalué un cambio en la interfaz del checkout con una prueba z de proporciones.

## SQL: funnel y cohortes

Con consultas sobre PostgreSQL conté los usuarios únicos por etapa del funnel. Con CTEs, `DATE_TRUNC` y `COUNT(DISTINCT CASE ...)` calculé la retención por cohorte mensual, contando los usuarios activos en cada semana o en una posterior.

## Power BI: dashboards

Construí un Overview Ejecutivo y un Detalle de pedidos y productos, con filtros por fecha, categoría, país y tipo de pedido (Atípico/Normal).
<img width="1541" height="912" alt="Captura de pantalla 2026-12-16 141058" src="https://github.com/user-attachments/assets/3697f6d1-e567-4f51-a1fe-9aacede5458d" />

<img width="1542" height="911" alt="Captura de pantalla 2026-12-16 141129" src="https://github.com/user-attachments/assets/96610155-6825-4784-be92-c6b8dd5da4bf" />


## Medidas DAX
- Cantidad_Promedio = AVERAGE(orders_clean[cantidad])
- Costo_Total = 
SUMX(
    orders_clean,
    orders_clean[cantidad] * RELATED(catalog_clean[costo_unitario])
  )
- Ingresos_YTD = TOTALYTD([Revenue_Total], Dim_fecha[Date])
- Margen_Bruto = DIVIDE([Utilidad_Bruta], [Revenue_Total])
- Profit_Total = [Revenue_total] - [Costo_Total] - [Gasto_Marketing]
- Profit_YTD = TOTALYTD([Profit_Total], Dim_fecha[Date])

## Resultados principales

Los ingresos fueron 51.948.363,19, con un profit de 5.954.131,12 (margen de 11,5 %). La conversión final fue de 80,04 % y la mayor pérdida ocurrió antes de agregar la información de pago. La retención en la semana 3 estuvo entre 63 % y 65 %. El cambio de interfaz no mostró una diferencia significativa (p = 0,416).

## Nota sobre valores atípicos

Se conservaron 10 pedidos de 10.000 o 20.000 unidades, que representan cerca del 82 % de los ingresos. Sin ellos, los ingresos serían 9.603.663,19 y el margen 59,5 %.
