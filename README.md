# Rosales-Alarcon-Alexis-Proyecto-12-Cadenas_de_Markov-para-Analisis-de-Sobrevivencia-y-Quejas
Análisis agregado de salud (2018–2026) con SUSALUD (C1 y F), SINADEF e INEI ENDES 2025 mediante matriz fundamental, correlaciones departamentales y Cadenas de Markov Absorbentes en Python (Databricks).
# Modelamiento Estocastico y Analisis Epidemiologico Agregado del Sistema de Salud Peruano (2018-2026)

## Descripcion del Proyecto

Este proyecto implementa un pipeline de Ingenieria de Datos, Estadistica Descriptiva Multifuente y Modelamiento Estocastico mediante Cadenas de Markov Absorbentes sobre los registros abiertos de salud publica del Peru en la ventana temporal 2018-2026.

El estudio consolida registros institucionales y poblacionales en un entorno de Databricks para analizar la dinamica de atencion en emergencias, la incidencia de eventos sanitarios, la mortalidad registrada y el contexto sociodemografico nacional.

Alcance Metodologico: La integracion de fuentes se realiza estrictamente a nivel agregado poblacional y territorial (Ano x Departamento e IPRESS). No se efectua cruce individual de personas ni inferencia de trayectorias clinicas individuales; los microdatos de la encuesta ENDES 2025 se incorporan exclusivamente como contexto poblacional y muestral.

---

## Fuentes de Datos Integradas

El pipeline procesa de forma automatizada multiples archivos heterogeneos (.CSV con distintos delimitadores y codificaciones y archivos .SAV de SPSS):

| Fuente | Archivo(s) | Ventana | Volumen Procesado | Descripcion |
| :--- | :--- | :---: | :---: | :--- |
| SUSALUD - Consulta C1 | CONSULTA C1 EMERGENCIA [2018-2026].CSV (9 archivos) | 2018-2026 | 1,951,554 filas validas (124.9M atenciones) | Registro agregado de atenciones y atendidos en servicios de emergencia por IPRESS, sexo, edad y departamento. |
| SUSALUD - Consulta F | CONSULTA F EVENTOS [2018-2026].CSV (9 archivos) | 2018-2026 | 2,627,953 filas validas (94.2M eventos) | Vigilancia y reporte agregado de eventos de salud publica (TBC MDR/XDR, controles prenatales, inmunizaciones, defunciones, etc.). |
| MINSA - SINADEF | fallecidos_sinadef.csv | 2018-2026 | 1,011,208 fallecidos agregados | Registro nacional de defunciones procesado por bloques (chunks) estratificado por ano, sexo, grupo etario, etnia y departamento. |
| INEI - ENDES 2025 | CSALUD01_2025.sav | 2025 | 33,569 encuestados (3,252 conglomerados) | Modulo de salud de la Encuesta Demografica y de Salud Familiar (cuestionario personas de 15 anos a mas). |

---

## Descarga de Datasets

Los archivos de trabajo estan empaquetados en tres archivos .zip (reemplaza TU_LINK_AQUI por tu enlace de descarga o ruta del repositorio):

1. Consultas C1 Emergencia 2018-2026_2.zip (17.95 MB comprimido / 230.23 MB descomprimido)[cite: 11]:
   - Enlace: TU_LINK_AQUI/Consultas%20C1%20Emergencia%202018-2026_2.zip
   - Incluye: CONSULTA C1 EMERGENCIA 2018.CSV a CONSULTA C1 EMERGENCIA 2026.CSV (9 archivos)[cite: 11].

2. Consulta F Eventos 2018-2026_2.zip (21.17 MB comprimido / 429.16 MB descomprimido)[cite: 10]:
   - Enlace: TU_LINK_AQUI/Consulta%20F%20Eventos%202018-2026_2.zip
   - Incluye: CONSULTA F EVENTOS 2018.CSV a CONSULTA F EVENTOS 2026.CSV (9 archivos)[cite: 10].

3. Sinadef Fallecidos y CSalud01 INEI_2.zip (53.01 MB comprimido / 395.37 MB descomprimido)[cite: 9]:
   - Enlace: TU_LINK_AQUI/Sinadef%20Fallecidos%20y%20CSalud01%20INEI_2.zip
   - Incluye: fallecidos_sinadef.csv (383.53 MB) y CSALUD01_2025.sav (11.84 MB)[cite: 9].

---

## Arquitectura del Notebook y Funcionalidades

El codigo esta modularizado en celdas secuenciales dentro de Databricks:

