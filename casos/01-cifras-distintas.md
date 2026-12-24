# 01 · ¿Por qué cada área tiene una cifra distinta?

**Consolidación de indicadores, fuentes y reglas de negocio**

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado. La demostración usa datos ficticios.

## El problema

La empresa creció y cada área armó sus propios reportes. Comercial cuenta los pedidos tomados, Finanzas lo facturado y Operaciones lo despachado. Las tres trabajan bien, pero cada una calcula "venta", "margen" o "cliente activo" a su manera, y desde sistemas o planillas distintas.

En la reunión de gestión, dos áreas llegan con cifras distintas para lo mismo. La conversación se va en averiguar cuál está bien en vez de decidir qué hacer.

## Qué le cuesta al negocio

- Las decisiones se postergan hasta que alguien cuadre los números.
- Personas con criterio pasan horas cada semana bajando, pegando y revisando planillas.
- El reporte depende de quien lo arma: si esa persona se va o está de vacaciones, el reporte no sale.
- Nadie ve la empresa completa sin juntar varios archivos a mano.

## Ejemplo

![Demostración con datos ficticios: la venta de noviembre según tres áreas y el puente entre la cifra de Comercial y la de Finanzas](../demos/01-cifras-distintas.svg)

En la demo, los mismos pedidos dan $519,5 millones para Comercial y $385,2 millones para Finanzas. Nadie se equivocó: la diferencia se explica completa por el IVA, los pedidos aún sin facturar y las notas de crédito. Datos: [`01-pedidos-noviembre.csv`](../demos/datos/01-pedidos-noviembre.csv).

## Qué revisamos

- Qué reportes existen, quién los arma, cada cuánto y cuánto tiempo toman.
- Cómo define cada área sus indicadores principales y dónde difieren.
- De qué sistemas salen los datos (ERP, punto de venta, CRM, planillas) y cuántos pasos manuales hay entre la fuente y el reporte.
- Qué decisiones se toman con esos reportes.

## Cómo lo abordamos

1. **Definir las métricas por escrito**, con las áreas, antes de construir cualquier tablero. Si un indicador necesita dos versiones (por ejemplo, venta comercial y venta contable), ambas quedan escritas y con nombre propio.
2. **Llevar los datos a una base única** (Data Warehouse, o almacén de datos), alimentada directo desde los sistemas con procesos automáticos de carga (ETL/ELT) y no desde planillas armadas a mano.
3. **Construir la reportería sobre esa base**, en Power BI o en la herramienta que la empresa ya usa, para que todas las áreas lean el mismo número.
4. **Automatizar la entrega**: el reporte llega a la hora acordada sin que nadie lo pida.

Se parte por los reportes que más se usan para decidir, no por todos a la vez.

**Servicios relacionados:** [Radiografía de Datos](https://arqdata.cl/#radiografia) para partir, e [inteligencia de negocios y reportería](https://arqdata.cl/#servicios) para construir.

## Qué se puede esperar

- Un mismo número para todas las áreas, con una definición conocida.
- Reuniones que parten desde la cifra, no desde la discusión sobre ella.
- Menos horas dedicadas a cuadrar planillas.
- Reportes que siguen funcionando aunque cambien las personas.

Cuánto tiempo se libera depende de cada empresa y se mide contra la situación inicial.

## A quién le aplica

- Empresas con al menos un reporte de gestión que se arma a mano cada semana o cada mes.
- Áreas que reportan cifras distintas para el mismo indicador.
- Empresas que tienen sistemas (ERP, punto de venta, CRM), pero cuya reportería vive en planillas.

---

[Todos los casos](../README.md) · [Siguiente: quiebres de stock →](02-quiebres-de-stock.md) · [Conversemos en arqdata.cl](https://arqdata.cl/#contacto)
