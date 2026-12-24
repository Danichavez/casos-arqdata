# 02 · Anticiparse a quiebres de stock y problemas operacionales

**Integración de ventas, inventario y operaciones**

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado. La demostración usa datos ficticios.

## El problema

La venta está en el sistema de ventas o en el punto de venta, el stock en el ERP y las compras en tránsito en otro módulo o en una planilla de abastecimiento. Cada sistema funciona, pero no conversan.

Por eso los quiebres de stock se descubren cuando el producto ya falta en la sala o en el despacho. Para anticiparlos hay que cruzar a mano varias fuentes, y eso rara vez se hace a tiempo.

## Qué le cuesta al negocio

- Venta perdida por productos sin stock, y clientes que compran en otro lado.
- Compras urgentes, más caras, o despachos parciales.
- Exceso de stock en productos que rotan poco, mientras faltan los que rotan mucho.
- El mismo producto aparece con códigos distintos en cada sistema y cuesta cruzarlo.

## Ejemplo

![Demostración con datos ficticios: stock proyectado de un producto, días sin stock antes de que llegue la reposición y cobertura de ocho productos](../demos/02-quiebres-de-stock.svg)

En la demo, el aceite alcanza para 5,2 días al ritmo de venta actual y la reposición llega el día 9. Al cruzar ventas, stock y compras en tránsito, el quiebre se ve con días de anticipación y queda tiempo para adelantar el pedido o mover stock. Datos: [`02-ventas-diarias.csv`](../demos/datos/02-ventas-diarias.csv) y [`02-cobertura-stock.csv`](../demos/datos/02-cobertura-stock.csv).

## Qué revisamos

- Dónde vive cada dato: venta, stock, compras en tránsito y plazos de reposición.
- Cómo se conectan hoy esos sistemas: exportaciones manuales, integraciones o nada.
- Si el código de producto, de bodega o de sucursal es el mismo en todos los sistemas.
- Con qué frecuencia se actualiza cada fuente y si alcanza para decidir a tiempo.
- Qué decisiones operacionales se toman hoy a ciegas o tarde.

## Cómo lo abordamos

1. **Mapear las fuentes** y acordar cuál es la fuente oficial de cada dato.
2. **Integrar los sistemas con procesos automáticos de extracción y carga** (ETL/ELT) hacia una base central, sin modificar los sistemas de origen.
3. **Unificar las claves**, para que un producto o una bodega sean los mismos en todos los reportes.
4. **Construir indicadores operacionales**, como cobertura de stock, quiebres proyectados o atrasos de reposición, con alertas cuando un indicador cruza el límite acordado.

Nos adaptamos al ecosistema de la empresa: si ya trabaja con Microsoft, la integración se hace ahí. Si no tiene plataforma, proponemos AWS, que es nuestra especialidad.

**Servicios relacionados:** [arquitectura e ingeniería de datos](https://arqdata.cl/#servicios) para integrar, y [reportería](https://arqdata.cl/#servicios) para seguir los indicadores.

## Qué se puede esperar

- Ventas, stock y compras vistos en un solo lugar, con la misma codificación.
- Alertas de quiebre con días de anticipación, no cuando el producto ya falta.
- Menos trabajo manual para cruzar información entre áreas.
- Una base para sumar después pronósticos de demanda (ver el [caso 06](06-decisiones-anticipadas.md)).

Cuánto quiebre se evita depende de los plazos de reposición y de la capacidad de reacción de cada empresa.

## A quién le aplica

- Distribuidoras, retail, importadoras, consumo masivo y manufactura con inventario.
- Empresas que usan dos o más sistemas que no conversan.
- Empresas que se enteran de los quiebres por el reclamo del cliente o de la sala de ventas.

---

[← Anterior: cifras distintas](01-cifras-distintas.md) · [Todos los casos](../README.md) · [Siguiente: reportes que fallan →](03-reportes-que-fallan.md)