1. Configuracion y Parametros Globales (Celda 1): Definicion de rutas del Workspace (/Workspace/...), ventana temporal (2018-2026) y estilo visual dark_background.
2. Ingesta Resiliente y Utilidades (Celda 2):
  - leer_csv_auto(): Autodeteccion de delimitadores (;, ,, |) y codificacion (utf-8-sig, utf-8, latin-1).
  - resolver_columna() y extraer_anho(): Normalizacion de esquemas variables entre anos.
  - resumen_estadistico_completo(): Calculo de media, mediana, desviacion estandar, varianza muestral, cuartiles (Q1, Q3), rango intercuartilico (RIC) y deteccion de valores atipicos (1.5 x IQR).
3. Validacion Numerica de Markov (Celda 3): Verificacion teorica de la forma canonica por bloques (matriz de transicion entre estados transitorios Q, matriz de transicion hacia estados absorbentes R, bloque nulo y matriz identidad I), computo de la matriz fundamental N = (I - Q)^(-1) con error numerico controlado (menor a 10^-15) y matriz de absorcion B = N x R.
4. Consolidacion y Estratificacion SUSALUD (Celdas 4-6): Procesamiento de los 18 archivos CSV de Consulta C1 y Consulta F, analisis por sexo, evolucion anual y ranking departamental.
5. Procesamiento Big Data por Chunks (Celda 7): Lectura optimizada en bloques (chunksize=150,000) para fallecidos_sinadef.csv (>380 MB) evitando desbordamiento de memoria.
6. Lectura de Microdatos SPSS (Celda 8): Instalacion dinamica de pyreadstat y extraccion de variables sociodemograficas (QS23, QS24, QS26) y conglomerados (QHCLUSTER) de ENDES 2025.
7. Panel Integrado y Analisis Multivariado (Celda 9): Union externa (outer merge) por (Ano, Departamento), calculo de tasas por cada 1,000 atenciones C1, Matriz de Covarianza y Matriz de Correlacion Lineal de Pearson.
8. Distribuciones Empiricas y Escenarios Estocasticos (Celdas 10-11): Graficos de Funcion de Distribucion Acumulada Empirica (CDF) en escala log1p y simulacion de 3 escenarios markovianos agregados (Base, Mayor Presion Critica y Mejora Resolutiva).

---

## Resultados Principales

### 1. Correlacion en el Panel Agregado (Ano x Departamento, 2018-2026)
- Atenciones C1 vs. Fallecimientos en Servicios (Consulta F): Correlacion positiva fuerte (r = 0.8354).
- Fallecimientos en Servicios (Consulta F) vs. SINADEF: Correlacion positiva moderada-alta (r = 0.5629).
- Atenciones C1 vs. SINADEF: Correlacion positiva moderada (r = 0.4463).

### 2. Comparativa de Escenarios Markovianos Absorbentes
A partir de los indicadores empiricos agregados (8.09 fallecidos SINADEF por cada 1,000 atenciones C1 y 754.10 eventos F por cada 1,000 atenciones C1), se calibraron las transiciones entre estados transitorios (T1: Ingreso Agregado, T2: Seguimiento Agregado) y absorbentes (A1: Resolucion Agregada, A2: Estado Critico Modelado):

| Escenario | E[T1 \| T1] | E[T2 \| T1] | E[T2 \| T2] | Tiempo Total Esperado (T1) | Prob. Resolucion A1 (%) | Prob. Critica A2 (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Escenario Base Agregado | 1.1111 | 0.9524 | 1.4286 | 2.0635 pasos | 81.69% | 18.31% |
| 2. Mayor Presion Critica (T2) | 1.1111 | 1.0256 | 1.5385 | 2.1368 pasos | 75.68% | 24.32% |
| 3. Mejora Resolutiva (T2) | 1.1111 | 0.8889 | 1.3333 | 2.0000 pasos | 85.70% | 14.30% |

---

## Requisitos y Ejecucion

### Dependencias
pip install numpy pandas scipy matplotlib pyreadstat

### Estructura de Directorios Esperada (Databricks Workspace)
/Workspace/
  CONSULTA C1/
    CONSULTA C1 EMERGENCIA [2018-2026].CSV
  CONSULTA F/
    CONSULTA F EVENTOS [2018-2026].CSV
  SINADEF/
    fallecidos_sinadef.csv
  INEI/
    CSALUD01_2025.sav

### Pasos para ejecutar
1. Sube los datasets a las rutas indicadas dentro de tu Workspace de Databricks (o ajusta las variables DIR_C1, DIR_F, DIR_SINADEF y DIR_INEI en la Celda 1).
2. Importa el notebook .ipynb en Databricks.
3. Ejecuta las celdas secuencialmente (Run All). La Celda 8 instal
