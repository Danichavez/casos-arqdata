# 06 · De reportes históricos a decisiones anticipadas

**Analítica, tendencias, escenarios y proyecciones**

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado. La demostración usa datos ficticios.

## El problema

Los reportes de la empresa cuentan bien lo que ya pasó: la venta del mes anterior, el margen del trimestre y el ranking de clientes. Pero las decisiones que importan miran hacia adelante: cuánto comprar, cuánta dotación tener para marzo o cómo va a estar la caja en tres meses.

Esas proyecciones se hacen hoy en una planilla personal, con supuestos que no están escritos y que nadie más puede revisar. Cuando la realidad se aleja de la proyección, nadie sabe si falló el supuesto o el cálculo.

## Qué le cuesta al negocio

- Compras y dotación planificadas tarde o "al ojo".
- Proyecciones distintas según quién las haga.
- Supuestos que nadie revisa porque no están escritos.
- Sorpresas en la caja o en el stock que se podían anticipar.

## Ejemplo

![Demostración con datos ficticios: venta mensual histórica y proyección a seis meses en tres escenarios](../demos/06-decisiones-anticipadas.svg)

En la demo, la proyección muestra que después del peak de diciembre la venta cae en enero y febrero y repunta en marzo (+33% respecto de febrero en el escenario base). Cada escenario tiene sus supuestos escritos. La proyección es una estimación y se compara cada mes con la venta real. Datos: [`06-venta-mensual-historica.csv`](../demos/datos/06-venta-mensual-historica.csv) y [`06-proyeccion-escenarios.csv`](../demos/datos/06-proyeccion-escenarios.csv).

## Qué revisamos

- Qué decisiones se toman hoy mirando hacia adelante y con qué información.
- Si hay historia suficiente y confiable: al menos dos años, con la misma definición en todo el período.
- Qué factores mueven el negocio: estacionalidad, precios, campañas o clientes grandes.
- Cómo se proyecta hoy, quién lo hace y con qué supuestos.

## Cómo lo abordamos

1. **Partir de una base confiable.** Una proyección sobre datos inconsistentes solo repite el error (ver los casos [01](01-cifras-distintas.md) y [03](03-reportes-que-fallan.md)).
2. **Escribir los supuestos de cada escenario** antes de calcular, para que se puedan discutir y revisar.
3. **Proyectar con métodos acordes a los datos**, de lo simple a lo avanzado según lo que el volumen y la historia permitan. A veces una tendencia con estacionalidad basta.
4. **Integrar la proyección al reporte** y compararla cada mes con lo real, para aprender y ajustar.

**Servicios relacionados:** [inteligencia de negocios y reportería](https://arqdata.cl/#servicios) y [arquitectura e ingeniería de datos](https://arqdata.cl/#servicios).

## Qué se puede esperar

- Decisiones de compras, dotación y caja tomadas con semanas de anticipación.
- Un rango de escenarios en lugar de una sola cifra que se presenta como segura.
- Supuestos a la vista, que se pueden discutir en la reunión.
- Proyecciones que mejoran con el tiempo, porque se comparan con lo real.

Ninguna proyección es exacta. Su valor está en anticipar y en mostrar el rango posible.

## A quién le aplica

- Empresas con estacionalidad marcada: retail, distribución, consumo masivo o agroindustria.
- Gerencias de operaciones, finanzas o control de gestión que planifican compras, dotación o caja.
- Empresas que ya tienen reportes históricos confiables y quieren dar el paso siguiente.

---

[← Anterior: preparación para IA](05-preparacion-ia.md) · [Todos los casos](../README.md) · [Conversemos en arqdata.cl](https://arqdata.cl/#contacto)
