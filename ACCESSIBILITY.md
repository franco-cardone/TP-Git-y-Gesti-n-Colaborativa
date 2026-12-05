# Accesibilidad

Análisis de Ventas es un trabajo práctico en Python: un sistema de análisis de datos de ventas que corre por consola. Su desarrollador es ciego y trabaja con lector de pantalla, así que toda la interacción principal es texto.

## Prioridades de accesibilidad

- Toda la interacción es por consola: entrada y salida de texto, operable con cualquier lector de pantalla de terminal.
- Los resultados se exportan a un archivo de texto (`resultados.txt`), además de mostrarse en pantalla.
- Código modular y comentado, legible con lector de pantalla línea por línea.

## Entornos de prueba

- Terminal con Python 3 y lector de pantalla (NVDA en Windows).

## Barreras conocidas

- El gráfico de evolución de ventas se exporta como imagen PNG sin alternativa textual propia. Los mismos datos están disponibles en texto en la salida de consola y en `resultados.txt`.
- Las librerías de terceros (Pandas, Matplotlib) tienen su propio nivel de accesibilidad, que este proyecto no controla.

## Mantenimiento

La accesibilidad de este proyecto la mantiene [Franco Cardone](https://github.com/franco-cardone), su desarrollador, que es ciego y usa lector de pantalla a diario.

## Cómo informar un problema de accesibilidad

Abrí un issue en [la sección Issues de este repositorio](https://github.com/franco-cardone/TP-Git-y-Gesti-n-Colaborativa/issues) con la palabra "accesibilidad" en el título. Incluí qué estabas haciendo, qué esperabas que pasara, qué pasó en cambio, y qué lector de pantalla o tecnología de apoyo usás con su versión. Los informes de accesibilidad tienen prioridad.
