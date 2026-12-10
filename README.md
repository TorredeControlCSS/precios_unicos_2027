# Precio Único 2027 · Modelo de cantidades y precios

Dashboard de la Dirección Nacional de Logística (CSS) para la mesa de licitación de Precio Único 2027: renglón por renglón, cantidad a licitar, compromiso mínimo, precio para la mesa contra lo pagado en 2026, monto por año y compra puente hasta el inicio.

- `index.html`: el dashboard (estático, GitHub Pages).
- `data/precios_unicos_2027.json`: datos publicados (cuadro del DG 24-nov-2026, base acordada con la DENSYPS 22-nov-2026, ME2N 2026, MB51 de los 3 CEDIS de noviembre, cuadro maestro de planificación may-2026).

Los parámetros (consumo que se licita, fecha de inicio, fecha de corte, meses, % de compromiso, presupuesto) y los ajustes por renglón se guardan en el navegador de cada usuario; los ajustes se comparten con Descargas › Exportar ajustes / Importar ajustes.

## Seguimiento de la ejecución (`seguimiento.html`)
Calendario por renglón (seis pasos con responsable y fecha), partidas por renglón y año fiscal, revisión de los lunes (agenda por jefatura y compromisos) y agentes de apoyo. Fase de demostración: los avances se guardan en el navegador y se comparten con Exportar/Importar. Datos: `data/seguimiento.json`.

## Cotización en línea D.E. 16 (`cotizacion_en_linea.html`)
Proceso propio, distinto del Precio Único: cotización en línea por desabastecimiento crítico (Decreto Ejecutivo 16 de 2026), versión 7 (9-dic-2026), 13 unidades ejecutoras con entrega directa y 3 CEDIS. Pestañas: por unidad ejecutora (mes y cantidad de cada entrega, mínimo tres por renglón; lo que vale menos de B/. 600 va al CEDIS de la zona), entregas por punto (pasos de cada entrega), revisión de la versión 7, partida por mes y puntos de entrega (Anexo A). El programa lo arma `build7.py` (fuera del repo) a partir de los cuadros y el Anexo B v7. Datos en `data/cotizacion_en_linea.json`.

## Portada (`index.html`)
Abre con dos botones grandes: **Precio Único 2027** (modelo de cantidades y precios en `modelo.html`, seguimiento en `seguimiento.html`) y **Cotización en línea D.E. 16** (`cotizacion_en_linea.html`). Son procesos distintos.
