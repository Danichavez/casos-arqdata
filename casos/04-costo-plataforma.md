# 04 · ¿Cuánto cuesta realmente mantener la plataforma de datos?

**AWS, FinOps, rendimiento y optimización**

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado. La demostración usa datos ficticios.

## El problema

La empresa llevó sus datos a la nube. Al principio la cuenta era baja, pero fue subiendo mes a mes. Hoy la factura trae decenas de servicios y nadie puede decir con seguridad qué proceso, qué área o qué reporte genera cada costo.

Al mismo tiempo, algunos procesos se volvieron lentos: consultas que tardan, cargas que terminan tarde y reportes que no están listos cuando se necesitan. La respuesta habitual es contratar más capacidad, y el costo sube otra vez.

## Qué le cuesta al negocio

- Un gasto que crece sin saber si es por más uso o por un mal diseño.
- Ninguna forma de asignar el costo a un área, un proceso o un proyecto.
- Procesos lentos que retrasan los reportes y obligan a pagar más capacidad.
- Sorpresas en la factura que se descubren a fin de mes.

## Ejemplo

![Demostración con datos ficticios: costo mensual de una plataforma de datos en AWS por servicio y por proceso, frente al presupuesto](../demos/04-costo-plataforma.svg)

En la demo, el costo sube 39% en seis meses mientras el volumen de datos sube 9%. La mayor parte del gasto está en consultas ad hoc, y un 19% no tiene dueño asignado. Antes de pagar más capacidad hay que saber qué se está pagando. Datos: [`04-costo-mensual-por-servicio.csv`](../demos/datos/04-costo-mensual-por-servicio.csv), [`04-costo-noviembre-por-proceso.csv`](../demos/datos/04-costo-noviembre-por-proceso.csv) y [`04-volumen-datos.csv`](../demos/datos/04-volumen-datos.csv).

## Qué revisamos

- Cuánto cuesta la plataforma de datos y cómo se reparte entre servicios.
- Qué procesos y consultas consumen más tiempo y recursos.
- Si la capacidad contratada corresponde al uso real.
- Qué alertas de presupuesto existen y quién las recibe.
- Si el diseño de la plataforma calza con el volumen de datos de la empresa.

## Cómo lo abordamos

1. **Hacer visible el costo**: separarlo por proceso, área o proyecto, para saber qué se paga y por qué (FinOps).
2. **Revisar rendimiento y capacidad**: identificar las consultas y cargas que más consumen y corregir su diseño, con criterio de DBA.
3. **Ajustar la plataforma al volumen real**, sin agregar herramientas que el tamaño de la empresa no justifica.
4. **Poner alertas de presupuesto**, para enterarse a tiempo y no a fin de mes.

Nuestra especialidad es AWS. También revisamos plataformas en Azure y Microsoft Fabric.

**Servicios relacionados:** [arquitectura e ingeniería de datos](https://arqdata.cl/#servicios). Si la empresa tiene equipo de TI, también ofrecemos una radiografía de sus bases de datos: rendimiento, accesos, respaldos y documentación.

## Qué se puede esperar

- Claridad sobre qué se paga y por qué.
- Procesos y reportes que terminan a tiempo.
- Gasto alineado con el uso real y alertas antes de pasarse del presupuesto.
- Una plataforma que puede crecer sin que el costo crezca a ciegas.

El ahorro posible depende de cada plataforma. Solo se estima después de revisar la facturación y el uso reales.

## A quién le aplica

- Empresas con datos en AWS, Azure o Fabric cuya factura sube sin explicación clara.
- Equipos de TI o de datos con procesos o reportes más lentos de lo necesario.
- Empresas sin alertas de presupuesto o que no saben qué área genera cada costo.

---

[← Anterior: reportes que fallan](03-reportes-que-fallan.md) · [Todos los casos](../README.md) · [Siguiente: preparación para IA →](05-preparacion-ia.md)
