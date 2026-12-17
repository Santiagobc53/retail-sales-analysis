
# Retail Sales Analysis

Proyecto integral de análisis de datos aplicado al sector retail, orientado a evaluar el desempeño comercial, la rentabilidad bruta y la calidad de los datos mediante Excel, Power Query, SQL, BigQuery, Python y Power BI.

**Estado del proyecto:** En desarrollo — etapa de Excel y Power Query completada.

## 1. Objetivos

- Explorar, validar, limpiar y transformar un conjunto de datos de ventas.
- Construir indicadores clave de desempeño (KPIs).
- Analizar la evolución mensual de las ventas y la utilidad bruta.
- Identificar las categorías de productos con mayor y menor rentabilidad bruta.
- Evaluar el desempeño de las diferentes modalidades de venta.
- Generar conclusiones y recomendaciones que apoyen la toma de decisiones.
- Integrar progresivamente diferentes herramientas de análisis de datos.

## 2. Fuente de datos

El conjunto de datos proviene de Mendeley Data y corresponde a una muestra estratificada de operaciones comerciales del sector retail.

| Característica | Detalle |
|---|---|
| Dataset | Retail Transactions and Stocks Data |
| Autor | Jimmy Smith |
| Publicación | 27 de abril de 2026 |
| Versión | 1 |
| Licencia | CC BY 4.0 |
| Archivo utilizado | retail_sales_ml_apl.csv |
| Registros | 125.751 |
| Columnas originales | 17 |
| Período analizado | 01/06/2025 – 24/04/2026 |
| Tiendas | 40 |
| Referencias de productos (SKU) | 2.326 |
| Proveedores | 30 |
| Divisiones | 3 |
| Categorías | 27 |
| Subcategorías | 51 |

