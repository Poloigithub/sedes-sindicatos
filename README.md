# Sedes sindicales, empleo y afiliación

Dónde tienen sede CCOO, UGT y CGT en el País Valencià y Catalunya, a cuánta gente que trabaja le quedan cerca y cuánto cuesta llegar sin coche.

**Ver la web: https://poloigithub.github.io/sedes-sindicatos/**

Elaborado por **@poloi** ([X / Twitter](https://x.com/polo__i) · [Bluesky](https://bsky.app/profile/poloi.eurosky.social) · [Substack](https://poloi.substack.com)) · usando Claude Opus 5.6 · 23 de diciembre de 2026 · última actualización: 23 de diciembre de 2026

## Lo principal

1. **Las sedes siguen al empleo.** Tienen sede 16 de los 17 municipios donde trabajan más de 50.000 personas, y solo 2 de los 1.127 con menos de 2.000.
2. **No se puede decir que tener la sede cerca haga que se afilie más gente.** Lejos de las sedes hay menos cuota sindical, pero casi toda la diferencia se debe a que son pueblos más pequeños, con otra renta y más alejados de la capital.
3. **En coche, casi todo el mundo tiene una sede cerca, salvo con CGT en el País Valencià.** El 98,6 % de las personas ocupadas vive a 30 minutos o menos de alguna sede. Pero el 27 % de las valencianas está a más de 30 minutos de una de CGT.
4. **Sin coche se puede llegar, pero cuesta el doble de tiempo.** Una gestión de media hora lleva 1 h 48 min en tren o autobús, y 54 min en coche. El 3 % no llega.
5. **Donde más se notaría una sede nueva es en Elx, con CGT.** El tiempo medio en coche de la provincia bajaría de 26,6 a 19,9 minutos. Es un cálculo solo por distancia, no una recomendación.

## Qué hay en la web

- Un mapa de los 1.489 municipios, con los minutos en coche hasta la sede más cercana de cada sindicato. Al tocar uno se ve también cuánto se tarda sin coche.
- Un mapa para probar dónde abrir la próxima sede, por sindicato y provincia. Se pueden añadir varias y se recalcula al momento.
- Todos los gráficos tienen también vista de tabla.

## Cómo se ha hecho

- **Sedes:** las 168 que publican los directorios valencianos y catalanes de cada sindicato (73 de CCOO, 63 de UGT y 32 de CGT), consultados el 22 y 23 de diciembre de 2026.
- **Coche:** ruta más rápida por carretera, sin tráfico ni aparcamiento, desde el núcleo de cada municipio.
- **Tren y autobús:** horarios oficiales de un día laborable. Hasta 60 minutos de viaje, un transbordo como mucho y al menos 4 viajes de ida y 4 de vuelta.
- **Próxima sede:** se prueba una sede en cada municipio de la provincia y se mide cuánto tiempo ahorraría a su población ocupada.

La explicación completa está en el apartado [Metodología](https://poloigithub.github.io/sedes-sindicatos/#metodo) de la web.

## Fuentes

| Dato | Fuente | Fecha |
|---|---|---|
| Sedes | CCOO ([PV](https://www.pv.ccoo.es/El_teu_sindicat/Directori), [Catalunya](https://www.ccoo.cat/contacta/)), UGT ([PV](https://www.ugt-pv.es/cms/index.php/contactar-con-ugtpv/direcciones-y-telefonos), [Catalunya](https://www.ugt.cat/seus-i-territoris/)) y CGT ([PV](https://www.cgtpv.org/contacte/), [Catalunya](https://cgtcatalunya.cat/directori-federacions-locals-i-sindicals/)) | 22-23/12/2026 |
| Empleo por municipio y sector | [Seguridad Social](https://www.seg-social.es/descarga/es/Muni112026) | Noviembre de 2026 |
| Personas ocupadas que viven en cada municipio | INE, Censo anual ([500 habitantes o más](https://www.ine.es/jaxiT3/Tabla.htm?t=69993), [entre 50 y 500](https://www.ine.es/jaxiT3/Tabla.htm?t=70003)) | 1/1/2024 |
| Cuota sindical en el IRPF | AEAT, a través de [cuotas-sindicales](https://poloigithub.github.io/cuotas-sindicales/) | 2024 |
| Renta por persona | INE, Atlas de distribución de renta de los hogares | 2024 |
| Contornos de los municipios | INE, secciones censales | 2025 |
| Tiempos en coche | [OSRM](https://project-osrm.org) y [OpenStreetMap](https://www.openstreetmap.org/copyright) | Diciembre de 2026 |
| Horarios de tren | [Renfe](https://data.renfe.com/dataset), [FGC](https://www.fgc.cat/opendata/), [Metrovalencia](https://www.metrovalencia.es) y [TRAM d'Alacant](https://www.tramalicante.es) | 13/01/2027 |
| Horarios de autobús | [Generalitat de Catalunya](https://analisi.transparenciacatalunya.cat/d/bca2-b4i3), [AMB](https://www.ambmobilitat.cat/OpenData/google_transit.zip) y [Generalitat Valenciana](https://dadesobertes.gva.es/dataset/tra-hyr-atmv-horaris-i-rutes) | 13/01/2027; la valenciana, 22/12/2026 |

## Límites

- No hay datos de afiliación por sindicato y municipio. La cuota del IRPF los suma a todos.
- Los minutos son solo de ida. La vuelta también cuenta: solo la gestión de media hora incluye los dos viajes.
- Los datos de empleo y de sectores miran dónde se trabaja, pero la gente se suele sindicar donde vive.
- Se mide cercanía, no servicio prestado. No se sabe cuántas horas abre cada sede.
- Faltan los autobuses del área de València (MetroBus), porque no se han encontrado horarios abiertos.
- 49 de las 168 sedes están situadas en el centro del municipio, no en su dirección exacta.
