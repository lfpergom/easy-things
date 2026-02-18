## Heat Maps of the Municipal Marginalization Index 2020

# Overview

This R script generates heat maps (choropleth maps) of the Normalized Marginalization Index (IMN 2020) at the municipal level for Mexico. The code produces a general map of the Mexican Republic and individual maps for each of the 32 federal entities, using official marginalization data and municipal shapefiles.

## Code Structure
The script is organized into the following sections:

- Loading required libraries
- Initial configuration and folder creation
- Loading and standardization of marginalization data
- Loading and preparation of municipal shapefile
- Data merging with municipal geometry
- Creation of the general Mexico map
- Generation of maps by federal entity
- Preparation of files for Power BI

## Requirements
Required R Libraries

library(sf)
library(tidyverse)
library(ggplot2)
library(RColorBrewer)
library(readxl)
library(scales)
library(writexl)

## Input Data
The script requires two data sources:

- 2020 Municipal Marginalization Database. Format: Excel or CSV
  Required variables: CVE_ENT, CVE_MUN, NOM_ENT, NOM_MUN, IMN_2020, GM_2020, and indicator variables

- Mexico Municipalities Shapefile. Format: Shapefile (.shp)
  Download location: https://www.inegi.org.mx/temas/mg/#descargas
  Geo-statistical framework 2025 -> mg-integrated -> 00mun.shp (+ complementary files).
  Also use 00ent.shp for outlines.

## Data Processing
Key Standardization
The script performs the following transformations to ensure correct data merging:

- CVE_ENT: standardized to 2 digits with leading zeros
- CVE_MUN: standardized to 5 digits with leading zeros

In the shapefile, if CVE_MUN comes as 3 digits, it is concatenated with CVE_ENT to form the complete 5-digit key.

## Data Merging

Marginalization data is merged with municipal geometry using the 5-digit CVE_MUN key, which is the official INEGI identifier.

## Generated Outputs
- Maps
The script generates two types of maps in PNG format:

- General Mexico Map
  File: mapa_marginacion_mexico.png
  Description: Heat map of the entire country with municipalities colored according to IMN_2020

- Maps by Federal Entity
  Files: mapa_STATE_NAME.png
  Description: 32 individual maps, one for each state

- Power BI File
  The script generates an Excel file with a star schema structure to facilitate analysis in Power BI:
  File: PowerBI_Marginacion_2020.xlsx

  The file contains the following sheets:

	Sheet		  Description				Primary Key
	Hechos		  Numerical data by municipality	CVE_MUN, PERIODO
	Dim_Entidad	  Entity catalog			CVE_ENT
	Dim_Municipio	  Municipality catalog			CVE_MUN
	Dim_Grado	  Marginalization classification	GM_2020
	Dim_Tiempo	  Time periods				PERIODO
	Dim_Indicadores	  Indicator metadata			INDICADOR_ID

 # Technical Map Specifications

  Color Scale
  Palette: RdYlGn (Red-Yellow-Green) inverted

  Red: Higher marginalization
  Green: Lower marginalization
  Na.value: gray80 for municipalities without data

  Dimensions
  General map: 12 x 8 inches, 300 dpi
  State maps: 8 x 6 inches, 300 dpi

  Visual Elements
  - Municipalities: fill color according to IMN_2020, white borders
  - State outlines: gray line of 0.3 mm
  - Legend: right position
  - Title and subtitle: centered

   Note: Small States Handling
   The script includes a special function for states with small surface areas such as Colima, Tlaxcala, and Aguascalientes. These states receive a larger amplification factor to ensure proper visualization.

## Script Usage
1. Verify that the input file paths are correct
2. Adjust column names according to the specific shapefile
3. Run the complete script in R
4. Check the output folders to verify the generated maps
5. Import the Power BI file for additional analysis

## Additional Notes
The script automatically creates the necessary folders if they do not exist. It is recommended to verify character encoding if municipality names present issues.
For years other than 2020, modify the PERIODO variable in the Power BI preparation section.