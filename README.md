# Coursework: Tree Growth in Hamburg

Coursework at Martin Luther University Halle-Wittenberg.

The project analyses how soil sealing, traffic volume and depth to groundwater affect the growth of street trees in Hamburg. The street tree register is joined spatially with the environmental data, and the average annual growth rate of established trees is modelled with linear regression and regression trees.

The report as PDF: [Coursework_Trees.pdf](Coursework_Trees.pdf)

![Average street tree growth by district](https://franzkoerner.com/projekte/baumwachstum-hamburg/wachstum-stadtteile.png)

*Average annual growth of street trees by district in cm per year. Grey: port area without data.*

## Data

All data come from the [Hamburg Transparency Portal](https://transparenz.hamburg.de) and are not included in this repository. The files are expected in `datasets/`:

- `de_hh_up_strassenbaumkataster_EPSG_25832.csv` from [Straßenbaumkataster](https://suche.transparenz.hamburg.de/dataset/strassenbaumkataster-hamburg32)
- `de_hh_up_versiegelungskarte_25m_raster_EPSG_25832.csv` from [Bodenversiegelung und Bodenbedeckung](https://suche.transparenz.hamburg.de/dataset/bodenversiegelung-und-bodenbedeckung-hamburg2)
- `de_hh_up_kfz_temporaere_zaehlungen_EPSG_25832.csv` from [Verkehrsstärken](https://suche.transparenz.hamburg.de/dataset/verkehrsstaerken-hamburg14)
- `de_hh_up_grundwasserflurabstand_min_EPSG_25832.csv` from [Grundwasserflurabstand](https://suche.transparenz.hamburg.de/dataset/grundwasserflurabstand-hamburg4)
- `app_stadtteile_EPSG_25832.json` from [ALKIS Verwaltungsgrenzen](https://suche.transparenz.hamburg.de/dataset/alkis-verwaltungsgrenzen-hamburg30)

## Running

Requires R, Quarto and the packages tidyverse, here, sf, ggridges, ggcorrplot, broom, rpart, rpart.plot, caret and patchwork.

```         
quarto render Coursework_Trees.qmd
```