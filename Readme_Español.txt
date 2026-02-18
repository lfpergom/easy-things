##  Mapas de Calor del Índice de Marginación Municipal 2020
# Descripción General
Este script en R genera mapas de calor (coropléticos) del Índice de Marginación Normalizado (IMN 2020) a nivel municipal para México. El código produce un mapa general de la República Mexicana y mapas individuales para cada una de las 32 entidades federativas, utilizando datos oficiales de marginación y shapefiles de municipios.

## Estructura del Código
El script está organizado en las siguientes secciones:

- Carga de librerías necesarias
- Configuración inicial y creación de carpetas
- Carga y estandarización de datos de marginación
- Carga y preparación del shapefile de municipios
- Unión de datos con geometría municipal
- Creación del mapa general de México
- Generación de mapas por entidad federativa
- Preparación de archivos para Power BI

## Requisitos
Librerías de R necesarias

library(sf)
library(tidyverse)
library(ggplot2)
library(RColorBrewer)
library(readxl)
library(scales)
library(writexl)

## Datos de entrada
El script requiere dos fuentes de datos:

- Base de datos de marginación municipal 2020. Formato: Excel o CSV.
  Variables requeridas: CVE_ENT, CVE_MUN, NOM_ENT, NOM_MUN, IMN_2020, GM_2020, y las variables de indicadores

- Shapefile de municipios de México. Formato: Archivo shapefile (.shp)
- Ubicación para descarga: https://www.inegi.org.mx/temas/mg/#descargas
  marco geoestadístico 2025 -> mg- integrado -> 00mun.shp (+archivos complementarios).
  También se usa 00ent.shp para contornos.

## Procesamiento de Datos
Estandarización de claves
El script realiza las siguientes transformaciones para garantizar una correcta unión de datos:

- CVE_ENT: se estandariza a 2 dígitos con ceros a la izquierda
- CVE_MUN: se estandariza a 5 dígitos con ceros a la izquierda

En el shapefile, si CVE_MUN viene de 3 dígitos, se concatena con CVE_ENT para formar la clave completa de 5 dígitos

## Unión de datos

Los datos de marginación se unen con la geometría municipal mediante la clave CVE_MUN de 5 dígitos, que es el identificador oficial del INEGI.

## Salidas Generadas
- Mapas
  El script genera dos tipos de mapas en formato PNG:

  - Mapa general de México. Archivo: mapa_marginacion_mexico.png
    Descripción: Mapa de calor de todo el país con municipios coloreados según IMN_2020

  - Mapas por entidad federativa. Archivos: mapa_NOMBRE_ESTADO.png
    Descripción: 32 mapas individuales, uno por cada estado

- Archivo para Power BI
  El script genera un archivo Excel con estructura de modelo estrella para facilitar el análisis en Power BI:

  - Archivo: PowerBI_Marginacion_2020.xlsx
    El archivo contiene las siguientes pestañas:

    Pestaña	     Descripción	                Llave primaria
    Hechos	     Datos numéricos por municipio	CVE_MUN, PERIODO
    Dim_Entidad	     Catálogo de entidades	        CVE_ENT
    Dim_Municipio    Catálogo de municipios	        CVE_MUN
    Dim_Grado	     Clasificación de marginación	GM_2020
    Dim_Tiempo	     Periodos de tiempo	                PERIODO
    Dim_Indicadores  Metadatos de indicadores	        INDICADOR_ID

- Especificaciones Técnicas de los Mapas
  Escala de color
  Paleta: RdYlGn (Rojo-Amarillo-Verde) invertida
  Rojo: Mayor marginación
  Verde: Menor marginación
  Na.value: gray80 para municipios sin datos

  Dimensiones
  Mapa general: 12 x 8 pulgadas, 300 dpi
  Mapas estatales: 8 x 6 pulgadas, 300 dpi

## Elementos visuales
Municipios: color de relleno según IMN_2020, bordes blancos
Contornos estatales: línea gris de 0.3 mm
Leyenda: posición derecha
Título y subtítulo centrados

Nota: Manejo de Estados Pequeños
El script incluye una función especial para estados de superficie reducida como Colima, Tlaxcala y Aguascalientes. Estos estados reciben un factor de ampliación mayor para garantizar su correcta visualización.

## Uso del Script

1. Verificar que las rutas de los archivos de entrada sean correctas
2. Ajustar los nombres de columnas según el shapefile específico
3. Ejecutar el script completo en R
4. Revisar las carpetas de salida para verificar los mapas generados
5. Importar el archivo de Power BI para análisis adicionales

## Notas Adicionales

El script crea automáticamente las carpetas necesarias si no existen. Se recomienda verificar la codificación de caracteres si los nombres de municipios presentan problemas.
Para años distintos a 2020, modificar la variable PERIODO en la sección de preparación para Power BI.