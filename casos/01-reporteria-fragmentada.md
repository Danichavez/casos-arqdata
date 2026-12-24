# 01 · Reportería fragmentada

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado.

## Contexto y problema

La empresa creció y cada área armó sus propios reportes. Ventas tiene su planilla, Finanzas la suya y Operaciones saca números directo del sistema. Todos trabajan bien, pero cada uno calcula "venta", "margen" o "cliente activo" a su manera.

El resultado se ve en la reunión de gestión: dos áreas llegan con cifras distintas para lo mismo, y la conversación se va en encontrar cuál está bien en vez de decidir qué hacer.

## Consecuencias para el negocio

- Las decisiones se postergan hasta que alguien cuadre los números.
- Personas con criterio pasan horas cada semana bajando, pegando y revisando planillas.
- El reporte depende de quien lo arma. Si esa persona se va o se enferma, el reporte no sale.
- No hay una vista consolidada: para ver la empresa completa hay que juntar varios archivos.

## Qué revisar

- Qué reportes existen, quién los arma y cuánto tiempo toman.
- Cómo define cada área sus indicadores principales y dónde difieren.
- De qué sistemas salen los datos y cuántos pasos manuales hay entre la fuente y el reporte.
- Qué decisiones se toman con esos reportes y con qué frecuencia.

## Cómo lo abordamos

1. **Definir las métricas por escrito**, con las áreas, antes de construir cualquier tablero. Una sola definición de "venta" para toda la empresa.
2. **Llevar los datos a una base única** (Data Warehouse), alimentada directo desde los sistemas y no desde planillas armadas a mano.
3. **Construir la reportería sobre esa base**, en Power BI o en la herramienta que la empresa ya usa, para que todas las áreas vean el mismo número.
4. **Automatizar la entrega**: el reporte llega a la hora acordada, sin que nadie tenga que pedirlo.

Se parte por los reportes que más se usan para decidir, no por todos a la vez.

## Beneficios esperados

- Un mismo número para todas las áreas, con una definición conocida.
- Reuniones que parten desde la cifra, no desde la discusión sobre ella.
- Tiempo del equipo liberado para analizar en vez de cuadrar.
- Reportes que siguen funcionando aunque cambien las personas.

## Cuándo aplica

- Hay al menos un reporte de gestión que se arma a mano cada semana o cada mes.
- Dos áreas reportan cifras distintas para el mismo indicador.
- La empresa tiene sistemas (ERP, POS, CRM) pero la reportería vive en planillas.

---

[← Volver a los casos](../README.md) · [arqdata.cl](https://arqdata.cl)
