# Datos de Iberia

Datos de la península ibérica (con Baleares) a escala 1:25 para **DsixIberia** 2, el modo Iberia de dsix mc. El
plugin descarga los trozos de `v2/` la primera vez que arranca, los junta en `iberia-datos-v2.bin` y comprueba su
huella. Celdas de 50 m con el relieve del Copernicus DEM de 30 m.
Los genera `herramientas/iberia/` del repositorio del servidor.

SHA-256 de `iberia-datos-v2.bin`: `b6554318d1fbe09bd079587d3ce7bebc1576884ea366c47482acdf4b95384b18`

## Fuentes y licencias

- **Relieve**: Copernicus DEM GLO-30. Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus
  Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.
- **Usos del suelo**: ESA WorldCover 10 m 2021 v200. © ESA WorldCover project 2021 / Contains modified Copernicus
  Sentinel data (2021) processed by ESA WorldCover consortium. Licencia CC BY 4.0.
- **Fronteras**: Natural Earth (dominio público).
- **Ríos**: calculados a partir del relieve (por dónde baja el agua), con el cauce suavizado.
