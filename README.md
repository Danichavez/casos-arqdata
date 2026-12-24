# Casos ArqData

**Problemas de datos que vemos en empresas medianas y cómo los abordamos.**

[ArqData](https://arqdata.cl) es una consultora de arquitectura de datos en Chile. Ayudamos a que los números cuadren entre áreas, lleguen solos y sigan funcionando cuando cambian los sistemas o las personas. Trabajamos con Data Warehouse, integración de fuentes (ETL/ELT), BI y bases de datos. Nuestra especialidad es AWS, y también trabajamos en Azure y Microsoft Fabric.

> **Sobre estos casos.** Son casos conceptuales: describen situaciones frecuentes y nuestra forma de trabajarlas. No corresponden a clientes ni a proyectos ejecutados. Las demostraciones usan una empresa ficticia, *Distribuidora Ejemplo*, con datos generados para ilustrar el problema.

---

## Los casos

| | Caso | Si en tu empresa… | Para |
|---|---|---|---|
| 01 | [¿Por qué cada área tiene una cifra distinta?](casos/01-cifras-distintas.md) | …Comercial y Finanzas llegan a la reunión con números distintos | Gerencia, control de gestión |
| 02 | [Anticiparse a quiebres de stock](casos/02-quiebres-de-stock.md) | …te enteras del quiebre cuando el producto ya falta | Operaciones, abastecimiento |
| 03 | [Cuando los reportes fallan y nadie se da cuenta](casos/03-reportes-que-fallan.md) | …un reporte salió con datos incompletos y nadie lo notó | Gerencia, TI |
| 04 | [¿Cuánto cuesta realmente la plataforma de datos?](casos/04-costo-plataforma.md) | …la factura cloud sube y nadie sabe explicar por qué | TI, finanzas |
| 05 | [¿Está preparada tu empresa para usar IA con sus datos?](casos/05-preparacion-ia.md) | …te están proponiendo IA y no sabes si los datos están listos | Gerencia, TI |
| 06 | [De reportes históricos a decisiones anticipadas](casos/06-decisiones-anticipadas.md) | …las proyecciones viven en la planilla de una persona | Operaciones, finanzas |

Cada caso explica el problema, lo que le cuesta al negocio, qué revisamos, cómo lo abordamos y a quién le aplica, con una demostración visual.

[![Demostración con datos ficticios: la misma venta de noviembre según tres áreas](demos/01-cifras-distintas.svg)](casos/01-cifras-distintas.md)

---

## Cómo trabajamos

| Paso | Qué pasa |
|---|---|
| **1. Entender** | [Radiografía de Datos](https://arqdata.cl/#radiografia): en 2 semanas revisamos tus fuentes, tus reportes y si los números cuadran, y te decimos qué arreglar primero. |
| **2. Ordenar** | Una base única (Data Warehouse, o almacén de datos), con las métricas definidas por escrito. |
| **3. Automatizar** | Reportes y tableros que se actualizan solos, en Power BI o en la herramienta que ya usas. |
| **4. Evolucionar** | Nuevas fuentes, proyecciones o IA sobre la misma base, documentado a nombre de tu empresa. |

Más detalle en [arqdata.cl](https://arqdata.cl/#metodologia).

---

## Sobre las demostraciones

- Todos los datos son **ficticios** y están rotulados así en cada imagen.
- Cada cifra de una imagen se puede recalcular desde su archivo de datos en [`demos/datos/`](demos/datos/).
- Las demostraciones muestran el **qué** (el problema y cómo se ve resuelto), no el **cómo** de la implementación.

## Respaldo técnico

Arquitecturas de referencia con datos ficticios o públicos:

- [modern-data-platform-elt](https://github.com/Danichavez/modern-data-platform-elt): integración de varias fuentes en un Data Warehouse con dbt, Airflow y Redshift.
- [sales-analytics-platform](https://github.com/Danichavez/sales-analytics-platform): modelo dimensional de ventas, segmentación de clientes y pronóstico.
- [analisis-inmobiliario](https://github.com/Danichavez/analisis-inmobiliario): análisis en SQL sobre un dataset público.

## Qué no publicamos

Las metodologías internas de diagnóstico, las plantillas, las herramientas propias y el diseño de cada proyecto. Eso se trabaja con cada empresa y queda a su nombre.

---

## Conversemos

Si te reconoces en alguno de estos casos, agenda 30 minutos en [arqdata.cl](https://arqdata.cl/#contacto). Cuéntanos qué reporte te cuesta armar o qué cifra no cuadra. Si la Radiografía de Datos no te sirve, te lo decimos.

**Daniela Chávez**, fundadora · Data Architect y DBA · 8+ años en producción
[arqdata.cl](https://arqdata.cl) · [daniela.chavez@arqdata.cl](mailto:daniela.chavez@arqdata.cl)

---

Contenido bajo licencia [CC BY-NC-ND 4.0](LICENSE): puedes leerlo y compartirlo citando la fuente, sin uso comercial ni modificaciones.
