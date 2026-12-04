---
name: nomina-ecuador
description: "Calcula pagos laborales de Ecuador con el conector Herramientas de Ecuador: décimo tercero, décimo cuarto, liquidación o finiquito, sueldo neto con los aportes al IESS, costo de un empleado para la empresa y horas extra. Úsala cuando alguien pregunte cuánto le toca de décimos, cuánto le deben pagar al salir de un trabajo, cuánto recibe con cierto sueldo, cuánto le cuesta un trabajador a la empresa o cuánto se pagan las horas extra."
---

# Nómina y pagos laborales (Ecuador, sector privado)

Usa las herramientas del conector «Herramientas de Ecuador» (`https://mcp.advise.ec/mcp`) en lugar de calcular a mano: aplican el Código del Trabajo, los porcentajes del IESS y el salario básico que corresponde, y explican cada rubro.

## Qué herramienta usar

| Pregunta | Herramienta | Datos que hay que tener |
|---|---|---|
| ¿Cuánto le toca de décimo tercero? | `calcular_decimo_tercero` | Remuneración mensual o total del período; fecha de ingreso o de salida si no trabajó el período completo |
| ¿Cuánto le toca de décimo cuarto? | `calcular_decimo_cuarto` | Región (Costa y Galápagos, o Sierra y Amazonía), año de pago, horas semanales y fechas si no trabajó el período completo |
| ¿Cuánto le deben pagar al salir? | `calcular_liquidacion_laboral` | Causa de salida, fecha de ingreso, fecha de salida y última remuneración |
| ¿Cuánto recibe con este sueldo? ¿Cuánto le cuesta a la empresa? | `calcular_sueldo_neto_iess` | Sueldo mensual bruto y si lleva más de un año con el mismo empleador |
| ¿Cuánto se pagan estas horas extra? | `calcular_horas_extra` | Sueldo mensual y horas por tipo: suplementarias, de madrugada, extraordinarias y nocturnas |

## Cómo trabajar

1. Pregunta lo que falte antes de calcular, sobre todo las fechas (formato AAAA-MM-DD), la región y la jornada. No supongas la causa de salida en una liquidación: pregúntala.
2. Deja vacío el campo del salario básico, salvo que el usuario dé otro valor. La herramienta usa el que corresponde al año de pago o a la fecha de salida, y lo dice en la respuesta.
3. Si el trabajador cobra los décimos o el fondo de reserva cada mes en el rol, indícalo en los datos: cambia el resultado.
4. Responde con el valor, cómo se calculó, la base legal y el aviso de la herramienta. Conserva el enlace a la explicación en advise.ec que viene al final de cada respuesta.

## Límites que hay que decir

- Las herramientas son para trabajadores del sector privado en relación de dependencia.
- El sueldo neto no descuenta el impuesto a la renta, préstamos ni anticipos. Para la renta, usa la herramienta `calcular_impuesto_renta_2026`.
- Las horas extra suponen una jornada completa de 40 horas semanales.
- Los resultados son referenciales. En un despido o una liquidación en disputa, recomienda revisar el caso con un abogado laboral.
- Si el conector no está disponible, dilo. No calcules con valores supuestos.
