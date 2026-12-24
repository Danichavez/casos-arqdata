# 02 · Datos desconectados

> Caso conceptual. No corresponde a un cliente ni a un proyecto ejecutado.

## Contexto y problema

La empresa usa varios sistemas, cada uno bueno en lo suyo: un ERP para la contabilidad y el inventario, un CRM para la relación con clientes, un sistema de ventas o de despacho, y planillas para lo que ningún sistema cubre.

El problema aparece cuando se necesita una respuesta que cruza sistemas, por ejemplo qué clientes compran más y cuánto cuesta atenderlos. Cada sistema tiene una parte de la respuesta. Juntarlas es trabajo manual, lento y difícil de repetir igual dos veces.

## Consecuencias para el negocio

- Las preguntas que cruzan áreas tardan días en responderse o no se responden.
- El mismo cliente o producto aparece con nombres o códigos distintos en cada sistema.
- Cambiar de ERP o de CRM se vuelve riesgoso, porque nadie sabe bien qué reportes dependen de qué.
- La información para decidir llega tarde.

## Qué revisar

- Qué sistemas tiene la empresa, qué datos guarda cada uno y quién es responsable de ellos.
- Cómo se conectan hoy: exportaciones manuales, integraciones o nada.
- Qué datos se repiten entre sistemas y cómo se identifican (códigos de cliente, producto o sucursal).
- Qué preguntas del negocio necesitan cruzar fuentes.

## Cómo lo abordamos

1. **Mapear las fuentes** y acordar cuál es la fuente oficial para cada dato.
2. **Integrar los sistemas con procesos automáticos de extracción y carga** (ETL/ELT) hacia una base central, sin modificar los sistemas de origen.
3. **Unificar las claves**, para que un cliente o un producto sea el mismo en todos los reportes.
4. **Documentar** de dónde viene cada dato, para que un cambio de sistema no rompa la reportería.

Nos adaptamos al ecosistema de la empresa. Si ya trabaja con Microsoft, la integración se hace ahí. Si no tiene plataforma, proponemos AWS, que es nuestra especialidad.

## Beneficios esperados

- Preguntas que cruzan áreas respondidas desde una sola base.
- Menos trabajo manual para juntar información.
- Cambios de sistema más tranquilos, porque se sabe qué depende de qué.
- Datos disponibles a tiempo para decidir.

## Cuándo aplica

- La empresa usa dos o más sistemas que no conversan entre sí.
- Para responder una pregunta de gestión hay que exportar y cruzar archivos.
- Se viene un cambio de ERP o CRM, o una integración nueva.

---

[← Volver a los casos](../README.md) · [arqdata.cl](https://arqdata.cl)
