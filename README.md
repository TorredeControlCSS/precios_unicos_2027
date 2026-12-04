# Precio Único 2027 · Modelo de cantidades y precios

Dashboard de la Dirección Nacional de Logística (CSS) para la mesa de licitación de Precio Único 2027: renglón por renglón, cantidad a licitar, compromiso mínimo, precio para la mesa contra lo pagado en 2026, monto por año y compra puente hasta el inicio.

- `index.html`: el dashboard (estático, GitHub Pages).
- `data/precios_unicos_2027.json`: datos publicados (cuadro del DG 24-nov-2026, base acordada con la DENSYPS 22-nov-2026, ME2N 2026, MB51 de los 3 CEDIS de noviembre, cuadro maestro de planificación may-2026).

Los parámetros (consumo que se licita, fecha de inicio, fecha de corte, meses, % de compromiso, presupuesto) y los ajustes por renglón se guardan en el navegador de cada usuario; los ajustes se comparten con Descargas › Exportar ajustes / Importar ajustes.

## Seguimiento de la ejecución (`seguimiento.html`)
Calendario por renglón (seis pasos con responsable y fecha), partidas por renglón y año fiscal, revisión de los lunes (agenda por jefatura y compromisos) y agentes de apoyo. Fase de demostración: los avances se guardan en el navegador y se comparten con Exportar/Importar. Datos: `data/seguimiento.json`.

### Entregas de la cotización por desabastecimiento (DE16 v5)
`seguimiento.html` tiene la pestaña **Entregas de la cotización**: las 897 entregas del Anexo B (274 renglones, 15 puntos) con nota de solicitud o confirmación, entrega, cita, informe de recepción y despacho. Datos en `data/entregas_de16.json`. Marca las entregas que coinciden con Precio Único 2027 y los 75 renglones de puente que la cotización no cubre.
