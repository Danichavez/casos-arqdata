# 03 · Cuando los reportes fallan y nadie se da cuenta

**Calidad, monitoreo, trazabilidad y confiabilidad de datos**

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado. La demostración usa datos ficticios.

## El problema

La empresa ya tiene reportes automáticos, pero de vez en cuando algo falla en silencio: una carga llega incompleta, un sistema no envió los datos del día o aparecen clientes duplicados. El reporte sale igual, con cifras incorrectas, y nadie lo nota hasta que alguien pregunta por qué la venta "cayó" un 40%.

Cuando se pregunta de dónde sale un número, la respuesta es "hay que preguntarle a quien armó el reporte". Con el tiempo, la gente deja de confiar y vuelve a revisar todo a mano.

## Qué le cuesta al negocio

- Decisiones tomadas con cifras incompletas.
- Errores que se descubren tarde, a veces después de la reunión o del cierre.
- Tableros que existen pero no se usan, porque cada área prefiere su propia planilla.
- Tiempo perdido verificando datos en vez de usarlos.

## Ejemplo

![Demostración con datos ficticios: filas cargadas por día durante noviembre, con una carga bloqueada por datos incompletos y otra atrasada](../demos/03-reportes-que-fallan.svg)

En la demo, el 23 de noviembre la carga llega a tiempo pero incompleta: trae el 61% de las filas esperadas y le faltan $6,1 millones respecto del sistema de origen. Los controles detienen la publicación y avisan al responsable antes de que el reporte llegue a gerencia. Datos: [`03-cargas-diarias.csv`](../demos/datos/03-cargas-diarias.csv).

## Qué revisamos

- Qué controles existen hoy antes de publicar un reporte, si los hay.
- Dónde aparecen duplicados, vacíos o valores que no calzan con la fuente.
- Si cada número se puede rastrear hasta su origen.
- Quién es responsable de cada dato y quién se entera cuando algo falla.
- Qué datos personales se manejan y cómo se protegen.

## Cómo lo abordamos

1. **Controles automáticos antes de publicar.** Revisan que los datos llegaron, que el volumen es el esperado y que los totales cuadran con la fuente. Si un control falla, el reporte no sale con cifras erróneas y se avisa al responsable.
2. **Monitoreo de las cargas**, para que las fallas se detecten en la mañana y no en la reunión.
3. **Trazabilidad**: cada número del reporte se puede seguir hasta el sistema y el registro de donde viene.
4. **Responsables y reglas definidas** para los datos principales, considerando la protección de datos personales que exige la Ley 21.719.

**Servicios relacionados:** [gobierno de datos](https://arqdata.cl/#servicios) y [arquitectura e ingeniería de datos](https://arqdata.cl/#servicios). Para partir, la [Radiografía de Datos](https://arqdata.cl/#radiografia) revisa si los números cuadran.

## Qué se puede esperar

- Reportes que no salen con datos incompletos.
- Fallas detectadas temprano, con un responsable que se entera.
- Una respuesta clara a la pregunta "¿de dónde sale este número?".
- Más confianza en los tableros, y menos planillas paralelas.

## A quién le aplica

- Empresas con reportes automáticos o tableros en los que la gente no termina de confiar.
- Áreas que todavía verifican las cifras a mano antes de usarlas.
- Empresas que han tenido diferencias con contabilidad o con el sistema de origen.

---

[← Anterior: quiebres de stock](02-quiebres-de-stock.md) · [Todos los casos](../README.md) · [Siguiente: costo de la plataforma →](04-costo-plataforma.md)