- [Dataset original](https://data.mendeley.com/datasets/27x8mjm8k4/1)
- [DOI: 10.17632/27x8mjm8k4.1](https://doi.org/10.17632/27x8mjm8k4.1)

## 3. Herramientas y etapas del proyecto

| Herramienta | Aplicación | Estado |
|---|---|---|
| Excel | Indicadores, análisis y visualización | Completado |
| Power Query | Exploración, limpieza y transformación | Completado |
| SQL y BigQuery | Consultas y validación de resultados | Pendiente |
| Python y Pandas | Análisis exploratorio y procesamiento | Pendiente |
| Power BI | Dashboard interactivo | Pendiente |

## 4. Exploración y calidad de los datos

Se realizó un perfilado sobre la totalidad del conjunto de datos, evitando limitar la exploración a las primeras 1.000 filas.

El proceso incluyó:

- Revisión de tipos de datos, valores nulos, errores y distribuciones.
- Identificación de valores distintos y únicos.
- Exploración de variables categóricas y numéricas.
- Validación del rango temporal y la jerarquía de productos.
- Identificación de valores negativos, ceros y registros atípicos.
- Comprobación de duplicados exactos sobre las columnas conservadas.

### Principales hallazgos de calidad

| Hallazgo | Resultado |
|---|---|
| Registros sin devolución | 118.260 |
| Registros con devolución | 7.491 |
| Registros con ventas iguales a cero | 9 |
| Registros con cantidad y costo iguales a cero | 2 |
| Reason of Return | 100 % vacío |
| Sales Channel | Un único valor: Channel Alpha |
| Duplicados exactos en columnas conservadas | 0 |

Se verificó la consistencia entre `Is Return` y los signos de `Qty Sold`, `Sales Amount` y `Cogs`. Los registros de devolución presentaron valores negativos, mientras que los registros sin devolución presentaron valores no negativos.

También se identificaron siete registros con cantidades positivas, ventas iguales a cero y costos positivos, los cuales generan pérdidas brutas.

Estos registros se conservaron debido a que no existe información suficiente para clasificarlos como errores.

![Perfilado de datos](images/01_data_profiling.png)

## 5. Limpieza y transformación con Power Query

### Limpieza

- Validación y asignación de tipos de datos.
- Conservación de identificadores de productos y tiendas como texto.
- Eliminación de `Reason of Return` por ausencia total de información.
- Eliminación de `Sales Channel` por no aportar variabilidad al análisis actual.
- Verificación de duplicados exactos.
- Conservación de devoluciones y registros atípicos.
- Eliminación de filtros y ordenamientos temporales utilizados durante la exploración.

No se eliminaron registros durante el proceso.

### Transformación

Se crearon seis columnas adicionales mediante funciones de fecha y expresiones en lenguaje M.

| Columna | Descripción |
|---|---|
| Gross Profit | Utilidad bruta: Sales Amount - Cogs |
| Gross Profit Margin | Utilidad bruta / Ventas netas |
| Year | Año de la operación |
| Month Number | Número del mes |
| Month Name | Nombre del mes |
| Year Month | Período en formato YYYY-MM |

Para evitar errores de división por cero, se utilizó la siguiente expresión:

```powerquery
if [Sales Amount] = 0
then null
else [Gross Profit] / [Sales Amount]
```

Esta transformación generó nueve valores nulos intencionales en `Gross Profit Margin`, correspondientes a registros sin ventas.

Durante la validación también se identificaron márgenes individuales extremos, entre -340,88 % y 96,43 %. Se investigaron los registros asociados al margen mínimo y se conservaron al no contar con evidencia suficiente para eliminarlos.

![Transformación financiera](images/02_financial_transformation.png)

### Resultado de la transformación

| Indicador | Antes | Después |
|---|---:|---:|
| Registros | 125.751 | 125.751 |
| Columnas | 17 | 21 |
| Columnas eliminadas | — | 2 |
| Columnas creadas | — | 6 |

![Resultado de Power Query](images/03_power_query_final.png)

## 6. Indicadores clave de desempeño (KPIs)

Se construyeron seis indicadores mediante funciones y fórmulas de Excel sobre los datos transformados.

| Indicador | Resultado |
|---|---:|
| Net Sales | 104.821.102.500 |
| Total COGS | 58.477.510.999 |
| Gross Profit | 46.343.591.501 |
| Gross Profit Margin | 44,21 % |
| Total Transactions | 131.120 |
| Return Record Rate | 5,96 % |

### Criterios de cálculo

- **Net Sales:** suma de Sales Amount, incluyendo devoluciones.
- **Total COGS:** suma del costo de los productos vendidos.
- **Gross Profit:** ventas netas menos costos.
- **Gross Profit Margin:** utilidad bruta total dividida entre ventas netas totales.
- **Total Transactions:** suma de Number of Transactions.
- **Return Record Rate:** proporción de registros con Is Return = 1.

El margen bruto global se calculó mediante la relación entre los totales, no mediante el promedio ni la suma de los márgenes individuales.

Se diferenció el número de registros (125.751) del total de transacciones (131.120), debido a que un registro puede representar más de una transacción.

![Indicadores de negocio](images/04_excel_kpis.png)

## 7. Análisis exploratorio en Excel

Se utilizaron tablas dinámicas, funciones de agregación, fórmulas, ordenamientos, formato condicional y gráficos para analizar tres dimensiones del negocio.

### 7.1. Análisis mensual

Se evaluaron las ventas netas, la utilidad bruta y el margen bruto por período mensual.

| Hallazgo | Resultado |
|---|---|
| Mes con mayores ventas | Diciembre de 2025 |
| Mayores ventas mensuales | 17.855.349.500 |
| Mayor utilidad bruta mensual | 7.963.519.000 |
| Mes con mayor margen bruto | Junio de 2025 |
| Mayor margen bruto mensual | 47,12 % |
| Mes con menor margen bruto | Enero de 2026 |
| Menor margen bruto mensual | 40,45 % |

Diciembre presentó el mayor desempeño en términos de ventas y utilidad bruta, mientras que junio presentó la mayor rentabilidad bruta relativa.

![Análisis mensual](images/05_excel_monthly_analysis.png)

![Evolución mensual de ventas y utilidad bruta](images/08_excel_monthly_chart.png)

### 7.2. Análisis por categoría de producto

Se analizaron 27 categorías mediante sus ventas netas, utilidad bruta y margen bruto.

| Hallazgo | Categoría | Resultado |
|---|---|---:|
| Mayores ventas | Scholar Footwear Retro Legend | 19.209.585.600 |
| Mayor utilidad bruta | Scholar Footwear Trailblazer | 9.277.153.700 |
| Mayor margen bruto | Scholar Footwear Sandals | 55,86 % |
| Menor margen bruto | Junior Apparel Light Shells | 4,90 % |

Se identificó que las categorías con mayores ventas no necesariamente presentan los mayores márgenes brutos.

También se construyó una visualización de las cinco categorías con mayores ventas netas.

![Análisis por categoría](images/06_excel_category_analysis.png)

![Top 5 categorías por ventas](images/09_excel_category_chart.png)

### 7.3. Análisis por modalidad de venta

Se evaluó el desempeño de las cinco modalidades comerciales presentes en el conjunto de datos.

| Sales Type | Gross Profit | Gross Profit Margin |
|---|---:|---:|
| Full Price | 42.948.867.901 | 48,28 % |
| Promo | 3.504.612.700 | 26,69 % |
| Markdown Tier 1 | 127.511.900 | 7,18 % |
| Markdown Tier 2 | -100.585.300 | -12,96 % |
| Clearance | -136.815.700 | -78,59 % |

Full Price presentó las mayores ventas, utilidad bruta y margen bruto entre las modalidades analizadas.

Clearance y Markdown Tier 2 presentaron pérdidas brutas, lo que indica que sus costos superaron las ventas netas.

![Análisis por modalidad de venta](images/07_excel_sales_type_analysis.png)

![Margen bruto por modalidad de venta](images/10_excel_sales_type_chart.png)

## 8. Conclusiones y recomendaciones de negocio

- El negocio presenta un margen bruto global del 44,21 % durante el período analizado.
- Diciembre de 2025 concentra las mayores ventas y utilidad bruta mensual. Se recomienda investigar los factores comerciales asociados a este comportamiento.
- Junio de 2025 presenta el mayor margen bruto mensual, demostrando que un mayor volumen de ventas no implica necesariamente una mayor rentabilidad relativa.
- Junior Apparel Light Shells presenta un margen bruto del 4,90 %. Se recomienda evaluar sus costos, precios, descuentos y devoluciones.
- Full Price es la modalidad con mejor desempeño financiero bruto.
- Se recomienda investigar las pérdidas asociadas a Clearance y Markdown Tier 2 antes de modificar sus estrategias comerciales, considerando que las liquidaciones podrían responder a objetivos de recuperación de costos o gestión de inventario.
- Se recomienda validar los registros con ventas iguales a cero y costos positivos con la fuente original.

## 9. Limitaciones del análisis

- La moneda y la escala de los valores monetarios no están especificadas en la descripción consultada.
- Las cantidades presentan múltiplos de 10.000. No se modificó su escala sin documentación que justificara el cambio.
- No se dispone de información sobre las razones de las devoluciones.
- El 5,96 % corresponde a registros con devolución, no necesariamente al porcentaje de transacciones o productos devueltos.
- La ausencia de duplicados exactos no garantiza la ausencia de duplicados a nivel de negocio, debido a que no se ha validado un identificador único de transacción.
- Abril de 2026 es un período incompleto, con información hasta el día 24.
- Los indicadores corresponden a utilidad y margen bruto, no a utilidad ni margen neto.
- Las tablas auxiliares utilizadas en los gráficos de categorías y modalidades requieren actualización manual si cambian los datos.
- El análisis es descriptivo y no permite establecer relaciones de causalidad.
- Los resultados corresponden a la muestra disponible y no necesariamente representan la totalidad del negocio.

## 10. Estructura del repositorio

```text
retail-sales-analysis/
├── excel/
│   └── Retail_Sales_Analysis.xlsx
├── images/
│   ├── 01_data_profiling.png
│   ├── 02_financial_transformation.png
│   ├── 03_power_query_final.png
│   ├── 04_excel_kpis.png
│   ├── 05_excel_monthly_analysis.png
│   ├── 06_excel_category_analysis.png
│   ├── 07_excel_sales_type_analysis.png
│   ├── 08_excel_monthly_chart.png
│   ├── 09_excel_category_chart.png
│   └── 10_excel_sales_type_chart.png
└── README.md
```

El archivo de Excel contiene las siguientes hojas:

- `Clean_Data`
- `KPIs`
- `Monthly_Analysis`
- `Category_Analysis`
- `Sales_Type_Analysis`

## 11. Próximas etapas

- [x] Exploración y perfilado de datos.
- [x] Limpieza y transformación con Power Query.
- [x] Construcción de KPIs en Excel.
- [x] Análisis mediante tablas dinámicas.
- [x] Visualización de datos en Excel.
- [x] Conclusiones y recomendaciones de negocio.
- [ ] Análisis y validación con SQL y BigQuery.
- [ ] Análisis exploratorio con Python y Pandas.
- [ ] Desarrollo de un dashboard interactivo en Power BI.
- [ ] Integración y documentación final del proyecto.

El repositorio se actualizará progresivamente conforme se completen las siguientes etapas.

## 12. Licencia y atribución de los datos

Smith, Jimmy (2026). Retail Transactions and Stocks Data. Mendeley Data, V1. DOI: 10.17632/27x8mjm8k4.1.

Los datos originales se encuentran disponibles bajo la licencia [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Este proyecto incorpora modificaciones al conjunto de datos original mediante procesos de limpieza, transformación, creación de variables derivadas, agregación y visualización.

## Autor

**Santiago Barrera**

Tecnólogo Industrial | Analista de Datos Junior

[GitHub](https://github.com/Santiagobc53)
