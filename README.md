# Monitor Rural

Página web que estima si un camino de tierra de 10 km está transitable, pensada para el acceso rural cercano a Cafferata (Santa Fe, Argentina). Permite elegir otras localidades argentinas.

**Ver la página:** https://USUARIO.github.io/REPOSITORIO/

> **Es una estimación, no una medición.** Se basa en modelos de grilla y en umbrales sin calibración de campo. Ante un reporte del lugar, prevalece siempre lo que se ve en el terreno.

## Qué muestra

- Un estado por día: **Transitable**, **Precaución**, **Intransitable** o **Sin datos**.
- El mejor día de la ventana mensual (del 4 al 11), o de los próximos 7 días si la ventana todavía no tiene pronóstico.
- Los 2 días previos, hoy y el pronóstico de hasta 16 días.
- Tres perfiles de vehículo: auto, SUV o pick-up 4x2, y 4x4.
- Un registro de campo para cargar la lluvia medida y el estado real del camino.
- La lluvia media mensual 2021–2025 como contexto.
- Modo de alto contraste ("Sol / Campo") y un resumen para copiar y compartir.

## Fuentes de datos

La página se consulta desde el navegador, sin claves de API. Al pie se listan solo las fuentes que están entregando datos, con el enlace a cada consulta.

| Dato | Fuente |
|---|---|
| Pronóstico y días previos | Modelos ECMWF, GFS, ICON, GEM, ARPEGE (Météo-France), UKMO, JMA y CMA, vía [Open-Meteo](https://open-meteo.com/) |
| Lluvia ya caída (contraste) | [NASA POWER](https://power.larc.nasa.gov/), parámetro `PRECTOTCORR` (reanálisis, no es una medición local) |
| Climatología 2021–2025 | ERA5 / ERA5-Land (Copernicus), vía Open-Meteo Archive |
| Búsqueda de localidades | Open-Meteo Geocoding |

Los ocho modelos llegan por un mismo intermediario: si Open-Meteo falla, fallan todos juntos.

## Cómo calcula

### Agua retenida

Cada modelo lleva su propio balance, a partir de los 21 días anteriores:

```
agua_hoy = agua_ayer × (1 − secado) + 0,85 × lluvia_del_día
secado   = ET₀ × 0,055  (+ 0,06 si el viento supera 25 km/h), entre 0,14 y 0,45
```

- En los días pasados, la lluvia de cada modelo se promedia en partes iguales con la de la NASA, cuando hay dato.
- Si un modelo llega al final de su alcance, conserva el agua acumulada y sigue con la lluvia promedio de los demás.
- Un día sin ningún dato se informa como "Sin datos", nunca como seco.

### Umbrales

El estado sale del agua retenida promedio y de la lluvia del día. Alcanza con superar uno de los dos valores.

| Vehículo | Precaución (retenida / diaria) | Intransitable (retenida / diaria) |
|---|---|---|
| Auto / sedán | 6 mm / 4 mm | 20 mm / 12 mm |
| SUV / pick-up 4x2 | 8 mm / 5 mm | 25 mm / 15 mm |
| 4x4 | 14 mm / 9 mm | 38 mm / 24 mm |

Además, un día no figura como transitable si ocurre alguna de estas cosas:

- al menos dos modelos indican humedad o barro (con menos de cuatro modelos, basta uno);
- algún modelo indica intransitable;
- el balance calculado con los datos de la NASA indica humedad.

### Registro de campo

Lo que se carga a mano reemplaza a los modelos y a la NASA en esa fecha, y afecta a los días siguientes. Se aceptan fechas de los últimos 21 días.

| Estado cargado | Ajuste del agua retenida |
|---|---|
| Seco / firme | 3 mm como máximo |
| Húmedo / blando | entre 10 y 18 mm |
| Barro | 30 mm como mínimo |

## Privacidad

- No hay servidor propio, cuentas ni analítica.
- Las coordenadas de la localidad se envían a Open-Meteo y NASA POWER. El texto buscado se envía a Open-Meteo.
- Las preferencias, el registro de campo y los últimos datos se guardan en el navegador (`localStorage`). No se sincronizan entre dispositivos y se pierden si se borran los datos del sitio.

## Limitaciones

- Los umbrales y el secado son supuestos propios. No consideran tipo de suelo, pendiente, drenaje ni napa.
- Los datos son regionales: una tormenta local puede no aparecer.
- A más de 7 días el pronóstico es solo orientativo.
- La NASA publica con atraso, así que suelen faltar los últimos días.
- **Sin señal, abrir la página publicada no está garantizado**, porque no usa *service worker*. Conviene consultarla antes de salir.

## Estructura y cambios

Todo está en un único archivo HTML, sin paso de instalación. Para publicarlo en GitHub Pages, debe llamarse `index.html` en la raíz o carpeta configurada.

Los estilos de Tailwind CSS vienen ya compilados dentro del archivo: agregar una clase nueva en el HTML no tiene efecto si esa clase no está en el CSS incluido.

## Créditos

- Datos meteorológicos: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), con modelos de los organismos indicados arriba.
- NASA Langley Research Center, proyecto POWER.
- Copernicus Climate Change Service (ERA5).
- [Chart.js](https://www.chartjs.org/) y [Tailwind CSS](https://tailwindcss.com/) (licencia MIT), incluidos en el archivo.
