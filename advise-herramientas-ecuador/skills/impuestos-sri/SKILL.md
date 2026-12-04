---
name: impuestos-sri
description: "Responde preguntas de impuestos y comprobantes del SRI de Ecuador con las calculadoras del conector Herramientas de Ecuador. Úsala cuando alguien pregunte si un RUC o una cédula ecuatoriana es válido, pegue una clave de acceso de 49 dígitos, quiera saber cuándo vence una declaración según el noveno dígito, cuánto impuesto a la renta paga una persona en 2026, cuánto retener en una factura de compra o cuánto es el IVA de un valor."
---

# Impuestos y comprobantes del SRI (Ecuador)

Usa las herramientas del conector «Herramientas de Ecuador» (`https://mcp.advise.ec/mcp`) en lugar de calcular a mano: aplican las tablas, los porcentajes y las fechas vigentes del SRI y devuelven la base legal de cada resultado.

## Qué herramienta usar

| Pregunta | Herramienta | Datos que hay que tener |
|---|---|---|
| ¿Este RUC o esta cédula es válido? ¿De qué tipo o de qué provincia es? | `validar_ruc_o_cedula` | El número |
| ¿Qué dice esta clave de acceso o este número de autorización? | `leer_clave_de_acceso_sri` | Los 49 dígitos |
| ¿Cuándo vence la declaración de IVA, retenciones, ATS o renta? | `vencimientos_tributarios_sri` | RUC, cédula o noveno dígito; tipo de contribuyente; mes y año |
| ¿Cuánto impuesto a la renta pago en 2026? ¿Cuánto me retienen al mes? | `calcular_impuesto_renta_2026` | Ingresos del año, gastos personales y cargas familiares |
| ¿Cuánto retengo en esta factura de compra? | `calcular_retencion_sri` | Concepto del pago, tipo de proveedor y base imponible |
| ¿Cuánto es el IVA? ¿Cuánto es sin IVA? | `calcular_iva` | Monto y si el IVA se agrega o se quita |

## Cómo trabajar

1. Si falta un dato obligatorio, pregúntalo antes de llamar a la herramienta. Para los datos opcionales, usa el valor por defecto que explica cada herramienta y dilo en la respuesta.
2. Para los vencimientos, pregunta el tipo de contribuyente (sociedad, persona natural, RIMPE o contribuyente especial) y si el domicilio principal está en Galápagos. La herramienta cubre de noviembre de 2026 a diciembre de 2027; fuera de ese rango, dilo y remite al calendario del SRI.
3. Para las retenciones, confirma el concepto del pago y el tipo de proveedor, y pregunta si quien paga es contribuyente especial.
4. Responde con el resultado, la base legal y el aviso que trae la herramienta. Conserva el enlace a la explicación en advise.ec que viene al final de cada respuesta.

## Límites que hay que decir

- La revisión del RUC, la cédula y la clave de acceso es solo de formato: no dice a nombre de quién está un RUC, si está activo ni si un comprobante está autorizado. Para eso, remite a las consultas del SRI que trae la respuesta.
- El impuesto a la renta es el de 2026 para personas naturales del régimen general. No incluye exoneraciones por tercera edad o discapacidad, ingresos de regímenes especiales ni los ajustes de Galápagos.
- Los resultados son referenciales. Para una decisión con consecuencias tributarias, recomienda confirmarla con el contador de la empresa o con el SRI.
- Si el conector no está disponible, dilo. No inventes porcentajes, tablas ni fechas.
